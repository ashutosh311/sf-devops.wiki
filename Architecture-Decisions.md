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
project; templates reference `{{project.storyStatusMap.readyForDesign}}`-style fields. The PM
key was generalised from `jiraKey` to `pmKey` to support multiple ALM tools.

**Consequence:** branches cut before this schema change will fail `pnpm typecheck` on the shared
config type until rebased onto `main` — a common gotcha (see [Troubleshooting](Troubleshooting)).

---

## ADR-005 — `pnpm typecheck` is the correctness gate (no test suite)

**Context:** `tools/slalom-sdlc` has no jest/vitest configured.

**Decision:** `tsc --noEmit` across all packages is the CI/correctness gate. Because the front
ends depend on `core` via `workspace:*`, a `core` type change surfaces breakage in all of them.

**Consequence:** always run `pnpm typecheck` after editing `core`, and treat a red typecheck as
a blocking failure.
