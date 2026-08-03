# FAQ

> **Track A · Using the Tool.** Plain-language answers and quick fixes for adopters. Developer/build errors live in **[Developer Troubleshooting](Troubleshooting)**.

## Getting started

**Q: I typed `@slalom-sdlc` but nothing appears.**
Make sure the **Slalom SDLC** extension is installed and enabled (Extensions view, `Cmd/Ctrl+Shift+X`), and that you're in the **Copilot Chat** panel with an active GitHub Copilot subscription. Reload VS Code after installing.

**Q: I don't see the `/` commands after `@slalom-sdlc`.**
Type `@slalom-sdlc`, then a space, then `/`. If they still don't show, reload the window (Command Palette → "Developer: Reload Window").

**Q: Do I have to be a developer to use this?**
No. Discovery, refinement, and design are built for functional/less-technical people. Developer knowledge helps most at the `/build` stage.

**Q: Which command do I run first?**
`/init` (once per project). Then `/discover` to build a backlog, or jump to `/refine PROJ-42` if your stories already exist.

## Claude Code

**Q: Can I use this in Claude Code instead of VS Code?**
Yes — it's installed as a plugin rather than a `.vsix`. See **[Claude Code Setup](Claude-Code-Setup)**.

**Q: How do I install/update it in Claude Code?**
Install once with `claude plugin marketplace add Slalom/salesforce-devops` then `claude plugin install slalom-sdlc@slalom`. Update later with `claude plugin update slalom-sdlc@slalom`. Full steps in [Claude Code Setup](Claude-Code-Setup).

**Q: Does `/init` work the same way in Claude Code?**
Better, in one respect: it asks its questions as proper input forms rather than in chat, so nothing gets paraphrased or skipped. Same questions, same resulting config as VS Code.

**Q: Do I still get instruction updates in Claude Code, like the VS Code daily sync?**
Yes, but it's a command you run rather than something that happens automatically in the background: `claude plugin update slalom-sdlc@slalom` updates the plugin *and* the delivery instructions together, since they're built into the same package.

**Q: I get every command and tool twice in Claude Code.**
You likely have both the plugin installed **and** an older manual MCP registration from `packages/mcp/setup.sh`. Run `claude mcp remove slalom-sdlc` to drop the manual one.

## Ticket sources

**Q: We don't use JIRA or Azure DevOps. Can I still use it?**
Yes — choose **Local files only** in `/init`. Everything runs from files in your repo, no external accounts. See **[Ticket Sources](Ticket-Sources)**.

**Q: We use Azure DevOps, not JIRA. Is that supported?**
Yes. Pick **Azure DevOps** in `/init`, add the Azure DevOps MCP to `.vscode/mcp.json` (ask your lead for the snippet), and every agent adapts.

**Q: Can I switch from Local to JIRA later?**
Yes — re-run `/init`, choose JIRA/ADO, and use the discovery `push-backlog` step to create the tickets from your reviewed backlog. Existing artifacts stay put.

**Q: My JIRA/ADO connection dropped mid-sprint.**
The agent falls back to **local mode** for that run so you're not blocked; it'll tell you. Status transitions resume once the connection is back.

## Using the agents

**Q: The refine agent won't tell me how to build the feature.**
That's intentional. `/refine` only produces acceptance criteria (the business *what*). Ask `/design` for the technical *how*.

**Q: Can I skip design and go straight to build?**
No — `/build` needs an agreed solution design and will stop and ask if one is missing. Run `/design` first.

**Q: I ran an agent twice — did I break anything?**
No. Agents run a **resume/review check** and won't blindly redo or overwrite completed work. Re-running is a safe way to see status.

**Q: Will it change my JIRA/org without asking?**
No. Agents present a summary and wait for your explicit approval before updating your PM tool or deploying.

**Q: Where does the tool store its work?**
In your repo: `artifacts/` (discovery, refinement notes, designs, records) and `.sdlc/config.json` (project settings). Commit these — they're your project's memory.

## Instructions & updates

**Q: How do I know I'm on the latest Slalom best practice?**
The extension auto-syncs instructions daily from GitHub. Check via Command Palette → **"Slalom SDLC: Instruction Status"**, or force it with **"Slalom SDLC: Sync Instructions"**.

**Q: I'm offline / on a client machine without repo access. Does it still work?**
Yes. It uses the instructions bundled into your `.vsix`. You just won't receive new updates until you're back online with repo access.

## Salesforce

**Q: `/build` or `/test` can't reach my org.**
Authorise the org once in a terminal:
```
sf org login web --alias <your-sandbox-alias> --set-default
```
Use the same alias you gave `/init` (the "sandbox org alias").

**Q: Do I need the Salesforce CLI just to do discovery/refinement?**
No. You only need `sf` (and Node for the MCPs) once you reach design/build/test.

## Still stuck?

- Re-read the **[Setup Guide](Setup-Guide)** — most issues are a missing prerequisite.
- Ask your project lead or the Slalom SDLC maintainers.
- If it's a build/packaging/typecheck error, that's the **[Developer Troubleshooting](Troubleshooting)** page.
