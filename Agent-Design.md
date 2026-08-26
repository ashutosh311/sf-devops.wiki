# `/design` — Technical Design Agent

> **Track A · Using the Tool.** Part of **[The Agents & When to Use Each](Agents-Guide)**. See also: **[Ticket Sources](Ticket-Sources)** · **[Workflows & Recipes](Workflows-and-Recipes)**.

## At a glance

| | |
|---|---|
| **Persona** | Technical Architect · Tech Lead |
| **Phase / timing** | Sprint −1 (technical readiness gate) — or any time, for brownfield work |
| **Runs per** | One story at a time |
| **Input** | A refined story (JIRA key / ADO work-item ID / local backlog Story ID) |
| **Output** | `sf-discovery.md`, `solution-design.md`, the per-story **design of record** (full write-up as a PM-tool comment by default, or a flat sequential build checklist written to a configured custom field — see [Design of record: comment vs. custom field](#design-of-record-comment-vs-custom-field)), implementation sub-tasks, story moved to **Ready for Build** |
| **PM tool required?** | No — runs in **Local mode** automatically if JIRA/ADO isn't connected |

---

## What it's for

`/design` is the **technical readiness gate**, and the **only** agent in the whole pipeline that is allowed to produce a detailed technical solution. It takes a story with agreed acceptance criteria (from `/refine`, or an existing brownfield story) and turns it into a concrete, reviewable plan: what org discovery revealed, what the data model/automation/UI/security approach will be, and how the work should be broken into implementation sub-tasks — all *before* a single line of code is written.

## Menu options

Running `@otto /design` with no arguments opens a picker in three steps:

1. **Action** — *Design a story* (the flow below), or **Data Dictionary** — build/maintain
   the shared object-reference data dictionary at **Logical** fidelity (proposed API names/types,
   intended permission-set access, validation rules from the solution design). See
   **[Data Dictionary](Agent-Discover#data-dictionary--a-capability-shared-across-four-agents)**
   for how this fits with Discover/Refine/Build.
2. **Mode** (only if you picked "Design a story") — **Local** or **ALM (JIRA/ADO)**; see **[Ticket Sources](Ticket-Sources)**.
3. **Scope** — a specific story/epic key, or everything currently in **Ready for Design**.

**Shortcuts:** typing a story key directly (e.g. `@otto /design PROJ-42`) skips straight
to ALM mode for that story; typing `@otto /design data-dictionary` (or `dd`) skips
straight to the Data Dictionary flow.

## What it does

1. **Detects mode** (ALM vs Local) the same way `/refine` does — see **[Ticket Sources](Ticket-Sources)**.
2. **Detects greenfield vs brownfield.** If `refinement-notes.md` already exists locally, it treats this as greenfield (built on `/refine`'s output). If not, it's brownfield — all context is gathered fresh from your PM tool and the org itself.
3. **Runs org discovery.** Inspects your Salesforce org (existing objects, fields, automation, flows, permission sets relevant to the story) via the Salesforce DX MCP, and records findings in `sf-discovery.md`.
4. **Produces the solution design.** Working from the AC and the org discovery, it designs the concrete approach: data model changes, automation (trigger/flow) design, UI/LWC approach, security model, test strategy, and deployment sequencing — written to `solution-design.md`.
5. **Posts the design of record to your PM tool.** By default this is the full solution design posted as a comment on the story. If the project's Otto config sets `design.deliverable.storyField`, it instead writes a **flat, sequential, numbered build checklist** (one step per component to create/change, in build-dependency order — data model → automation/validation → UI → security) to that custom field, with a trailing link back to the full `solution-design.md` for anyone who needs the full rationale. See **[Design of record: comment vs. custom field](#design-of-record-comment-vs-custom-field)** below.
6. **Scaffolds implementation sub-tasks** in your PM tool (or notes them locally), one per logical chunk of work, so `/build` has a clear checklist to work through.
7. **Transitions the story to Ready for Build** (ALM mode) once the design is complete, and stops — it hands off rather than continuing into implementation.

It also supports **Review Mode**: if you run `/design` again on a story that already has a `solution-design.md` but wasn't transitioned, it gap-checks the existing design instead of rewriting it from scratch.

## Design of record: comment vs. custom field

By default, `/design` posts the **full** solution design as a comment on the story — this remains the design of record `/build` reads, and is unchanged unless you configure otherwise. The comment contains:

- A header line (*"Solution Design v1.0 — {date}. Full artifact stored at `solution-design.md`."*)
- **Approach** — the overall plan in prose
- **Data Model** — objects/fields created or changed
- **Business Logic** — Apex/automation design
- **Process Flow** — a Mermaid sequence diagram (rendered as a fenced `mermaid` code block in ADO, or an ADF `codeBlock` with `language: "mermaid"` in JIRA)
- **UI/UX** — LWC/page-layout approach
- **Security & Config** — permission sets, sharing, validation rules
- **Test Considerations** — what `/build`'s tests need to cover
- **Deployment Sequence** — the order components must be deployed in
- **Open Design Questions** — anything still unresolved
- The **sub-tasks table** (added after sub-tasks are created — see below)

If the comment exceeds the PM tool's size limit, it's split into two sequential comments (Part 1: design + diagram; Part 2: open questions + sub-tasks table).

Projects can opt into a more concise alternative by setting `design.deliverable.storyField` in the project's Otto config to the target custom field:

- **JIRA** — the field's key (e.g. `customfield_10050`), typically a "Solution Description"-style field. Written via `contentFormat: adf`.
- **ADO** — the field's reference name. Written as HTML/Markdown (ADO has no ADF).

When configured, the field content is **only** a flat numbered list of build steps — no section headers, no restated requirements/AC, no open-questions or risk call-outs. Each step names the exact component (real/proposed API name); multi-part steps (e.g. several changes to one flow) nest as a numbered sub-list rather than becoming separate top-level steps; a blocking open question is folded into its step as a clause instead of a separate note. One trailing paragraph may link to the full `solution-design.md` (and, on a batch run, the epic synthesis design) for anyone who needs the complete rationale.

This is **config-file-only** (no interview prompt asks for it) and **additive** — leaving it unset keeps today's full-comment behaviour exactly as-is. It has no effect in **Local mode**, which always writes `solution-design.md` into the story's backlog folder regardless. `/build` checks the configured field first when set, falling back to the comment, sub-tasks, linked design page, and local artifact exactly as before.

## Epic synthesis design (batch runs only)

When `/design` is run at **epic, sprint, or "all Ready for Design"** scope (never for a single story), it also publishes a **cross-story synthesis** — one page **per epic** in scope, produced once after every eligible story under that epic has been designed. This is a readout layered *above* the per-story records, never a replacement for them: `/build` always reads the per-story design of record (comment or custom field) and never reconciles against the synthesis page.

Where it's published depends on the project's configured `design.deliverable.target` (defaults: JIRA → Confluence, ADO → wiki, Local → a markdown file):

- **Confluence (JIRA projects)** — a page titled to include the epic key (e.g. *"{EPIC-KEY} — {epic title} — Solution Design"*), created in the configured space (`design.deliverable.spaceKey`) or under a configured parent page. `/design` searches for an existing page by epic key before creating a new one, and re-fetches immediately before writing to reduce the risk of two runs clobbering each other.
- **Azure DevOps wiki (ADO projects)** — the wiki-page equivalent, created via `create_wiki_page`/`update_wiki_page` in the configured wiki (`design.deliverable.wikiIdentifier` / `wikiPath`).
- **Local file** — if write access to Confluence/wiki isn't available, or the project is in Local mode, `/design` falls back to a local markdown file (`{EPIC-KEY}/epic-design.md`, or the equivalent backlog path in Local mode) instead of failing the run.
- **`pm-comment` target** — synthesis is suppressed entirely; the per-story comments are the whole output.

Whichever target it lands on, the page contains these sections (the project default — overridable via `design.deliverable.sections`), synthesised **across** the epic rather than concatenated per-story:

**Introduction · Traceability · Profile/Perms · Data Model Diagram · Process Diagram · Objects/Fields · UI · Automation · Key Components · Linked Stories**

- **Data Model Diagram** and **Process Diagram** are epic-wide Mermaid diagrams.
- **Traceability** and **Linked Stories** map each child story to the sections/components it contributes.
- Every generated section is wrapped in `<!-- otto:managed:{section-slug} -->` markers, so a human's manual edits outside those markers survive the next `/design` run — updates only ever replace content *inside* the markers, never the whole page.
- A short changelog/version line (*"Rev {n} — {date} — designed {STORY-KEYS}"*) is kept at the top.
- Every designed child story gets a remote link back to the synthesis page (titled *"Epic Solution Design"*), and the epic itself is linked too — this is how `/build` and developers discover it as cross-story context.
- You're always shown the section list and target location and asked for explicit go-ahead before the page is created or overwritten (folded into the same approval prompt as the sub-task/comment confirmation).

## What you get (outcomes)

| Artifact | Where | What it's for |
|---|---|---|
| `sf-discovery.md` | `artifacts/{STORY-KEY}/` (ALM) or backlog story folder (Local) | What org discovery found — existing objects/fields/automation relevant to this story |
| `solution-design.md` | Same location | The agreed technical approach: data model, automation, UI, security, test considerations, deployment sequence — this is what `/build` implements |
| Design of record (PM tool) | Story comment (default) or the configured `design.deliverable.storyField` custom field | The design `/build` reads first — full write-up by default, or a flat build checklist when a story field is configured |
| Epic synthesis design (batch scope only) | Confluence page (JIRA) / wiki page (ADO) / local `epic-design.md` — per `design.deliverable.target` | Cross-story readout — never the design of record; context for `/build` and developers |
| Implementation sub-tasks | JIRA/ADO (ALM mode) | The breakdown `/build` works through |
| Story status → **Ready for Build** | JIRA/ADO (ALM mode only) | Signals `/build` can now pick it up |

## Example use-cases

- **A refined story is ready for its technical solution.** Run `@otto /design PROJ-42` — it reads `refinement-notes.md`, inspects the org, and comes back with a proposed data model + automation approach for you to review before anything gets built.
- **A brownfield story already sitting in JIRA** with no `/refine` history. Run `/design` directly — it detects there's no local `refinement-notes.md`, gathers everything it needs from JIRA and the org instead, and proceeds.
- **Reviewing a design a colleague already started.** Run `/design` again on a story that has a `solution-design.md` but is still "Ready for Design" — it enters Review Mode and gap-checks rather than starting over.
- **Working without JIRA/ADO.** Run `@otto /design STORY-001` — it reads the local `refinement-notes.md`, writes `solution-design.md` into the same backlog folder, and skips any PM-tool actions.

## Boundaries — what it won't do

- **Never touches `force-app/`.** No Apex classes, metadata XML, LWC components, triggers, objects, or fields — ever. It designs; it does not implement.
- **Never deploys or runs builds/tests.** No `sf` deploy commands, no build execution.
- **If asked to "just start the implementation," it will refuse and point you to `/build`.**

## Tips

- Treat `solution-design.md` as the contract between design and build — if `/build` later hits something not covered by it, that's a sign to update the design rather than let the developer improvise.
- For brownfield stories with a lot of existing org complexity, expect `/design` to take longer on org discovery — it's being thorough on purpose.
- If your team wants a short, actionable build checklist on the ticket itself (rather than the full write-up as a comment), set `design.deliverable.storyField` in your Otto config once — every subsequent `/design` run then writes the concise checklist there instead.

---

**Before this:** **[`/refine`](Agent-Refine)** produces the agreed AC this agent designs against.
**Next in the pipeline:** **[`/build`](Agent-Build)** — implement the design that was just agreed.
