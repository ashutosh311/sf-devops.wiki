# The Agents & When to Use Each

> **Track A · Using the Tool.** A reference for every `@slalom-sdlc` command — what it's for, when to reach for it, what you feed it, and what you get back.

**How to invoke:** in the Copilot Chat panel, type `@slalom-sdlc` then the command, e.g.
```
@slalom-sdlc /refine PROJ-42
```
For JIRA use the story key (`PROJ-42`); for Azure DevOps use the work-item ID; for Local mode use the backlog Story ID (e.g. `STORY-001`).

---

## Quick picker — "I want to…"

| I want to… | Use |
|---|---|
| Understand what the tool does | `/about` |
| Set up (or reconfigure) a project | `/init` |
| Turn workshops/requirements into a backlog | `/discover` |
| Make a story clear and testable | `/refine` |
| Produce the technical solution for a story | `/design` |
| Actually build & deploy the story | `/build` |
| Test a built story | `/test` |
| Package & ship a set of done stories | `/release` |

---

## `/about` — orientation

**When:** any time you need a reminder.
**Gives you:** an in-chat summary of the tool and every command. Read-only; changes nothing.

---

## `/init` — project setup

**When:** once per project (and again if settings change).
**You provide:** answers to a short interview (project name, ticket source, sprint length, org alias, standards).
**You get:** `.sdlc/config.json`, MCP configs, and the standards scaffold.
**See:** the full walkthrough in the **[Setup Guide](Setup-Guide)** and options in **[Ticket Sources](Ticket-Sources)**.

---

## `/discover` — DISCOVER phase

**Persona:** BA · SA · Functional Lead
**When:** at the start of an engagement or sprint, when you have workshop notes, a brief, or raw requirements and need structure.

**What it does:** runs a structured, four-phase engagement (Prepare → Learn → Ideate → Plan) backed by a local **discovery knowledge hub** under `artifacts/discovery/`. It processes session notes, synthesises the current state, and builds an evidence-backed backlog of epics and stories.

**You provide:** workshop transcripts, notes, documents (drop them in and point the agent at them).
**You get:** session notes, registers (pain points, systems, stakeholders, RAID), current/future-state docs, and a **Backlog Tracker** you review before anything is pushed to JIRA/ADO.

**Handy sub-skills** (invoke with `#sdlc/discover <skill>`): `process-session`, `synthesize`, `manage-backlog`, `push-backlog`, `sync-pm`, `whats-next`, and more. `push-backlog` is the **only** step that creates tickets in your PM tool — and only after you've reviewed the backlog.

**Boundary:** high-level only — no component design or field-level data models.

---

## `/refine` — REFINE phase (functional readiness gate)

**Persona:** BA · Functional Lead · Product Owner
**When:** a story exists but is vague. You want crisp, agreed, testable acceptance criteria before any design work.

**What it does:** validates the story against INVEST, breaks it down if it's too big, resolves open business questions, and writes unambiguous **Gherkin acceptance criteria**.

**You provide:** a story key/ID (or, in Local mode, a backlog Story ID) + optional workshop notes.
**You get:** `refinement-notes.md` (INVEST assessment, AC, business context) and — in JIRA/ADO mode — the story moved to **Ready for Design**.

**Boundary:** business *what*, never technical *how*. It will not suggest Salesforce components, data models, or effort in story points — that's `/design`.

---

## `/design` — DESIGN phase (technical readiness gate)

**Persona:** Technical Architect · Tech Lead
**When:** a story is refined (has agreed AC) and you need the technical solution before building.

**What it does:** inspects your Salesforce org, produces a **solution design** (data model, automation, UI, security, test considerations, deployment sequence), and creates implementation sub-tasks.

**You provide:** a refined story.
**You get:** `sf-discovery.md`, `solution-design.md`, sub-tasks, and — in JIRA/ADO mode — the story moved to **Ready for Build**.

**Boundary:** the **only** agent that authors detailed designs and does org discovery. It does **not** write code or deploy — that's `/build`.

---

## `/build` — BUILD phase

**Persona:** Salesforce Developer
**When:** a story has an agreed solution design and is Ready for Build.

**What it does:** implements the design — scaffolds standards-compliant Apex/LWC/config, runs unit tests, deploys to your sandbox, and raises a pull request. This is the **only** agent that writes to `force-app/`.

**You provide:** a designed story.
**You get:** deployed metadata, passing tests, a PR, an `implementation-record.md`, and — in JIRA/ADO mode — the story moved to **Ready for Test**.

**Boundary:** implements the agreed design; it doesn't invent one. If a design is missing it stops and asks.

---

## `/test` — TEST phase

**Persona:** QA · Tester
**When:** a story has been built and deployed.

**What it does:** turns the acceptance criteria into executable test cases, guides execution in the sandbox, raises defects for failures, and closes the story when everything passes.

**You provide:** a built story.
**You get:** a `test-execution-record.md`, any defects raised, and — in JIRA/ADO mode — the story moved to **Done** (or flagged as a defect).

---

## `/release` — RELEASE phase

**Persona:** Release Manager · DevOps
**When:** a set of stories is done and you're preparing to ship.

**What it does:** bundles completed stories into a release candidate, validates PRs are merged, deploys to UAT for sign-off, and coordinates the production deployment with release notes and a checklist.

**You provide:** the list of stories in the release (or it gathers all "Done" stories in JIRA/ADO).
**You get:** a deployment runbook and release notes.

---

## The status flow the agents follow

In JIRA / Azure DevOps mode, each agent picks up a story at a specific status and moves it forward:

```
To Do → [/refine] → Ready for Design → [/design] → Ready for Build
      → [/build] → Ready for Test → [/test] → Done → [/release] → Released
```

In **Local mode** there are no ticket statuses — the agents key work off the presence of local files (`refinement-notes.md`, `solution-design.md`, …) in the backlog folder instead. See **[Ticket Sources](Ticket-Sources)**.

---

## Golden rules

- **Run them in order.** Each agent expects the previous one's output.
- **You approve everything.** Agents show you changes before touching your PM tool or org.
- **Respect the boundaries.** If an agent redirects you to another command, that's by design.

👉 Next: the **[typical sprint workflow & recipes](Workflows-and-Recipes)**.
