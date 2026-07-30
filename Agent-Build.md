# `/build` — Build Agent

> **Track A · Using the Tool.** Part of **[The Agents & When to Use Each](Agents-Guide)**. See also: **[Ticket Sources](Ticket-Sources)** · **[Workflows & Recipes](Workflows-and-Recipes)**.

## At a glance

| | |
|---|---|
| **Persona** | Salesforce Developer |
| **Phase / timing** | Sprint (build week) |
| **Runs per** | One story or bug at a time |
| **Input** | A JIRA/ADO story or bug key that's in **Ready for Build** status (or, in Local mode, a backlog Story ID with a `solution-design.md` present) |
| **Output** | Scaffolded/fixed metadata deployed to your sandbox org, a pull request, ticket moved to **Ready for Test** |
| **PM tool required?** | No — runs in **Local mode** automatically if JIRA/ADO isn't connected |

---

## What it's for

`/build` is where the agreed solution actually becomes working Salesforce metadata. It's the **only** agent allowed to write to `force-app/` — everything before it (discover, refine, design) is planning; everything from here on is real, deployable code. It follows Slalom's coding standards automatically (trigger framework, logging, feature toggles, selector/service patterns, test coverage) without needing to be reminded.

It handles **both stories and bugs**: for a story it implements the agreed `solution-design.md`; for a bug it resolves the fix via JIRA/ADO first (comments, linked pages), falling back to local artifacts only if the PM tool has nothing.

## Menu options

Running `@slalom-sdlc /build` with no arguments opens a picker in three steps:

1. **Action** — *Build a story* (the flow below), or **Data Dictionary** — reconcile the shared
   object-reference data dictionary to **Physical** fidelity against both the deployed `force-app/`
   metadata and the live org (needs the **Salesforce DX MCP** connected). See
   **[Data Dictionary](Agent-Discover#data-dictionary--a-capability-shared-across-four-agents)**
   for how this fits with Discover/Refine/Design.
2. **Mode** (only if you picked "Build a story") — **Local** or **ALM**; see **[Ticket Sources](Ticket-Sources)**.
3. **Scope** — a specific story key, or everything currently in **Ready for Build**.

**Shortcuts:** typing a story key directly (e.g. `@slalom-sdlc /build PROJ-42`) skips straight
to ALM mode for that story; typing `@slalom-sdlc /build data-dictionary` (or `dd`) skips
straight to the Data Dictionary flow.

## What it does

1. **Prerequisite gate.** Confirms the ticket is actually in **Ready for Build** status before doing anything (ALM mode) — or, in Local mode, that `solution-design.md` exists locally.
2. **Branches by issue type.**
   - **Story:** resolves the implementation approach by checking, in order: the design comment posted by `/design`, implementation sub-tasks, a linked wiki/Confluence design page, then the local `solution-design.md` as a last resort. If none of these exist, it **stops and asks** rather than inventing a design.
   - **Bug:** works the same PM-tool-first resolution chain to find the agreed fix approach.
3. **Implements the change** — scaffolds or edits Apex/LWC/config/flows per the design and the project's standards (see `devops/standards/`), always through the established framework classes (trigger handler, selector, service, logger, feature toggle) rather than ad hoc code.
4. **Runs tests locally** and fixes failures before deploying.
5. **Deploys to the sandbox org** via the Salesforce DX MCP.
6. **Raises a pull request** with a clear description of the change.
7. **Writes `implementation-record.md`** documenting what was built and how it maps to the design.
8. **Transitions the ticket** through **In Development → Ready for Test** (ALM mode).

## What you get (outcomes)

| Artifact | Where | What it's for |
|---|---|---|
| Deployed metadata | Your sandbox org | The working feature/fix |
| Pull request | Your git host (GitHub/Bitbucket) | Code review before merge |
| `implementation-record.md` | `artifacts/{STORY-KEY}/` (ALM) or backlog story folder (Local) | What was built, referencing the design it implements — `/test` and `/release` both read this |
| Passing unit tests | CI / sandbox | Confidence the change meets the coverage bar (85% minimum) |
| Ticket status → **Ready for Test** | JIRA/ADO (ALM mode only) | Signals `/test` can now pick it up |

## Example use-cases

- **A story just came out of `/design` with an agreed solution.** Run `@slalom-sdlc /build PROJ-42` — it reads the design comment/sub-tasks, scaffolds the trigger/service/selector stack per Slalom standards, deploys, and raises a PR.
- **A bug was triaged and a fix approach agreed in a JIRA comment**, with no formal `/design` run (bugs usually skip `/design`). Run `/build` directly on the bug key — it reads the fix approach from JIRA and implements it.
- **A build was interrupted halfway.** Re-run `@slalom-sdlc /build PROJ-42` — it resumes from what's already been scaffolded/deployed rather than starting over.
- **No PM tool connected.** Run `@slalom-sdlc /build STORY-001` — it reads `solution-design.md` from the local backlog folder, implements and deploys the same way, and records progress in `implementation-record.md` only.

## Boundaries — what it won't do

- **Never authors or rewrites a design.** If `solution-design.md`/the design comment is missing or ambiguous, it stops and asks — it will not improvise one.
- **Never runs org discovery from scratch** or edits `sf-discovery.md`/`solution-design.md`.
- **Never creates PM-tool sub-tasks** — those should already exist from `/design`.
- **Never moves a ticket backwards** to a design status, and never invokes `/design` or `/refine` itself.

## Tips

- If `/build` stops and asks for a design, that's a sign `/design` needs to run (or needs updating) first — don't try to describe the design inline as a workaround.
- Keep an eye on the PR description — it's generated from the implementation record, so it's a good sanity check that the build matches what was actually agreed.

---

**Before this:** **[`/design`](Agent-Design)** produces the solution this agent implements.
**Next in the pipeline:** **[`/test`](Agent-Test)** — verify the built feature against the acceptance criteria.
