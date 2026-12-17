# springtree-ci-workflows

Shared GitHub Actions workflows for SpringTree repositories.

A repository does not copy these definitions; it calls them. One change here
reaches every caller, which is the whole point — a control that has to be
re-applied by hand to each repository is a control that drifts.

The workflows here are the *enforcing* copy of SpringTree's supply-chain
controls. A developer's own setup protects that developer; what CI refuses to
merge is what the control actually rests on.

---

## Calling the supply-chain gates

Add `.github/workflows/compliance.yml` to the repository that should be gated:

```yaml
name: compliance

on:
  pull_request:
    # Required: drafts are skipped below, so this is what runs the gates once
    # a pull request is marked ready. See "Draft pull requests".
    types: [opened, synchronize, reopened, ready_for_review]
  workflow_dispatch:
    inputs:
      full-history:
        description: Scan all history rather than the pull request's range
        type: boolean
        # A manual run has no pull request range, so it scans all history
        # whatever this says; true states what actually happens.
        default: true
  schedule:
    - cron: "0 5 * * 1"

# A second push to the same pull request makes the first run's answer
# irrelevant, so cancel it rather than paying for both. Never cancel the
# scheduled run — it has no successor to replace it.
concurrency:
  group: compliance-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  supply-chain:
    # Skip pull requests from forks and drafts — see "Public repositories and
    # forks" and "Draft pull requests".
    if: >-
      github.event_name != 'pull_request'
      || (github.event.pull_request.head.repo.full_name == github.repository && !github.event.pull_request.draft)
    uses: SpringTree/springtree-ci-workflows/.github/workflows/supply-chain.yml@main
    # Required, even without labs packages — see "Prerequisites".
    permissions:
      contents: read
      id-token: write
    with:
      # `github.event.inputs`, not `inputs`: the latter does not exist on a
      # pull_request event, and referencing it fails the workflow before any
      # job starts.
      full-history: ${{ github.event_name == 'schedule' || github.event.inputs.full-history == 'true' }}
```

Nothing else is required: no secrets, no tokens, no repository variables.

### Prerequisites

- None for visibility. This repository is public, so both public and private
  repositories can call it. A public repository can only call reusable
  workflows that are themselves public; that is why this one is.
- The caller grants `contents: read` and `id-token: write` on the calling job,
  and nothing else. No gate writes. The `licences` job asks for `id-token:
  write` to read packages from the springtree-labs registry (see
  [Private packages from springtree-labs](#private-packages-from-springtree-labs)).
  GitHub checks this before the run starts, including for jobs that would be
  skipped. A caller that does not grant it starts no gate at all, so the
  permission is required even in a repository that uses no labs packages. It
  is only used where a committed `.npmrc` points at the labs registry.

### Draft pull requests

A draft pull request is not gated. While a branch is being built up, every
push would otherwise run every gate; skipping drafts saves those Actions
minutes. A draft cannot be merged, so nothing reaches the default branch
ungated.

The gates run when the pull request is marked ready for review, and on every
push after that. That depends on `ready_for_review` in the `pull_request`
types: it is not one of GitHub's defaults, so the `types:` line and the draft
condition in the `if:` belong together — add both or neither.

### Public repositories and forks

The `if:` on the calling job is required in every public repository and
harmless in private ones, so the example carries it everywhere.

Without it, anyone can fork a public repository, open a pull request, and have
the gates run on their code — on our runners. The `licences` job installs the
pull request's dependencies to read their licences, so a malicious pull request
would get code execution before anyone had looked at it. The guard skips a
pull request whose head lives in another repository; pushes, pull requests
from branches in the repository itself, and the weekly scan run as normal.

The cost: a fork's pull request never reports the required checks, so it
cannot be merged as-is. A maintainer reviews it first and then pushes the
change to a branch of the repository itself, where the gates run. That review
is the point — code from outside is read before it is executed.

Run logs of a public repository are public. `gitleaks` redacts what it finds;
TruffleHog prints the matched value. A secret found in a public repository is
already in public history, so the log exposes nothing new — it only makes it
easier to find. Rotate it either way.

---

## Checking the pull request title

A squash merge turns a pull request into one commit, and release tooling such as
release-please reads that commit to decide the next version and write the
changelog. Its message must therefore be a Conventional Commit. A commit hook
only checks commits made locally; the message GitHub builds at merge time is
checked here.

Add `.github/workflows/pull-request-title.yml` to the repository:

```yaml
name: pull-request-title

on:
  pull_request:
    # edited reruns the check when only the title changes.
    types: [opened, edited, reopened, synchronize]

# A newer title or push makes the running check irrelevant.
concurrency:
  group: pull-request-title-${{ github.ref }}
  cancel-in-progress: true

jobs:
  pull-request-title:
    uses: SpringTree/springtree-ci-workflows/.github/workflows/pull-request-title.yml@main
    permissions:
      contents: read
      pull-requests: read
```

Then require the `pull-request-title / conventional` check in the branch
ruleset.

The check judges the text GitHub will actually use as the squash commit's
message. That depends on the repository's "Default commit message" setting for
squash merging:

| Setting                                 | Commits in the pull request | Checked                  |
| --------------------------------------- | --------------------------- | ------------------------ |
| any of the three "Pull request title…"  | any                         | the title                |
| "Default message"                       | one                         | that commit's message    |
| "Default message"                       | several                     | the title                |
| unreadable                              | one                         | the title and the commit |
| unreadable                              | several                     | the title                |

**In practice the setting is unreadable.** GitHub only shows merge settings to a
token that can write to the repository, and the check's token can only read. So
a pull request with several commits has its title checked, and one with a
single commit has both its title and that commit checked, because either could
land. A single commit that is not conventional, such as "Update README.md" from
GitHub's web editor, fails the check even where only the title would land. Reword
the commit, or push a second one.

- **The rules are `@commitlint/config-conventional`**, the same the
  `coding-guidelines` commit hook installs. A repository's own commitlint config
  is not read: the rules are decided once, here.
- **Body and footer lines may be any length.** Release tooling does not read
  line wrapping, and a long URL or endpoint path cannot be wrapped. The header
  is still limited to 100 characters.
- **Merge, revert and `fixup!` messages fail.** commitlint passes them
  unchecked by default, but release tooling cannot read them. A pull request
  made with GitHub's Revert button needs its title changed to `revert: …`.
- **Drafts are checked too.** The check takes seconds, and a title fixed early is
  one less surprise at merge time.
- **Forks are checked too.** The check runs none of the pull request's code; it
  reads the title and commit message as text.
- **Only squash merges are covered.** A repository that also allows merge
  commits or rebasing lands every commit of the pull request, and this check
  does not look at those. Allow squash merging only, or rely on the commit hook
  for the rest.
- commitlint is installed at a pinned version, under the same quarantine window
  as every other dependency.

Dependabot's default titles, such as "Bump lodash from 4.17.20 to 4.17.21", fail
the check. Give each update in `.github/dependabot.yml` a commit message prefix,
which Dependabot uses in both the title and the commit:

```yaml
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
    # Produces "chore: bump lodash from 4.17.20 to 4.17.21".
    commit-message:
      prefix: chore
```

Pick the type by what release tooling should do with it: `chore` releases
nothing, `fix` makes a patch release.

---

## Checking the branch name

A branch cannot be renamed under an open pull request: a wrong name means
pushing it again under a new name and opening a new pull request. A pre-push
hook catches the name before it leaves the machine; a required check enforces
it on every pull request.

### The rule

| A branch name is allowed when it                    | Examples                                         |
| --------------------------------------------------- | ------------------------------------------------ |
| starts with one of the prefixes below and a name    | `feat/export-endpoint`, `release/v2.1.0`         |
| is a long-lived integration branch, exactly         | `beyond`, `develop`, `next`                      |
| is created by a bot                                 | `dependabot/…`, `release-please--…`              |

The prefixes: `build/`, `chore/`, `ci/`, `docs/`, `feat/`, `fix/`, `hotfix/`,
`perf/`, `refactor/`, `release/`, `test/`. Apart from `hotfix/` and `release/`
they are the commit types of the pull request title.

- A bare prefix such as `feat/` is refused: a name must follow.
- Integration branch names match exactly, so `next-thing` or `develop/x` still
  need a prefix.
- Names are case-sensitive, as git compares them: `Feat/x` is refused.

### The required check

Add `.github/workflows/branch-name.yml` to the repository:

```yaml
name: branch-name

on:
  pull_request:
    types: [opened, reopened, synchronize]

# A newer push makes the running check irrelevant.
concurrency:
  group: branch-name-${{ github.ref }}
  cancel-in-progress: true

jobs:
  branch-name:
    uses: SpringTree/springtree-ci-workflows/.github/workflows/branch-name.yml@main
    permissions:
      contents: read
```

Then require the `branch-name / conventional` check in the branch ruleset, the
same way as the pull request title check. Like that check, it runs on drafts
and forks: it reads the branch name as text and runs none of the pull request's
code.

### The pre-push hook

The hook gives the same answer before the push. It is feedback, not
enforcement: `git push --no-verify` skips it, and the required check still
refuses the pull request. It checks the name each branch gets on the remote,
which is what the pull request will carry. Deleting a branch and pushing a tag
are not checked, and `main`, `master` and `support/<version>` are let through
as well: they are pushed, but never a pull request's branch. A support branch
holds a released line for hot-fixes; it is created by pushing the release's
commit, and hot-fixes reach it through `hotfix/` pull requests.

#### A new pre-push hook

For a repository without a `.husky/pre-push`:

```sh
#!/bin/sh
#
# Refuses to push a branch whose name breaks the SpringTree convention.
#
# A branch cannot be renamed under an open pull request, so a wrong name found
# by CI means a new pull request. This catches it first. Feedback, not
# enforcement: `git push --no-verify` skips it, and the branch-name check in CI
# still applies. The rule: https://github.com/SpringTree/springtree-ci-workflows#checking-the-branch-name
#

set -eu

# Exit 0 when branch name $1 is allowed. Shell patterns, matched in order and
# case-sensitively, as git compares branch names:
# - beyond, develop, next: long-lived integration branches, exact names only
# - main, master: pushed, but never a pull request's branch
# - support/?*: a released line for hot-fixes, pushed directly, never a pull
#   request's branch either; a name must follow, as for the prefixes
# - dependabot/*, release-please--*: branches bots create and name
# - <prefix>/?*: a conventional prefix followed by at least one character
#
branch_name_allowed() {
  case "$1" in
    beyond | develop | main | master | next) return 0 ;;
    support/?*) return 0 ;;
    dependabot/* | release-please--*) return 0 ;;
    build/?* | chore/?* | ci/?* | docs/?* | feat/?* | fix/?* | hotfix/?* | perf/?* | refactor/?* | release/?* | test/?*) return 0 ;;
  esac
  return 1
}

# $1 is what git passes on stdin: one line per ref being pushed, as
# <local ref> <local sha> <remote ref> <remote sha>. Returns 1 when any pushed
# branch has a name that is not allowed, after reporting every one of them.
#
check_pushed_branch_names() {
  # Prefixed names: POSIX sh has no local variables, so these are visible to
  # the rest of a hook this is copied into.
  branch_names_refused=0
  while read -r _local_ref local_sha remote_ref _remote_sha; do
    # A deletion pushes the all-zero SHA.
    case "$local_sha" in 0000000000000000000000000000000000000000) continue ;; esac
    # Tags and other refs are not branches.
    case "$remote_ref" in refs/heads/*) ;; *) continue ;; esac
    pushed_branch="${remote_ref#refs/heads/}"
    if ! branch_name_allowed "$pushed_branch"; then
      echo "Branch '${pushed_branch}' must start with build/ chore/ ci/ docs/ feat/ fix/ hotfix/ perf/ refactor/ release/ or test/ followed by a name, e.g. feat/export-endpoint. Rename it before pushing: git branch -m <new-name>" >&2
      branch_names_refused=1
    fi
  done <<PUSHED_REFS
$1
PUSHED_REFS
  return "$branch_names_refused"
}

# stdin can be read only once; keep it for any check added below.
pushed_refs="$(cat)"
# An up-to-date push passes no refs: nothing to check or scan.
[ -n "$pushed_refs" ] || exit 0
check_pushed_branch_names "$pushed_refs" || exit 1
```

#### Adding it to an existing pre-push hook

A hook that already reads the pushed refs, such as a gitleaks hook, cannot
read them a second time: git passes them on stdin once.

1. Copy the two functions above into the hook, near the top: after the shebang
   and any `set` line.
2. Directly below them, add the last four lines of the hook above. They must
   come before anything else reads stdin and before any early `exit`: they read
   the refs once, stop when nothing is pushed, and check the names.
3. Find the loop that reads git's stdin: `while read … done` with nothing
   piped into it. Make it read the kept refs instead, by putting the here-doc
   directly after its `done`, before any `||`, `|` or `>`, which stay after it
   (`done <<PUSHED_REFS || true`). The two lines after it must start at the
   beginning of the line, however far the loop is indented:

   ```sh
   done <<PUSHED_REFS
   $pushed_refs
   PUSHED_REFS
   ```

A hook that exits early, for example when gitleaks is not installed, still
checks the names first, because the check sits above it.

---

## The gates

Four jobs, run in parallel, with no dependency between them — one failure does
not prevent the other three from reporting. A pull request therefore shows every
problem it has in one run rather than one problem per push.

| Job          | What it refuses                                                                         | Tool                    | Sends anything out |
| ------------ | --------------------------------------------------------------------------------------- | ----------------------- | ------------------ |
| `secrets`    | A credential committed anywhere in the scanned range                                      | gitleaks and TruffleHog | No                 |
| `licences`   | A dependency whose licence is not on the allow-list                                       | `@lizenz/checker`       | No                 |
| `code`       | A code pattern the ruleset classes as a security defect, introduced by the change         | Semgrep CE              | No                 |
| `quarantine` | A repository whose committed configuration does not enforce the package-cooldown window   | built in                | No                 |

On the last column: TruffleHog runs with verification disabled, so no candidate
secret is ever sent to a provider to see whether it authenticates. Semgrep runs
with metrics off. Both are deliberate and both are commented at the call site —
read those comments before changing either.

### `secrets`

Two tools rather than one, for the union of their detector sets. Both run in git
mode over a range: a pull request is scanned for what it introduces, and the
scheduled run re-scans all history, which catches a rewritten history a range
scan cannot see.

Filesystem mode is deliberately not used. It has no `.gitignore` support, so it
flags a developer's local `.env` on every run — invisible in CI, where a fresh
checkout has none, and noisy everywhere else. A gate that cries wolf locally
while showing green in CI stops being read.

Four kinds of TruffleHog finding are set aside in every repository, each with a
notice in the log: package integrity hashes, JDBC URLs without credentials,
embedded fonts and commit SHAs.

Package integrity hashes: several of TruffleHog's detectors are a keyword followed by a run of alphanumerics, and a
base64 or hex hash satisfies that by chance — `TLy` and `Box` both fire on npm
and Bun `sha512-` values. A finding is set aside, with a notice in the log, only
when its value lies wholly inside a hash on the line it was found on:

- `sha1/256/384/512-<base64>`: SRI integrity, used by npm, Bun, Yarn and pnpm
- `sha1/256/384/512:<hex>`: pip and Poetry
- `h1:<base64>`: `go.sum`

Lockfiles are not excluded, which is what TruffleHog's maintainers suggest
([#3370](https://github.com/trufflesecurity/trufflehog/issues/3370)): a lockfile
can carry a registry token in a `resolved` URL, and that must still fail. A
secret shaped exactly like one of these hashes would pass; that is the trade.

JDBC URLs: the JDBC detector reports every JDBC URL, though the secret it looks
for is a password, and configuration usually passes credentials separately. A
JDBC finding is set aside only when every JDBC URL on its line has the bare
form `jdbc:<driver>://<host>[:<port>][/<database>]`, where host, port and
database may be `${...}` interpolations. A URL with userinfo, parameters or
properties stays a finding.

Embedded fonts: a font embedded in code as base64 is a long run of
random-looking characters, which keyword detectors match by chance. A finding is
set aside only when its value lies inside a base64 run of at least 1000
characters, on its line, that decodes to a TrueType, OpenType, font collection,
WOFF or WOFF2 file, recognised by the format's first four bytes. Base64 that
decodes to anything else, such as an encoded key file, stays a finding.

Commit SHAs: some API tokens are 40 characters, like a commit SHA, so a detector
fires on a SHA when its keyword is nearby. Pinning `cloudflare/wrangler-action`
by commit is reported as a Cloudflare token. A finding is set aside only when
its value is exactly the SHA in one of these lines:

- `uses: <owner>/<repo>[/<path>]@<sha>`: a pinned action or reusable workflow
- `<sha>:<file>:<detector>:<line>` in `.gitleaksignore` or `.trufflehogignore`

A 40-character hex secret in exactly that place would pass; that is the trade.

No detector is switched off. Both tools run with the organisation's
configuration only:

| Mechanism                               | Honoured |
| --------------------------------------- | -------- |
| `.gitleaksignore` at the repository root | yes, for gitleaks findings |
| `.trufflehogignore` at the repository root | yes, for TruffleHog findings |
| `.gitleaks.toml` in the repository      | no — gitleaks runs with its pinned default rules |
| inline `gitleaks:allow` comments        | no       |
| inline `trufflehog:ignore` comments     | no       |

These two files are the only places a repository accepts a finding, including
one in history, which cannot be edited. Each tool reads only its own file, so a
value both tools report needs an entry in both. They hold one fingerprint per
line, with a comment on the line above saying why: a secret that was rotated, or
a value that was never one, such as a match in a bundled third-party file.

TruffleHog itself can only exclude whole paths, not one finding;
`.trufflehogignore` is read by this gate. A failed run prints each finding's fingerprint, ready to copy:

```
# <commit>:<file>:<detector>:<line>
# Never a secret: sample value in a bundled library
3f1c0e5a9b7d2c4e6f8091a2b3c4d5e6f7089abc:vendor/library.min.js:Box:12
```

- **An entry accepts one detector on one line of one commit.** Wildcards and
  whole files are not supported. An accepted finding is still named in a notice.
- **Never put the secret's value in the file**, not even in the comment.
- **A squash merge creates a new commit.** An entry made for a pull request's
  commit does not match it, so the scheduled scan reports the finding again
  under the new commit. Add the new fingerprint then. Where possible, avoid this
  by removing the value before the merge.

Both files belong under security-officer review in `CODEOWNERS`, with the other
lines in [Who decides what](#who-decides-what). The gate fails when a repository
has one of these files and `CODEOWNERS` does not give it an owner:

- the file needs a line of its own, with an owner; a `*` line does not count
- no wildcard line that also matches it may follow, because the last match wins
- the file must be a regular file, not a symbolic link

A repository without the files needs no lines. Add the line in an earlier pull
request than the file: GitHub reads `CODEOWNERS` from the base branch, so a line
added together with the file does not yet request that review. The gate cannot
see whether the ruleset requires code owner review.

An inline comment can sit in any file, so no review rule can cover it; that
is why both kinds are ignored.

### `licences`

Reads the installed dependency tree, not GitHub's dependency graph. The graph
does not fully resolve Bun lockfiles in either format, so on a Bun repository it
sees a fraction of what is installed and a licence check built on it would pass
without having looked at most of the dependencies.

Every directory with its own lockfile is installed and checked, not just the
repository root — that is what a lockfile means, and a subdirectory resolving
its own tree is a tree nothing else reads. A workspace package has no lockfile
of its own, so each tree is still installed exactly once.

A pull request checks only the roots whose dependencies it changed: a root is
checked when the pull request changes its lockfile, any `package.json` under
it, its `.npmrc` or its `bunfig.toml`. A pull request that changes none of
those passes without installing anything. Every root is checked when:

- the pull request changes `licence-exemptions.json`, because removing an
  exemption can fail a root whose dependencies did not change
- the pull request changes a workflow, because the caller decides which version
  of the gates runs
- the run is not a pull request: the scheduled scan and a manual run check
  every root

A change to the allow-list here therefore reaches a repository's unchanged
roots through its next scheduled scan, not through its open pull requests.
Unused exemptions are only reported when every root was checked.

Each root installs with the package manager its lockfile belongs to:
`npm ci --ignore-scripts --no-audit --no-fund` beside a `package-lock.json`, `bun install
--frozen-lockfile --ignore-scripts` beside a `bun.lock` or `bun.lockb`. Bun
cannot stand in for npm here. It migrates `package-lock.json` to its own format
and then fails because the frozen lockfile changed. A root with both lockfiles
installs with Bun and warns that `package-lock.json` was not read.

In private and internal repositories npm's download cache (`~/.npm`) is kept
between runs, keyed on every `package-lock.json`. Only downloads are cached,
never `node_modules`, so every tree is still installed by the gate itself. npm
checks each cached download against the lockfile's integrity hash and fetches
it again when it does not match. A pull request only restores the cache; the
scheduled scan and manual runs save it, and only when no cache was found under
the current lockfiles. A pull request's own cache would be
visible to that pull request alone, so uploading it cost more than it saved.
Public repositories install without the cache.

The allow-list fails closed: a licence nobody has classified is refused until
someone looks at it, and a malformed list refuses everything rather than
permitting everything. A package whose metadata names a licence that is not a
valid SPDX identifier is refused for the same reason — the string cannot be
matched against anything, so it is a question for a person rather than a pass.

A licence is read as an SPDX expression, not matched as text:

| Licence                          | Passes when                    |
| -------------------------------- | ------------------------------ |
| `A OR B`                         | either is allowed              |
| `A AND B`                        | both are allowed               |
| `A WITH <exception>`             | `A` is allowed                 |
| anything that does not parse     | never                          |

Identifiers and operators are matched regardless of case: SPDX says identifiers
are case-insensitive, and a lower-case operator such as `mit or isc` can only
mean one thing. `@lizenz/checker` supplies the
inventory of installed packages and their licences; the decision is made by the
workflow's own licence policy, which also reports every refused package in one
run rather than stopping at the first.

`Unlicense` on the list is the public-domain dedication. It is not `UNLICENSED`,
which npm uses for the opposite — proprietary, no permission to use at all.
Never add `UNLICENSED`: a package carrying it is one we have no right to ship.

The repository's own packages are not checked. Each tracked `package.json` is
excluded by its `name@version` (or `name` when it has no version), because a
private package without a `license` field reads as `UNLICENSED` and would fail
every private repository on itself. `--excludePrivatePackages` is deliberately
not used: a git or `file:` dependency can be marked private and still be someone
else's proprietary code.

A repository with manifests but no lockfile warns rather than fails: nothing can
be installed from a frozen lockfile, so nothing can be read.

#### Private packages from springtree-labs

A dependency from the springtree-labs Artifact Registry cannot be installed
without logging in, so the gate logs in when any tracked `.npmrc` (comment
lines aside) maps a scope to a URL of the form
`https://<region>-npm.pkg.dev/springtree-labs/<repository>/`. It logs in as
`gha-consumer`, which can only read the labs registries, through Workload
Identity Federation. The repository must be listed in springtree-labs'
`github_consumer_repositories`, or the login step fails.

How exposure is kept down:

- `id-token: write` is granted to the `licences` job only. The other gates
  never get it.
- The login yields a short-lived access token, not a credentials file.
- The token is written to the user-level `~/.npmrc`, keyed to the labs URLs
  only, and removed once every root is installed, before the checker runs.
- Install scripts never run.

#### Clarifications

Some packages name their licence in a form no tool can match — `url-template`
declares `"license": "BSD"`, which is not an SPDX identifier, though its text is
BSD-3-Clause verbatim. A clarification states what the licence actually is:

```json
{
  "url-template@2.0.8": {
    "licenses": "BSD-3-Clause",
    "licenseFile": "LICENSE",
    "checksum": "70723b90e3f26aa2808616e846cd8cd349fe33864fd328a91a5bb9d33e58e9d9"
  }
}
```

This is not a waiver. The entry names one version and carries the SHA-256 of the
licence text it was read from, so if upstream ever changes that text the checksum
stops matching and the gate fails until someone reads it again — a clarification
cannot outlive its evidence. `licenseFile` resolves inside the package's own
directory, so it is `LICENSE`, never `node_modules/…/LICENSE`.

The set lives in the workflow and nowhere else, so the same reading is not
re-done in each repository. There is no repository-local clarifications file: a
clarification states what licence a package has, so a local one could restate a
refused licence as an allowed one. That is a licence decision — see
[Who decides what](#who-decides-what).

#### Exemptions

A clarification says what a licence *is*. An exemption says a package is accepted
*despite* its licence. That is a decision for one package in one repository,
narrower than adding the licence to the allow-list for everyone. Record it in
`licence-exemptions.json` at the repository root, naming the package and the
one licence it is accepted under:

```json
{
  "@img/sharp-libvips-linux-x64": {
    "licence": "LGPL-3.0-or-later",
    "reason": "libvips, loaded as a shared library by sharp. Server-side only, so nothing is distributed"
  },
  "lightningcss@1": {
    "licence": "MPL-2.0",
    "reason": "Build-time CSS transformer for Vite 8 and Tailwind 4, used unmodified",
    "withOptionalDependencies": true
  }
}
```

- **Bound to the licence, not the version.** Upgrades pass without touching the
  file. If the package is relicensed, the exemption stops applying and the gate
  fails until someone decides again. A relicence to something already on the
  allow-list passes, with a warning that the entry is no longer needed.
- **Keys:** a package name (any version), `name@major` (`lightningcss@1`, so a
  new major is looked at again) or an exact `name@x.y.z`. Ranges and tags are
  refused.
- **`withOptionalDependencies`** extends the exemption to the package's own
  optional dependencies — the per-platform native binaries packages such as
  `lightningcss` ship as `lightningcss-darwin-arm64` and friends — but only
  those under the same licence.
- **Every entry needs a licence and a reason.** The reason is printed in the run
  log, so the decision is on record with the code that needed it. Unknown fields
  are refused, so a `"license"` typo cannot leave an entry silently doing
  nothing.
- **Stale entries are warned about.** An exemption matching no installed package
  is reported, so the list cannot quietly fill up.
- No file means no exemptions. The path is fixed, so the CODEOWNERS line below
  cannot be sidestepped by pointing the gate at another file.

A licence that keeps needing exemptions across repositories is a candidate for
the allow-list instead — decided on the licence, not package by package.

#### Who decides what

| Decision                                  | Where                                   | Reviewed by                    |
| ----------------------------------------- | --------------------------------------- | ------------------------------ |
| Which licences are acceptable             | allow-list in this workflow             | this repository's code owners  |
| What licence a package actually has       | clarifications in this workflow         | this repository's code owners  |
| Accepting one package despite its licence | `licence-exemptions.json` in the project | the project's Security Officers |

None of the first two are inputs, so a calling repository cannot widen the
allow-list or restate a package's licence. It can only accept packages one at a
time. Give that file, the caller that wires up the gates and `CODEOWNERS`
itself an owner outside the project team — below the `*` line, because the last
matching line wins:

```
/licence-exemptions.json            @SpringTree/security-officers
/.github/workflows/compliance.yml   @SpringTree/security-officers
/.gitleaksignore                    @SpringTree/security-officers
/.trufflehogignore                  @SpringTree/security-officers
/CODEOWNERS                         @SpringTree/security-officers
```

The caller matters as much as the file: whoever can edit it can drop the gates,
pin an old version of this workflow or loosen the quarantine. `CODEOWNERS`
decides who reviews all of these, so it needs the same owner; use the path where
the file lives, such as `/.github/CODEOWNERS`. None of these lines does anything
unless the team has write access to the repository and a ruleset on the default
branch requires review from code owners.

### `code`

Semgrep with a baseline. A pull request is answerable for what it introduces,
not for everything that was already there — without a baseline, every
pre-existing finding blocks every change, which is how a gate gets switched off
rather than satisfied. The scheduled run has no baseline and sees the lot.

A confirmed false positive is accepted with an inline comment on the line above
the finding, naming the rule and the reason:

```ts
// nosemgrep: <rule-id> -- the metadata server is HTTP-only and reachable only from inside Google Cloud
```

The comment sits next to the code it excuses, so the pull request's reviewer
sees both in the same diff. A bare `nosemgrep` without a rule ID silences every
rule on that line, and is not accepted in review. `.semgrepignore` is not the way
to accept a finding: it drops whole files from the scan.

### `quarantine`

A freshly published malicious package version is caught by waiting rather than
by scanning, so both package managers are configured to refuse a version younger
than the quarantine window. This gate checks that the repository carries that
configuration:

| Check                                                            | Verdict on failure |
| ---------------------------------------------------------------- | ------------------ |
| `.npmrc` sets `min-release-age` at or above the window (npm)      | fail               |
| `bunfig.toml` sets `minimumReleaseAge` under `[install]` (Bun)    | fail               |
| `.npmrc` carries no literal credential (an `${ENV}` ref is fine)  | fail               |
| the Bun lockfile is the text format, not `bun.lockb`              | warn               |

**The files are required beside every `package.json`, at any depth**, not only
at the repository root. That is not belt-and-braces; it is what the two package
managers actually do:

| Install run in | npm reads the root `.npmrc` | Bun reads the root `bunfig.toml` |
| -------------- | --------------------------- | -------------------------------- |
| the repository root | yes | yes |
| a package inside a declared workspace | **no** | yes |
| a subdirectory with its own manifest, no root manifest | **no** | **no** |

npm resolves project configuration from the nearest ancestor holding a
`package.json` and stops there; Bun walks up to the workspace root. So a root
config file is read by nothing at all when someone runs an install inside a
subdirectory that carries its own manifest — and checking only the root would
report green for a monorepo that enforces the window nowhere.

Two things keep that from becoming noise. A manifest that declares no
dependencies and no `workspaces` installs nothing, so it is skipped — which is
most test fixtures. Anything left that is genuinely not an install location goes
in `quarantine-exclude` on the caller, where someone can be asked why.

A repository with no `package.json` anywhere installs nothing from a package
registry, so the gate reports that and passes.

Which of the two files is required follows the committed lockfiles. The
nearest lockfile at or above the `package.json` decides, because a workspace
package resolves through its root's lockfile and has none of its own:

| Nearest lockfile                  | Required          |
| --------------------------------- | ----------------- |
| `package-lock.json`               | `.npmrc`          |
| `bun.lock` or `bun.lockb`         | `bunfig.toml`     |
| both                              | both              |
| none at or above the manifest     | both              |

The last row is the safe default. Without a lockfile the manager is unknown, and
guessing wrong would exempt the location without anyone noticing. A
`packageManager` field is not read. It is usually absent and nothing enforces
it. Running Bun in an npm project creates a `bun.lock`, and committing it
switches the Bun check back on.

#### Exempting a package from the window

A package that must install before the window has passed, such as one of our
own packages released for immediate use, is exempted by name in the same file
that sets the window. Repeat the exemption beside every `package.json` that
installs the package, for the reason given above.

npm, in `.npmrc`:

```ini
min-release-age=7
# One line per package name or glob.
min-release-age-exclude[]=@springtree/*
```

Bun, in `bunfig.toml`:

```toml
[install]
minimumReleaseAge = 604800
# Exact package names only.
minimumReleaseAgeExcludes = ["@springtree/example-package"]
```

- **Only the named package is exempt.** Its own dependencies still wait out the
  window, unless they are exempted too.
- **npm takes globs, Bun does not.** A scope glob such as `@springtree/*` works
  in `.npmrc`, but in `bunfig.toml` it matches nothing, so the window still
  applies. List every package by name for Bun.
- **The registry does not change.** An exempted package is still fetched from
  wherever its scope points, so exempt only names nobody else can publish.
- **The gate does not check the list.** It reads only the window setting, so
  an exemption is accepted by whoever reviews the pull request that adds it.

Tested with npm 11.19 and Bun 1.4.5.

---

## Inputs

| Input                  | Default                                      | Effect                                                           |
| ---------------------- | -------------------------------------------- | ---------------------------------------------------------------- |
| `full-history`         | `false`                                      | Scan all history instead of the pull request's range              |
| `code-scan-rules`      | `p/default`                                  | Semgrep ruleset                                                   |
| `min-release-age-days` | `7`                                          | The package quarantine window the `quarantine` gate enforces      |
| `quarantine-exclude`   | none                                         | Semicolon-separated globs of `package.json` paths the gate ignores |

`min-release-age-days` is the single place the window is stated; the seconds
value Bun wants is derived from it, so the two settings cannot come to disagree.
The window itself is a management decision recorded in the secure development
standard — change it there first, and here to match.

---

## Required status checks

A job's name becomes the status check, reported as `<caller job> / <job>`. With
the caller above, the four checks are:

```
supply-chain / secrets
supply-chain / licences
supply-chain / code
supply-chain / quarantine
```

The pull request title check reports as `pull-request-title / conventional`,
and the branch name check as `branch-name / conventional`.

Renaming a job here silently turns a required check on a caller into one that
never reports — and a check that never reports is indistinguishable from one
that has not finished, so the pull request simply waits forever. Job names and
the branch ruleset change together.

---

## Pinning

Callers may pin to a commit SHA instead of `@main`. That guarantees a caller's
gates never change without an explicit bump, and costs an update in every
repository whenever a gate is improved or a tool is upgraded.

The `@main` form is what the starter repositories ship, on the reasoning that a
security gate improving without being asked is the behaviour we want, and that
`main` here is protected and code-owner reviewed. Pin a repository that needs a
reproducible pipeline more than it needs the newest gate.

Tool *versions* are pinned regardless of which form the caller uses: scanner
binaries by version and SHA-256, container images by digest, third-party actions
by commit SHA. A mutable action reference is exactly what the quarantine gate
exists to prevent, so this repository does not use one.

A tool version is adopted only once its release has cleared the same quarantine
window every other dependency has to clear.

A pinned tool only gains new detectors and rules when someone raises the pin,
and Dependabot does not read versions held in env values or image digests. The
`tool-pins` workflow runs on the first of every month, and on demand, and
compares every pin with the newest release out of quarantine: the scanner
binaries, the Semgrep image, Bun, the licence checker, commitlint and every
action pinned by commit. It fails when a pin is behind or cannot be resolved,
and its run summary has a table naming what to raise. It reports; raising a pin stays a
reviewed change here.

---

## Relation to the developer tool

`stc.sh`, the SpringTree compliance tool, checks a **developer's machine**: that
the required tools are installed and that the global npm and Bun configuration
carries the quarantine window. It lives in the ISMS repository, where the rules
it enforces are decided.

These workflows check a **repository**: the files it has committed. The two do
not share an implementation and are not meant to — different subjects, and
sharing one would mean handing every caller a way to reach a script in a private
repository, which needs a cross-repository token the per-repository
`GITHUB_TOKEN` is not.

A developer whose machine is set up correctly can still push a repository that
fails `quarantine`, and vice versa. Both are needed.

---

## Changing a gate

1. Open a pull request. `main` is protected; the self-check workflow runs these
   gates against this repository on every pull request.
2. A gate that becomes stricter breaks callers that were passing. Say so in the
   pull request, and check whether the change wants a grace period as a warning
   before it becomes a failure.
3. If a job is renamed, update the branch rulesets that require it in the same
   change.
