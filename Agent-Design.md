# `/design` — Technical Design Agent

> **Track A · Using the Tool.** Part of **[The Agents & When to Use Each](Agents-Guide)**. See also: **[Ticket Sources](Ticket-Sources)** · **[Workflows & Recipes](Workflows-and-Recipes)**.

## At a glance

| | |
|---|---|
| **Persona** | Technical Architect · Tech Lead |
| **Phase / timing** | Sprint −1 (technical readiness gate) — or any time, for brownfield work |
| **Runs per** | One story at a time |
| **Input** | A refined story (JIRA key / ADO work-item ID / local backlog Story ID) |
| **Output** | `sf-discovery.md`, `solution-design.md`, implementation sub-tasks, story moved to **Ready for Build** |
| **PM tool required?** | No — runs in **Local mode** automatically if JIRA/ADO isn't connected |

---

## What it's for

`/design` is the **technical readiness gate**, and the **only** agent in the whole pipeline that is allowed to produce a detailed technical solution. It takes a story with agreed acceptance criteria (from `/refine`, or an existing brownfield story) and turns it into a concrete, reviewable plan: what org discovery revealed, what the data model/automation/UI/security approach will be, and how the work should be broken into implementation sub-tasks — all *before* a single line of code is written.

## Menu options

Running `@slalom-sdlc /design` with no arguments opens a picker in three steps:

1. **Action** — *Design a story* (the flow below), or **Data Dictionary** — build/maintain
   the shared object-reference data dictionary at **Logical** fidelity (proposed API names/types,
   intended permission-set access, validation rules from the solution design). See
   **[Data Dictionary](Agent-Discover#data-dictionary--a-capability-shared-across-four-agents)**
   for how this fits with Discover/Refine/Build.
2. **Mode** (only if you picked "Design a story") — **Local** or **ALM (JIRA/ADO)**; see **[Ticket Sources](Ticket-Sources)**.
3. **Scope** — a specific story/epic key, or everything currently in **Ready for Design**.

**Shortcuts:** typing a story key directly (e.g. `@slalom-sdlc /design PROJ-42`) skips straight
to ALM mode for that story; typing `@slalom-sdlc /design data-dictionary` (or `dd`) skips
straight to the Data Dictionary flow.

## What it does

1. **Detects mode** (ALM vs Local) the same way `/refine` does — see **[Ticket Sources](Ticket-Sources)**.
2. **Detects greenfield vs brownfield.** If `refinement-notes.md` already exists locally, it treats this as greenfield (built on `/refine`'s output). If not, it's brownfield — all context is gathered fresh from your PM tool and the org itself.
3. **Runs org discovery.** Inspects your Salesforce org (existing objects, fields, automation, flows, permission sets relevant to the story) via the Salesforce DX MCP, and records findings in `sf-discovery.md`.
4. **Produces the solution design.** Working from the AC and the org discovery, it designs the concrete approach: data model changes, automation (trigger/flow) design, UI/LWC approach, security model, test strategy, and deployment sequencing — written to `solution-design.md`.
5. **Scaffolds implementation sub-tasks** in your PM tool (or notes them locally), one per logical chunk of work, so `/build` has a clear checklist to work through.
6. **Transitions the story to Ready for Build** (ALM mode) once the design is complete, and stops — it hands off rather than continuing into implementation.

It also supports **Review Mode**: if you run `/design` again on a story that already has a `solution-design.md` but wasn't transitioned, it gap-checks the existing design instead of rewriting it from scratch.

## What you get (outcomes)

| Artifact | Where | What it's for |
|---|---|---|
| `sf-discovery.md` | `artifacts/{STORY-KEY}/` (ALM) or backlog story folder (Local) | What org discovery found — existing objects/fields/automation relevant to this story |
| `solution-design.md` | Same location | The agreed technical approach: data model, automation, UI, security, test considerations, deployment sequence — this is what `/build` implements |
| Implementation sub-tasks | JIRA/ADO (ALM mode) | The breakdown `/build` works through |
| Story status → **Ready for Build** | JIRA/ADO (ALM mode only) | Signals `/build` can now pick it up |

## Example use-cases

- **A refined story is ready for its technical solution.** Run `@slalom-sdlc /design PROJ-42` — it reads `refinement-notes.md`, inspects the org, and comes back with a proposed data model + automation approach for you to review before anything gets built.
- **A brownfield story already sitting in JIRA** with no `/refine` history. Run `/design` directly — it detects there's no local `refinement-notes.md`, gathers everything it needs from JIRA and the org instead, and proceeds.
- **Reviewing a design a colleague already started.** Run `/design` again on a story that has a `solution-design.md` but is still "Ready for Design" — it enters Review Mode and gap-checks rather than starting over.
- **Working without JIRA/ADO.** Run `@slalom-sdlc /design STORY-001` — it reads the local `refinement-notes.md`, writes `solution-design.md` into the same backlog folder, and skips any PM-tool actions.

## Boundaries — what it won't do

- **Never touches `force-app/`.** No Apex classes, metadata XML, LWC components, triggers, objects, or fields — ever. It designs; it does not implement.
- **Never deploys or runs builds/tests.** No `sf` deploy commands, no build execution.
- **If asked to "just start the implementation," it will refuse and point you to `/build`.**

## Tips

- Treat `solution-design.md` as the contract between design and build — if `/build` later hits something not covered by it, that's a sign to update the design rather than let the developer improvise.
- For brownfield stories with a lot of existing org complexity, expect `/design` to take longer on org discovery — it's being thorough on purpose.

---

**Before this:** **[`/refine`](Agent-Refine)** produces the agreed AC this agent designs against.
**Next in the pipeline:** **[`/build`](Agent-Build)** — implement the design that was just agreed.
