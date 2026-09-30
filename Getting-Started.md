# Getting Started (Contributing & Maintaining)

How to develop and maintain the **`otto`** tool — the pnpm/TypeScript monorepo in
`tools/otto/` that ships the Agentic SDLC as a VS Code / GitHub Copilot extension
(primary, supported) and as a Claude Code plugin wrapping the MCP server.

> This page is for **contributors to the tool** (Track B). If you're delivering a Salesforce
> project *using* the agents, start with the **[Overview](Overview)** and **[Setup Guide](VS-Code-Setup-Guide)**
> in Track A instead. The agents' delivery rules live in the code repo (`AGENTS.md`).

> 📐 **Otto is developed spec-first.** Every feature and bug fix goes through GitHub Spec Kit
> (`/speckit-specify` → … → `/speckit-converge`, or `/speckit-bug-assess` → `-fix` → `-test`).
> Read **[Spec-Driven Development](Spec-Driven-Development)** before starting work.

## 1. Prerequisites

- **Node.js** (LTS) and **pnpm** — the workspace uses pnpm workspaces (`workspace:*` deps).
- **VS Code** with GitHub Copilot — to run/debug the extension.
- (Optional) A Claude Code install — only if working on the MCP/plugin front end.

## 2. Clone and install

```bash
git clone git@github.com:Slalom/salesforce-devops.git
cd salesforce-devops/tools/otto
pnpm install
```

## 3. Core dev loop

```bash
pnpm build        # builds all packages in dependency order: core → mcp / vscode / cli
pnpm typecheck    # tsc --noEmit across all packages — THE primary correctness gate
pnpm dev          # watch mode across packages
```

> **`pnpm typecheck` is the primary correctness gate** across every package. Because `vscode`,
> `mcp`, and `cli` all depend on `core` via `workspace:*`, **always run `pnpm typecheck` after
> editing `core`** — a type change there surfaces breakage in every front end.

`packages/core` also has a lightweight **render test suite** (Node's built-in runner) covering
prompt rendering for all templates across every ticket source (JIRA / ADO / LOCAL), status-map
resolution, and the `/init` question gating:

```bash
cd packages/core && npm test   # runs `tsup` then `node --test test/*.test.mjs`
```

Run it after changing templates, the engine, the schema, or the interview questions.

Work on a single package:

```bash
pnpm -r --filter @otto/core build
pnpm -r --filter @otto/core typecheck
```

## 4. Architecture — where to make a change

```
packages/
  core/     @otto/core        — single source of truth: config schema (Zod), Handlebars
                                 prompt templates, scaffold logic, JIRA client, standards
                                 loader, instruction-cache reader. ALL logic lives here.
  vscode/   slalom-sdlc       — VS Code extension + Copilot chat participant (@otto)
                                 — PRIMARY, SUPPORTED
  mcp/      otto-mcp   — Claude Code MCP server, shipped inside the plugin
  cli/      @otto/cli         — standalone init/reconfigure CLI, packaged as native binaries
plugin/     Claude Code plugin source (manifest, .mcp.json, commands/) — the built
            server is added by scripts/package-plugin.mjs, never committed
```

The repo-root `.claude-plugin/marketplace.json` publishes that plugin, sourced from the
generated **`plugin-dist`** branch (see [Release Runbook](Release-Runbook)). `plugin-dist` is
CI-owned — never commit to it, merge it, or delete it.

`core` holds the logic; `vscode`, `mcp`, and `cli` are **thin front ends** that call into it.

**Adding a new SDLC command / phase** almost always starts in `core` and is then exposed from
each front end:

| Layer | File(s) to touch |
|---|---|
| Logic + template | `packages/core/src/templates/<phase>.ts`, `engine.ts`, `schema.ts` |
| VS Code | `packages/vscode/src/handlers/<phase>.ts` |
| MCP | `packages/mcp/src/tools.ts` + `packages/mcp/src/prompts.ts` |
| CLI | `packages/cli/src/index.ts` |

### Prompt rendering pipeline

1. `/init` writes `.otto/config.json` into the *client* project (PM key/site, status-name map,
   sprint length, org alias, enabled phases). Schema: `packages/core/src/schema.ts`.
2. `engine.ts` → `renderPrompt(phase, config)` compiles the phase's Handlebars template
   (`packages/core/src/templates/*.ts`) with the resolved config, exposing `phases.<name>`
   flags and an `instructions` object.
3. `instructions.deployment` / `.orgImpactAssessment` / `.prerequisiteCheck` are markdown
   fragments imported from `devops/instructions/*.md` **at build time** and compiled into the
   bundle as string constants — **not read from disk at runtime**.

> **Two "instructions" locations, not interchangeable:**
> - `devops/standards/` — coding-standards docs, referenced by name in `AGENTS.md`.
> - `devops/instructions/` — SDLC-agent fragments compiled into `core` by `engine.ts`.
>   Editing these requires a **rebuild** to take effect.

## 5. Debug the VS Code extension

Open `tools/otto` in VS Code and launch the extension host (F5 / Run and Debug).
Invoke the chat participant `@otto` and phases via `#otto/<phase>`. Handlers live in
`packages/vscode/src/handlers/`.

## 6. Run the MCP server locally (against Claude Code)

This is the **contributor** path — quick iteration on `core`/`mcp` source without packaging a
plugin. It is **not** how end users install the tool any more; that's the plugin (Step 6a below).

```bash
cd tools/otto && pnpm build              # MCP runs the built dist/server.js
cd packages/mcp && ./setup.sh                    # wires it into a Claude Code session
```

Source edits do nothing until you rebuild — the server runs `dist/`, not source. `setup.sh`
registers the server at **user scope** under the name `otto` — the same name the plugin
uses — so if you also have the plugin installed, remove one or you'll see every tool twice:

```bash
claude mcp remove otto          # drop the manual registration
# or
claude plugin uninstall otto    # drop the plugin
```

### 6a. Build and test the plugin itself

To exercise the actual install path — the plugin, not the dev registration:

```bash
cd tools/otto
pnpm -r build
node scripts/package-plugin.mjs --version 0.0.0-dev   # → dist/plugin/
claude plugin validate dist/plugin
claude plugin marketplace add /absolute/path/to/salesforce-devops --scope local
claude plugin install otto@<marketplace-name> --scope local
```

`dist/plugin/` is the exact tree that ships to users: the plugin manifest and `commands/*.md`
from `plugin/`, plus the built `packages/mcp/dist/server.js` copied in as `server/server.js`
(deliberately without its sourcemap — a sourcemap would put the prompt templates on disk in
plain text). Remove the local marketplace/plugin when you're done testing.

## 7. Instruction auto-update / IP protection (important nuance)

- Templates & instructions are **compiled into the bundle** (`dist/extension.js`), not shipped
  as plain files — deliberate IP protection.
- **Only the VS Code extension** (`packages/vscode/src/sync.ts`) checks GitHub Releases daily and
  populates `~/.otto/instructions-cache/current/` (validated via SHA-256 against
  `manifest.json`, see `packages/core/src/cache.ts`). `renderPrompt` prefers the cache and falls
  back to the bundled constant.
- The **CLI never syncs** — it runs whatever was bundled at its last build, and needs a
  **separate release** for a `devops/instructions/` fix to reach CLI users.
- The **Claude Code plugin** doesn't sync in the background either, but a fix reaches it as
  soon as the user runs `claude plugin update` — every release rebuilds the server bundle with
  the current templates baked in, so updating the plugin *is* the instruction update. See
  [Architecture Decisions](Architecture-Decisions).

## 8. Package & release

See the **[Release Runbook](Release-Runbook)** for building the VSIX, CLI binaries, and the
`instructions.zip` bundle, plus the "which artifacts does my change need" matrix.

## 9. Conventions

- **Backlog:** GitHub Issues on `Slalom/salesforce-devops` (use the *Otto — feature* / *Otto — bug* forms).
- **Spec first:** features need a `tools/otto/specs/NNN-name/` folder, bugs a `tools/otto/.specify/bugs/<slug>/`
  report, both in the same PR as the code — see [Spec-Driven Development](Spec-Driven-Development).
- **Branch:** `{type}/GH-{issue}-{short-description}` — e.g. `feat/GH-86-configurable-status-transitions`.
- **Commit:** Conventional Commits `type(scope): summary` (≤72 chars). Types:
  `feat fix refactor test chore docs style perf revert ci`.
- Run `pnpm -r build`, `pnpm -r typecheck`, and (for template/engine/schema changes) `cd packages/core && npm test`
  **before** raising a PR; any failure is blocking.

## Troubleshooting

Stuck? See [Troubleshooting](Troubleshooting) — covers the typecheck-rebase gotcha, why `core`
/ MCP edits "don't show up", why VS Code changes need a repackage, and `devops/instructions/`
build-time behaviour.
