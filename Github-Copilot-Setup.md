# GitHub Copilot App Setup — Install Slalom SDLC as a Plugin

> **Track B · Using the Tool.** A step-by-step, no-assumptions walkthrough for using Slalom SDLC from the **GitHub Copilot app** (or the `copilot` CLI). If you already followed the **[VS Code Setup](VS-Code-Setup-Guide)**, most of this will feel familiar — same agents, same `.sdlc/config.json`, different front door.

This is a **one-time setup** per machine (plus a quick `/init` per project). Now that it installs straight from the marketplace, setup takes **~5 minutes**.

> **VS Code / GitHub Copilot remains the primary, fully-supported way to run Slalom SDLC.** The Copilot app plugin is a supported alternative for teams that prefer it — same engine, same standards, same artifacts. If you're not sure which to use, the [VS Code Setup](VS-Code-Setup-Guide) is the default recommendation.

---

## Before you start — what you need

| # | Requirement | How to check / get it |
|---|---|---|
| 1 | **GitHub Copilot app** (desktop) with an active Copilot subscription | Open the app and sign in with your GitHub account. *(Prefer the terminal? The `copilot` CLI works too — check with `copilot --version`.)* |
| 2 | **Node.js 20+** | Run `node --version`; install the LTS from [nodejs.org](https://nodejs.org) if missing — the SDLC server runs as a Node process and is required from the start |
| 3 | **GitHub access to `Slalom/salesforce-devops`** | You need to be an org member **and** signed in to the Copilot app (or `copilot auth login` for the CLI). The marketplace install (Step 1) pulls the plugin from this repo — no zip download and no SSH key needed. |
| 4 | **Salesforce CLI (`sf`)** — only needed for `/build`, `/test`, `/release` | Run `sf --version`; install from [the Salesforce CLI page](https://developer.salesforce.com/tools/salesforcecli) if missing |

> **Just doing discovery or refinement?** You only strictly need items 1–3. The Salesforce CLI matters once you reach design/build.

---

## Step 1 — Install the plugin from the marketplace

You do this **once** — the plugin then works across every project, with no per-project setup. The easiest way is straight from the Copilot app UI; a terminal is not required.

### Recommended — GitHub Copilot app (no terminal)

1. **Open the GitHub Copilot app** and make sure you're signed in with your GitHub account (the one that has access to `Slalom/salesforce-devops`).
2. **Open Settings** — click your avatar / the gear icon and choose **Settings**.
3. **Go to Plugins** — select the **Plugins** tab in the settings panel. This lists any marketplaces you've added and the plugins available from them.
4. **Click Install** — this starts the add-a-plugin flow.
5. **Click "Add marketplace"** — you're telling Copilot where to find Slalom's plugins.
6. **Paste the GitHub URL** and confirm:

   ```
   https://github.com/Slalom/salesforce-devops
   ```

   Copilot reads the marketplace manifest committed at `.github/plugin/marketplace.json` on the repo's default branch and registers the **`slalom`** marketplace. *(If prompted to authorise access to the repo, approve it — that's the moment your GitHub access is checked.)*
7. **Enable the `slalom-sdlc` plugin** — it now appears in the Plugins list under the `slalom` marketplace. Toggle it **on** to install and activate it. Copilot registers the bundled MCP server automatically — nothing else to wire up.

That's it — the SDLC agents are now available in every project. Copilot keeps the plugin updated from the marketplace; you can also trigger an update from the same Plugins screen.

> **`Repository not found` or an authorisation prompt you can't complete?** That's a GitHub-access problem, not a plugin problem — confirm you're signed in with an account that can see `Slalom/salesforce-devops`, then retry the **Add marketplace** step.

> **The plugin's agents are _namespaced_ under the plugin name:** `slalom-sdlc:about`, `slalom-sdlc:init`, `slalom-sdlc:discover`, and so on. Use those ids everywhere this guide shows a command.

### ✅ Check it worked

Open the agent picker (type `/agent`, or use the agent menu in the composer) and confirm the **`slalom-sdlc:*`** agents are listed — then run:

```
/agent slalom-sdlc:about
```

You should see a help message describing the available SDLC commands and the active version.

---

### Alternative — Copilot CLI (terminal)

Prefer the terminal? The same install is two commands, from anywhere:

```bash
copilot plugin marketplace add Slalom/salesforce-devops
copilot plugin install slalom-sdlc@slalom
```

The first registers Slalom's marketplace (declared in this repo's `.github/plugin/marketplace.json`); the second installs the `slalom-sdlc` plugin. Both are **user-level**, so the agents are available across **every project** with no per-project setup.

> **`Repository not found` or an auth error?** Confirm `copilot auth login` and that your GitHub account can see `Slalom/salesforce-devops`, then re-run the two commands.


---

### Alternative — zip pack (manual / air-gapped)

If you can't reach the marketplace (offline or restricted network), install from the release zip instead. This installs the same agents **un-namespaced** (`slalom-about`, `slalom-init`, …) — everywhere this guide shows `slalom-sdlc:<name>`, drop the `sdlc:` prefix.

1. Download `slalom-sdlc-copilot.zip` from the [latest release](https://github.com/Slalom/salesforce-devops/releases).
2. Unzip and run the installer:

```bash
unzip slalom-sdlc-copilot.zip -d slalom-sdlc-copilot
cd slalom-sdlc-copilot
./install.sh
```

The installer runs at **user level** — it places files under `~/.copilot/`, so the agents are available across every project with no per-project setup.

| Step | What happens |
|------|--------------|
| 1 | Copies the bundled MCP server to `~/.copilot/slalom-sdlc/server.js` |
| 2 | Installs the custom agent profiles to `~/.copilot/agents/slalom-*.agent.md` |
| 3 | Registers (or merges) the `slalom-sdlc` MCP entry in `~/.copilot/mcp-config.json` |

All steps are idempotent — re-running `./install.sh` upgrades in place, nothing is duplicated. To install into a non-default Copilot home, set `COPILOT_HOME=/path/to/.copilot ./install.sh`.

---

## Step 2 — Open your project

Point Copilot at the folder for your Salesforce project — everything the agents do is scoped to this folder (artifacts, standards, and config all land here).

- **Copilot app:** open the project folder as your workspace / working directory in the app.
- **CLI:** open a terminal in the folder and launch Copilot:

  ```bash
  cd /path/to/your/project
  copilot
  ```

> New or empty project? That's fine — `/init` (next step) scaffolds the standard structure for you.

---

## Step 3 — Run `/init` (project setup)

```
/agent slalom-sdlc:init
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

The agents talk to your Salesforce org and your ticket source through the **MCP server** bundled with the plugin. This step is about authorising those connections.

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
/agent slalom-sdlc:about
```

If you get a friendly overview of the tool, its commands, and the active version — **you're ready**. 🎉

---

## Running the agents

Pick an agent from Copilot's agent menu (in the app), or type `/agent <name>` (in the CLI):

| Agent | Phase | What it does |
|-------|-------|--------------|
| `slalom-sdlc:about` | Any | Tool overview and command list |
| `slalom-sdlc:init` | Setup | Set up or reconfigure a project |
| `slalom-sdlc:discover` | DISCOVER | Map requirements, engagement hub, evidence-backed backlog |
| `slalom-sdlc:refine` | Sprint -1 | Acceptance criteria, INVEST validation, effort estimate |
| `slalom-sdlc:design` | Sprint -1 | Org discovery, solution design, PM-tool sub-tasks |
| `slalom-sdlc:build` | Sprint | Apex/LWC scaffolding, deployment to sandbox |
| `slalom-sdlc:test` | Sprint +1 | Test classes, Jest tests, coverage validation |
| `slalom-sdlc:release` | Transition | Deployment runbook, handover checklist, PM-tool transitions |

**Typical sprint workflow:**

```
/agent slalom-sdlc:discover    ← map requirements, create epics and stories
/agent slalom-sdlc:refine      ← refine each story: AC, estimates, open questions
/agent slalom-sdlc:design      ← technical design → solution-design.md
/agent slalom-sdlc:build       ← scaffold, deploy, raise PR
/agent slalom-sdlc:test        ← test coverage and validation
/agent slalom-sdlc:release     ← release notes and deployment checklist
```

> When running phase agents (`refine`, `design`, `build`, etc.), provide your story key when the agent asks — e.g. `ACME-42` for JIRA, or `#42` for ADO.

> **Installed via the zip pack instead?** The agents are un-namespaced — use `slalom-about`, `slalom-discover`, `slalom-refine`, and so on (drop the `sdlc:` prefix shown above).

---

## Keeping the plugin up to date

- **Copilot app:** open **Settings → Plugins**, find **`slalom-sdlc`**, and choose **Update** (the app also refreshes it from the marketplace automatically).
- **CLI:** `copilot plugin update slalom-sdlc`

Because the agent instructions are built into the bundled server, **updating the plugin updates both the tool and Slalom's latest delivery instructions together** — no separate sync step required.

> **Zip-pack install?** Download the newer `slalom-sdlc-copilot-<version>.zip`, unzip it, and re-run `./install.sh` — it upgrades in place.

---

## Uninstalling

- **Copilot app:** open **Settings → Plugins**, toggle **`slalom-sdlc`** off (or **Uninstall**), and remove the **`slalom`** marketplace if you no longer need it.
- **CLI:**

  ```bash
  copilot plugin uninstall slalom-sdlc
  copilot plugin marketplace remove slalom
  ```

> **Zip-pack install?** Remove it manually instead:
> ```bash
> rm ~/.copilot/agents/slalom-*.agent.md
> rm -rf ~/.copilot/slalom-sdlc
> ```
> Then open `~/.copilot/mcp-config.json` in a text editor and remove the `"slalom-sdlc"` entry from the `mcpServers` block.

---

## Next step

👉 Learn **[which agent to use for what](Agents-Guide)** — every command works the same way, just with `/agent slalom-sdlc:<phase>` instead of `@slalom-sdlc /<phase>`.

Stuck? See the **[FAQ](User-FAQ)**.
