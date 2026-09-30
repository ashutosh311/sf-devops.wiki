# Architecture Decisions

Lightweight ADRs capturing *why* things are built the way they are. Keep entries short.
Add a new one when a non-obvious design choice is made; don't rewrite history.

---

## ADR-001 — `@otto/core` is the single source of truth; front ends are thin

**Context:** three delivery surfaces (VS Code extension, MCP server, CLI) need the same
config schema, prompt templates, scaffold logic, JIRA/PM client, and standards loader.

**Decision:** all logic lives in `packages/core`. `vscode`, `mcp`, and `cli` depend on it via
`workspace:*` and are thin front ends that call into it.

**Consequence:** adding a phase/command starts in `packages/core/src/`, then is exposed from
`packages/vscode/src/handlers/`, `packages/mcp/src/tools.ts` + `prompts.ts`, and
`packages/cli/src/index.ts`. Always `pnpm typecheck` after editing `core`.

---

## ADR-002 — Instructions & templates are compiled into the bundle, not shipped as files

**Context:** the prompt templates and instruction fragments are proprietary IP and must not
be dropped as readable files into every client repo.

**Decision:** `devops/instructions/*.md` and the phase templates are imported **at build time**
and compiled into `dist/extension.js` (and `core`) as string constants — not read from disk at
runtime.

**Consequence:** editing `devops/instructions/*.md` or a template has **no effect until you
rebuild** `core` and the downstream packages. See [Troubleshooting](Troubleshooting).

---

## ADR-003 — Only the VS Code extension auto-syncs instructions

**Context:** we want to push instruction updates to users without shipping a whole new build,
while protecting the IP.

**Decision:** the VS Code extension (`packages/vscode/src/sync.ts`) checks GitHub Releases on
`Slalom/salesforce-devops` **daily** and populates `~/.otto/instructions-cache/current/`,
validated against `manifest.json` via SHA-256 (`packages/core/src/cache.ts`). `renderPrompt`
prefers the cached template/instruction and falls back to the bundled constant if absent/invalid.

**Consequence:** the **CLI never syncs** — it only benefits from a warm cache if the VS Code
extension populated it on the same machine; otherwise it runs what was bundled at its last
build, and a fix under `devops/instructions/` needs a **separate build/release** to reach CLI
users. See the artifact matrix in [Release Runbook](Release-Runbook).
>
> **Update — see ADR-007.** The Claude Code plugin closes this gap for Claude Code users: every
> release rebuilds the plugin's server bundle with current templates baked in, so
> `claude plugin update` *is* the instruction update. The asymmetry above now applies to the CLI
> only, not to "everything except VS Code" as originally decided here.

---

## ADR-004 — PM-tool status names are per-project config, not hardcoded

**Context:** different clients use different workflow status names, and not everyone uses JIRA
(ADO support was added).

**Decision:** status-name mapping (e.g. "Ready for Design") lives in `.otto/config.json` per
project (`jira.statusMap` / `ado.statusMap`); templates reference tool-neutral
`{{statusMap.story.readyForDesign}}`-style fields resolved by the engine. The active tool is
carried in the `alm` block (see ADR-006).

**Consequence:** branches cut before this schema change will fail `pnpm typecheck` on the shared
config type until rebased onto `main` — a common gotcha (see [Troubleshooting](Troubleshooting)).

---

## ADR-005 — `pnpm typecheck` is the primary correctness gate; `core` has a render test suite

**Context:** `tools/otto` has no jest/vitest, but prompt rendering across three ticket
sources (JIRA / ADO / LOCAL) is easy to break silently (e.g. a template referencing a status
field that resolves to blank for one tool).

**Decision:** `tsc --noEmit` across all packages remains the primary gate. In addition,
`packages/core/test/render.test.mjs` (Node's built-in `node --test`) asserts every template
renders for every ticket source with **no unresolved handlebars and no blank status cells**,
plus status-map resolution, ADO-vs-JIRA call correctness, Local-mode presence, the
misconfiguration guard, and `/init` question gating. Run `cd packages/core && npm test`.

**Consequence:** always run `pnpm typecheck` after editing `core`, and run the render tests
after touching templates, the engine, the schema, or interview questions. A red typecheck or a
failing render test is a blocking failure.

---

## ADR-006 — ALM tool is a per-project choice: JIRA, Azure DevOps, or Local

**Context:** teams use JIRA or Azure DevOps, and some engagements have no PM tool at all (early
discovery, disconnected/secure environments, demos).

**Decision:** `.otto/config.json` carries a discriminated-union `alm` block —
`{ tool: "JIRA" | "ADO" | "LOCAL", … }` — chosen once during `/init`. The engine exposes
tool-neutral render context (`almTool`, `statusMap`, `projectKey`, `pmToolName`, `pmMcp`) so a
single set of templates serves all three, branching tool-specific calls with `{{#eq almTool "ADO"}}`.
LOCAL carries no status map and falls back to a built-in `DEFAULT_STATUS_MAP`; agents run purely
from backlog files under `artifacts/04 - Backlog/stories/{EPIC-ID}/{STORY-KEY}/` and
perform no status transitions. Local mode also engages automatically at run time when a PM-tool
MCP is unavailable.

**Consequence:** templates must use `{{statusMap.*}}` / `{{projectKey}}` / `{{pmToolName}}`
(never `{{jira.statusMap.*}}` or `{{project.jiraKey}}`), or ADO/LOCAL configs render blank cells —
the engine guard now catches the legacy form. Adding a new phase means adding its Local-mode and
ADO branches too. See the user-facing **[Ticket Sources](Ticket-Sources)**.

---

## ADR-007 — Claude Code ships as a plugin, not a clone-and-build script

**Context:** the original Claude Code distribution model (recorded when the MCP server was
first built) was "clone the repo, build locally, register with `claude mcp add`" — no registry,
access gated by existing repo permissions. That got the server *installed* but left it with
**no update path**: the release workflow built `packages/mcp` and discarded the output, so a
user who ran the setup script once was frozen on that day's templates indefinitely.

**Decision:** ship the MCP server as a Claude Code **plugin** instead. A repo-root
`.claude-plugin/marketplace.json` declares the `slalom` marketplace; its one entry is a
`git-subdir` source pointing at a generated **`plugin-dist`** branch, republished by
`.github/workflows/release.yml` on every `vX.Y.Z` tag with the plugin manifest, slash commands,
and a freshly built server bundle. Install is `claude plugin marketplace add` +
`claude plugin install`; update is `claude plugin update`. Plugin source lives on `main` at
`tools/otto/plugin/` — the built server is never committed there, only to `plugin-dist`.

Because `/init`'s setup interview can't be a static Handlebars-rendered chat prompt and still
give Claude Code users the same guarantees VS Code's `showInputBox`/`showQuickPick` sequence
gives VS Code users, `/init` also moved to driving [MCP
elicitation](https://modelcontextprotocol.io/specification/server/elicitation) forms directly
from the server (`packages/mcp/src/elicit.ts`) wherever the client supports it, falling back to
the old conversational flow otherwise. Both surfaces share one question list
(`packages/core/src/questions.ts`) and one config assembler
(`packages/core/src/config-builder.ts`).

**Consequence:** access control is unchanged in substance — installing the plugin still clones
the private repo, so repo permissions remain the gate. The clone-and-build path survives only as
the **development** workflow (`packages/mcp/setup.sh` says so explicitly); registering it that
way alongside the plugin causes a name collision (`otto` twice) — see
[Troubleshooting](Troubleshooting). `plugin-dist` is CI-owned: never commit to it, merge it, or
delete it. See [Release Runbook](Release-Runbook) for the packaging/publish steps.

Looking at what the Copilot pack decision parallels — ADR-007 covered the Claude Code plugin. The equivalent decision here is shipping for GitHub Copilot CLI/desktop as a **downloadable zip pack with a shell installer**, rather than an npm package or marketplace listing.

---

## ADR-008 — GitHub Copilot CLI / desktop ships as a downloadable zip pack, not an npm package or marketplace listing

**Context:** the GitHub Copilot CLI and desktop app support custom agents via `~/.copilot/agents/*.agent.md` and a local MCP server registered in `~/.copilot/mcp-config.json`. There is no official Copilot extension marketplace analogous to the VS Code Marketplace or the Claude plugin registry. Options considered were: publish to npm and have users `npm install -g`; ship agent files directly in the repo for consultants to copy by hand; or produce a self-contained zip that installs itself.

There was also an active design question from ADR-007: the Claude Code plugin gave that surface a clean update path (`claude plugin update`), but the Copilot CLI has no equivalent registry command. Whatever distribution mechanism was chosen needed to close the same "frozen on install-day templates" gap.

**Decision:** assemble a self-contained `otto-copilot.zip` as part of the same release workflow that produces the VSIX, the CLI binaries, and the Claude plugin. The zip contains the built MCP server (`server.js` from `packages/mcp/dist/`), the resolved agent profiles (`copilot/agents/*.agent.md` with the server-path token replaced by `__OTTO_SERVER__`), `install.sh`, and `README.md`. The installer copies the server to `~/.copilot/otto/server.js`, writes the agents to `~/.copilot/agents/`, and merges the `otto` entry into `~/.copilot/mcp-config.json` (with `--surface=copilot`). All three steps are idempotent — re-running the installer upgrades in place. The zip is published as a GitHub Release asset alongside the VSIX, so the download URL is always the release page.

Because the agent instructions are compiled into the bundled `server.js`, downloading the new zip and re-running `./install.sh` is the complete update path — the same single-command guarantee as `claude plugin update`, just triggered manually rather than by a registry.

The canonical agent templates live in `copilot/agents/*.agent.md`. The repo-level `.github/agents/*.agent.md` wrappers are **generated** from those templates by `scripts/generate-copilot-agents.mjs`; CI verifies they match on every push. Never hand-edit `.github/agents/` — edit the templates and regenerate.

**Consequence:** updating the pack requires users to download the new release zip and re-run `./install.sh` — there is no silent background refresh (contrast with the VS Code extension's daily sync from ADR-003). This is acceptable because: (a) the Copilot CLI surface is used by a smaller audience who are comfortable with a manual step, and (b) the bundled server always contains current instructions, so a user who upgrades gets everything in one step. For the same reason, `package-copilot.mjs` must run **after** `pnpm -r build` in the release pipeline so the server bundle it copies is the freshly compiled one. The `plugin-dist` branch mechanism (ADR-007) is not used here — the zip is the distribution artifact, not a git ref.

---

## ADR-009 — Renamed to Otto with the VS Code extension *identity* deliberately frozen

**Context:** the tool outgrew the "SDLC" name — it now covers a full discovery engagement, ARM approvals governance, Revenue Cloud RCA skills, standards enforcement, and a JIRA/ADO/Local ALM abstraction — so it was rebranded `slalom-sdlc` → **Otto** (branded *Slalom Otto*). The rename had to reach every user-facing surface (`@otto`, `/otto:*`, `/mcp__otto__*`, `/agent otto-*`, `otto_*` tools, `tools/otto/`, `@otto/*` packages) **without** silently breaking the existing install base — the VS Code extension especially.

**Decision:** ship the whole rename in one release, but **freeze the strings that are contracts with already-installed copies**, changing only display/handle strings:

- **VS Code extension `name` (`slalom-sdlc`) and chat-participant `id` (`slalom.slalom-sdlc`) are frozen.** Only the participant `name` flips to `otto` (so users type `@otto`) and the `displayName`/`fullName` become `Slalom Otto`. Keeping the ext `name`+`id` means VS Code treats v1.0.0 as an **update of the same extension**, so the existing one-click *Install Update* path upgrades in place. Hard-flipping the id would install Otto *alongside* the old extension — two participants, two daily syncs, two update nudges.
- **The VSIX release asset is still published as `slalom-sdlc-<version>.vsix`.** The update-discovery code already on users' machines (`packages/vscode/src/sync.ts`) matches assets by the literal prefix `slalom-sdlc-`; renaming the file would make every installed copy go permanently silent — no update nudge, ever. The `instructions.zip` asset name is frozen for the same reason.
- **VS Code command ids, `globalState` keys, and the `slalom-sdlc-vscode` User-Agent are frozen** (renaming them re-nags everyone or drops stored state for zero user benefit).
- **`pnpm --filter slalom-sdlc`** in CI/release still selects the (frozen-named) VS Code package.

Machine-local and repo-local state migrate automatically: `~/.slalom-sdlc/` → `~/.otto/` is a one-time move at startup (rename, with a cross-device copy-then-remove fallback so the unsent usage queue is never orphaned), and the committed `.sdlc/config.json` is read-both — new projects create `.otto/`, existing ones keep `.sdlc/` so teammates on the old version aren't broken.

**Consequence:** ⚠️ **Do not "tidy" the frozen `slalom-sdlc` ext name, the `slalom.slalom-sdlc` participant id, or the `slalom-sdlc-*.vsix` asset prefix.** They look like leftovers from the old name but are load-bearing — changing any of them silently orphans every installed VS Code extension from its update channel. Non-VS-Code surfaces (Claude plugin, Copilot marketplace/pack, hand-registered MCP, CLI) have their namespace tied to the tool name, so they require a one-time reinstall under `otto` — see **[Migrating from Slalom SDLC](Migrating-from-Slalom-SDLC)**.

---

## ADR-010 — Otto is developed spec-first with GitHub Spec Kit

**Context:** Otto features and fixes were largely built by ad-hoc prompting ("vibe coding"). Intent lived in chat sessions, each contributor prompted differently, and gaps surfaced late as multi-round PR review rework. Otto also has cross-cutting rules (core is the source of truth, parity across VS Code / Claude / Copilot / CLI and JIRA / ADO / LOCAL, IP protection, generated artifacts) that are easy to miss in a chat.

**Decision:** develop Otto with **[GitHub Spec Kit](https://github.com/github/spec-kit)** (`specify-cli` pinned at 1.0.13):

- A **constitution** (`tools/otto/.specify/memory/constitution.md`) codifies Otto's architecture and quality rules; every plan is checked against it.
- **Features** run `specify → clarify → plan → tasks → analyze → implement → converge`, with artifacts in `tools/otto/specs/NNN-name/`. **Bugs** run the `bug` extension's `assess → fix → test`, with reports in `tools/otto/.specify/bugs/<slug>/`.
- An Otto **spec template override** makes every spec state its GitHub issue, release impact (MAJOR/MINOR/PATCH), surface and PM-mode impact, and verification approach.
- **Backlog = GitHub Issues** (feature and bug issue forms); a PR template enforces spec links and quality gates.
- The Spec Kit project is rooted at **`tools/otto/`**, not the repo root, so the `/speckit-*` skills don't load during Salesforce delivery work and aren't inherited by client projects modelled on this repo. Agents must be launched from `tools/otto/`.
- Both **Copilot** (default) and **Claude Code** integrations are installed. The `git` extension is not installed, because its `NNN-name` branch naming conflicts with `{type}/GH-{issue}-…`.
- **Spec persistence = flow-forward:** completed specs are immutable change records; `DESIGN.md` / `DESIGN-mcp.md` remain the living architecture and must be updated by any feature that changes it.

**Consequence:** each change carries a small upfront cost (spec, plan, review) in exchange for less rework and traceability from issue → spec → PR → release. Typo/docs-only, dependency-only, and CI-only changes are exempt. Contributors need Python 3.11+, `uv`, and `specify-cli` alongside Node/pnpm. The adoption also serves as a learning vehicle for spec-driven practices before recommending them on client projects. See **[Spec-Driven Development](Spec-Driven-Development)**.
