# `/discover` — Discovery Agent

> **Track A · Using the Tool.** Part of **[The Agents & When to Use Each](Agents-Guide)**. See also: **[Overview](Overview)** · **[Workflows & Recipes](Workflows-and-Recipes)**.

## At a glance

| | |
|---|---|
| **Persona** | Business Analyst · Solution Architect · Functional Lead |
| **Phase / timing** | Start of an engagement, or the start of any sprint that needs new backlog |
| **Runs across** | The whole engagement/backlog — not one story at a time |
| **Input** | Workshop transcripts, notes, slides, diagrams, a client brief — any combination, pasted or dropped into the repo |
| **Output** | A structured **discovery knowledge hub** under `artifacts/`, and — only when you explicitly ask — tickets pushed to your PM tool |
| **PM tool required?** | No — works fully offline. Only two of its sub-skills (`push-backlog`, `sync-pm`) need JIRA/ADO connected |

---

## What it's for

`/discover` turns the messy, early part of a project — workshops, client documents, half-formed ideas — into a **validated, evidence-backed backlog**. It's the only agent that operates before individual stories exist; everything downstream (`/refine`, `/design`, …) works on the epics and stories this agent produces.

Think of it as running a mini consulting engagement inside your repo: it keeps a "knowledge hub" of registers (pain points, systems, stakeholders, risks), synthesises them into current/future-state narratives, and only then drafts a backlog — so every story can be traced back to real evidence, not a guess.

## What it does

`/discover` doesn't run as a single linear script — it's a **menu of sub-skills** you invoke as needed, following a four-phase engagement shape:

| Engagement phase | Typical timing | What happens |
|---|---|---|
| **Prepare** | Weeks 0–1 | Set up the knowledge hub, capture project context, prep for first workshops |
| **Learn** | Week 2 | Process workshop sessions into pain points, requirements, decisions |
| **Ideate** | Weeks 3–4 | Synthesise current state, analyse and prioritise, check for contradictions |
| **Plan** | Weeks 5–6 | Build the backlog, review it, then push it to JIRA/ADO |

Invoke a sub-skill directly, e.g. `@slalom-sdlc /discover process-session`, or just run `@slalom-sdlc /discover` on its own and pick from the menu it shows you.

| Sub-skill | What it does |
|---|---|
| `setup` | Scaffolds the knowledge hub folders and captures initial project context |
| `process-session` | Extracts pain points, requirements, and decisions from a workshop transcript or notes |
| `prep-workshop` | Builds an agenda, facilitation guide, and pre-read for an upcoming session |
| `synthesize` | Summarises themes, insights, and patterns across processed sessions into a current-state narrative |
| `analyze` | Ranks pain points, checks requirement coverage, compares solution options |
| `conflict-check` | Surfaces contradictions between sessions and registers before they become rework |
| `manage-backlog` (also available as `generate-backlog`) | Seeds the `Backlog Tracker.xlsx` with evidence-backed epics and stories from the registers |
| `generate-functional-requirements` | Fills in missing Functional Requirements on backlog stories, aligned to discovery evidence |
| `generate-solution-comments` | Fills in missing Solution Notes on backlog stories, aligned to discovery evidence |
| `registers-to-stories` | A faster bridge straight from register entries to story candidates |
| `data-dictionary` | Seeds the shared object-reference **data dictionary** at **Conceptual** fidelity — business entities and attributes, no API names yet. See **Data Dictionary** below. |
| `push-backlog` | **The only step that creates real tickets.** Reads your reviewed Excel file, writes it into the local markdown backlog, creates the epics/stories in JIRA or ADO, and archives the Excel file. Irreversible — the PM tool becomes the source of truth afterwards. |
| `sync-pm` | Pulls current PM tool status back into the repo as a read-only snapshot |
| `compose-deliverable` | Generates a client-facing document (executive readout, technical handoff) from what's in the hub |
| `hub-audit` | Checks knowledge hub completeness and whether you're ready to move to the next phase |
| `whats-next` | "Where are we, and what should I do next?" — a full orientation of the current state |

### Data Dictionary — a capability shared across four agents

**Data Dictionary is not its own top-level agent.** It's a shared sub-command offered
as a menu option inside **Discover, Refine, Design, and Build** — the same command,
running at a different **fidelity** depending on which agent invoked it:

| Invoked from | Fidelity | What it captures |
|---|---|---|
| **Discover** (`data-dictionary`, this page) | Conceptual | Business entities and attributes only — no API names, field types, or permission sets |
| **[Refine](Agent-Refine)** | Inferred | Attributes implied by the acceptance criteria; API names marked `(proposed)` |
| **[Design](Agent-Design)** | Logical | Proposed API names/types, intended permission-set access, validation rules from the solution design |
| **[Build](Agent-Build)** | Physical | Reconciled against deployed `force-app/` metadata and the live org (needs the Salesforce DX MCP) |

Each run **upgrades** the same per-object file under `artifacts/data-dictionary/objects/` rather
than starting a new one — see `devops/standards/data-dictionary.md` for the full format and
merge rules. Choosing it opens the dictionary prompt pre-filled in Copilot Chat; make sure
**Agent mode** is selected before pressing Enter, since it needs to read/write files (and, for
Build's Physical fidelity, query the org).

**Shortcuts** — you don't have to go through the menu: typing `@slalom-sdlc /discover data-dictionary`
(or the shorter `dd` / `datadictionary`) jumps straight to it from any of the four agents.

## What you get (outcomes)

| Artifact | Where | What it's for |
|---|---|---|
| Session notes | `artifacts/01 - Sessions/` | Processed record of each workshop |
| Registers (pain points, systems, stakeholders, RAID) | `artifacts/00 - Registers/` | Structured, evidence-level source data |
| Current/future-state narratives | `artifacts/02 - Current State/`, `03 - Future State/` | Synthesised story of "how it works now" and "where we're headed" |
| `Backlog Tracker.xlsx` + `MVP Scope.md` | `artifacts/04 - Backlog/` | The reviewable backlog, before anything is pushed |
| `push-record.md` | `artifacts/04 - Backlog/pushed/` | Proof the backlog was pushed, and when |
| Epics/stories in JIRA or ADO | Your PM tool | The actual tickets `/refine` will pick up next |

## Example use-cases

- **Kicking off a new client engagement.** You've just run three discovery workshops. Run `process-session` on each transcript, then `synthesize` to get a current-state narrative you can sanity-check with the client before proposing a solution.
- **Turning a client's existing requirements doc into a backlog** without running workshops at all — drop the document in, run `registers-to-stories` or `manage-backlog` directly, review the Excel, then `push-backlog`.
- **Mid-project backlog top-up.** A new workstream opens up. Run `/discover` again — it's not "one and done"; use it whenever you need more backlog.
- **"Where were we?"** Coming back to a project after a break — run `whats-next` for an instant orientation instead of re-reading everything by hand.

## Boundaries — what it won't do

- **No component design, field-level data models, or automation specs.** That's `/design`'s job, later in the pipeline.
- **Never creates PM-tool tickets automatically.** The only path to real tickets is the explicit, user-run `push-backlog`, and only after you've reviewed the Excel file yourself.

## Exit gate — when discovery is "done"

- The backlog has been pushed (`push-record.md` exists), **or** you're deliberately working in Local mode and the backlog folders are populated
- At least one current-state synthesis document exists
- `MVP Scope.md` has been reviewed/approved by stakeholders

Once that's true, the agent will point you at `/refine` to start making individual stories build-ready.

---

**Next in the pipeline:** **[`/refine`](Agent-Refine)** — turn each backlog story into agreed, testable acceptance criteria.
