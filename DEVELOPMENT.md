# Development

This document describes aspects of the project relevant to developers of Tinny
itself.

## Running CI checks locally

Every CI check is a [mise] task, and CI runs exactly those tasks, so what passes
locally passes in CI. With mise installed, `mise install` fetches the pinned tools
(git-cliff, cargo-deny, cargo-semver-checks, actionlint, zizmor, shellcheck); the
Rust toolchain comes from `rust-toolchain.toml` via rustup.

```sh
# Everything, cheapest first, stopping at the first failure
mise run ci

# The same, against the commit a release of HEAD would create (see below).
# Fetch first, so the base branch and tags are current.
git fetch origin --tags
mise run ci:release-preview
```

Or one stage at a time, in the order CI runs them:

| Task | Runs |
|---|---|
| `mise run lint` | `workflow-lint` (actionlint, zizmor), `shellcheck`, `fmt`, `deny` (cargo-deny), `clippy` |
| `mise run test` | `cargo test` |
| `mise run docs` | `cargo doc`, denying warnings |
| `mise run semver` | cargo-semver-checks: does the version cover the public-API changes since the last published release? |
| `mise run publish-dry-run` | `cargo publish --dry-run` |
| `mise run package [TARGET]` | tests for TARGET (default: the host), its release build, and its archive in `target/package/` |

`mise run ci` checks your working tree as it is, so two stages say less there than in
CI: `semver` compares against an unbumped version, and `publish-dry-run`, like `cargo
publish`, refuses uncommitted changes and warns that the version is already published.
`ci:release-preview` checks what CI checks, but from your last commit.

`package` runs what it builds, so it only handles targets your machine can run: CI
packages each target on a matching runner (arm64 Linux included). Other targets need
`rustup target add TARGET`, and `x86_64-unknown-linux-musl` needs musl-tools.

`mise run prepare` makes the release commit on its own: HEAD rebased onto
`origin/HEAD` (or `origin/$RELEASE_BASE_BRANCH`, or `--base REF`), version bumped,
`CHANGELOG.md` updated, tagged. It works in a clone under `target/release-preview/`,
so your checkout, branches and tags are never touched.

## Build and Release

Releasing is automated, driven by conventional commits: nobody manually bumps
`Cargo.toml`, writes `CHANGELOG.md`, creates a tag, merges a PR, or runs `cargo
publish`. A PR only reaches its base branch by being released, and every release
publishes a new version.

| File | What it does |
|---|---|
| [`.github/workflows/build.yaml`](.github/workflows/build.yaml) | Build: on every push, checks the commit a release would create |
| [`.github/workflows/release.yml`](.github/workflows/release.yml) | Release: merges and publishes a PR |
| [`.github/actions/setup-rust/`](.github/actions/setup-rust/action.yaml) | Installs mise, its tools, and the Rust toolchain |
| [`.github/actions/checkout-prepared/`](.github/actions/checkout-prepared/action.yaml) | Checks out the commit `prepare` made |
| [`scripts/prepare-release.sh`](scripts/prepare-release.sh) | Rebases, bumps the version, writes the changelog, commits and tags (`mise run prepare`) |
| [`scripts/package.sh`](scripts/package.sh) | Tests, builds and archives one target (`mise run package`) |
| [`cliff.toml`](cliff.toml) | How git-cliff reads commits and writes the changelog |
| [`mise.toml`](mise.toml) | The pinned tools, and every CI task |

Some of the pipeline's configuration lives outside the repository, in GitHub's
and crates.io's settings: see [Setting up a repository](#setting-up-a-repository).

### Build

[Build runs][build-runs] on every push, except the release App's (a release has
just checked those commits). It doesn't check the branch as pushed, but the commit a release
of it would create: [`scripts/prepare-release.sh`](scripts/prepare-release.sh)
rebases it onto the base branch (the `RELEASE_BASE_BRANCH` repository variable, or
the default branch), sets the version [git-cliff] computes from the commits since
the last release (or a higher one already in `Cargo.toml`), updates `CHANGELOG.md`,
commits and tags. That fails if the branch doesn't rebase cleanly, if any commit
isn't conventional, or if the version is already tagged or on crates.io. Then,
cheapest first, each stage only if the last passed:

1. `prepare`
2. `lint`
3. `test`, `docs`, `semver`, `publish-dry-run`
4. `package`, for each release target, including a check that `can --version`
   reports the release version (build.rs's release-build path)

Every cargo command uses `--locked`, so the branch's `Cargo.lock` is what gets built
and released; prepare only changes our own package's version in it.

### Releasing a pull request

When a PR is ready:

1. Open [Actions → Release][release-runs] and click **Run workflow**.
2. Under "Use workflow from", choose the PR's base branch.
3. Enter the PR number, and run it.

Or, from the command line:

```sh
gh workflow run release.yml --ref main -f pr=NUMBER
```

The workflow:

1. checks the PR is open, not a draft, not from a fork, and targets the branch the
   workflow was run from;
2. runs the whole build workflow again, from scratch, on the PR's current head;
3. in the `publish` job (the `release` environment):
   1. force-pushes the PR's branch to its commits as rebased (stopping if anyone has
      pushed to it since step 2 started);
   2. fast-forwards the base branch to the release commit and pushes its tag,
      atomically. The PR's head is now on the base, so GitHub marks it merged (if
      it doesn't, the workflow closes the PR with a comment);
   3. attests build provenance for the archives;
   4. creates a **draft** GitHub Release with the archives, their checksums, and
      the version's changelog section;
   5. publishes to crates.io (trusted publishing: no stored token);
   6. publishes the GitHub Release.

### When a release fails

Releases run one at a time. If the PR's branch or the base branch moved after the
release started rebuilding it, the push is refused and nothing has been released: run
the workflow again.

If anything after the pushes fails, fix the cause and re-run the failed `publish`
job (in the run's page, or `gh run rerun RUN_ID --failed`): every step skips
whatever it already did. Re-running only the failed job keeps the run's checks and
archives.

If `publish` fails at once with "Branch … is not allowed to deploy to release", the
base branch isn't in the `release` environment's deployment branches: see
[Adding or renaming a base branch](#adding-or-renaming-a-base-branch). Nothing has
been pushed, so add it, then re-run the failed job.

### What the release trusts

Nothing from the PR's own build runs. The release workflow, the build workflow it
calls and every action they use are read from the base branch: the run comes from
it, and `uses: $/...` loads in-repo actions from the workflow's own commit, whatever
is checked out. So a PR that changes CI is released under the base branch's CI (its
own pushes still exercise its version).

The PR's code does run during verification (build.rs, tests, and the tools its
`mise.toml` pins), but with read-only repository access, no secrets, no OIDC, and
no caches. Caches matter because a release run has the base branch's cache scope:
anything its jobs saved could be restored into a later release's builds.

The `publish` job has the secrets, so it never builds or runs the PR's code, nor
lets config from the PR's tree steer a tool: cargo uses the base branch's toolchain
(the PR's `rust-toolchain.toml` could name any binary), the release notes come from
prepare rather than running git-cliff on the PR's `cliff.toml`, and it refuses to run
`cargo publish` at all if the tree has a `.cargo/config.toml`, which could change how
cargo authenticates. A signing key would go in the `release` environment, used by a
step after the archives are downloaded and verified.

## Setting up a repository

How to configure a repository for this process from scratch: [`tinny`][tinny]
itself, or its testing copy [`tinny-testing`](#tinny-testing). Everything here
needs admin access; below, `REPO` is the repository's name (`tinny` or
`tinny-testing`) and `CRATE` its crate's.

### Once per account: the GitHub App

The release pushes to the protected `main` as a GitHub App, the only actor the
ruleset lets past. One App, `tinny-release`, serves every repository. It's in the
`the-goatfish` account's [GitHub Apps][gh-apps] (Developer settings). To create it
again:

- **Name**: `tinny-release`. `build.yaml` skips pushes by its bot user,
  `tinny-release[bot]`, so if the App is renamed, update the name there.
- **Webhook**: off (clear "Active"); the App only provides tokens.
- **Repository permissions**: Contents read and write, to push `main` and the tag;
  Pull requests read and write, to update the PR's branch and close the PR if
  GitHub doesn't mark it merged.
- **Where can this GitHub App be installed?**: Only on this account.

Its **Client ID** is on the App's settings page, which is also where **private
keys** are generated and deleted.

### Per repository

In this order: the ruleset goes last, since after it nobody but the App can push to
`main`.

1. **Install the App** on the repository: [installed Apps][gh-installations] →
   `tinny-release` → Configure → Repository access → add `REPO`.
2. **Generate a private key** for it on the App's settings page, one per
   repository, so each can be revoked alone. The key can't be downloaded again,
   so it goes straight into the next step.
3. **Create the `release` environment**: `REPO`'s Settings → Environments → New
   environment, named `release`. It holds everything only the `publish` job may
   use:
   - **Deployment branches and tags**: "Selected branches and tags", with `main`
     only. A release from any other branch can't reach the secrets.
   - **Environment variable** `RELEASE_APP_CLIENT_ID`: the App's client ID.
   - **Environment secret** `RELEASE_APP_PRIVATE_KEY`: the private key (the whole
     `.pem` file). Then delete the downloaded file.
   - A signing key would go here too.
4. **Tag the first release.** prepare counts versions from tags, so the commit
   `Cargo.toml`'s version came from needs its tag (`0.0.0` for a new project, on
   its root commit):
   ```sh
   git tag -a v0.0.0 -m v0.0.0 ROOT_COMMIT && git push origin v0.0.0
   ```
5. **crates.io.** Trusted publishing can only publish a crate that already exists,
   so a new crate's first version is published by hand:
   1. On crates.io, Account Settings → API Tokens → New Token: scope
      `publish-new`, crate `CRATE`, expiring in a day.
   2. From a clean checkout of the tagged commit:
      `cargo publish --locked --token TOKEN`.
   3. Revoke the token.

   Then, in the crate's Settings → Trusted Publishing → Add, a GitHub entry: owner
   `the-goatfish`, repository `REPO`, workflow `release.yml`, environment
   `release`. The `publish` job exchanges its OIDC token for a short-lived
   crates.io token, so no API token is stored anywhere.
6. **Create the ruleset**: `REPO`'s Settings → Rules → Rulesets → New ruleset →
   New branch ruleset:
   - **Enforcement status**: Active.
   - **Target branches**: Add target → Include by pattern → `main`.
   - **Bypass list**: the App only. Not the Repository admin role, which would let
     admins past it too.
   - **Rules**: Restrict updates, Require linear history, Block force pushes,
     Restrict deletions.

   Then a release is the only way onto `main`: "Restrict updates" also refuses the
   PR's Merge button, which "Require a pull request" wouldn't. Rule insights
   (beside Rulesets) shows every refused push, and every push the App made past
   the ruleset.
7. **Locally**, in a new clone: `mise trust`, then `mise install`. mise refuses an
   untrusted `mise.toml`, and its `cargo` shim with it, which breaks rust-analyzer.

To check the result:

```sh
gh api repos/the-goatfish/REPO/environments/release/deployment-branch-policies --jq '.branch_policies[].name'
gh api repos/the-goatfish/REPO/environments/release/variables --jq '.variables[].name'
gh api repos/the-goatfish/REPO/environments/release/secrets --jq '.secrets[].name'
gh api repos/the-goatfish/REPO/rulesets --jq '.[] | "\(.name) \(.enforcement)"'
git ls-remote --tags origin
```

Optionally, a `RELEASE_BASE_BRANCH` repository variable makes push builds check
branches against a branch other than the default one. It only steers push builds: a
release always uses the PR's base.

### Adding or renaming a base branch

Renaming a branch on GitHub doesn't update the settings that name it. For each base
branch, update:

1. the `release` environment's deployment branches;
2. the ruleset's target branches;
3. `RELEASE_BASE_BRANCH`, if it names the branch.

### tinny-testing

[`tinny-testing`][tinny-testing] exists to try changes to this process without
touching `tinny`'s tags, Releases or crate. It's set up exactly as above, with
`REPO` and `CRATE` both `tinny-testing`. Its `main` is `tinny`'s history plus
one commit, `build: flip to testing crate`, near the bottom, and its own
releases. That flip changes only:

- `Cargo.toml`: `name = "tinny-testing"`, a description saying it's for testing,
  `[lib] name = "tinny"` (so no `use tinny::` line has to change), and the
  `repository` and `documentation` URLs;
- `Cargo.lock`: the package's name;
- `cliff.toml`: `[remote.github] repo = "tinny-testing"`, for the changelog's
  links.

Its clone has `tinny` as a fetch-only `upstream` that never brings in `tinny`'s
tags, which would otherwise throw off `prepare`'s versions:

```sh
git clone git@github.com:the-goatfish/tinny-testing.git
cd tinny-testing
git remote add upstream https://github.com/the-goatfish/tinny.git
git remote set-url --push upstream no-push
git config remote.upstream.tagOpt --no-tags
```

To sync it with `tinny`, cherry-pick `tinny`'s new commits, apart from its release
commits (whose version and changelog belong to `tinny`), and release them:

```sh
git fetch upstream
git cherry -v origin/main upstream/main | grep '^+' | grep -v 'chore(release): '
git switch -c sync origin/main
git cherry-pick COMMIT...
git push -u origin sync      # then open a PR into main, and release it
```

`git cherry` leaves out commits already synced, unless resolving a conflict changed
them.

To try a change to the process itself, cherry-pick it into `tinny-testing` the same
way. A release runs `main`'s workflows, so a change only takes effect for the
release after the one that lands it: release the change, then release a throwaway
PR to exercise it.

### Starting over

Neither project had users when this process was introduced, so both were re-rooted:
`main` was force-pushed to a single commit that already contained it, tagged
`v0.0.0`. That's the only way to put the process onto a `main` without it, as a
release always runs the base branch's `release.yml`. Doing it again means turning
off the ruleset, deleting every tag and Release, clearing the Actions caches, and
the per-repository steps from 4 on. crates.io versions can't be deleted, only
yanked, so the next release has to be above what's published there.

[mise]: https://mise.jdx.dev/
[git-cliff]: https://git-cliff.org/
[tinny]: https://github.com/the-goatfish/tinny
[tinny-testing]: https://github.com/the-goatfish/tinny-testing
[build-runs]: https://github.com/the-goatfish/tinny/actions/workflows/build.yaml
[release-runs]: https://github.com/the-goatfish/tinny/actions/workflows/release.yml
[gh-apps]: https://github.com/settings/apps
[gh-installations]: https://github.com/settings/installations

## Versioning

This project contains a number of different parts, and therefore the versioning
can seem complicated. There are 3 distinct versions.

1. The Tinny Cargo package version
2. The Can file schema version
3. The Tinny web user-interface (WUI) version

The Tinny version as it appears in the `Cargo.toml` in Git, GitHub Releases, and
Cargo refers to the Cargo package, which is mainly about the library. The `can`
_binary_ is part of that package and so shares that version. This version follows
[semantic versioning][semver].

The `can.yaml` file schema has it's own version which appears inside the file.
This version is a simple number.

The web user-interface (WUI) is a Node package which is compiled and bundled as
a static website into the `dist` directory. When the Tinny package is built, whatever
is in that directory is included in the package, and embedded at compile time into
the Tinny library crate; thus it has its own [semantic version][semver].

### Automatic Versioning

Tinny's version is calculated at build time from the build environment,
the repository, and the working directory.

#### Cargo Package or Dependency

These two contexts always use the version as written in `Cargo.toml`, with no bump
or pre-release tag. It needs only a Rust/Cargo toolchain.

* **Packaging** — `cargo package`/`cargo publish` (including its own dry-run
  verification build), or building an already-packaged/vendored source tree (e.g.
  `cargo install`, since a downloaded `.crate` has no `.git`). Detected by
  [`.cargo_vcs_info.json`][cargo_vcs_info] being present at the crate root, or more
  generally by there being no `.git` working directory (or no `git` tool) to ask.
* **Consumption as a dependency** — tinny being built as a dependency inside someone
  else's `Cargo.toml`, not as the package they're directly building. Detected by the
  absence of Cargo's [`CARGO_PRIMARY_PACKAGE`][cargo_primary_package] build-script
  environment variable, which Cargo sets only for packages being built directly.

Build metadata may still be attached opportunistically here from `.cargo_vcs_info.json`
(see below) — SemVer build metadata never affects a version's precedence, so attaching
it doesn't alter the version's meaning.

#### Other builds

Every other `cargo build`/`test`/`run` a contributor or CI job runs inside a checkout
of this repository defaults to a **pre-release** version: a bump attempt, a pre-release
tag, and build metadata. The one exception is the **release build**: HEAD is exactly at
a tag matching `CARGO_PKG_VERSION`, and the working tree is clean. That's the state the
GitHub release pipeline leaves the repository in immediately after tagging, which only
happens once every check has passed (see `scripts/prepare-release.sh`, which bumps and
tags, and `release.yml`, which pushes and publishes) — nobody reaches it by accident.
There, and only there, the version is exactly `CARGO_PKG_VERSION`, with no pre-release
tag: the official release version.

If `git` isn't available at all, or there's no Git working directory to inspect, this
whole section is moot and we get the same plain outcome as above.

#### Tools

Two external CLIs are used opportunistically, each detected independently by attempting
to invoke it (a failed spawn or non-zero exit counts as "not available"):

* `git` — read-only repository introspection (HEAD hash, dirty state, commit timestamp,
  tags). Needed for everything in this section, including the plain-build checks above.
* `git-cliff` — computing a conventional-commits version bump. Only consulted once `git`
  has confirmed this isn't a plain or release build.

Both are invoked as subprocesses; automatic versioning works whether or not these
happen to be installed, and the plain-build paths must never need to compile or link
them at all.

#### Build metadata (`+...`)

Tried in this order, independently of everything else in this section:

1. **[`.cargo_vcs_info.json`][cargo_vcs_info]**, if present — its `git.sha1` and
   `git.dirty` fields. This is what makes build metadata available even for a packaging
   build, or for anyone who later `cargo install`s or vendors the published crate, with
   no `.git` directory in sight.
2. Otherwise, if `git` is available and this is a Git working directory: the HEAD
   commit's short hash and whether the tree is dirty (uncommitted or untracked changes),
   read from `git` directly.
3. Otherwise: no build metadata is attached.

When both a commit hash and a CI-native build reference are available (e.g. GitHub
Actions' `GITHUB_RUN_ID`+`GITHUB_RUN_ATTEMPT`), prefer the CI-native reference, to
disambiguate repeated builds of the same commit.

#### Version core and pre-release tag

1. If `git` isn't available, or there's no Git working directory: plain outcome —
   `CARGO_PKG_VERSION`, no pre-release (same as a plain build above; this is also what
   happens if a packaging build somehow reaches this point at all, since it will already
   have been caught above).
2. If HEAD is exactly at a tag matching `CARGO_PKG_VERSION`, and the tree is clean:
   **release build** — `major.minor.patch` = `CARGO_PKG_VERSION`, no pre-release.
3. Otherwise, this is a development build, always pre-release:
   * If `git-cliff` is available, run `git-cliff --bumped-version` to get the next
     semantic version implied by conventional commits since the last tag; this becomes
     `major.minor.patch`.
   * If `git-cliff` isn't available, increment the patch by one and use
     `max(candidate, CARGO_PKG_VERSION)` as `major.minor.patch` (ordinary SemVer
     precedence comparison). This needs only `git` and guarantees the result always
     sorts after the last real release regardless of whether Cargo.toml has been
     manually bumped yet on this branch, while still honouring a manual minor/major
     bump already committed. If no tag is reachable at all, fall back to
     `CARGO_PKG_VERSION` unchanged.
   * **Pre-release identifier**: the HEAD commit's timestamp (commit time if clean,
     build time if dirty, so a dirty rebuild always sorts later than the last clean one),
     formatted so pre-release identifiers still order correctly.

#### Assembly

`{major.minor.patch}` + (`-{prerelease}` if this was a development build) +
(`+{buildmeta}` if any source above produced one).

[semver]: https://semver.org/
[cargo_vcs_info]: https://doc.rust-lang.org/cargo/commands/cargo-package.html#cargo_vcs_infojson-format
[cargo_primary_package]: https://doc.rust-lang.org/cargo/reference/environment-variables.html#environment-variables-cargo-sets-for-build-scripts
