# Slalom Otto — Wiki

Welcome to the knowledge hub for **Slalom Otto**: the AI-assisted delivery tool that runs a full Salesforce project lifecycle — discovery, refinement, design, build, test, and release — from inside **VS Code / GitHub Copilot** (primary, fully-supported) or **Claude Code** (supported alternative, installed as a plugin).

> 🔀 **Used this tool as "Slalom SDLC"?** It was renamed to **Slalom Otto** at v1.0.0. See **[Migrating from Slalom SDLC](Migrating-from-Slalom-SDLC)** — VS Code users just click *Install Update* and switch to `@otto`; other surfaces need a one-time reinstall.

This Wiki is split into **two tracks**. Pick the one that matches what you're here to do.

---

## 🧑‍💼 Track A — Using the Tool

For consultants, BAs, functional leads, testers, and anyone **delivering a project with the agents**. No deep coding knowledge required.

| Start here | What you'll learn |
|---|---|
| **[Overview](Overview)** | What Slalom Otto is, who it's for, and how the phases fit together |
| **[VS Code Setup](VS-Code-Setup-Guide)** | Step-by-step install & first-run for the **VS Code + GitHub Copilot extension** (written for non-developers) |
| **[Claude Code Setup](Claude-Code-Setup)** | Step-by-step install & first-run in **Claude Code** — installed as a plugin, not a VSIX |
| **[GitHub SSH Access Setup](GitHub-SSH-Setup)** | One-time SSH key setup so Claude Code can clone Slalom's private plugin marketplace — written for non-developers |
| **[Github Copilot Setup](Github-Copilot-Setup)** | Step-by-step install & first-run in **Github Copilot App** — installed as a plugin, not a VSIX |
| **[The Agents & When to Use Each](Agents-Guide)** | What every command does, when to reach for it, and what it produces — with a [dedicated deep-dive page](Agent-Discover) per agent |
| **[Choosing Your Ticket Source](Ticket-Sources)** | JIRA, Azure DevOps, or **Local files only** — and how each behaves |
| **[Workflows & Recipes](Workflows-and-Recipes)** | The typical sprint flow plus common "how do I…" recipes |
| **[FAQ](User-FAQ)** | Plain-language answers and quick fixes |

**Never used it before?** Go **[Overview](Overview) → [Setup Guide](VS-Code-Setup-Guide) → [The Agents](Agents-Guide)** in order.

---

## 🛠️ Track B — Building & Maintaining the Tool

For engineers working on the `otto` product itself (the pnpm/TypeScript monorepo in `tools/otto/`).

| Page | What it covers |
|---|---|
| **[Contributing & Maintaining](Getting-Started)** | Dev loop, architecture, debugging the extension/MCP, conventions |
| **[Spec-Driven Development](Spec-Driven-Development)** | How every Otto feature and bug is built with GitHub Spec Kit — workflow, commands, worked examples |
| **[Architecture Decisions](Architecture-Decisions)** | Lightweight ADRs explaining key design choices |
| **[Release Runbook](Release-Runbook)** | Building/packaging the VSIX, CLI binaries, instruction bundle |
| **[Developer Troubleshooting](Troubleshooting)** | Build/typecheck/packaging errors and fixes |

---

## 📖 Shared reference

- **[Glossary](Glossary)** — phases, personas, statuses, and terms used across both tracks.

---

## ⚠️ Important — this Wiki is for humans, not agents

The AI agents read their rules from files **in the code repo** — `AGENTS.md`, `.github/copilot-instructions.md`, `devops/standards/*.md`, and `.github/prompts/**`. Those are normative and version-locked to the code. **Don't copy agent rules or coding standards into this Wiki** — link to the repo instead. Use the Wiki for living, human-facing guidance (onboarding, adoption, runbooks, decisions).
