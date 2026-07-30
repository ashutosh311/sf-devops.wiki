# `/refine` — Refinement Agent

> **Track A · Using the Tool.** Part of **[The Agents & When to Use Each](Agents-Guide)**. See also: **[Ticket Sources](Ticket-Sources)** · **[Workflows & Recipes](Workflows-and-Recipes)**.

## At a glance

| | |
|---|---|
| **Persona** | Business Analyst · Functional Lead · Product Owner |
| **Phase / timing** | Sprint −1 (one sprint ahead of build) — or any time, for brownfield work |
| **Runs per** | One story at a time |
| **Input** | A JIRA story key / ADO work-item ID / local backlog Story ID, plus any extra business context you paste in |
| **Output** | INVEST-validated story (split if too big) with Gherkin acceptance criteria |
| **PM tool required?** | No — runs in **Local mode** automatically if JIRA/ADO isn't connected |

---

## What it's for

`/refine` is the **functional readiness gate**. A story coming out of `/discover` (or an existing backlog item) is often too vague, too big, or missing agreed detail to design against safely. This agent forces that clarity *before* any technical work starts: it checks the story is well-formed (INVEST), splits it if it isn't, resolves open business questions, and writes precise Gherkin acceptance criteria everyone can agree on.

It is deliberately **not** a technical agent — if you ask it "how should we build this?", it will redirect you to `/design`.

## Menu options

Running `@slalom-sdlc /refine` with no arguments opens a picker in three steps:

1. **Action** — *Refine a story* (the flow below), or **Data Dictionary** — build/maintain
   the shared object-reference data dictionary at **Inferred** fidelity (attributes implied
   by the acceptance criteria; API names marked `(proposed)`). See
   **[Data Dictionary](Agent-Discover#data-dictionary--a-capability-shared-across-four-agents)**
   for how this fits with Discover/Design/Build.
2. **Mode** (only if you picked "Refine a story") — **Local** or **ALM**; see **[Ticket Sources](Ticket-Sources)**.
3. **Scope** — Local mode lets you refine all eligible stories, one epic, or hand-picked
   stories; ALM mode lets you enter a specific key or refine everything currently in
   **Backlog** status.

**Shortcuts:** typing a story key directly (e.g. `@slalom-sdlc /refine PROJ-42`) skips straight
to ALM mode for that story; typing `@slalom-sdlc /refine data-dictionary` (or `dd`) skips
straight to the Data Dictionary flow.

## What it does

1. **Detects mode.** If your PM tool (JIRA/ADO) MCP is connected and you gave a story key, it runs in **ALM mode** — fetching the real ticket, checking its status, and later transitioning it. If not connected, it runs in **Local mode** — reading/writing entirely within `artifacts/04 - Backlog/`, keyed by the backlog Story ID (e.g. `STORY-001`). See **[Ticket Sources](Ticket-Sources)** for the full comparison.
2. **Gathers context.** Reads the story description, comments, the parent epic, and (carefully) sibling stories in the same sprint/epic — for the *business* context only, never copying whatever technical state those siblings happen to be in.
3. **Validates against INVEST** (Independent, Negotiable, Valuable, Estimable, Small, Testable). If the story fails — usually because it's too large or has unresolved questions — it proposes a **split** into smaller stories and helps you write AC for each.
4. **Resolves open questions.** Surfaces ambiguities and asks you to confirm business decisions rather than guessing.
5. **Writes Gherkin acceptance criteria** — `Given / When / Then` scenarios that are unambiguous enough for `/test` to turn directly into test cases later.
6. **Writes `refinement-notes.md`** with the INVEST assessment, business context, and the final AC.
7. **ALM mode only:** transitions the story to **Ready for Design** in JIRA/ADO once refinement is complete.

## What you get (outcomes)

| Artifact | Where | What it's for |
|---|---|---|
| `refinement-notes.md` | `artifacts/{STORY-KEY}/` (ALM) or the backlog story folder (Local) | INVEST assessment + business context + Gherkin AC — the single source of truth `/design` and `/test` both read from |
| Story split (if needed) | New stories in your backlog / PM tool | Smaller, INVEST-clean stories instead of one oversized one |
| Story status → **Ready for Design** | JIRA/ADO (ALM mode only) | Signals `/design` can now pick it up |

## Example use-cases

- **A story just landed from `/discover` and reads like a paragraph of requirements.** Run `@slalom-sdlc /refine PROJ-42` — it will likely flag it as too big and propose a split with AC for each half.
- **A brownfield story already sitting in your JIRA backlog**, written months ago with no AC. Run `/refine` directly against it — it works the same way regardless of whether the story came from `/discover` or already existed.
- **No PM tool at all.** Run `@slalom-sdlc /refine STORY-001` — it reads straight from the local backlog folder and writes `refinement-notes.md` there; nothing needs to exist in JIRA or ADO.
- **A business stakeholder is unsure what "done" means for a feature.** Run `/refine` and use the Gherkin AC it produces as the literal thing to review and sign off in the story review meeting.

## Boundaries — what it won't do

- **No technical suggestions.** No Salesforce components, data model choices, automation patterns, or architecture — ever. That's exclusively `/design`'s job.
- **No estimation.** It won't assign story points or assess technical complexity.
- **Won't copy sibling stories' technical state.** It reads other stories for business context only, never as a template to imitate.

## Tips

- If a story keeps bouncing back from `/design` with technical questions, that's usually a sign the AC in `refinement-notes.md` needs to be tightened — re-run `/refine` to fix it.
- Re-running `/refine` on an already-refined story is safe — it will show you what's already agreed and let you amend it rather than starting over.

---

**Before this:** **[`/discover`](Agent-Discover)** builds the backlog this agent works from.
**Next in the pipeline:** **[`/design`](Agent-Design)** — produce the technical solution for this now-agreed story.
