# Overview — What is Slalom SDLC?

> **Track A · Using the Tool.** Start here, then go to the **[Setup Guide](Setup-Guide)**.

## In one sentence

Slalom SDLC is a set of **AI agents** that walk a Salesforce feature through its whole delivery lifecycle — from "we have a vague requirement" to "it's designed, built, tested, and released" — while automatically following Slalom's coding standards and updating your project's tickets.

You talk to it using simple slash commands, either in the **GitHub Copilot Chat** panel in VS Code (`@slalom-sdlc /refine PROJ-42`) or in **Claude Code**, installed as a plugin (`/slalom-sdlc:refine PROJ-42`). Same agents, same standards, same artifacts — pick whichever tool your team already lives in.

## Who is it for?

| You are a… | You'll mostly use… |
|---|---|
| Business Analyst / Functional Lead | `/discover`, `/refine` |
| Technical Architect / Tech Lead | `/design` |
| Salesforce Developer | `/build` |
| Tester / QA | `/test` |
| Release Manager / DevOps | `/release` |

You **don't** need to be a developer to get value. The discovery, refinement, and design agents are built for functional and less-technical people. The build agent is where developer knowledge helps most.

## Why use it?

- **One place, no context-switching.** The agent talks to your PM tool (JIRA or Azure DevOps), your Salesforce org, and applies Slalom standards — you stay in VS Code.
- **Consistency.** Every story is refined, designed, built, and tested the same way, to the same standards, every time.
- **Guardrails.** Each agent has a strict job. The refine agent won't start designing; the design agent won't start coding. This keeps quality gates clean.
- **It meets you where you are.** Use it with **JIRA**, **Azure DevOps**, or **no ticket tool at all** (local files). See **[Ticket Sources](Ticket-Sources)**.

## The delivery pipeline at a glance

Each phase is an agent. They run in order, and each one hands off to the next.

```
/discover  →  /refine  →  /design  →  /build  →  /test  →  /release
  ideas       agreed AC    solution    working    verified   shipped
              per story     design      metadata   feature
```

| Phase | Agent | Turns this… | …into this |
|---|---|---|---|
| **Discover** | `/discover` | Workshops, notes, a client brief | A structured backlog of epics & stories |
| **Refine** | `/refine` | A rough story | Clear, testable acceptance criteria (Gherkin) |
| **Design** | `/design` | Refined story + org context | A technical solution design + sub-tasks |
| **Build** | `/build` | A solution design | Deployed Salesforce metadata + a PR |
| **Test** | `/test` | A built story | Executed test cases + results |
| **Release** | `/release` | A set of done stories | Release notes + deployment checklist |

Two helper commands sit outside the pipeline:

- **`/init`** — one-time project setup (run this first).
- **`/about`** — a quick in-chat reminder of what the tool does and every command.

> **Phase boundaries are deliberate.** An agent only does *its* job. If you ask the refine agent "how should we build this?", it will politely redirect you to `/design`. This is a feature, not a limitation — it keeps each quality gate honest.

## What it is *not*

- It's **not** a replacement for your judgement — you review and approve at every step. Agents never push changes to your PM tool or org without showing you first.
- It's **not** a chatbot that writes random code — it works from an agreed design and your standards.

## Next step

👉 **[Set it up in VS Code](Setup-Guide)** or **[set it up in Claude Code](Claude-Code-Setup)** (either takes ~10 minutes the first time).
