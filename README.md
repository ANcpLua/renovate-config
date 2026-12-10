# ANcpLua Framework Conventions & Renovate Config

Canonical home for the three ANcpLua framework repos:
[`ANcpLua.Roslyn.Utilities`](https://github.com/ANcpLua/ANcpLua.Roslyn.Utilities),
[`ANcpLua.NET.Sdk`](https://github.com/ANcpLua/ANcpLua.NET.Sdk),
[`ANcpLua.Analyzers`](https://github.com/ANcpLua/ANcpLua.Analyzers).
`ANcpLua.Agents` was archived on 2026-12-10.

The Renovate preset the three repos extend is
[`ANcpLua/github-settings-automation`](https://github.com/ANcpLua/github-settings-automation)
(`default.json`), as of 2026-12-10. That repository is archived: Renovate still reads the preset,
and a change to it means unarchiving the repository first. The `default.json` here is not what the
framework repos read.

This repo holds:
1. A **Renovate preset** (`default.json`) that the framework repos no longer extend (see above).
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
raised by Renovate (regex manager in the preset), so first-party versions move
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
   - `renovate.json` (extends `github>ANcpLua/github-settings-automation`; add a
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
  "extends": ["github>ANcpLua/github-settings-automation"]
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

## Microsoft Agent Framework matrix (2026-05-05)

Authoritative local data:
[`data/microsoft-agent-framework-packages.json`](data/microsoft-agent-framework-packages.json).
The active NuGet.org profile count is 31 packages: 6 stable, 6 RC (4 active,
2 superseded), 18 preview (17 active, 1 superseded), and 1 alpha.

| Track | Behavior |
|---|---|
| Stable (6) | `allowedVersions: /^\d+\.\d+\.\d+$/` — automerge including majors, stable only |
| RC (4 active) | `allowedVersions: /^\d+\.\d+\.\d+(?:-[Rr][Cc]\d+)?$/` + `ignoreUnstable:false` — automerge including majors, stable or `-rcN` only |
| Preview/alpha quarantine (19 names) | Same allowed-versions regex as RC; `automerge:false` + `dependencyDashboardApproval:true`. Renovate cannot propose new preview/alpha bumps; only graduation PRs to stable/RC can open, and those require manual approval unless explicitly allowlisted |
| Superseded (3) | `replacementName` rules → `Foundry` family, manual approval |

Stable allowlist:

```text
Microsoft.Agents.AI
Microsoft.Agents.AI.Abstractions
Microsoft.Agents.AI.Foundry
Microsoft.Agents.AI.OpenAI
Microsoft.Agents.AI.Workflows
Microsoft.Agents.AI.Workflows.Generators
```

Active RC allowlist:

```text
Microsoft.Agents.AI.Declarative
Microsoft.Agents.AI.Purview
Microsoft.Agents.AI.Workflows.Declarative
Microsoft.Agents.AI.Workflows.Declarative.Foundry
```

Source or alternate-feed observations are recorded as tripwires, not as
active NuGet.org allowlist entries:

| Package | Status |
|---|---|
| `Microsoft.Agents.AI.Hyperlight` | Source-observed for Hyperlight CodeAct integration; not in the MicrosoftAgentFramework NuGet.org profile |
| `Microsoft.Agents.AI.Mem0` | Source-observed in `dotnet-1.4.0`; the project has `IsPackable=false`. A live NuGet.org flat-container lookup also returned an older `1.0.0-preview.251028.1`, so this stays out of the active allowlist until package ownership/profile status is verified |
| `Microsoft.Agents.AI.Workflows.Declarative.Mcp` | Source/GitHub-Packages observed; NuGet.org flat-container lookup returned 404. Do not treat it as a NuGet.org allowlist package unless publication is verified |
| `Microsoft.Agents.AI.Hosting.AzureAIResponses` | GitHub-Packages observed alpha; not in the MicrosoftAgentFramework NuGet.org profile |

**`replacementName` does not apply to `customManagers` (`customType: "regex"`)** —
for `Version.props` indirection, the replacement PR opens but the property
rename is manual. Each replacement-rule's `prBodyNotes` says so.

## Other automerge rules

| Dimension | Behavior |
|---|---|
| Patch bumps (any ecosystem) | Automerge on green CI |
| npm devDependencies, minor | Automerge on green CI |
| Lockfile maintenance + digest pins | Automerge always |
| Major bumps (default) | Manual review |
| `.NET SDK` (`global.json`) | Stable channel only (`x.y.z`) |
| `platformAutomerge: true` | Default; GitHub's native auto-merge needs branch protection with required checks. The framework repos have none (2026-12-10), so Renovate merges itself once the checks pass |
| `prHourlyLimit: 2` / `prConcurrentLimit: 5` | Caps Renovate PR rate per repo |

Rule order matters: the global "majors → manual review" rule sits **before**
the MAF stable + RC allowlists, so the allowlists override it.

## Default-deny unstable

Two early `packageRules` reject prereleases by default:

- **npm**: `allowedVersions: !/(?:alpha|beta|rc|preview|pre|dev|canary|next|nightly)/i`
- **NuGet**: `allowedVersions: !/(?:alpha|beta|preview|pre|dev|experimental|nightly)/i`
  (note: `rc` is **allowed** — the MAF RC track and other Microsoft RC packages
  still flow through)

A follow-up exception rule resets `allowedVersions` for packages where the
deny would freeze legitimate prerelease pins:

- All first-party `^ANcpLua\.` packages (you control the cadence)
- `Microsoft.OpenApi.Readers` — upstream has no stable 2.0
- `JonSkeet.RoslynAnalyzers` — upstream beta-only

The MAF stable / RC / quarantine rules later in the file set their own
`allowedVersions` and override the global default-deny for matrix packages.

## Validation

`npm run validate` runs `scripts/assert-maf-config.mjs` (matrix consistency,
regex behavior, rule ordering, no broad MAF automerge regex) and
`renovate-config-validator --strict --no-global default.json`. CI
([`.github/workflows/validate.yml`](.github/workflows/validate.yml)) does the
same on every push and PR. See the script for the exact assertion list.

## Rollback

- **Disable MAF major automerge only** — drop the stable + RC allowlist
  rules; the global "majors → manual review" rule handles MAF again.
- **Quarantine all MAF** — delete the stable + RC rules; everything in the
  matrix becomes manual review.
- **Drop the indirection** — remove `customManagers`; CPM literals fall back
  to Renovate's native NuGet manager.

## Deprecated: App-based reusable auto-merge workflow

[`auto-merge-reusable.yml`](.github/workflows/auto-merge-reusable.yml) is
**deprecated**. It was the framework's auto-merge mechanism until 2026-05-13;
all four framework repos now use the inline GITHUB_TOKEN workflow described
under [Auto-merge](#auto-merge-the-2026-pattern-native-no-github-app) above.

The file remains in the repo to avoid breaking any external consumer that
might still reference it, but no first-party consumer should add a `uses:`
to it. Future cleanup task: delete the file once external usage is confirmed
to be zero.