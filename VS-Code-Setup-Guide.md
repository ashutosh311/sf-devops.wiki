# VS Code Setup — Install Slalom SDLC as an Extension

> **Track A · Using the Tool (VS Code Extension).** A step-by-step, no-assumptions walkthrough. If a step already looks done on your machine, just skip it.
>
> **Prefer Claude Code?** This guide is VS Code-specific. See **[Claude Code Setup](Claude-Code-Setup)** instead — it's a plugin install, not a VSIX.

This is a **one-time setup** per machine (plus a quick `/init` per project). Setup Time ~10–15 minutes the first time.

---

## Before you start — what you need

| # | Requirement | How to check / get it |
|---|---|---|
| 1 | **Visual Studio Code** | Download from [code.visualstudio.com](https://code.visualstudio.com) |
| 2 | **GitHub Copilot** (active subscription + the VS Code extension) | Install "GitHub Copilot" and "GitHub Copilot Chat" from the VS Code Extensions view; sign in with your GitHub account |
| 3 | **GitHub access to `Slalom/salesforce-devops`** | You need to be a member; ask your lead if the repo won't load |
| 4 | **The Slalom SDLC VS Code extension (`.vsix` file)** | Get the latest from the team (GitHub Release asset or shared drive) |
| 5 | **Salesforce CLI (`sf`)** — only needed for `/build`, `/test`, `/release` | Run `sf --version` in a terminal; install from [the Salesforce CLI page](https://developer.salesforce.com/tools/salesforcecli) if missing |
| 6 | **Node.js (LTS)** — only needed if you use the Salesforce/Atlassian MCPs | Run `node --version`; install the LTS from [nodejs.org](https://nodejs.org) if missing |

> **Just doing discovery/refinement?** You only strictly need items 1–4. The Salesforce CLI and Node bits matter once you reach design/build.

---

## Step 1 — Install the extension

1. Open **VS Code**.
2. Open the Command Palette: **`Cmd+Shift+P`** (Mac) or **`Ctrl+Shift+P`** (Windows/Linux).
3. Type **`Install from VSIX`** and select **"Extensions: Install from VSIX…"**.
4. Choose the **`slalom-sdlc-x.x.x.vsix`** file you downloaded.
5. When prompted, **reload / restart** VS Code.

✅ **Check it worked:** open the Extensions view (`Cmd+Shift+X`) and confirm **"Slalom SDLC"** is listed and enabled.

---

## Step 2 — Open your project

Open the folder for your Salesforce project in VS Code (**File → Open Folder…**). Everything the agents do is scoped to this folder.

> New/empty project? That's fine — `/init` (next) will scaffold the standard structure for you.

---

## Step 3 — Find the chat and the agent

1. Open the **Copilot Chat** panel (the chat icon in the Activity Bar, or `Cmd+Ctrl+I` / `Ctrl+Alt+I`).
2. In the chat box, type **`@slalom-sdlc`** and then a space.
3. Type **`/`** — you'll see the list of agents (`about`, `init`, `discover`, `refine`, `design`, `build`, `test`, `release`).

> Tip: `@slalom-sdlc /about` any time gives you an in-chat cheat-sheet of every command.

---

## Step 4 — Run `/init` (project setup)

In the Copilot Chat panel, run:

```
@slalom-sdlc /init
```

This starts a short **setup interview**. Here's what it asks and what to answer:

| Question | What it means | Typical answer |
|---|---|---|
| **Client / project name** | A label for the project | e.g. `Acme CRM` |
| **Where do work items live?** | Your ticket source | **JIRA**, **Azure DevOps**, or **Local files only** — see [Ticket Sources](Ticket-Sources) |
| *(JIRA)* project key / site / email | Connects to your JIRA | e.g. `ACME`, `https://acme.atlassian.net`, your Atlassian email |
| *(Azure DevOps)* org URL / project | Connects to your ADO | e.g. `https://dev.azure.com/acme`, `MyProject` |
| *(Local)* work-item key prefix | Names your local story folders | e.g. `LOCAL` → `LOCAL-001` |
| **Which phases are in scope?** | Which agents you'll use | Usually all: discover, refine, design, build, test |
| **Sprint length** | Weeks per sprint | e.g. `2` |
| **Estimation approach** | Who sizes stories | TA assigns / team vote / both |
| **Sandbox org alias** | The Salesforce org agents deploy to | e.g. `acme-uat` |
| **Apex coverage threshold** | Minimum test coverage % | `85` (Slalom standard) |

When it finishes, `/init` scaffolds your project. You'll see new files:

```
.sdlc/config.json          ← your project settings (PM tool, statuses, org, paths)
.vscode/mcp.json           ← Salesforce DX + your PM tool's MCP connection for Copilot (see Step 5)
.mcp.json                  ← equivalent config for Claude Code (if you use it)
devops/standards/          ← Slalom coding standards
```

✅ **Check it worked:** confirm `.sdlc/config.json` exists and shows your project name and chosen ticket source.

---

## Step 5 — Connect the org & PM tool (MCP setup)

The agents talk to your Salesforce org and your ticket source through **MCP servers** — small connectors that GitHub Copilot launches on your behalf. `/init` already wrote a `.vscode/mcp.json` for you with the right entries for your chosen ticket source (Step 4); this step is about **authorising** those connections so they actually work, plus what to do for Azure DevOps, which needs one extra manual check.

> **What's an MCP server, in plain terms?** It's a small local helper process that GitHub Copilot starts up so it can safely query Salesforce or your PM tool (read stories, check statuses, run Apex tests) instead of guessing. You don't run or manage it yourself — VS Code does, based on `.vscode/mcp.json`.

### 5a. Salesforce DX MCP (always required, from `/build` onward)

`/init` already added this entry to `.vscode/mcp.json`:

```json
"Salesforce DX": {
  "type": "stdio",
  "command": "npx",
  "args": ["-y", "@salesforce/mcp", "--orgs", "DEFAULT_TARGET_ORG",
           "--toolsets", "orgs,metadata,data,users",
           "--tools", "run_apex_test", "--allow-non-ga-tools"]
}
```

`DEFAULT_TARGET_ORG` means "whatever org the Salesforce CLI currently treats as default" — so you need to authorise and default an org **once per machine**:

1. Open a terminal in your project folder.
2. Run:
   ```
   sf org login web --alias acme-uat --set-default
   ```
   This opens a browser, you log in to Salesforce, and `sf` remembers it as your default org (`--set-default`).
3. Back in VS Code, open the **MCP view** (Command Palette → **"MCP: List Servers"**, or the MCP icon shown next to tools in Copilot Chat's Agent Mode) and confirm **"Salesforce DX"** is running/started.

✅ **Check it worked:** in Copilot Chat (Agent Mode), ask something like *"list my Salesforce orgs"* — you should get a real answer, not an error about no default org.

> Working with more than one org (e.g. a Dev Hub + a sandbox)? You can swap `DEFAULT_TARGET_ORG` for a specific alias or username in `.vscode/mcp.json`, or list multiple values comma-separated. See the [Salesforce DX MCP Server docs](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_mcp.htm) for the full flag reference.

### 5b. Atlassian MCP (JIRA projects only)

If you chose **JIRA** in Step 4, `/init` already added this entry:

```json
"atlassian": {
  "type": "http",
  "url": "https://mcp.atlassian.com/v1/mcp"
}
```

There's nothing to install — VS Code connects to Atlassian's own hosted MCP server directly. The first time an agent (usually `/discover` or `/refine`) actually calls a JIRA tool:

1. VS Code/Copilot will pop up a browser window asking you to **sign in to Atlassian**.
2. Log in with the account that has access to your project's Jira site, and **approve** the requested permissions.
3. The browser tab confirms you're connected — go back to VS Code and re-run the command.

✅ **Check it worked:** ask Copilot Chat *"find Jira issues assigned to me"* — you should see real issues, not an auth error.

> If your organisation requires API tokens instead of the browser sign-in, your Atlassian admin needs to enable that first — see [Atlassian's IDE setup guide](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/setting-up-ides/) for the token-based variant.

### 5c. Azure DevOps MCP (ADO projects only)

If you chose **Azure DevOps** in Step 4, `/init` already added an entry shaped like this (with your real org name filled in):

```json
"ado": {
  "type": "stdio",
  "command": "npx",
  "args": ["-y", "@azure-devops/mcp", "acme-org", "-d", "core", "work", "work-items",
           "--authentication", "interactive"]
}
```

Unlike Atlassian, this one **does** run a local process (via `npx`), so:

1. **Node.js 20+** must be installed (see the prerequisites table above).
2. The first time an agent calls an ADO tool, a browser window opens asking you to **sign in with the Microsoft account** that has access to that Azure DevOps organisation.
3. Sign in and approve — the terminal/MCP process stays connected after that.

✅ **Check it worked:** ask Copilot Chat *"list my Azure DevOps projects"* — you should see your real ADO projects.

> **Double-check the org name.** `/init` derives it from the org URL you gave it (e.g. `https://dev.azure.com/acme-org` → `acme-org`). If you typed the URL slightly differently, open `.vscode/mcp.json` and fix the org name argument by hand. Full reference: [Azure DevOps MCP Server](https://github.com/microsoft/azure-devops-mcp).

### 5d. Local files only

Nothing to connect — `/init` didn't add a PM-tool MCP entry at all. `/refine`, `/design`, etc. read and write directly under `artifacts/04 - Backlog/`. You still need the **Salesforce DX MCP** (5a) once you reach `/build`.

### If a server won't start

- Command Palette → **"MCP: List Servers"** → select the server → **"Show Output"** for its logs.
- Most failures are either: Node/npx not on PATH, no default Salesforce org set, or a stale/declined browser auth — retry the sign-in prompt.

---

## Step 6 — Verify with a safe command

Run:

```
@slalom-sdlc /about
```

If you get a friendly overview of the tool and its commands, **you're ready**. 🎉

---

## Keeping instructions up to date (automatic)

The extension quietly refreshes Slalom's latest delivery instructions **once a day** using your GitHub login — you don't have to do anything. To check or force it:

- **Command Palette → "Slalom SDLC: Instruction Status"** — shows the active version and last sync.
- **Command Palette → "Slalom SDLC: Sync Instructions"** — updates immediately.

If you're offline or don't have repo access, the tool just uses the instructions bundled into your `.vsix` — nothing breaks.

---

## Next step

👉 Learn **[which agent to use for what](Agents-Guide)**, or jump into the **[typical sprint workflow](Workflows-and-Recipes)**.

Stuck? See the **[FAQ](User-FAQ)**.