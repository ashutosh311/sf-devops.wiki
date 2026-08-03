# Glossary

Terms, phases, and personas used across this repo.

## SDLC phases (agents)

Invoked in VS Code Copilot via `@slalom-sdlc` and `#sdlc/<phase>`. Run in order; each has an
entry and exit gate driven by the story's PM-tool status.

| Phase | Agent | Persona(s) | Produces |
|---|---|---|---|
| About | `/about` | Any | In-chat tool overview & command list |
| Init | `/init` | Any | Project scaffold + `.sdlc/config.json` |
| Discover | `#sdlc/discover` | BA / SA / FL | Discovery knowledge hub, evidence-backed backlog |
| Refine | `#sdlc/refine` | BA / FL | Gherkin acceptance criteria + business context |
| Design | `#sdlc/design` | TA / TL | `sf-discovery.md`, `solution-design.md`, sub-tasks |
| Build | `#sdlc/build` | Developer | Salesforce metadata under `force-app/` |
| Test | `#sdlc/test` | Tester / QA | `test-plan.md`, test results |
| Release | `#sdlc/release` | DevOps | Deployment runbook, release notes, BAU handover |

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

## Product packages (`tools/slalom-sdlc/`)

| Package | Name | Role |
|---|---|---|
| `core` | `@sdlc/core` | Single source of truth: schema, templates, scaffold, JIRA client, standards loader |
| `vscode` | `slalom-sdlc` | VS Code extension + Copilot chat participant — **primary, supported** |
| `mcp` | `slalom-sdlc-mcp` | Claude Code MCP server — shipped inside the `slalom-sdlc` plugin (see `plugin/`) |
| `cli` | `@sdlc/cli` | Standalone init/reconfigure CLI, packaged as native binaries |
| *(n/a)* | `plugin/` | Claude Code plugin source (manifest, `.mcp.json`, slash commands) — not a pnpm package, just files copied at package time |

## Key locations

| Path | What |
|---|---|
| `devops/standards/` | Coding standards (apex, lwc, omniscript, configuration, data-model, git) |
| `devops/instructions/` | SDLC agent instruction fragments compiled into `core` |
| `.github/prompts/sdlc/` | Phase prompt files (read from repo at runtime) |
| `artifacts/` | Discovery knowledge hub |
| `artifacts/{STORY-KEY}/` | Per-story artifacts (refinement, design, test) |
| `.sdlc/config.json` | Per-project config: `alm.tool` (JIRA/ADO/LOCAL) + key/site or org/project or key prefix, status map, sprint length, org alias |
| `.claude-plugin/marketplace.json` | Repo-root manifest publishing the `slalom` marketplace, consumed by `claude plugin marketplace add` |
| `tools/slalom-sdlc/plugin/` | Claude Code plugin source — manifest, `.mcp.json`, `commands/*.md`. The built server is added at package time (`scripts/package-plugin.mjs`), never committed |

## Salesforce framework classes (must exist before writing Apex)

`TriggerHandler`, `TriggerSettingSelector`, `Logger`, `UnitOfWork`, `StubBuilder` —
plus `TriggerConfiguration__mdt`, `FeatureToggle__mdt`, and `Log__e` metadata.

## Conventions

- **Branch:** `{type}/{JIRA-KEY}-{short-description}` (e.g. `feat/PROJ-123-account-pricing`).
- **Commit:** `type(scope): summary` (Conventional Commits, ≤72 chars).
- **API version:** `62.0`.
