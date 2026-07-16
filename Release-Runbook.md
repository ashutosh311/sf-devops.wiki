# Release Runbook

> **Track B · Building the Tool.**

How to build, package, and ship the `tools/slalom-sdlc` product. Run everything from
`tools/slalom-sdlc/` unless noted.

## 0. Pre-flight

```bash
cd tools/slalom-sdlc
pnpm install
pnpm typecheck                 # must be green — the primary correctness gate
cd packages/core && npm test   # render tests: all templates × JIRA/ADO/LOCAL
cd ../..
```

If typecheck fails on a feature branch, see [Troubleshooting](Troubleshooting) (usually a rebase).

## 1. Build everything

```bash
pnpm build   # builds all packages in order: core → mcp / vscode / cli
```

## 2. Package the VS Code extension (primary, supported)

```bash
cd packages/vscode && pnpm package   # → slalom-sdlc-x.x.x.vsix
```

Ship this `.vsix` to users / the marketplace. **Any change under `packages/vscode`
(including `extract.ts`, `handlers/`) requires this repackage to reach users.**

## 3. Package the CLI native binaries (if changed)

```bash
cd packages/cli && pnpm package   # → native binaries (macOS / Windows / Linux via pkg)
```

Only needed when `packages/cli` or `packages/core` changed.

## 4. Package the instruction bundle (for the auto-sync mechanism)

```bash
node scripts/package-instructions.mjs --version x.x.x   # → instructions.zip + manifest.json
```

Upload `instructions.zip` + `manifest.json` to a **GitHub Release** on `Slalom/salesforce-devops`.
The VS Code extension checks Releases **daily** and populates
`~/.slalom-sdlc/instructions-cache/current/`, validated against `manifest.json` via SHA-256.

> **Front-end asymmetry:** only the VS Code extension performs this sync. The MCP server and
> CLI never sync — they run whatever was bundled at their last build. A fix under
> `devops/instructions/` or the templates therefore needs a **separate build/release** for
> MCP/CLI users to receive it. See [Architecture Decisions](Architecture-Decisions).

## 5. Which artifacts does my change require?

| Change touches… | Rebuild VSIX | Rebuild CLI | Repackage instructions.zip |
|---|:---:|:---:|:---:|
| `packages/vscode/**` only | ✅ | — | — |
| `packages/core/**` | ✅ | ✅ | if templates/instructions changed |
| `packages/cli/**` | — | ✅ | — |
| `packages/mcp/**` | — | — | — (rebuild `dist` locally) |
| `devops/instructions/*.md` or phase templates | ✅ | ✅ | ✅ |
| `.github/prompts/**` (Copilot markdown) | — | — | — (read from repo at runtime) |

## Salesforce deployment (client delivery side)

```bash
sf project deploy start --source-dir force-app/
sf apex run test --test-level RunLocalTests --result-format human
```

Bitbucket CI tiers live in `pipeline-scripts/` (`bronze/`, `silver/`, `gold/`).
