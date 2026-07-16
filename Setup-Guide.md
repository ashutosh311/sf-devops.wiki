# Setup Guide — Install Slalom SDLC in VS Code

> **Track A · Using the Tool.** A step-by-step, no-assumptions walkthrough. If a step already looks done on your machine, just skip it.

This is a **one-time setup** per machine (plus a quick `/init` per project). Budget ~10–15 minutes the first time.

---

## Before you start — what you need

| # | Requirement | How to check / get it |
|---|---|---|
| 1 | **Visual Studio Code** | Download from [code.visualstudio.com](https://code.visualstudio.com) |
| 2 | **GitHub Copilot** (active subscription + the VS Code extension) | Install "GitHub Copilot" and "GitHub Copilot Chat" from the VS Code Extensions view; sign in with your GitHub account |
| 3 | **GitHub access to `Slalom/salesforce-devops`** | You need to be a member; ask your lead if the repo won't load |
| 4 | **The Slalom SDLC `.vsix` file** | Get the latest from the team (GitHub Release asset or shared drive) |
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
.vscode/mcp.json           ← Salesforce + Atlassian tool connections for Copilot
.mcp.json                  ← equivalent config for Claude Code (if you use it)
devops/standards/          ← Slalom coding standards
```

✅ **Check it worked:** confirm `.sdlc/config.json` exists and shows your project name and chosen ticket source.

---

## Step 5 — Connect the org & PM tool (as needed)

- **Salesforce org:** the first time an agent needs your org (design/build/test), you'll be guided to authorise it. You can pre-authorise with:
  ```
  sf org login web --alias acme-uat --set-default
  ```
- **JIRA:** the Atlassian connection is configured by `/init`. The first agent that reaches JIRA will prompt you to authorise it once.
- **Azure DevOps:** add the Azure DevOps MCP to `.vscode/mcp.json` (your lead can share the snippet), then reload.
- **Local files only:** nothing to connect — you're done.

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
