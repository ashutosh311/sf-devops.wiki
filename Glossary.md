# Glossary

Terms, phases, and personas used across this repo.

## Otto

**Otto** (branded **Slalom Otto**) is the AI delivery tool this repo ships — phase agents plus governance, discovery, and Revenue Cloud skills for Salesforce projects. It was renamed from **Slalom SDLC** (`slalom-sdlc`) at `v1.0.0` because it outgrew "SDLC"; the name nods to the *auto* in automation. Invoked as `@otto` (VS Code), `/otto:<cmd>` (Claude Code plugin), or `/agent otto-<phase>` / `otto:<phase>` (GitHub Copilot). See **[Migrating from Slalom SDLC](Migrating-from-Slalom-SDLC)** if you used the tool under its old name.

> A few identifiers keep the old `slalom-sdlc` name **on purpose** — the VS Code extension package name + participant id, and the `slalom-sdlc-<version>.vsix` release asset — so existing installs upgrade in place. See **ADR-009** in [Architecture Decisions](Architecture-Decisions). These are not leftovers; don't rename them.

## SDLC phases (agents)

Invoked in VS Code Copilot via `@otto` and `#otto/<phase>`. Run in order; each has an
entry and exit gate driven by the story's PM-tool status.

| Phase | Agent | Persona(s) | Produces |
|---|---|---|---|
| About | `/about` | Any | In-chat tool overview & command list |
| Init | `/init` | Any | Project scaffold + `.otto/config.json` |
| Discover | `#otto/discover` | BA / SA / FL | Discovery knowledge hub, evidence-backed backlog |
| Refine | `#otto/refine` | BA / FL | Gherkin acceptance criteria + business context |
| Design | `#otto/design` | TA / TL | `sf-discovery.md`, `solution-design.md`, sub-tasks |
| Build | `#otto/build` | Developer | Salesforce metadata under `force-app/` |
| Test | `#otto/test` | Tester / QA | `test-plan.md`, test results |
| Release | `#otto/release` | DevOps | Deployment runbook, release notes, BAU handover |

### Status flow

```
To Do → [refine] → Ready for Design → [design] → Ready for Build → [build] → Ready for Test → [test] → Done / Defect → [release] → Released
```

> **Phase boundaries are hard constraints.** `/refine` produces AC only (no solution design);
> `/design` is the only agent that produces detailed designs and org discovery; `/build` is the
> only agent that writes to `force-app/`. See `AGENTS.md` for the full rules.

## Ticket sources (ALM modes)

Chosen once during `/init`; every agent adapts. See the user-facing **[Ticket Sources](Ticket-Sources)** page.

| Mode | `alm.tool` | Work items | Status transitions |
|---|---|---|---|
| **JIRA** | `JIRA` | JIRA project (Atlassian MCP) | Yes |
| **Azure DevOps** | `ADO` | ADO project (Azure DevOps MCP) | Yes |
| **Local files only** | `LOCAL` | Backlog markdown in `artifacts/04 - Backlog/` | No — file-based |

> The **status flow** above applies to JIRA/ADO. In **Local mode** agents track progress by which
> files exist (`refinement-notes.md`, `solution-design.md`, …) in the story folder. Local mode
> also engages automatically if a PM-tool connection is unavailable at run time.

## Personas

| Abbrev | Role |
|---|---|
| BA | Business Analyst |
| SA | Solution Architect |
| TA | Technical Architect |
| TL | Tech Lead |
| FL | Functional Lead |
| QA | Quality Assurance / Tester |

## Product packages (`tools/otto/`)

| Package | Name | Role |
|---|---|---|
| `core` | `@otto/core` | Single source of truth: schema, templates, scaffold, JIRA client, standards loader |
| `vscode` | `otto` | VS Code extension + Copilot chat participant — **primary, supported** |
| `mcp` | `otto-mcp` | Claude Code MCP server — shipped inside the `otto` plugin (see `plugin/`) |
| `cli` | `@otto/cli` | Standalone init/reconfigure CLI, packaged as native binaries |
| *(n/a)* | `plugin/` | Claude Code plugin source (manifest, `.mcp.json`, slash commands) — not a pnpm package, just files copied at package time |

## Key locations

| Path | What |
|---|---|
| `devops/standards/` | Coding standards (apex, lwc, omniscript, configuration, data-model, git) |
| `devops/instructions/` | SDLC agent instruction fragments compiled into `core` |
| `.github/prompts/sdlc/` | Phase prompt files (read from repo at runtime) |
| `artifacts/` | Discovery knowledge hub |
| `artifacts/{STORY-KEY}/` | Per-story artifacts (refinement, design, test) |
| `.otto/config.json` | Per-project config: `alm.tool` (JIRA/ADO/LOCAL) + key/site or org/project or key prefix, status map, sprint length, org alias |
| `.claude-plugin/marketplace.json` | Repo-root manifest publishing the `slalom` marketplace, consumed by `claude plugin marketplace add` |
| `tools/otto/plugin/` | Claude Code plugin source — manifest, `.mcp.json`, `commands/*.md`. The built server is added at package time (`scripts/package-plugin.mjs`), never committed |

## Salesforce framework classes (must exist before writing Apex)

`TriggerHandler`, `TriggerSettingSelector`, `Logger`, `UnitOfWork`, `StubBuilder` —
plus `TriggerConfiguration__mdt`, `FeatureToggle__mdt`, and `Log__e` metadata.

## Conventions

- **Branch:** `{type}/{JIRA-KEY}-{short-description}` (e.g. `feat/PROJ-123-account-pricing`).
- **Commit:** `type(scope): summary` (Conventional Commits, ≤72 chars).
- **API version:** `62.0`.
