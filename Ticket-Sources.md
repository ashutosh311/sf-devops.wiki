# Choosing Your Ticket Source — JIRA / Azure DevOps / Local

> **Track A · Using the Tool.** Slalom SDLC works whether your tickets live in JIRA, in Azure DevOps, or nowhere at all. You choose once during **`/init`**, and every agent adapts automatically.

## The three modes

| Mode | Pick this when… | Where work items live |
|---|---|---|
| **JIRA** | Your team tracks work in JIRA (Atlassian) | Your JIRA project |
| **Azure DevOps (ADO)** | Your team tracks work in Azure DevOps | Your ADO project |
| **Local files only** | There's no shared PM tool (yet), or you want to work offline / self-contained | Markdown files in your repo |

You set this in the `/init` interview under **"Where do work items live?"**. You can re-run `/init` later to change it.

---

## JIRA mode

- **What you connect:** your JIRA site URL, project key, and Atlassian account email (collected during `/init`). The first agent that reaches JIRA prompts you to authorise the Atlassian connection once.
- **How agents behave:** they fetch stories, read comments and linked issues, post updates (e.g. the solution design as a comment), and **transition statuses** (To Do → Ready for Design → … → Done).
- **You refer to work items by** their JIRA key, e.g. `PROJ-42`.

## Azure DevOps (ADO) mode

- **What you connect:** your ADO organisation URL and project name (collected during `/init`). You'll also add the Azure DevOps MCP to `.vscode/mcp.json` — ask your lead for the snippet.
- **How agents behave:** identical workflow to JIRA, but using ADO work items — reading `System.State`, updating work items, adding work-item comments, and creating child tasks. Wiki pages stand in for Confluence.
- **You refer to work items by** their ADO work-item ID, e.g. `1042`.

## Local files only (no PM tool)

The tool runs **entirely from files in your repo** — no JIRA, no ADO, no external accounts.

- **What you connect:** nothing. During `/init` you just choose a **key prefix** (e.g. `LOCAL`) used to name your story folders (`LOCAL-001`, `LOCAL-002`, …).
- **Where work lives:** the discovery backlog under
  ```
  artifacts/discovery/04 - Backlog/
    _index.md                                  ← the backlog index
    epics/{EPIC-ID}.md                         ← epic narratives
    stories/{EPIC-ID}/{STORY-KEY}/             ← one folder per story
      refinement-notes.md                      ← written by /refine
      solution-design.md                       ← written by /design
  ```
- **How agents behave:**
  - `/refine` reads the backlog and writes `refinement-notes.md` into the story folder — it does **not** touch any PM tool.
  - `/design` reads that `refinement-notes.md` and writes `solution-design.md` alongside it.
  - `/build`, `/test`, `/release` read those same local files and record progress locally.
  - There are **no status transitions** — the agents track progress by which files exist.
- **You refer to work items by** their backlog Story ID, e.g. `STORY-001`.

> **Great for:** early discovery before a PM tool is stood up, disconnected/secure environments, demos, or spikes. You can move to JIRA/ADO later by re-running `/init` and pushing the backlog.

---

## "Local mode" can also happen automatically

Even on a JIRA/ADO project, if the PM tool connection isn't available when you run an agent, the agent will **fall back to local mode** for that run — reading and writing the same backlog files instead of failing. It will tell you it's doing so. This means a dropped connection never blocks your work; you just won't get status transitions until the tool is reachable again.

---

## Switching sources later

Re-run `@slalom-sdlc /init` and choose a different source. Your existing artifacts stay in place. If you move **from Local to JIRA/ADO**, use the discovery `push-backlog` step to create the tickets from your reviewed backlog.

---

## Quick reference

| | JIRA | Azure DevOps | Local |
|---|---|---|---|
| External account needed | Yes (Atlassian) | Yes (ADO) | No |
| Status transitions | Yes | Yes | No (file-based) |
| Refer to items by | `PROJ-42` | `1042` | `STORY-001` |
| Design/refine notes stored | Artifacts + PM tool | Artifacts + PM tool | Backlog story folder |
| Works offline | No | No | Yes |

👉 Next: put it together in the **[Workflows & Recipes](Workflows-and-Recipes)**.
