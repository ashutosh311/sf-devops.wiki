# `/release` — Release Agent

> **Track A · Using the Tool.** Part of **[The Agents & When to Use Each](Agents-Guide)**. See also: **[Ticket Sources](Ticket-Sources)** · **[Workflows & Recipes](Workflows-and-Recipes)**.

## At a glance

| | |
|---|---|
| **Persona** | Release Manager · Tech Lead · DevOps |
| **Phase / timing** | End of sprint, or a dedicated release sprint |
| **Runs across** | A set of Done stories, not one story at a time |
| **Input** | A list of story keys, or "all stories currently Done" (fetched from your PM tool) |
| **Output** | UAT deployment, release notes, go-live sign-off, production deployment |
| **PM tool required?** | No — runs in **Local mode** automatically if JIRA/ADO isn't connected |

---

## What it's for

`/release` is the last stop in the pipeline: it takes everything that's been individually built and tested to **Done**, bundles it into a single release candidate, and coordinates getting it safely into production — with an explicit human sign-off gate before anything touches production.

## What it does

1. **Confirms release scope.** Either you give it the list of story keys to include, or (ALM mode) it fetches everything currently **Done** for the sprint from JIRA/ADO. It shows you the scope — story, title, test status, PR — before proceeding.
2. **Validates all PRs are merged.** If any included story still has an outstanding PR, it stops and flags it — nothing ships with unmerged code.
3. **Deploys to UAT** using `sf project deploy start`, diagnosing and fixing deployment failures rather than pushing through them.
4. **Requests UAT sign-off.** Explicitly asks the business to validate the deployed changes in UAT and confirm before going further — it will not proceed to production without that confirmation.
5. **Coordinates the production deployment**, producing release notes and a go-live checklist alongside it.

## What you get (outcomes)

| Artifact | Where | What it's for |
|---|---|---|
| UAT deployment | Your UAT/sandbox org | What stakeholders sign off on before go-live |
| Release notes | `artifacts/release-{version}/` | What's in this release, for stakeholders and support teams |
| Deployment runbook / go-live checklist | `artifacts/release-{version}/` | The record of how the release was executed |
| Production deployment | Your production org | The shipped result |

## Example use-cases

- **End of sprint, a batch of stories are all Done.** Run `@slalom-sdlc /release` — it gathers the Done stories automatically, shows you the scope table, and walks through UAT deployment and sign-off before production.
- **A curated release** that isn't simply "everything Done this sprint" (e.g. holding one story back). Give `/release` the explicit list of story keys to include instead of letting it auto-gather.
- **A UAT deployment fails.** The agent stops and helps diagnose the failure rather than silently retrying or skipping ahead to production.
- **Local mode / no PM tool.** Run `/release` and provide the story keys manually — release notes are drawn from the local artifacts under `artifacts/discovery/04 - Backlog/stories/` and each story's own `artifacts/{STORY-KEY}/` folder instead of a PM tool query.

## Boundaries — what it won't do

- **Never deploys to production without explicit sign-off.** The UAT gate is a hard stop, not a formality.
- **Never includes stories with unmerged PRs** in the release scope.

## Tips

- Treat the scope table at Step 0 as your last chance to catch a story that shouldn't be in this release — check it carefully before confirming.
- If UAT sign-off is delayed, it's fine to leave the release "parked" at that step; nothing further happens until you confirm.

---

**Before this:** **[`/test`](Agent-Test)** is what moves stories to Done, making them eligible for a release.
**Full pipeline:** see the **[Overview](Overview)** or the **[Agents Guide](Agents-Guide)** for how all six agents fit together.
