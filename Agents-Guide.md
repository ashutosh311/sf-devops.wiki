# The Agents & When to Use Each

> **Track A · Using the Tool.** A reference for every `@slalom-sdlc` command — what it's for, when to reach for it, and what it produces. Each agent below also has its own **full guide** with step-by-step detail and example use-cases — follow the links.

**How to invoke:**
- **VS Code / Copilot Chat** — type `@slalom-sdlc` then the command, e.g. `@slalom-sdlc /refine PROJ-42`
- **Claude Code** *(see [Claude Code Setup](Claude-Code-Setup))* — type `/slalom-sdlc:` then the command, e.g. `/slalom-sdlc:refine PROJ-42`

Every command below works identically on both — only the invocation syntax differs. For JIRA use the story key (`PROJ-42`); for Azure DevOps use the work-item ID; for Local mode use the backlog Story ID (e.g. `STORY-001`).

---

## Quick picker — "I want to…"

| I want to… | Use | Full guide |
|---|---|---|
| Understand what the tool does | `/about` | — |
| Set up (or reconfigure) a project | `/init` | **[Setup Guide](Setup-Guide)** |
| Turn workshops/requirements into a backlog | `/discover` | **[Agent-Discover](Agent-Discover)** |
| Make a story clear and testable | `/refine` | **[Agent-Refine](Agent-Refine)** |
| Produce the technical solution for a story | `/design` | **[Agent-Design](Agent-Design)** |
| Actually build & deploy the story | `/build` | **[Agent-Build](Agent-Build)** |
| Test a built story | `/test` | **[Agent-Test](Agent-Test)** |
| Package & ship a set of done stories | `/release` | **[Agent-Release](Agent-Release)** |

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

Runs a structured, four-phase engagement (Prepare → Learn → Ideate → Plan) backed by a local **discovery knowledge hub**, producing an evidence-backed backlog you review before anything is pushed to JIRA/ADO.

📖 **[Full guide: what it does, sub-skills, artifacts, example use-cases →](Agent-Discover)**

---

## `/refine` — REFINE phase (functional readiness gate)

**Persona:** BA · Functional Lead · Product Owner
**When:** a story exists but is vague. You want crisp, agreed, testable acceptance criteria before any design work.

Validates the story against INVEST, breaks it down if it's too big, resolves open business questions, and writes unambiguous **Gherkin acceptance criteria**. Business *what*, never technical *how* — that's `/design`.

📖 **[Full guide: what it does, modes, artifacts, example use-cases →](Agent-Refine)**

---

## `/design` — DESIGN phase (technical readiness gate)

**Persona:** Technical Architect · Tech Lead
**When:** a story is refined (has agreed AC) and you need the technical solution before building.

Inspects your Salesforce org, produces a **solution design** (data model, automation, UI, security, test considerations, deployment sequence), and creates implementation sub-tasks. The **only** agent that authors detailed designs and does org discovery — it does not write code or deploy.

📖 **[Full guide: what it does, artifacts, example use-cases →](Agent-Design)**

---

## `/build` — BUILD phase

**Persona:** Salesforce Developer
**When:** a story has an agreed solution design and is Ready for Build.

Implements the design — scaffolds standards-compliant Apex/LWC/config, runs unit tests, deploys to your sandbox, and raises a pull request. The **only** agent that writes to `force-app/`. Implements the agreed design; if one is missing, it stops and asks rather than inventing one.

📖 **[Full guide: what it does, artifacts, example use-cases →](Agent-Build)**

---

## `/test` — TEST phase

**Persona:** QA · Tester
**When:** a story has been built and deployed.

Turns the acceptance criteria into executable test cases, guides execution in the sandbox, raises defects for failures, and closes the story when everything passes.

📖 **[Full guide: what it does, artifacts, example use-cases →](Agent-Test)**

---

## `/release` — RELEASE phase

**Persona:** Release Manager · DevOps
**When:** a set of stories is done and you're preparing to ship.

Bundles completed stories into a release candidate, validates PRs are merged, deploys to UAT for sign-off, and coordinates the production deployment with release notes and a checklist.

📖 **[Full guide: what it does, artifacts, example use-cases →](Agent-Release)**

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
- **Respect the boundaries.** If an agent redirects you to another command, that's by design — each per-agent guide above spells out exactly what it will and won't do.

👉 Next: the **[typical sprint workflow & recipes](Workflows-and-Recipes)**.
