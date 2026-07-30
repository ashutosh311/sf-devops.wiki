# `/test` — QA Agent

> **Track A · Using the Tool.** Part of **[The Agents & When to Use Each](Agents-Guide)**. See also: **[Ticket Sources](Ticket-Sources)** · **[Workflows & Recipes](Workflows-and-Recipes)**.

## At a glance

| | |
|---|---|
| **Persona** | QA Engineer · Tester |
| **Phase / timing** | Sprint (test week) |
| **Runs per** | One story at a time |
| **Input** | A story that's in **Ready for Test** status, with an `implementation-record.md` already present |
| **Output** | Executed test cases, defects raised for failures, story moved to **Done** |
| **PM tool required?** | No — runs in **Local mode** automatically if JIRA/ADO isn't connected |

---

## What it's for

`/test` closes the loop between what the business agreed (`/refine`'s Gherkin AC) and what was actually built (`/build`'s implementation). It converts each acceptance-criteria scenario into an executable test case, guides you through running it in the sandbox, and only lets the story reach **Done** once everything passes — raising defects for anything that doesn't.

## Menu options

Running `@slalom-sdlc /test` with no arguments opens a two-step picker:

1. **Mode** — **Local** or **ALM**; see **[Ticket Sources](Ticket-Sources)**.
2. **Scope** — a specific story key, or everything currently in **Ready for Test**.

Unlike Discover/Refine/Design/Build, `/test` has no Data Dictionary option — the dictionary's
fidelity ladder stops at Build's **Physical** tier.

**Shortcut:** typing a story key directly (e.g. `@slalom-sdlc /test PROJ-42`) skips straight to
ALM mode for that story.

## What it does

1. **Prerequisite gate.** Confirms `implementation-record.md` exists and the story status is **Ready for Test** before starting.
2. **Resume check.** Shows what's already in place (`refinement-notes.md`, `implementation-record.md`, any existing `test-execution-record.md`) so you can pick up mid-testing rather than starting over.
3. **Builds test cases from the AC.** Loads the Gherkin scenarios from `refinement-notes.md` and turns each into an executable test case (steps, expected result) — nothing is tested that wasn't actually agreed as acceptance criteria.
4. **Guides execution in the sandbox.** Walks you through running each test case in the sandbox org, recording pass/fail and observations as you go.
5. **Raises defects for failures.** Any failing test case becomes a defect in your PM tool (or a local record, in Local mode), linked back to the story.
6. **Closes the story.** Once every AC scenario passes, transitions the story to **Done** (ALM mode).

## What you get (outcomes)

| Artifact | Where | What it's for |
|---|---|---|
| `test-execution-record.md` | `artifacts/{STORY-KEY}/` (ALM) or backlog story folder (Local) | Every test case run, its result, and observations — the evidence trail for the story |
| Defects | JIRA/ADO (ALM mode) or the local record (Local mode) | Anything that failed, ready for triage/fix |
| Story status → **Done** | JIRA/ADO (ALM mode only) | Signals the story is release-ready; picked up by `/release` |

## Example use-cases

- **A story just came back from `/build` with a PR merged and deployed to sandbox.** Run `@slalom-sdlc /test PROJ-42` — it turns the AC into test cases and walks you through executing each one.
- **One AC scenario fails during testing.** The agent raises a defect automatically, links it to the story, and the story stays out of Done until it's resolved and re-tested.
- **Picking testing back up after a break.** Re-run `/test` on the same story — the resume check shows which test cases are already recorded so you don't redo work.
- **No PM tool connected.** Run `@slalom-sdlc /test STORY-001` — defects and results are recorded purely in the local `test-execution-record.md`, with no JIRA/ADO interaction.

## Boundaries — what it won't do

- **Only tests what's in the agreed AC.** It won't invent extra test scenarios beyond what `/refine` captured — if you think coverage is missing, that gap belongs back in `/refine`.
- **Won't close a story with failing AC.** Every scenario must pass before the story can move to Done.

## Tips

- If a test keeps failing for the same reason across retests, check whether the underlying `solution-design.md`/AC actually covered that case — sometimes the fix belongs in `/design` or `/refine`, not just another `/build` patch.
- Keep testing scoped to the sandbox the story was actually deployed to — mixing orgs mid-cycle causes confusing false negatives.

---

**Before this:** **[`/build`](Agent-Build)** deploys the feature this agent tests.
**Next in the pipeline:** **[`/release`](Agent-Release)** — package this (and other done stories) for shipping.
