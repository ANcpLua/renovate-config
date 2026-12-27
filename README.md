# ANcpLua Framework Conventions & Renovate Config

Canonical home for the Renovate preset and the conventions of the ANcpLua repositories that the
Renovate app manages (10 active on 2026-12-27, listed under [Repo settings](#repo-settings-one-time-per-framework-repo)).
The framework repository is [`ANcpLua.NET.Sdk`](https://github.com/ANcpLua/ANcpLua.NET.Sdk)
(`ANcpLua.Roslyn.Utilities` was archived on GitHub on 2026-12-27);
[Ward](https://github.com/ANcpLua/Ward) (`ANcpLua.Ward`) is the analyzer package the others reference.

The Renovate preset is this repository's `default.json`; repositories extend
`github>ANcpLua/renovate-config`. It moved here on 2026-12-10 from
`ANcpLua/github-settings-automation`, which is archived, so that a change needs no unarchiving. The
qyl repositories, archived by word, still extend the old copy there.

This repo holds:
1. The shared **Renovate preset** (`default.json`) the ANcpLua repositories extend.
2. The framework's **CI / auto-merge / branch-protection / review conventions**
   (this README).
3. The **operations cookbook** for adding a new framework repo (also here).

If a contributor or agent ever asks "what's the right way to set up auto-merge /
CodeRabbit / branch protection on a framework repo," the answer is *this file*.
Don't redocument it per-repo; each repo's `CLAUDE.md` links here.

---

## Layer architecture

```
LAYER 1: ANcpLua.NET.Sdk           ← additional MSBuild SDK: build defaults and the shared rule set
LAYER 2: the other ANcpLua repositories, each pinning its own packages (ANcpLua.Ward among them)
```

(`ANcpLua.Roslyn.Utilities`, formerly Layer 0, was archived on GitHub on 2026-12-27.)

**Package versions** live in each repository: its `Directory.Packages.props` or `Version.props`.
Since ANcpLua.NET.Sdk 6.0 (2026-12-11) the SDK ships no `Version.props`, injects no package and defines
no version variable. A version property in a `Version.props` with
`<!-- renovate: datasource=nuget depName=<Package.Id> -->` directly above it is
raised by Renovate (the regex manager in `default.json`), so first-party versions move
without an agent.

---

## Framework conventions

### Where agent work lands

Agents (Claude, Neon, Copilot, Jules) commit to `main` after the repository's gate and push at
once; they open no pull request (since 2026-12-05), except where a repository's own workflow
requires pull requests (for example `RefTrace`, whose marketplace sync triggers on merge, and
`nami`). A pull request here waits for a merge click
that unattended work doesn't get, and a commit left in one checkout is invisible to the other
sessions. The [Auto-merge](#auto-merge) section below covers bot pull requests such as Renovate's and any pull
request that already exists.

### Auto-merge

Every active Renovate-managed repository pairs `platformAutomerge: true` (`default.json`),
`allow_auto_merge=true` + `delete_branch_on_merge=true`, and a `ci-required-checks` branch ruleset
(dotcov: classic branch protection with three required checks instead) on `~DEFAULT_BRANCH` (`required_status_checks` with `strict_required_status_checks_policy: false`
and `bypass_actors`: Repository Admin `actor_id: 5`, `bypass_mode: "always"`, since 2026-12-13).
Because `main` requires the repository's CI check(s) for non-admin pull requests, Renovate enables
GitHub native auto-merge in the same run that opens a PR and GitHub merges it immediately once CI
turns green — while direct pushes to `main` by local agents (running as repository admin) still
bypass cleanly without needing a pull request (except where a PR-only ruleset applies, as on
`RefTrace`; see [Branch protection](#branch-protection-as-of-2026-12-14)). Majors of `ANcpLua.*`
packages (since 2026-12-10, `ANcpLua/github-settings-automation` commit `2d901f8`) and `reftrace`
(since 2026-12-11, `renovate-config` commit `6e15255`, which also made `ANcpLua.*` matching
case-insensitive) automerge the same way: a consumer that a major breaks stays red, and the
package's "Moving to N.0" README section says what changed. Third-party majors wait for review,
except the Microsoft Agent Framework (stable and RC; see [What the preset does](#what-the-preset-does)).
No auto-merge workflow is left: `ANcpLua.NET.Sdk`, `ANcpLua.Roslyn.Utilities` and this repository
removed theirs on 2026-12-08, and `ANcpLua.Roslyn.Utilities` removed the dispatcher that went with
it on 2026-12-15 (a merge by Renovate's app starts the push run itself). Don't recreate the `AUTOMERGE_APP_ID` GitHub App, deleted on
2026-05-12 as a single point of failure.

### Repo settings (one-time, per framework repo)

```bash
# Required for native auto-merge and clean Renovate branch cleanup.
gh api -X PATCH repos/ANcpLua/<repo> -F allow_auto_merge=true -F delete_branch_on_merge=true

# Verify (both must return true).
gh api repos/ANcpLua/<repo> -q '{allow_auto_merge, delete_branch_on_merge}'
```

Verified `true` on all 10 active repositories in the Renovate app (checked 2026-12-14; on
2026-12-27 `ANcpLua.Roslyn.Utilities` was archived on GitHub, `ancplua-fprog`
was absorbed into `Ward` and archived on GitHub, `csharp15` (`a40a639`) disabled Renovate as
dormant, and `ancplua-task-engine` was unarchived on GitHub and then re-enabled Renovate in
`d3a3d9f`, superseding its `b67b500` and `renovate-config` `fc5c9c1`): `ANcpLua.NET.Sdk`,
`ErrorOrX`, `Paperless`, `dotcov`, `nami`, `Ward`, `dotnet-api-notes`, `RefTrace`,
`ancplua-task-engine` and `renovate-config`.

### CodeRabbit posture (`.coderabbit.yaml`)

```yaml
reviews:
  request_changes_workflow: false  # advisory only — comments don't block auto-merge
```

A `Request Changes` review blocks GitHub native auto-merge **even with 0
required approvals on branch protection**. With `false`, CodeRabbit posts
comments instead of `Request Changes` reviews, so its feedback never freezes
a PR while the owner is away. As of 2026-12-14 only `renovate-config` among the 13 repositories in
the app at that time (10 active since 2026-12-27, when `ANcpLua.Roslyn.Utilities` and `ancplua-fprog`
were archived, `csharp15` turned Renovate off, and `ancplua-task-engine` was unarchived and
re-enabled Renovate in `d3a3d9f`)
has a `.coderabbit.yaml`, set this way.

### Branch protection (as of 2026-12-14)

- Twelve of the 13 repositories in the app on 2026-12-14 (9 of the 10 active since
  2026-12-27, when `ANcpLua.Roslyn.Utilities` and `ancplua-fprog` were
  archived, `csharp15` turned Renovate off, and `ancplua-task-engine` was unarchived and
  re-enabled Renovate in `d3a3d9f`) carry the
  `ci-required-checks` ruleset
  described under [Auto-merge](#auto-merge): pull requests need the CI checks, while repository
  admins (the local agents) push to `main` directly, matching [Where agent work lands](#where-agent-work-lands).
  `RefTrace`'s `ci-required-checks` (`29438316`) sits beside a pull-request-only ruleset (`28448577`,
  an exception to direct pushes to `main`), because claude.ai syncs its marketplace on a merge, not
  on a push. `dotcov` has no ruleset of that name: classic branch protection on `main`
  requires three status checks (`strict` off).
- Conversation resolution is **not** required, and optional checks (CodeRabbit, GitGuardian, Copilot
  review) do not block.

### Release flow (since 2026-12-10)

`ANcpLua.NET.Sdk` releases from one workflow, `.github/workflows/nuget-publish.yml`
(nuget.org's trusted publishing policy names that file):

- Every push and pull request builds and tests; a push to `main` publishes when the
  diff since the last release touches a file that reaches a package. The publish job lists
  the paths that cannot (docs, tests, tools, `.github/`, instruction files and the
  like).
- `VERSION` holds MAJOR.MINOR; the patch is the number of commits since `VERSION`
  last changed, so each commit has one version. Raising `VERSION` ships a new minor
  or major with the same push. Nobody pushes a tag: the run tags the commit whose
  files it packed and creates a GitHub release with notes from the commits.
- A run fails with the fix in its message when `VERSION` is below the highest
  release or the version's tag belongs to another commit.
- Versions flow on through Renovate: a release of `ANcpLua.Ward` or
  `ANcpLua.NET.Sdk` reaches each consumer's pins (`Directory.Packages.props`, `Version.props`,
  `msbuild-sdks` in `global.json`) as a Renovate pull request. Renovate sees only versions nuget.org has
  indexed, so a pin never points at a package restore cannot find (`NU1102`).

**Self-reference rule:** a repo's local `Version.props` entry for its *own*
package points at the **last-published** version, not the one about to ship. CI
stamps the new version at pack time via `-p:Version=X.Y.Z`.

### Dependency graph

```
ANcpLua.NET.Sdk
  └── additional MSBuild SDK: build defaults and the shared rule set; injects no package, defines no versions (since 6.0)

Ward (ANcpLua.Ward)
  └── the analyzer package the other repositories reference; depends on no first-party package
```

---

## Operations cookbook: adding a new framework repo

1. Copy these files from `ANcpLua.NET.Sdk` (and `.coderabbit.yaml` from `renovate-config`):
   - `.github/workflows/nuget-publish.yml` and a `VERSION` file (see Release flow)
   - `.coderabbit.yaml` (from `renovate-config`; must include `request_changes_workflow: false`)
   - `renovate.json` (extends `github>ANcpLua/renovate-config`; add a
     self-bump-block rule for the repo's own packages)
2. Enable the repo settings: `gh api -X PATCH repos/ANcpLua/<repo> -F allow_auto_merge=true -F delete_branch_on_merge=true`
3. Add the `ci-required-checks` branch ruleset as on the other repositories (required status checks, `strict_required_status_checks_policy: false`, Repository Admin bypass `always`), so agents still push directly to `main`.
4. Link this README from the new repo's `CLAUDE.md` under a `## Framework
   conventions` section so contributors know where the source of truth is.

---

## Renovate preset usage

```jsonc
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>ANcpLua/renovate-config"]
}
```

Per-repo self-bump blocks (in the consumer's local `renovate.json`, written as JSON strings in
`matchPackageNames`) — keep Renovate from auto-bumping a package the repo itself publishes:

| Repo | JSON pattern |
|---|---|
| `ANcpLua.NET.Sdk` | `"/^ANcpLua\\.NET\\.Sdk/"` |

---

## Why customManagers exist

Renovate handles native NuGet `PackageReference` and CPM `PackageVersion`
literals out of the box (since [v23.67.0][rel], 2020-11-01); the
[2018 issue about MSBuild-property versions][r2266] was closed in favor of
CPM that same week. The framework repos add a symbolic-name layer
(`Version.props`) above CPM and reference variables via `$(VarName)` in
`Directory.Packages.props`. Renovate cannot follow that substitution into a
separate file, so the `customManagers` parse `Version.props` directly. If a
consumer drops the indirection and inlines literal versions in CPM, every
custom manager here becomes redundant and Renovate's native NuGet manager
takes over.

[rel]: https://github.com/renovatebot/renovate/releases/tag/23.67.0
[r2266]: https://github.com/renovatebot/renovate/issues/2266

## What the preset does

`default.json`, as of 2026-12-25 (read the file for the exact rules; later rules override earlier ones):

- Extends `config:best-practices`, `:semanticCommits`, `:enableVulnerabilityAlerts`; dependency
  dashboard on; no hourly limit and at most 10 open pull requests for third-party packages (since
  2026-12-14; until then 2 an hour and 5 open, which held automergeable PRs back). `rebaseWhen:
  conflicted`: a pull request is rebased only when it conflicts, so the agents' direct pushes to
  `main` don't restart its checks and auto-merge (the rulesets don't require an up-to-date branch)
  (first-party `ANcpLua.*` and `reftrace` rules set `prPriority: 10` and `prHourlyLimit: 0` /
  `prConcurrentLimit: 0` so SDK, Ward and RefTrace updates open ahead of third-party PRs,
  since 2026-12-13). The .NET SDK (`dotnet-sdk` in `global.json`) and Microsoft's
  `mcr.microsoft.com/dotnet/*` images get the same exemption with `prPriority: 9` and one group,
  `dotnet-sdk`, so an SDK patch and the image digests that must follow it land in one pull request.
- No waiting period for new releases: `ignorePresets` drops `security:minimumReleaseAgeNpm`, the
  3-day `minimumReleaseAge` that `config:best-practices` sets for npm packages (since 2026-12-13).
  The few repositories are checked before a merge anyway, and the wait had cost more than it
  caught over two months. With bun it also made Renovate report "Could not re-extract the
  packageFile" for every update with a pending newer release, because Renovate's bun manager
  cannot re-read a single package file (renovatebot/renovate discussion 45284, PR 48006).
- Automerges when the checks pass: digest pins and lockfile maintenance, every minor and patch
  across all ecosystems (since 2026-12-13), and the groups for ANcpLua and RefTrace (majors included), Roslyn
  compiler packages (`roslyn-compiler`, capped at `<= 5.12.x` to match SDK 11.0.101's compiler and
  avoid `CS9057` while keeping `.CSharp`, `.Common` and `.Workspaces*` together; its
  `allowedVersions` regex also excludes prereleases including `rc`), Roslyn-adjacent
  tooling (`roslyn-tooling`: `Microsoft.CodeAnalysis.*Analyzers`, `*Testing` / `*Testing.*` and
  `Basic.Reference.Assemblies*`, uncapped — checked 2026-12-14 that
  `Analyzers 5.12.0` and `BannedApiAnalyzers 5.6.0` target Roslyn 4.12.0),
  Microsoft.Extensions/BCL/`System.Threading.Channels`/ASP.NET, AI clients,
  Meziantou, test frameworks, OpenAPI/YAML, OpenTelemetry and the Microsoft Agent Framework (stable
  and RC, majors included).
- Other majors wait for review.
- Blocks prereleases (npm/bun: alpha/beta/rc/preview/pre/dev/canary/next/nightly; NuGet:
  alpha/beta/preview/pre/dev/experimental/nightly, rc allowed), except on NuGet for `ANcpLua.*`
  (case-insensitive), `Microsoft.OpenApi.Readers`, and `JonSkeet.RoslynAnalyzers`.
- A regex manager reads `<!-- renovate: datasource=nuget depName=… -->` above a property in a
  `Version.props` (see "Why customManagers exist"). It compares versions as `semver-extended`
  unless the comment adds `versioning=…` (changed from `semver-coerced` on 2026-12-25 so
  prerelease tags and 4th numeric segments are preserved while bare versions remain exact). Under
  `nuget` versioning a bare `3.0.1` is the range ">= 3.0.1". A newer release already satisfies it,
  and a custom manager can't take `rangeStrategy: bump`, so until 2026-12-10 no such property ever
  got an update (dry run with Renovate 43 on ANcpLua.NET.Sdk and ANcpLua.Analyzers).

## Validation

[`.github/workflows/validate.yml`](.github/workflows/validate.yml) runs
`renovate-config-validator --strict --no-global default.json renovate.json` (on Renovate 45,
matching Mend) on every pull request and on pushes that change more than Markdown or `docs/`. Locally
`npm run validate:renovate` does the same; under bun 1.4.5 the validator crashed (2026-12-10),
so CI is the check when running under bun.
