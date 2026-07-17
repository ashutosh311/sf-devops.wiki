# Workflows & Recipes

> **Track A · Using the Tool.** The end-to-end sprint flow, plus short recipes for common situations. All commands go in the Copilot Chat panel prefixed with `@slalom-sdlc`.

---

## The typical sprint flow

```
/discover          ← start of engagement/sprint: build the backlog
/refine  PROJ-42   ← make each story clear & testable (AC)
/design  PROJ-42   ← produce the technical solution design
/build   PROJ-42   ← scaffold, test, deploy, raise PR
/test    PROJ-42   ← execute tests, log defects
/release           ← package & ship the done stories
```

Run them **in order per story**. Refine/design/build/test operate one story at a time; discover and release work across many.

> Replace `PROJ-42` with your JIRA key, ADO work-item ID, or local `STORY-001` depending on your **[ticket source](Ticket-Sources)**.

📖 **Full guide for each agent:** [`/discover`](Agent-Discover) · [`/refine`](Agent-Refine) · [`/design`](Agent-Design) · [`/build`](Agent-Build) · [`/test`](Agent-Test) · [`/release`](Agent-Release)

---

## Recipe: Start a brand-new project

1. Install the extension and open your project — see the **[Setup Guide](Setup-Guide)**.
2. `@slalom-sdlc /init` — answer the interview, choose your ticket source.
3. `@slalom-sdlc /discover` — feed it your workshop notes/brief and build the backlog.
4. Review the backlog, then (JIRA/ADO) push it to your PM tool.

## Recipe: Take one story from idea to done

```
@slalom-sdlc /refine  PROJ-42     # agree the acceptance criteria
@slalom-sdlc /design  PROJ-42     # get the solution design + sub-tasks
@slalom-sdlc /build   PROJ-42     # build, test, deploy, PR
@slalom-sdlc /test    PROJ-42     # execute the test cases
```

At each step, **review what the agent proposes** before it writes to your PM tool or org.

## Recipe: I don't have JIRA/ADO — work locally

1. `@slalom-sdlc /init` → choose **Local files only**, set a prefix like `LOCAL`.
2. `@slalom-sdlc /discover` → build the backlog under `artifacts/discovery/04 - Backlog/`.
3. `@slalom-sdlc /refine STORY-001` → writes `refinement-notes.md` into the story folder.
4. `@slalom-sdlc /design STORY-001` → writes `solution-design.md` alongside it.
5. Continue with `/build`, `/test`, `/release` — all file-based, no external accounts.

See **[Ticket Sources → Local files only](Ticket-Sources)** for the folder layout.

## Recipe: Resume where I left off

Most agents run a **resume check** — re-run the same command and they'll show you what's already done and what's outstanding, then continue. For example, re-running `@slalom-sdlc /refine` lists which stories already have `refinement-notes.md`.

## Recipe: A story is too big

Run `@slalom-sdlc /refine PROJ-42`. If the story fails INVEST (too large), the agent proposes a split into smaller stories and helps you write AC for each. Splitting happens in **refine**, before design.

## Recipe: Review an already-designed story

Run `@slalom-sdlc /design PROJ-42` on a story that already has a `solution-design.md`. The agent enters **Review Mode** — it gap-checks the existing design instead of rewriting it, and won't move the story backwards.

## Recipe: Prepare a release

```
@slalom-sdlc /release
```
Provide the stories to include (or let it gather all "Done" stories). It validates PRs are merged, deploys to UAT for sign-off, and produces release notes + a checklist.

---

## Tips for a smooth run

- **Approve deliberately.** When an agent asks "shall I update JIRA / deploy?", read the summary first.
- **Keep artifacts in git.** The `artifacts/` and `.sdlc/` files are your project's memory — commit them.
- **Use `/about`** whenever you forget a command.
- **Let instructions auto-update** — the tool refreshes Slalom's latest best practice daily.

Something not working? → **[FAQ](User-FAQ)**.
