# Slalom Otto — One-Page Overview

> A copy-paste-ready summary for a client Confluence space. For the full docs, see the
> [Otto GitHub wiki](https://github.com/Slalom/salesforce-devops/wiki).

## What is it?

**Slalom Otto** is a set of AI agents that walk a Salesforce feature through its whole
delivery lifecycle — from a rough requirement to a designed, built, tested, and released
change — while automatically following Slalom's coding standards and keeping your
project's tickets (JIRA / Azure DevOps) up to date. Each phase is a simple slash command;
run them in order, typically one story at a time — though `/refine` and `/design` can
also be pointed at a whole epic to work through several stories in one run, and
`/discover`/`/release` always operate across the backlog or a batch, never a single story.

**No PM tool required.** Every agent also runs in **Local mode** — reading/writing plain
markdown files under `artifacts/` in the repo — if JIRA/ADO isn't connected. Behaviour is
otherwise the same either way.

## How you invoke it

| Surface | How you type a command |
|---|---|
| VS Code (Copilot Chat) | `@otto /refine PROJ-42` |
| GitHub Copilot app / CLI | pick the `otto:refine` agent |
| Claude Code | `/otto:refine PROJ-42` |

## The flow at a glance

```
/discover  →  /refine  →  /design  →  /build  →  /test  →  /release
 (backlog)    (story or    (story or    (1 story    (1 story    (batch of
              epic)        epic)        or bug)      or bug)     Done stories)
```

`/refine` and `/design` scale up from a single story to an epic — Otto just works through
every eligible child story in sequence, and `/design` additionally publishes one
cross-story synthesis page per epic once a batch finishes (see below). `/build` and
`/test` are always one story or bug at a time. `/discover` and `/release`
always work across a backlog or a batch of stories, never a single one.

## The pipeline, one command at a time

### `/discover` — Discovery Agent
*Persona: Business Analyst · Solution Architect · Functional Lead. Runs across the whole backlog, not one story at a time.*

Turns the messy, early part of a project — workshop transcripts, notes, slides, client
documents — into a validated, evidence-backed backlog. It keeps a "knowledge hub" of
registers (pain points, systems, stakeholders, risks), synthesises them into
current/future-state narratives, and only *then* drafts epics/stories — so everything
downstream can be traced back to real evidence, not a guess.

**Produces:**
- A structured discovery knowledge hub under `artifacts/` (registers, current-state and future-state narratives, a draft backlog)
- Epics/stories pushed to JIRA or ADO — **only** when you explicitly run the push step

### `/refine` — Refinement Agent
*Persona: BA · Functional Lead · Product Owner. Runs on one story at a time.*

The **functional readiness gate**. Checks a story is well-formed (INVEST — small, testable,
independently valuable), splits it if it's too big, resolves open business questions with
the team, and writes precise Gherkin acceptance criteria everyone can agree on. It is
deliberately non-technical — ask it "how should we build this?" and it will redirect you
to `/design`.

> **What is INVEST?** A standard checklist for whether a story is ready to build:
> **I**ndependent (doesn't hard-depend on another unfinished story), **N**egotiable
> (describes an outcome, not a locked-in spec), **V**aluable (delivers real value, not
> just a technical task), **E**stimable (the team can size it), **S**mall (fits in a
> single sprint), **T**estable (has clear pass/fail criteria). A story that fails one of
> these — e.g. it's too big or bundles two unrelated outcomes — gets split into smaller
> stories before AC is drafted.

**Produces:**
- An INVEST-validated story (split into smaller stories if needed)
- **Gherkin acceptance criteria** attached to the story
- Story status moved to **Ready for Design**

### `/design` — Technical Design Agent
*Persona: Technical Architect · Tech Lead. Runs on one story at a time (or a whole epic/sprint for a batch run).*

The **technical readiness gate**, and the only agent allowed to produce a detailed
technical solution. Inspects the org (existing objects, fields, automation, permission
sets) via the Salesforce DX MCP, then designs the concrete approach — data model,
automation, UI, security, test strategy, deployment sequence — before a single line of
code is written.

**Produces:**
- `sf-discovery.md` — what org discovery found
- `solution-design.md` — the agreed technical approach
- The **design of record** on the ticket: by default a full write-up posted as a PM-tool comment; or — if the project configures a target field — a flat, sequential build checklist written to that custom field instead
- Implementation sub-tasks in JIRA/ADO
- On an epic/sprint/all-eligible batch run: a cross-story **synthesis design** (a Confluence page for JIRA projects, an ADO wiki page, or a local file)
- Story status moved to **Ready for Build**

### `/build` — Build Agent
*Persona: Salesforce Developer. Runs on one story or bug at a time.*

Where the agreed solution becomes working Salesforce metadata. The **only** agent allowed
to write to `force-app/` — everything before it is planning; everything from here on is
real, deployable code. Applies Slalom's coding standards automatically (CMT-driven
trigger framework, structured logging, feature toggles, selector/service patterns, 85%+
test coverage) without needing to be reminded. Handles both stories (implements
`solution-design.md`) and bugs (resolves the fix from JIRA/ADO first).

**Produces:**
- Scaffolded or fixed Salesforce metadata (Apex, LWC, flows, objects/fields, etc.) deployed to a sandbox org
- A pull request
- Story/bug status moved to **Ready for Test**

### `/test` — QA Agent
*Persona: QA Engineer · Tester. Runs on one story at a time.*

Closes the loop between what the business agreed (`/refine`'s Gherkin AC) and what was
actually built (`/build`'s implementation). Converts each acceptance-criteria scenario
into an executable test case, guides you through running it in the sandbox, and only lets
the story reach **Done** once everything passes — raising defects for anything that
doesn't.

**Produces:**
- Executed test cases, one per AC scenario
- Defects raised in JIRA/ADO for any failures
- Story status moved to **Done** once all tests pass

### `/release` — Release Agent
*Persona: Release Manager · Tech Lead · DevOps. Runs across a set of Done stories, not one at a time.*

The last stop in the pipeline. Bundles everything that's individually been built and
tested to **Done** into a single release candidate, and coordinates getting it safely
into production — with an explicit human sign-off gate before anything touches
production. Validates every included story has a merged PR before proceeding.

**Produces:**
- UAT deployment
- Release notes
- A go-live sign-off checkpoint
- Production deployment

## Running `/refine` and `/design` on a whole Epic

Both agents normally run **one story at a time**, but you can also point them at an
**epic key** (or a **sprint**) instead of a single story — useful once `/discover` has
drafted a batch of stories under an epic and you want to push the whole epic through a
phase in one go, rather than typing the command per story.

**`/refine {EPIC-KEY}`**
- Expands the epic into its child stories and refines **every story that isn't refined yet** — one at a time, in sequence.
- Each story still gets its own full single-story treatment: INVEST check, open-question resolution, and its own Gherkin acceptance criteria.
- Shows you the list of eligible vs. already-refined stories up front and asks you to confirm (or narrow it) before starting.
- Stories with unresolved blockers are left as-is (not transitioned) so nothing is lost or silently skipped.
- Produces: one refined story (with AC, status → **Ready for Design**) per eligible child story. No epic-level artifact is produced — refinement is purely per-story.

**`/design {EPIC-KEY}`**
- Expands the epic into its child stories and designs **every story eligible by status** (again, one at a time), exactly as a single-story `/design` would — its own `sf-discovery.md`, `solution-design.md`, sub-tasks, and design of record per story.
- **Plus one extra thing a single-story run never produces:** after every eligible story in the epic is designed, it publishes (or refreshes) a single cross-story **epic synthesis design** — a Confluence page (JIRA projects), an ADO wiki page, or a local file, depending on how the project is configured. This is a readout of the *whole epic's* architecture (data model, process flow, shared objects/automation, and which story contributes what) — it is never the design of record for any individual story, and `/build` never reads from it.
- A **sprint** run behaves the same way but can span **multiple** epics — in that case you get one synthesis page **per epic**, not one shared page.
- Produces, per story: the same as a single-story `/design` run. Once per epic in scope: one synthesis design page/file, plus a link back to it from each of that epic's designed stories.

> 💡 Both commands are safe to re-run on the same epic later — they only pick up stories that still need that phase, and the epic synthesis design (from `/design`) is refreshed in place rather than duplicated.

## Guardrails worth knowing

- Each agent has a **hard boundary** it won't cross — e.g. `/design` never writes Salesforce metadata; `/build` never invents its own acceptance criteria; `/release` never deploys with an unmerged PR in scope.
- Coding standards (trigger framework, logging, no hardcoded feature flags, test coverage minimums, commit/branch naming) are applied automatically during `/build` — no need to remind the agent.
- Every phase hands off with a clear "next command to run" message, so the team always knows what's next.

---

## Worked example — a warranty claims feature

To make this concrete, here's a single feature walked through every command, using a
fictional client ("Acme Field Services", JIRA project key **AFS**) and a fictional
requirement: *service agents need to log a warranty claim against an Asset when a covered
repair is needed.*

| Step | Command | What happens | What you'd see afterwards |
|---|---|---|---|
| 1 | `@otto /discover` | Workshop notes about the current paper-based warranty process are dropped into the repo. `/discover` synthesises them and drafts an epic. | Epic **AFS-200 "Warranty Claims Management"** with 4 draft stories, one of them **AFS-214 "Log a warranty claim against an Asset"**, pushed to JIRA on request. |
| 2 | `@otto /refine AFS-214` | The story is checked against INVEST, business questions ("can a claim be logged without a Case?" → *no, always via a Case*) are resolved, and AC is drafted. | AFS-214 now carries Gherkin AC, e.g. *`Given a Case is linked to a covered Asset, When the agent selects "Log Warranty Claim", Then a Warranty_Claim__c record is created linked to both the Case and the Asset`*. Status → **Ready for Design**. |
| 3 | `@otto /design AFS-214` | Org discovery finds the existing `Asset` and `Case` objects and no current warranty tracking. The agent designs a new custom object, automation, and UI. | `solution-design.md` proposing a new **`Warranty_Claim__c`** object (fields: `Asset__c`, `Case__c`, `Claim_Status__c`, `Repair_Cost__c`), a validation rule blocking claims on non-covered Assets, a Screen Flow launched from the Case page, and a permission set (`Warranty_Claims_Agent`). Design of record posted to AFS-214 (comment or a build-checklist field, depending on project config). Sub-tasks created. Status → **Ready for Build**. |
| 4 | `@otto /build AFS-214` | The developer agent scaffolds the object, fields, flow, validation rule, and permission set metadata, following the CMT trigger framework and logging standards, and deploys to a sandbox. | New metadata under `force-app/main/default/objects/Warranty_Claim__c/`, a `WarrantyClaimTriggerHandler.cls`, an `WarrantyClaimServiceTest.cls` at 90% coverage, PR **#128** opened, branch `feat/AFS-214-warranty-claim-object`. Status → **Ready for Test**. |
| 5 | `@otto /test AFS-214` | Each AC scenario becomes a test case — e.g. logging a claim on a covered vs. non-covered Asset — and is run in the sandbox. | Both test cases pass; a third edge case (claim on an Asset with no Case) fails and a defect **AFS-231** is raised, fixed, and retested. Status → **Done**. |
| 6 | `@otto /release` (or `@otto /release AFS-214, AFS-215, AFS-216`) | All Done stories for the sprint, including AFS-214, are bundled, PRs confirmed merged, and deployed to UAT. | Release notes for **Sprint 14**, UAT deployment confirmed, sign-off requested from the client's Product Owner, then production deployment once approved. |

*(Object, field, and class names above are illustrative only — the actual names Otto
proposes depend on your org's existing conventions and the real requirement.)*

### Same feature, but run at Epic level instead

Rather than refining/designing AFS-214 on its own, the team could instead point both
commands at the whole epic once all 4 draft stories exist under it:

| Step | Command | What happens | What you'd see afterwards |
|---|---|---|---|
| 2′ | `@otto /refine AFS-200` | Otto expands epic **AFS-200** into its 4 child stories, finds all 4 still unrefined, confirms the list, then refines each one in turn — same INVEST check and AC drafting as running it story-by-story. | AFS-214, AFS-215, AFS-216, and AFS-217 **each** get their own Gherkin AC and move to **Ready for Design**. No epic-level artifact — just 4 refined stories. |
| 3′ | `@otto /design AFS-200` | Otto expands the epic again, finds all 4 stories now **Ready for Design**, and designs each one in turn (its own `sf-discovery.md`, `solution-design.md`, sub-tasks, design of record) — same as step 3 above, just done 4 times in sequence. **Then**, once all 4 are designed, it publishes one extra artifact the single-story run never produces. | Each of the 4 stories individually reaches **Ready for Build**, same as before. **Plus:** one **epic synthesis design** — e.g. a Confluence page titled *"AFS-200 — Warranty Claims Management — Solution Design"* — summarising the shared `Warranty_Claim__c` data model, the automation and UI across all 4 stories, and which story delivers what. Each of the 4 stories gets a remote link back to this page. `/build` still reads each story's *own* design of record — never this synthesis page. |

*(Otto also accepts a **sprint** key the same way — e.g. `@otto /design SPRINT-14` — which
behaves identically but can span more than one epic; in that case you'd get one synthesis
page per epic, e.g. one for AFS-200 and a separate one for any other epic that had
eligible stories in that sprint.)*
