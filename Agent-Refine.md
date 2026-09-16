# `/refine` — Refinement Agent

> **Track A · Using the Tool.** Part of **[The Agents & When to Use Each](Agents-Guide)**. See also: **[Ticket Sources](Ticket-Sources)** · **[Workflows & Recipes](Workflows-and-Recipes)**.

## At a glance

| | |
|---|---|
| **Persona** | Business Analyst · Functional Lead · Product Owner |
| **Phase / timing** | Sprint −1 (one sprint ahead of build) — or any time, for brownfield work |
| **Runs per** | One story at a time (`story` skill) · a batch of drafts under one epic (`generate-stories` skill) |
| **Input** | A JIRA story key / ADO work-item ID / local backlog Story ID, plus any extra business context you paste in — or, for `generate-stories`, an **epic** + source transcripts/files |
| **Output** | INVEST-validated story (split if too big) with Gherkin acceptance criteria — or freshly drafted candidate stories under an epic |
| **PM tool required?** | No — runs in **Local mode** automatically if JIRA/ADO isn't connected |

---

## What it's for

`/refine` is the **functional readiness gate**. A story coming out of `/discover` (or an existing backlog item) is often too vague, too big, or missing agreed detail to design against safely. This agent forces that clarity *before* any technical work starts: it checks the story is well-formed (INVEST), splits it if it isn't, resolves open business questions, and writes precise Gherkin acceptance criteria everyone can agree on.

It is deliberately **not** a technical agent — if you ask it "how should we build this?", it will redirect you to `/design`.

## Menu options

Running `@otto /refine` with no arguments opens a picker:

1. **Action** — one of:
   - **Refine a story** (the `story` flow below);
   - **Generate stories** — draft candidate stories under an epic from transcripts/notes/documents (the `generate-stories` skill, described [below](#generate-stories--drafting-a-backlog-under-an-epic));
   - **Data Dictionary** — build/maintain the shared object-reference data dictionary at **Inferred** fidelity (attributes implied
   by the acceptance criteria; API names marked `(proposed)`). See
   **[Data Dictionary](Agent-Discover#data-dictionary--a-capability-shared-across-four-agents)**
   for how this fits with Discover/Design/Build.
2. **Mode** — **Local** or **ALM**; see **[Ticket Sources](Ticket-Sources)**.
3. **Scope / target** — for *Refine a story*: Local mode lets you refine all eligible stories, one epic, or hand-picked
   stories; ALM mode lets you enter a specific key or refine everything currently in
   **Backlog** status. For *Generate stories*: pick the epic (from the local backlog in Local mode, or by
   key in ALM mode), then select the source files to read.

**Shortcuts:** typing a story key directly (e.g. `@otto /refine PROJ-42`) skips straight
to ALM mode for that story; `@otto /refine generate-stories` jumps straight to the
generate-stories flow; `@otto /refine data-dictionary` (or `dd`) skips
straight to the Data Dictionary flow.

## What it does

1. **Detects mode.** If your PM tool (JIRA/ADO) MCP is connected and you gave a story key, it runs in **ALM mode** — fetching the real ticket, checking its status, and later transitioning it. If not connected, it runs in **Local mode** — reading/writing entirely within `artifacts/04 - Backlog/`, keyed by the backlog Story ID (e.g. `STORY-001`). See **[Ticket Sources](Ticket-Sources)** for the full comparison.
2. **Gathers context.** Reads the story description, comments, the parent epic, and (carefully) sibling stories in the same sprint/epic — for the *business* context only, never copying whatever technical state those siblings happen to be in.
3. **Validates against INVEST** (Independent, Negotiable, Valuable, Estimable, Small, Testable). If the story fails — usually because it's too large or has unresolved questions — it proposes a **split** into smaller stories and helps you write AC for each.
4. **Resolves open questions.** Surfaces ambiguities and asks you to confirm business decisions rather than guessing.
5. **Writes Gherkin acceptance criteria** — `Given / When / Then` scenarios that are unambiguous enough for `/test` to turn directly into test cases later.
6. **Writes `refinement-notes.md`** with the INVEST assessment, business context, and the final AC.
7. **ALM mode only:** transitions the story to **Ready for Design** in JIRA/ADO once refinement is complete.

## Generate stories — drafting a backlog under an epic

Sometimes you already have an **epic** and a pile of raw material (a workshop transcript, meeting notes, a requirements doc) and just want the epic's **candidate stories drafted** — without re-running a full `/discover` engagement. That's the **`generate-stories`** skill (`@otto /refine generate-stories`).

- **Input:** an epic (a JIRA/ADO epic key in ALM mode, or a backlog Epic ID like `EPIC-01` in Local mode) plus one or more **source files you name** — or the default `artifacts/00 - Inbox/`. It reads **only** those sources, never the whole repo.
- **What it does:** drafts each story with a user story, business context, and **draft** Gherkin AC, applying light INVEST judgement (several small stories over one big one, split by business value). It stays inside the same hard boundary — **no** design, components, data-model choices, or estimation.
- **Where the drafts land:** straight into the **canonical discovery backlog** (`artifacts/04 - Backlog/` — the workbook, `_index.md`, epic markdown, and `_manifest.json`), reusing Discover's story schema and workbook writer. So `/design`, `/build`, `/test`, and `push-backlog` all consume them unchanged. New stories are numbered with the existing local scheme (`STORY-NNN`) and written at **Draft** status (**New** on ADO).
- **Push is explicit.** Nothing is created in the PM tool automatically. When you're ready, run **`#otto/discover push-backlog`** — it creates the PM items under the epic and **writes the real key back** (`STORY-NNN` → the new JIRA key / ADO ID) into the manifest and workbook, keeping the local traceability record (no drafts are deleted).

> **How this differs from `/discover`.** Discover owns bulk source→backlog work (`process-session`, `manage-backlog`, `registers-to-stories`). Use `generate-stories` for the **epic-scoped, ad-hoc** case — an epic exists and you want its stories drafted from a handful of named files without standing up the discovery registers.

## What you get (outcomes)

| Artifact | Where | What it's for |
|---|---|---|
| `refinement-notes.md` | `artifacts/{STORY-KEY}/` (ALM) or the backlog story folder (Local) | INVEST assessment + business context + Gherkin AC — the single source of truth `/design` and `/test` both read from |
| Story split (if needed) | New stories in your backlog / PM tool | Smaller, INVEST-clean stories instead of one oversized one |
| Story status → **Ready for Design** | JIRA/ADO (ALM mode only) | Signals `/design` can now pick it up |
| Drafted candidate stories (`generate-stories`) | `artifacts/04 - Backlog/` — workbook + epic markdown + `_manifest.json` | New `STORY-NNN` drafts under the chosen epic, ready to refine or push |

## Example use-cases

- **A story just landed from `/discover` and reads like a paragraph of requirements.** Run `@otto /refine PROJ-42` — it will likely flag it as too big and propose a split with AC for each half.
- **A brownfield story already sitting in your JIRA backlog**, written months ago with no AC. Run `/refine` directly against it — it works the same way regardless of whether the story came from `/discover` or already existed.
- **No PM tool at all.** Run `@otto /refine STORY-001` — it reads straight from the local backlog folder and writes `refinement-notes.md` there; nothing needs to exist in JIRA or ADO.
- **A business stakeholder is unsure what "done" means for a feature.** Run `/refine` and use the Gherkin AC it produces as the literal thing to review and sign off in the story review meeting.
- **You have an epic and a workshop transcript, and just want the stories drafted.** Run `@otto /refine generate-stories`, point it at the epic and the transcript, and it drafts the candidate stories into the backlog for review — then push them with `#otto/discover push-backlog` when you're happy.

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
