# Migrating from Slalom SDLC

The tool was renamed **Slalom SDLC → Slalom Otto** (`slalom-sdlc` → `otto`) at **v1.0.0**. This page is for anyone who used it under the old name. Commands are unchanged — only the name and the invocation prefix move.

## What happens automatically (all surfaces)

On the first run of the Otto build, the tool migrates your machine-local state for you — **you don't need to do anything for these**:

- `~/.slalom-sdlc/` → `~/.otto/` — a one-time move of the instruction cache **and** the unsent usage queue (falls back to a copy if the two live on different filesystems).
- Your committed **`.sdlc/config.json` is read as-is** (read-both). Client repos need no change, and teammates still on the old version keep working. New projects created with `/init` use `.otto/config.json`; existing projects stay on `.sdlc/`.

## What you need to do — by surface

### VS Code extension (near-seamless) ✅

The extension **identity is frozen**, so v1.0.0 upgrades the *same* extension in place — no reinstall.

1. Wait for the daily sync (or reload) — you'll get a notification: *"Slalom Otto v1.0.0 is available… Install Update"*.
2. Click **Install Update** (downloads the VSIX, verifies its checksum, installs in place).
3. Click **Reload Now**.
4. Start typing **`@otto`** instead of `@slalom-sdlc`. Commands are identical (`/init`, `/refine`, `/design`, `/build`…).

**Fallback** (very old build without the update nudge, or the nudge fails): download `slalom-sdlc-1.0.0.vsix` from the [release](Release-Runbook), then Command Palette → **Extensions: Install from VSIX…** → Reload. It's the same extension id, so it upgrades in place.

> The release asset is still named `slalom-sdlc-<version>.vsix` on purpose (see ADR-009) — that's not a mistake.

### GitHub Copilot — one-time reinstall

The command namespace derives from the plugin name, so a rename means a reinstall.

**Marketplace plugin:**
```
copilot plugin uninstall slalom-sdlc      # if you had it as a plugin
copilot plugin marketplace add Slalom/salesforce-devops
copilot plugin install otto@slalom
```
Invoke with **`/agent otto:build`** (was `/agent slalom-sdlc:build`).

**Zip pack (air-gapped):** just re-run `./install.sh` from `otto-copilot.zip`. It installs to `~/.copilot/otto` and **auto-removes** the old `~/.copilot/slalom-sdlc/` server dir and the stale `slalom-sdlc` MCP-config entry. Invoke with **`/agent otto-build`**.

### Claude Code plugin — one-time reinstall

```
claude plugin uninstall slalom-sdlc@slalom
claude plugin install otto@slalom
```
Invoke with **`/otto:build`** (was `/slalom-sdlc:build`).

> A deprecated `slalom-sdlc` marketplace entry is kept for ~2 releases so anyone who lands on the old name is pointed to `otto@slalom`.

### Hand-registered MCP / standalone CLI (edge cases)

- **Hand-registered MCP:** edit your `.mcp.json` server key to `otto`; the tools become `/mcp__otto__*`. The first `otto_*` call may prompt once for permission — approve it.
- **CLI binary:** re-download the `otto-*` binary (was `slalom-sdlc-*`); the command is now `otto`.

## Quick reference — old → new

| Old | New |
|---|---|
| `@slalom-sdlc /build` | `@otto /build` |
| `/slalom-sdlc:build` (Claude) | `/otto:build` |
| `/agent slalom-sdlc:build` (Copilot marketplace) | `/agent otto:build` |
| `/agent slalom-build` (Copilot pack) | `/agent otto-build` |
| `mcp__slalom-sdlc__build` (MCP tool) | `mcp__otto__build` |
| `#sdlc/discover` (prompt) | `#otto/discover` |
| `~/.slalom-sdlc/` | `~/.otto/` (auto-migrated) |
| `.sdlc/config.json` | `.otto/config.json` (new projects; existing keep `.sdlc/`) |

## Kept on the old name on purpose (don't be confused)

These deliberately still say `slalom-sdlc` so existing VS Code installs upgrade in place — see **ADR-009** in [Architecture Decisions](Architecture-Decisions):

- the VS Code extension package name and chat-participant **id** (`slalom.slalom-sdlc`)
- the release asset **`slalom-sdlc-<version>.vsix`** and the `instructions.zip` bundle

**Bottom line:** VS Code users click *Install Update* then type `@otto`; Copilot-pack users re-run `install.sh`; everyone else does a one-time reinstall under the `otto` name.
