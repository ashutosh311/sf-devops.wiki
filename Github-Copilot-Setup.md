# GitHub Copilot App Setup — Install Slalom SDLC as a Pack

> **Track B · Using the Tool.** A step-by-step, no-assumptions walkthrough for using Slalom SDLC from the **GitHub Copilot CLI or desktop app**. If you already followed the **[Setup Guide](Setup-Guide)** for VS Code, most of this will feel familiar — same agents, same `.sdlc/config.json`, different front door.

This is a **one-time setup** per machine (plus a quick `/init` per project). Setup time ~10 minutes the first time.

> **VS Code / GitHub Copilot remains the primary, fully-supported way to run Slalom SDLC.** The Copilot CLI / desktop app pack is a supported alternative for teams that prefer a terminal-first workflow — same engine, same standards, same artifacts. If you're not sure which to use, the [Setup Guide](Setup-Guide) is the default recommendation.

---

## Before you start — what you need

| # | Requirement | How to check / get it |
|---|---|---|
| 1 | **GitHub Copilot CLI or desktop app** with an active Copilot subscription | Run `copilot --version` to confirm; install / auth with `copilot auth login` |
| 2 | **Node.js 20+** | Run `node --version`; install the LTS from [nodejs.org](https://nodejs.org) if missing — the SDLC server runs as a Node process and is required from the start |
| 3 | **`slalom-sdlc-copilot.zip`** from the latest release | Download from the [latest GitHub Release](https://github.com/Slalom/salesforce-devops/releases) — your delivery lead or TA can share the direct link |
| 4 | **Salesforce CLI (`sf`)** — only needed for `/build`, `/test`, `/release` | Run `sf --version`; install from [the Salesforce CLI page](https://developer.salesforce.com/tools/salesforcecli) if missing |

> **Just doing discovery or refinement?** You only strictly need items 1–3. The Salesforce CLI matters once you reach design/build.

---

## Step 1 — Install the pack

Download the zip, unzip it, and run the installer:

```bash
unzip slalom-sdlc-copilot.zip -d slalom-sdlc-copilot
cd slalom-sdlc-copilot
./install.sh
```

The installer runs at **user level** — it places files under `~/.copilot/`, so the agents are available across **every project** on your machine without any per-project setup.

### What the installer does

| Step | What happens |
|------|--------------|
| 1 | Copies the bundled MCP server to `~/.copilot/slalom-sdlc/server.js` |
| 2 | Installs the custom agent profiles to `~/.copilot/agents/slalom-*.agent.md` |
| 3 | Registers (or merges) the `slalom-sdlc` MCP entry in `~/.copilot/mcp-config.json` |

All steps are idempotent — re-running `./install.sh` upgrades in place, nothing is duplicated.

### Non-default Copilot home

If you've configured Copilot to use a different home directory:

```bash
COPILOT_HOME=/path/to/.copilot ./install.sh
```

### ✅ Check it worked

```bash
copilot
/agent slalom-about
```

You should see a help message describing the available SDLC commands and the active version. If `slalom-about` doesn't appear in the agent list, re-run `./install.sh` and confirm `~/.copilot/agents/slalom-*.agent.md` files exist.

---

## Step 2 — Open your project

Open a terminal session in the folder for your Salesforce project and launch the Copilot CLI:

```bash
cd /path/to/your/project
copilot
```

Everything the agents do is scoped to this folder — artifacts, standards, and config all land here.

> New or empty project? That's fine — `/init` (next step) scaffolds the standard structure for you.

---

## Step 3 — Run `/init` (project setup)

```
/agent slalom-init
```

The init agent runs an interactive setup interview. It will ask you a short sequence of questions in chat:

| Question group | What it asks | Typical answer |
|---|---|---|
| **Project** | Client / project name, where work items live | e.g. `Acme CRM`; **JIRA**, **Azure DevOps**, or **Local files only** — see [Ticket Sources](Ticket-Sources) |
| **Work item details** *(depends on above)* | JIRA key / site / email, or ADO org / project, or a local key prefix | e.g. `ACME` / `https://acme.atlassian.net` / your Atlassian email |
| **Delivery settings** | Phases in scope, sprint length, estimation approach, sandbox org alias, Apex coverage threshold | Usually all phases, `2` weeks, `85`% |
| **Workflow statuses** *(skipped for Local)* | Use defaults, or customise each status name | **Use defaults** unless your JIRA/ADO board uses different names |

If you're re-running `/init` on a project that's already configured, it will read your existing `.sdlc/config.json` and pre-fill everything — it's a reconfigure, not a restart.

When it finishes, the following files are created in your project:

```
.sdlc/config.json          ← your project settings (PM tool, statuses, org, paths)
.vscode/mcp.json           ← Salesforce DX + PM tool MCP config for VS Code / Copilot (if your team also uses it)
artifacts/                 ← discovery and story artefacts
devops/standards/          ← Slalom coding standards (Apex, LWC, Git, etc.)
```

✅ **Check it worked:** confirm `.sdlc/config.json` exists in your project root and shows your project name and chosen ticket source.

> **Commit these files** — they are shared across the team and should live in source control.

---

## Step 4 — Connect the org & PM tool

The agents talk to your Salesforce org and your ticket source through the **MCP server** bundled with the pack. This step is about authorising those connections.

### 4a. Salesforce DX (always required, from `/build` onward)

Authorise and default a Salesforce org **once per machine**:

```bash
sf org login web --alias acme-uat --set-default
```

This opens a browser, you log in, and `sf` remembers it as your default org. The SDLC agents use whichever org `sf` currently treats as default.

✅ **Check it worked:** run `sf org list` — confirm your org appears and is marked as default.

### 4b. JIRA / Atlassian (JIRA projects only)

If you chose **JIRA** in Step 3, no extra install is needed. The first time an agent calls a JIRA tool (typically during `/discover` or `/refine`), you'll be prompted to sign in to Atlassian in your browser and approve access.

✅ **Check it worked:** try asking in chat: *"find Jira issues assigned to me"* — you should see real issues, not an auth error.

### 4c. Azure DevOps (ADO projects only)

If you chose **Azure DevOps** in Step 3, the MCP server connects via `npx` (covered by Node.js already installed). The first time an agent calls an ADO tool, a browser window opens asking you to sign in with the Microsoft account that has access to your organisation.

✅ **Check it worked:** ask *"list my Azure DevOps projects"*.

### 4d. Local files only

Nothing to connect — no PM tool MCP was configured. Agents read and write directly under `artifacts/04 - Backlog/`. You still need the Salesforce CLI (4a) once you reach `/build`.

---

## Step 5 — Verify with a safe command

```
/agent slalom-about
```

If you get a friendly overview of the tool, its commands, and the active version — **you're ready**. 🎉

---

## Running the agents

Invoke any agent from inside the `copilot` CLI using `/agent <name>`:

| Agent | Phase | What it does |
|-------|-------|--------------|
| `slalom-about` | Any | Tool overview and command list |
| `slalom-init` | Setup | Set up or reconfigure a project |
| `slalom-discover` | DISCOVER | Map requirements, engagement hub, evidence-backed backlog |
| `slalom-refine` | Sprint -1 | Acceptance criteria, INVEST validation, effort estimate |
| `slalom-design` | Sprint -1 | Org discovery, solution design, PM-tool sub-tasks |
| `slalom-build` | Sprint | Apex/LWC scaffolding, deployment to sandbox |
| `slalom-test` | Sprint +1 | Test classes, Jest tests, coverage validation |
| `slalom-release` | Transition | Deployment runbook, handover checklist, PM-tool transitions |

**Typical sprint workflow:**

```
/agent slalom-discover    ← map requirements, create epics and stories
/agent slalom-refine      ← refine each story: AC, estimates, open questions
/agent slalom-design      ← technical design → solution-design.md
/agent slalom-build       ← scaffold, deploy, raise PR
/agent slalom-test        ← test coverage and validation
/agent slalom-release     ← release notes and deployment checklist
```

> When running phase agents (`refine`, `design`, `build`, etc.), provide your story key when the agent asks — e.g. `ACME-42` for JIRA, or `#42` for ADO.

---

## Keeping the pack up to date

When a new release is available, download the new zip and re-run the installer:

```bash
unzip slalom-sdlc-copilot-<new-version>.zip -d slalom-sdlc-copilot
cd slalom-sdlc-copilot
./install.sh
```

Because the agent instructions are built into the bundled server, **this single step updates both the tool and Slalom's latest delivery instructions together** — no separate sync step required.

---

## Uninstalling

```bash
rm ~/.copilot/agents/slalom-*.agent.md
rm -rf ~/.copilot/slalom-sdlc
```

Then open `~/.copilot/mcp-config.json` in a text editor and remove the `"slalom-sdlc"` entry from the `mcpServers` block.

---

## Next step

👉 Learn **[which agent to use for what](Agents-Guide)** — every command works the same way, just with `/agent slalom-<phase>` instead of `@slalom-sdlc /<phase>`.

Stuck? See the **[FAQ](User-FAQ)**.

---