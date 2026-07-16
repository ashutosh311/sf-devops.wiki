# Architecture Decisions

Lightweight ADRs capturing *why* things are built the way they are. Keep entries short.
Add a new one when a non-obvious design choice is made; don't rewrite history.

---

## ADR-001 — `@sdlc/core` is the single source of truth; front ends are thin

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
`Slalom/salesforce-devops` **daily** and populates `~/.slalom-sdlc/instructions-cache/current/`,
validated against `manifest.json` via SHA-256 (`packages/core/src/cache.ts`). `renderPrompt`
prefers the cached template/instruction and falls back to the bundled constant if absent/invalid.

**Consequence:** the **MCP server and CLI never sync** — they only benefit from a warm cache if
the VS Code extension populated it on the same machine; otherwise they run what was bundled at
their last build. A fix under `devops/instructions/` needs a **separate build/release** to reach
MCP/CLI users. See the artifact matrix in [Release Runbook](Release-Runbook).

---

## ADR-004 — PM-tool status names are per-project config, not hardcoded

**Context:** different clients use different workflow status names, and not everyone uses JIRA
(ADO support was added).

**Decision:** status-name mapping (e.g. "Ready for Design") lives in `.sdlc/config.json` per
project (`jira.statusMap` / `ado.statusMap`); templates reference tool-neutral
`{{statusMap.story.readyForDesign}}`-style fields resolved by the engine. The active tool is
carried in the `alm` block (see ADR-006).

**Consequence:** branches cut before this schema change will fail `pnpm typecheck` on the shared
config type until rebased onto `main` — a common gotcha (see [Troubleshooting](Troubleshooting)).

---

## ADR-005 — `pnpm typecheck` is the primary correctness gate; `core` has a render test suite

**Context:** `tools/slalom-sdlc` has no jest/vitest, but prompt rendering across three ticket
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

**Decision:** `.sdlc/config.json` carries a discriminated-union `alm` block —
`{ tool: "JIRA" | "ADO" | "LOCAL", … }` — chosen once during `/init`. The engine exposes
tool-neutral render context (`almTool`, `statusMap`, `projectKey`, `pmToolName`, `pmMcp`) so a
single set of templates serves all three, branching tool-specific calls with `{{#eq almTool "ADO"}}`.
LOCAL carries no status map and falls back to a built-in `DEFAULT_STATUS_MAP`; agents run purely
from backlog files under `artifacts/discovery/04 - Backlog/stories/{EPIC-ID}/{STORY-KEY}/` and
perform no status transitions. Local mode also engages automatically at run time when a PM-tool
MCP is unavailable.

**Consequence:** templates must use `{{statusMap.*}}` / `{{projectKey}}` / `{{pmToolName}}`
(never `{{jira.statusMap.*}}` or `{{project.jiraKey}}`), or ADO/LOCAL configs render blank cells —
the engine guard now catches the legacy form. Adding a new phase means adding its Local-mode and
ADO branches too. See the user-facing **[Ticket Sources](Ticket-Sources)**.
