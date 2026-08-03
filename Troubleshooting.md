# Developer Troubleshooting

> **Track B · Building the Tool.** Build/typecheck/packaging errors for maintainers. Adopter
> questions live in the Track A **[FAQ](User-FAQ)**.

Common problems and their fixes. Add new entries as you hit them.

---

## `pnpm typecheck` fails on a feature branch, but `main` is clean

**Symptom:** errors in files you never touched (e.g. `interview.ts`, `refine.ts`,
`design.ts`, `agent.ts`) such as `Property 'statusMap' does not exist` or
`Argument of type 'string | undefined' is not assignable to parameter of type 'string'`.

**Cause:** your branch is **behind `main`** and is missing a change that altered the
shared config schema (for example the `jiraKey → pmKey` / ADO-support rename). The
outdated consumer files no longer match the current `@sdlc/core` types.

**Fix:** rebase the feature branch onto the latest `main`, then re-run `pnpm typecheck`:

```bash
git fetch origin
git rebase origin/main
cd tools/slalom-sdlc && pnpm install && pnpm typecheck
```

---

## My changes to `packages/core` / `mcp` don't show up in the MCP server

**Cause:** the MCP server runs the **built** `dist/server.js`. Editing source alone does nothing.

**Fix:** rebuild after any `core` or `mcp` change:

```bash
cd tools/slalom-sdlc && pnpm build
```

---

## VS Code extension changes aren't reflected for users

**Cause:** templates and instructions are **compiled into `dist/extension.js`**, not shipped
as loose files. Source edits require a rebuild **and** repackage.

**Fix:**

```bash
cd tools/slalom-sdlc/packages/vscode && pnpm package   # → new .vsix
```

Then reinstall the `.vsix`. Note the front-end asymmetry: the **VS Code extension** is the
only one that auto-syncs updated instructions from GitHub Releases. The **MCP server and CLI**
only ever run what was bundled at their last build — they need their own rebuild/release.
See [Architecture Decisions](Architecture-Decisions).

---

## Edits to `devops/instructions/*.md` have no effect at runtime

**Cause:** `devops/instructions/*.md` (deployment, org-impact-assessment, prerequisite-check)
are imported **at build time** and compiled into `packages/core`. They are not read from disk
at runtime.

**Fix:** rebuild `core` and the downstream packages:

```bash
cd tools/slalom-sdlc && pnpm build
```

> Don't confuse `devops/instructions/` (SDLC agent instruction fragments, compiled into `core`)
> with `devops/standards/` (coding-standards docs referenced by name in `AGENTS.md`).

---

## Every SDLC command/tool shows up twice in Claude Code

**Symptom:** you see both `slalom-sdlc:refine` and `mcp__slalom-sdlc__refine` (or the same tool
listed under two different MCP server names) in the same Claude Code session.

**Cause:** the plugin and a manual dev registration (`packages/mcp/setup.sh`, or a hand-added
`claude mcp add slalom-sdlc`) are both active — both use the plain name `slalom-sdlc`, so they
coexist instead of one replacing the other.

**Fix:** keep only one. For a normal delivery setup, keep the plugin and drop the manual one:

```bash
claude mcp remove slalom-sdlc
```

For active `core`/`mcp` development, you may prefer the reverse:

```bash
claude plugin uninstall slalom-sdlc
```

---

## My changes to `packages/mcp` / `core` don't show up in the Claude Code plugin

**Cause:** the installed plugin runs a server bundle from **`plugin-dist`**, a branch populated
only by the release workflow. Rebuilding `packages/mcp` locally doesn't touch it.

**Fix:** for local iteration, don't use the plugin — register the built server directly (see
[Getting Started § 6](Getting-Started)). If you specifically need to test the *plugin* packaging
itself, build and install it from a local marketplace (Getting Started § 6a) rather than editing
`plugin-dist` by hand — that branch is CI-owned; see
[Architecture Decisions → ADR-007](Architecture-Decisions).

---

## Commit rejected by the git hooks

- **`System.debug` found** → replace with `Logger.info()/warn()/error()`; `System.debug` is never committed.
- **Logic in a `.trigger` file** → move it to `{Object}TriggerHandler`; the trigger must contain exactly `new {Object}TriggerHandler().run();`.
- **Commit message rejected** → follow Conventional Commits: `type(scope): summary` (≤72 chars). Valid types: `feat fix refactor test chore docs style perf revert ci`.

Hooks not firing at all? Run `sh devops/scripts/install-hooks.sh` once to register `core.hooksPath`.

---

## Salesforce deploy fails on API version mismatch

This project targets **API version `62.0`** (`sfdx-project.json`). Use `62.0` in all
`.js-meta.xml` files.
