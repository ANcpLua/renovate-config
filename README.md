# ANcpLua Framework Conventions & Renovate Config

Canonical home for the three ANcpLua framework repos:
[`ANcpLua.Roslyn.Utilities`](https://github.com/ANcpLua/ANcpLua.Roslyn.Utilities),
[`ANcpLua.NET.Sdk`](https://github.com/ANcpLua/ANcpLua.NET.Sdk),
[`ANcpLua.Analyzers`](https://github.com/ANcpLua/ANcpLua.Analyzers).
`ANcpLua.Agents` was archived on 2026-12-10.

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
LAYER 0: ANcpLua.Roslyn.Utilities  ← Roslyn helpers (TypeCache, SymbolMatch, extensions)
LAYER 1: ANcpLua.NET.Sdk           ← MSBuild SDK (Version.props is source of truth)
LAYER 2: ANcpLua.Analyzers         ← AL diagnostics, auto-injected by the SDK
LAYER 3: the other ANcpLua repositories
```

**Truth source for package versions** is
[`ANcpLua.NET.Sdk/src/Build/Common/Version.props`](https://github.com/ANcpLua/ANcpLua.NET.Sdk/blob/main/src/Build/Common/Version.props),
shipped inside the SDK NuGet and resolved automatically for every consumer. A
local `Version.props` at the root of any framework repo is imported *after*
the SDK copy (last-wins) — only for pinning AHEAD of the currently-published
SDK. Drift in a local copy that's behind/equal to the SDK is silent
regression, not a feature; prune local entries once the SDK publishes
matching values. A version property with
`<!-- renovate: datasource=nuget depName=<Package.Id> -->` directly above it is
raised by Renovate (the regex manager in `default.json`), so first-party versions move
through the chain without an agent.

---

## Framework conventions

### Where agent work lands

Agents (Claude, Neon, Copilot, Jules) commit to `main` after the repository's gate and push at
once; they open no pull request (since 2026-12-05). A pull request here waits for a merge click
that unattended work doesn't get, and a commit left in one checkout is invisible to the other
sessions. The auto-merge table below covers bot pull requests such as Renovate's and any pull
request that already exists.

### Auto-merge

Renovate merges its own pull requests as `app/renovate` once their checks pass (the preset's
`automerge` rules; no branch protection requires checks, so GitHub's native auto-merge is not in
play). Majors of `ANcpLua.*` packages automerge the same way since 2026-12-10 (preset
`2d901f8`): a consumer that a major breaks stays red, and the package's "Moving to N.0" README
section says what changed. Majors of other packages wait for review. A Renovate run can
take hours: `ANcpLua.Analyzers` pull request 232 opened 2026-12-09 10:46Z and merged 23:14Z. No auto-merge workflow is left: `ANcpLua.NET.Sdk` and this
repository removed theirs on 2026-12-08, and `ANcpLua.Analyzers` has none.
`ANcpLua.Roslyn.Utilities` keeps `dispatch-publish-after-auto-merge.yml`, which starts its
publish workflow when a native auto-merge left no push run. Don't recreate the
`AUTOMERGE_APP_ID` GitHub App, deleted on 2026-05-12 as a single point of failure.

### Repo settings (one-time, per framework repo)

```bash
# Required for native auto-merge to work at all.
gh api -X PATCH repos/ANcpLua/<repo> -F allow_auto_merge=true

# Verify (must return true).
gh api repos/ANcpLua/<repo> -q .allow_auto_merge
```

Verified `true` on all four framework repos as of 2026-05-13.

### CodeRabbit posture (`.coderabbit.yaml`)

```yaml
reviews:
  request_changes_workflow: false  # advisory only — comments don't block auto-merge
```

A `Request Changes` review blocks GitHub native auto-merge **even with 0
required approvals on branch protection**. With `false`, CodeRabbit posts
comments instead of `Request Changes` reviews, so its feedback never freezes
a PR while the owner is away. Set on all four framework repos as of
2026-05-13.

### Branch protection (as of 2026-12-07)

- **Direct pushes to `main` are allowed** (`required_pull_request_reviews: null`, `required_status_checks: null`, `enforce_admins: false`), matching [Where agent work lands](#where-agent-work-lands) above. Only `ANcpLua/claude-skills` and `ANcpLua/RefTrace` enforce PR-only rulesets.
- Force push and branch deletion are blocked on `main` in `ANcpLua.NET.Sdk` and `ANcpLua.Agents`; as of 2026-12-07 `ANcpLua.Roslyn.Utilities` has `allow_force_pushes: true` and `allow_deletions: true`, and `ANcpLua.Analyzers` has no branch protection rule configured.
- Conversation-resolution is **not** required, and optional checks (CodeRabbit, GitGuardian, Copilot review) do not block.

### Release flow (since 2026-12-10)

The three repos release the same way, from one workflow each,
`.github/workflows/nuget-publish.yml` (nuget.org's trusted publishing policy names
that file):

- Every push and pull request builds and tests; a push to `main` publishes when the
  diff since the last release touches a file that reaches a package. Each repo lists
  the paths that cannot (docs, tests, tools, `.github/`, instruction files and the
  like) in its publish job.
- `VERSION` holds MAJOR.MINOR; the patch is the number of commits since `VERSION`
  last changed, so each commit has one version. Raising `VERSION` ships a new minor
  or major with the same push. Nobody pushes a tag: the run tags the commit whose
  files it packed and creates a GitHub release with notes from the commits.
- A run fails with the fix in its message when `VERSION` is below the highest
  release or the version's tag belongs to another commit.
- Versions flow on through Renovate: `ANcpLua.Roslyn.Utilities` → the
  `ANcpLuaRoslynUtilities*` pins in `ANcpLua.Analyzers/Version.props` →
  `ANcpLuaAnalyzersVersion` in the SDK's `Version.props` → `msbuild-sdks` in each
  consumer's `global.json`. Renovate sees only versions nuget.org has indexed, so a
  pin never points at a package restore cannot find (`NU1102`).

**Self-reference rule:** a repo's local `Version.props` entry for its *own*
package (e.g. `$(ANcpLuaAnalyzersVersion)` in `ANcpLua.Analyzers/Version.props`)
points at the **last-published** version, not the one about to ship. CI
stamps the new version at pack time via `-p:Version=X.Y.Z`.

### Dependency graph

```
ANcpLua.NET.Sdk
  ├── injects ANcpLua.Analyzers (compile-time, every consumer project)
  └── ships Version.props (version truth for all consumers)

ANcpLua.Analyzers
  └── consumes ANcpLua.Roslyn.Utilities.Sources (source-only, internal)

ANcpLua.Roslyn.Utilities
  └── builds with the shared rule set of ANcpLua.NET.Sdk (a PackageReference; no runtime first-party deps)
```

---

## Operations cookbook: adding a new framework repo

1. Copy these files from any existing framework repo:
   - `.github/workflows/nuget-publish.yml` and a `VERSION` file (see Release flow)
   - `.coderabbit.yaml` (must include `request_changes_workflow: false`)
   - `renovate.json` (extends `github>ANcpLua/renovate-config`; add a
     self-bump-block rule for the repo's own packages)
2. Enable the repo setting: `gh api -X PATCH repos/ANcpLua/<repo> -F allow_auto_merge=true`
3. Configure branch protection on `main` to block force pushes and branch deletion without requiring PRs (agents commit and push directly to `main`).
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

Per-repo self-bump blocks (in the consumer's local `renovate.json`) — keep
Renovate from auto-bumping a package the repo itself publishes:

| Repo | Pattern |
|---|---|
| `ANcpLua.NET.Sdk` | `/^ANcpLua\\.NET\\.Sdk/` |
| `ANcpLua.Roslyn.Utilities` | `/^ANcpLua\\.Roslyn\\.Utilities/` |
| `ANcpLua.Analyzers` | `/^ANcpLua\\.Analyzers/`, `/^Dummy/` |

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

`default.json`, as of 2026-12-10 (read the file for the exact rules; later rules override earlier ones):

- Extends `config:best-practices`, `:semanticCommits`, `:enableVulnerabilityAlerts`; dependency
  dashboard on; at most 2 new pull requests an hour and 5 open.
- Automerges when the checks pass: digest pins and lockfile maintenance, every patch, minor
  updates of npm/bun devDependencies, and the groups for ANcpLua (majors included), Roslyn
  analyzers, Microsoft.Extensions/BCL/ASP.NET, AI clients, Meziantou, test frameworks,
  OpenAPI/YAML, OpenTelemetry and the Microsoft Agent Framework (stable and RC).
- Other majors wait for review.
- Blocks prereleases (npm: alpha to nightly including rc; NuGet: alpha to nightly, rc allowed),
  except for `ANcpLua.*`, `Qyl.*` and upstreams with no stable release.
- A regex manager reads `<!-- renovate: datasource=nuget depName=… -->` above a property in a
  `Version.props` (see "Why customManagers exist"). It compares versions as `semver-coerced`
  unless the comment adds `versioning=…`. Under `nuget` versioning a bare `3.0.1` is the range
  ">= 3.0.1". A newer release already satisfies it, and a custom manager can't take
  `rangeStrategy: bump`, so until 2026-12-10 no such property ever got an update (dry run with
  Renovate 43 on ANcpLua.NET.Sdk and ANcpLua.Analyzers).
- Three legacy Microsoft Agent Framework packages get a migration rule to their Foundry names.

## Validation

[`.github/workflows/validate.yml`](.github/workflows/validate.yml) runs
`renovate-config-validator --strict default.json` on every push and pull request that changes
more than Markdown. Locally `npm run validate:renovate` does the same; under bun 1.4.5 the
validator crashed (2026-12-10), so CI is the check on this Mac.
