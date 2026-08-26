# Slalom Otto — One-Page Overview

> A copy-paste-ready summary for a client Confluence space. For the full docs, see the
> [Otto GitHub wiki](https://github.com/Slalom/salesforce-devops/wiki).

## What is it?

**Slalom Otto** is a set of AI agents that walk a Salesforce feature through its whole
delivery lifecycle — from a rough requirement to a designed, built, tested, and released
change — while automatically following Slalom's coding standards and keeping your
project's tickets (JIRA / Azure DevOps) up to date. Each phase is a simple slash command;
run them in order, one story at a time (except `/discover` and `/release`, which work
across the whole backlog).

**No PM tool required.** Every agent also runs in **Local mode** — reading/writing plain
markdown files under `artifacts/` in the repo — if JIRA/ADO isn't connected. Behaviour is
otherwise the same either way.

## How you invoke it

| Surface | How you type a command |
|---|---|
| VS Code (Copilot Chat) | `@otto /refine PROJ-42` |
| GitHub Copilot app / CLI | pick the `otto:refine` agent |
| Claude Code | `/otto:refine PROJ-42` |

## The pipeline, one command at a time

| Command | Persona | What it does | What it produces |
|---|---|---|---|
| **`/discover`** | BA · Solution Architect · Functional Lead | Turns workshop notes, transcripts, and client documents into a validated, evidence-backed backlog — before any individual story exists. | A discovery knowledge hub (registers, current/future-state narratives) under `artifacts/`, and — only when asked — epics/stories pushed to JIRA/ADO. |
| **`/refine`** | BA · Functional Lead · Product Owner | Checks a story is well-formed (INVEST), splits it if too big, resolves open business questions, and writes precise acceptance criteria. | An INVEST-validated story with **Gherkin acceptance criteria**; status moved to **Ready for Design**. |
| **`/design`** | Technical Architect · Tech Lead | Inspects the org, then designs the concrete technical solution — data model, automation, UI, security, test strategy — and breaks it into implementation sub-tasks. | `sf-discovery.md`, `solution-design.md`, the **design of record** (a full write-up posted as a PM-tool comment by default — or, if configured, a flat build checklist written to a custom field), implementation sub-tasks, status moved to **Ready for Build**. On an epic/sprint/all-eligible run, also a cross-story **synthesis design** (Confluence page / ADO wiki page / local file). |
| **`/build`** | Salesforce Developer | Implements the agreed solution design as real Salesforce metadata — the only agent allowed to write to `force-app/`. Follows Slalom's standards (trigger framework, logging, feature toggles, selector/service patterns, test coverage) automatically. Also resolves bugs. | Scaffolded/fixed metadata deployed to a sandbox, a pull request, status moved to **Ready for Test**. |
| **`/test`** | QA Engineer / Tester | Converts each acceptance-criteria scenario into an executable test case and guides you through running it. | Executed test cases, defects raised for failures, status moved to **Done** once everything passes. |
| **`/release`** | Release Manager · Tech Lead · DevOps | Bundles a set of Done stories into a release candidate and coordinates getting it safely into production, with an explicit human sign-off gate. | UAT deployment, release notes, go-live sign-off, production deployment. |

## The flow at a glance

```
/discover → /refine → /design → /build → /test → /release
 (backlog)  (1 story)  (1 story)  (1 story) (1 story)  (batch)
```

## Guardrails worth knowing

- Each agent has a **hard boundary** it won't cross — e.g. `/design` never writes Salesforce metadata; `/build` never invents its own acceptance criteria; `/release` never deploys with an unmerged PR in scope.
- Coding standards (trigger framework, logging, no hardcoded feature flags, test coverage minimums, commit/branch naming) are applied automatically during `/build` — no need to remind the agent.
- Every phase hands off with a clear "next command to run" message, so the team always knows what's next.
