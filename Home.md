# salesforce-devops Wiki

Human-facing knowledge hub for the Slalom UK&I **salesforce-devops** repository.

> ⚠️ **This Wiki is for humans, not agents.** The AI SDLC agents read their rules
> from files **in the code repo** (`AGENTS.md`, `.github/copilot-instructions.md`,
> `devops/standards/*.md`, `.github/prompts/**`). Those are normative, PR-reviewed,
> and version-locked to the code — **do not copy or move them here**. Use this Wiki
> only for living, human-facing docs that evolve independently of a code version.

## What lives where

| Need | Location |
|---|---|
| Coding standards (Apex, LWC, OmniStudio, config, data model, git) | Repo → `devops/standards/` |
| Agent behaviour rules & non-negotiables | Repo → `AGENTS.md`, `.github/copilot-instructions.md` |
| SDLC agent prompts | Repo → `.github/prompts/sdlc/` |
| Client / engagement discovery content | Repo → `artifacts/discovery/` (knowledge hub) |
| **Onboarding, troubleshooting, runbooks, decisions, glossary** | **This Wiki** |

## Pages

- **[Getting Started](Getting-Started)** — contributor/maintainer guide for the `slalom-sdlc` tool: dev loop, architecture, debugging the extension/MCP, conventions.
- **[Troubleshooting](Troubleshooting)** — common errors and their fixes.
- **[Release Runbook](Release-Runbook)** — building/packaging the VSIX, CLI binaries, and the instruction bundle.
- **[Architecture Decisions](Architecture-Decisions)** — lightweight ADRs explaining key design choices.
- **[Glossary](Glossary)** — SDLC phases, personas, and terms.

## Repository at a glance

Two things live side by side:

1. **Salesforce consulting delivery repo** — `force-app/` (SFDX metadata), `devops/standards/`, `artifacts/`, `config/`, `pipeline-scripts/`.
2. **`tools/slalom-sdlc/`** — the Agentic SDLC product: a pnpm/TypeScript monorepo shipping a VS Code / GitHub Copilot extension (primary) and an experimental Claude Code MCP server.

**Salesforce API version:** `62.0`.
