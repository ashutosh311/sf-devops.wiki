# Overview — What is Slalom Otto?

> **Track A · Using the Tool.** Start here, then go to the **[Setup Guide](VS-Code-Setup-Guide)**.

## In one sentence

Slalom Otto is a set of **AI agents** that walk a Salesforce feature through its whole delivery lifecycle — from "we have a vague requirement" to "it's designed, built, tested, and released" — while automatically following Slalom's coding standards and updating your project's tickets.

You talk to it using simple slash commands. Same agents, same standards, same artifacts — pick whichever tool your team already lives in.

## Which surface am I using? (and don't mix the command styles)

Otto ships as **three separate front doors**. They do the same thing, but the way you invoke a command differs — and the two most common support questions come from mixing them up.

| Surface | How you invoke a phase | Under the hood |
|---|---|---|
| **VS Code extension** (the `.vsix`) — *primary* | `@otto /refine PROJ-42` in the **Copilot Chat** panel | Runs inside the extension. **No `otto` MCP server involved.** |
| **GitHub Copilot app / `copilot` CLI** (marketplace plugin) | Pick the **`otto:refine`** agent (namespaced) | Uses the plugin's bundled **`otto` MCP server** (a local Node process). |
| **Claude Code** (plugin) | `/otto:refine PROJ-42` | Uses the plugin's **`otto` MCP server**. |

> ⚠️ **The two things people trip over:**
>
> 1. **In VS Code, use the `@otto` chat participant — not the agent picker.** If you *also* installed the Copilot app plugin on the same machine, its `otto-*` / `otto:*` **agents** show up in VS Code's agent dropdown too. Picking one there tries to reach the MCP server and fails with *"the otto MCP server tool appears disabled or unavailable."* That's the wrong door — type `@otto /refine …` in **Copilot Chat** instead.
> 2. **The Copilot app/CLI and Claude Code *do* need the `otto` MCP server running.** If a phase agent there says the `otto` server is unavailable, the server didn't start — see the **[FAQ](User-FAQ)** ("Using more than one surface").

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

👉 **[Set it up in VS Code](VS-Code-Setup-Guide)** or **[set it up in Claude Code](Claude-Code-Setup)** (either takes ~10 minutes the first time).
