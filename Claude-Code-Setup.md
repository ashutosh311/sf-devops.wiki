# Claude Code Setup — Install Slalom SDLC as a Plugin

> **Track A · Using the Tool.** A step-by-step, no-assumptions walkthrough for using Slalom SDLC from **Claude Code** instead of VS Code. If you already followed the **[Setup Guide](Setup-Guide)** for VS Code, most of this will feel familiar — same agents, same `.sdlc/config.json`, different front door.

This is a **one-time setup** per machine (plus a quick `/init` per project). Setup Time ~10 minutes the first time.

> **VS Code / GitHub Copilot remains the primary, fully-supported way to run Slalom SDLC.** Claude Code is a supported alternative for teams that prefer it — same engine, same standards, same artifacts. If you're not sure which to use, the [Setup Guide](Setup-Guide) is the default recommendation.

---

## Before you start — what you need

| # | Requirement | How to check / get it |
|---|---|---|
| 1 | **Claude Code** (CLI or IDE extension) | Install from [claude.ai/code](https://claude.ai/code); run `claude --version` to confirm |
| 2 | **Node.js 20+** | Run `node --version`; install the LTS from [nodejs.org](https://nodejs.org) if missing — Claude Code launches the SDLC server as a Node process, so this is required from the start, unlike VS Code where Node only matters once you reach `/build` |
| 3 | **GitHub access to `Slalom/salesforce-devops` over SSH** | You need to be an org member **and** have an SSH key set up — the plugin install (Step 1) clones the private marketplace over SSH. Not sure? Follow **[GitHub SSH Access Setup](GitHub-SSH-Setup)** first (~10 min, non-developer friendly). |
| 4 | **Salesforce CLI (`sf`)** — only needed for `/build`, `/test`, `/release` | Run `sf --version`; install from [the Salesforce CLI page](https://developer.salesforce.com/tools/salesforcecli) if missing |

> **Just doing discovery/refinement?** You only strictly need items 1–3. The Salesforce CLI matters once you reach design/build.

---

## Step 1 — Add the marketplace and install the plugin

Run these once, from anywhere (they're not tied to a project folder):

```bash
claude plugin marketplace add Slalom/salesforce-devops
claude plugin install slalom-sdlc@slalom
```

The first command registers Slalom's plugin marketplace (declared in this repo's `.claude-plugin/marketplace.json`). The second installs the `slalom-sdlc` plugin from it. Because the marketplace points at a private GitHub repo, Claude Code clones it **over SSH** — that's the moment your repo access (item 3 above) is checked.

> **See `Permission denied (publickey)`, `Repository not found`, or an authentication error here?** That's an SSH-access problem, not a plugin problem. Stop and follow **[GitHub SSH Access Setup](GitHub-SSH-Setup)** — it walks you through creating a key, adding it to GitHub, and (the commonly-missed step) authorising it for Slalom SSO. Then re-run the two commands above.

**Restart Claude Code** for the plugin to take effect.

✅ **Check it worked:** run `claude plugin list` in a terminal, or type `/plugin` inside Claude Code — you should see **`slalom-sdlc`** listed and enabled.

---

## Step 2 — Open your project

Open a Claude Code session in the folder for your Salesforce project (`claude` in that directory, or point your IDE's Claude Code extension at it). Everything the agents do is scoped to this folder.

> New/empty project? That's fine — `/init` (next) will scaffold the standard structure for you.

---

## Step 3 — Find the commands

Type `/` in the Claude Code prompt — you'll see `/slalom-sdlc:about`, `/slalom-sdlc:init`, `/slalom-sdlc:discover`, and the rest of the phase commands, alongside your other slash commands.

> Tip: `/slalom-sdlc:about` any time gives you an in-chat cheat-sheet of every command and confirms which plugin/instruction version you're running.

---

## Step 4 — Run `/init` (project setup)

```
/slalom-sdlc:init
```

**This works differently from VS Code, in a way that makes it more reliable, not less.** Claude Code supports a feature called MCP *elicitation* — it lets the SDLC server ask you questions as proper input forms (text fields, dropdowns, multi-selects) instead of putting the interview in the model's hands. So `/init` here behaves less like "chat with an AI" and more like a structured setup wizard: you'll be shown a form, you fill it in, submit, and the next form appears. The model can't paraphrase a question, skip one, or quietly invent an answer for you.

You'll get a short sequence of forms:

| Form | Asks | Typical answer |
|---|---|---|
| **Project** | Client / project name, where work items live | e.g. `Acme CRM`; **JIRA**, **Azure DevOps**, or **Local files only** — see [Ticket Sources](Ticket-Sources) |
| **Where work items live** *(fields depend on your answer above)* | JIRA key/site/email, or ADO org/project, or a local key prefix | e.g. `ACME` / `https://acme.atlassian.net` / your Atlassian email |
| **Delivery** | Phases in scope, sprint length, estimation approach, sandbox org alias, Apex coverage threshold | Usually all phases, `2` weeks, `85`% |
| **Workflow statuses** *(skipped for Local)* | Use defaults, or customise each status name | **Use defaults** unless your JIRA/ADO workflow uses different names |

If you're re-running `/init` on a project that's already configured, every form is pre-filled with your current settings — it's a reconfigure, not a restart.

When it finishes, you'll see a summary of what was created, and the same files land as they would from VS Code:

```
.sdlc/config.json          ← your project settings (PM tool, statuses, org, paths)
.mcp.json                  ← Salesforce DX + your PM tool's MCP connection for Claude Code
.vscode/mcp.json           ← equivalent config for VS Code / Copilot (if your team also uses it)
devops/standards/          ← Slalom coding standards
```

✅ **Check it worked:** confirm `.sdlc/config.json` exists and shows your project name and chosen ticket source.

> **Using an older Claude Code build, or a different MCP client entirely?** If your client doesn't support elicitation forms, `/init` falls back automatically to a conversational interview — same questions, asked in chat, finishing with the same result. You'll notice the difference (it feels like the VS Code flow used to), but nothing is missing.

---

## Step 5 — Connect the org & PM tool (MCP setup)

Just like in VS Code, the agents talk to your Salesforce org and your ticket source through **MCP servers**. `/init` already wrote a `.mcp.json` at your project root with the right entries for your chosen ticket source (Step 4) — this step is about **authorising** those connections.

The first time you open this project in Claude Code, it will ask whether to trust the project's `.mcp.json` and enable the servers listed in it (`Salesforce DX`, and `atlassian` or `ado` depending on your PM tool). Approve this once per project — Claude Code remembers your answer in `.claude/settings.local.json`.

### 5a. Salesforce DX MCP (always required, from `/build` onward)

Authorise and default a Salesforce org **once per machine**:

```bash
sf org login web --alias acme-uat --set-default
```

This opens a browser, you log in, and `sf` remembers it as your default org. `.mcp.json`'s `Salesforce DX` entry uses `DEFAULT_TARGET_ORG`, which just means "whatever `sf` currently treats as default."

✅ **Check it worked:** type `/mcp` inside Claude Code to see connected servers — confirm **Salesforce DX** is connected, then ask something like *"list my Salesforce orgs"*.

### 5b. Atlassian MCP (JIRA projects only)

If you chose **JIRA** in Step 4, there's nothing to install — Claude Code connects to Atlassian's own hosted MCP server directly. The first time an agent (usually `/slalom-sdlc:discover` or `/slalom-sdlc:refine`) calls a JIRA tool, you'll be prompted to sign in to Atlassian in your browser and approve access.

✅ **Check it worked:** ask *"find Jira issues assigned to me"* — you should see real issues, not an auth error.

### 5c. Azure DevOps MCP (ADO projects only)

If you chose **Azure DevOps** in Step 4, `.mcp.json` runs the Azure DevOps MCP as a local process via `npx` — Node.js (already required, see prerequisites) covers this. The first time an agent calls an ADO tool, a browser window opens asking you to sign in with the Microsoft account that has access to that organisation.

✅ **Check it worked:** ask *"list my Azure DevOps projects"*.

### 5d. Local files only

Nothing to connect — `/init` didn't add a PM-tool MCP entry. `/slalom-sdlc:refine`, `/slalom-sdlc:design`, etc. read and write directly under `artifacts/04 - Backlog/`. You still need the Salesforce DX MCP (5a) once you reach `/build`.

### If a server won't start

Type `/mcp` inside Claude Code to see server status, or run `claude mcp list` in a terminal. Most failures are either: Node not on `PATH`, no default Salesforce org set, or a declined browser sign-in — retry the prompt.

---

## Step 6 — Verify with a safe command

```
/slalom-sdlc:about
```

If you get a friendly overview of the tool, its commands, and the active plugin/instruction version, **you're ready**. 🎉

---

## Keeping the plugin up to date

Unlike VS Code's daily automatic sync, updating in Claude Code is a command you run yourself when you know a new release is out:

```bash
claude plugin update slalom-sdlc@slalom
```

(Use the full `plugin@marketplace` form — `claude plugin update slalom-sdlc` on its own won't resolve.) Restart Claude Code afterwards.

Because the agent instructions are built into the plugin's server, **this single command updates both the tool and Slalom's latest delivery instructions together** — there's no separate "instruction sync" step to run, and no risk of running the plugin on stale guidance.

---

## Already have the MCP server registered by hand?

If you (or a colleague) previously set this up via `packages/mcp/setup.sh` from a clone of the repo, you have a second registration of the same server under the plain name `slalom-sdlc`. Remove it before installing the plugin, or you'll see every tool and command twice:

```bash
claude mcp remove slalom-sdlc
```

That manual path is now the **tool-development** route (for people editing the SDLC tool itself), not the way to install it for delivery work — see [Contributing & Maintaining](Getting-Started) if that's what you're doing.

---

## Next step

👉 Learn **[which agent to use for what](Agents-Guide)** — every command works the same way, just with `/slalom-sdlc:` instead of `@slalom-sdlc /`.

Stuck? See the **[FAQ](User-FAQ)**.
