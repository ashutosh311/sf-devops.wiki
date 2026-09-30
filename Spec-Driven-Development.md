# Spec-Driven Development (GitHub Spec Kit)

How we build and maintain **Otto itself**: every feature and bug fix starts from a written,
reviewed specification, and the AI agent builds against it. We don't build from an open-ended chat prompt ("vibe coding").

> **Track B only.** This page is for people changing the Otto product (`tools/otto/`).
> Salesforce delivery work on client projects uses Otto's own `/refine` → `/design` → `/build`
> agents. See [The Agents](Agents-Guide). The normative rules live in the repo:
> [`tools/otto/CONTRIBUTING.md`](https://github.com/Slalom/salesforce-devops/blob/main/tools/otto/CONTRIBUTING.md)
> and the constitution at `tools/otto/.specify/memory/constitution.md`. If this page and the
> repo ever disagree, the repo wins.

---

## 1. What is GitHub Spec Kit?

[GitHub Spec Kit](https://github.com/github/spec-kit) is an open-source toolkit that gives AI
coding agents (GitHub Copilot, Claude Code, …) a **structured process** and **templates**. It
has two parts:

| Part | What it is |
|---|---|
| **`specify` CLI** | A small Python tool you run in a terminal. It installs and upgrades the Spec Kit files in the repo, and adds extensions. You rarely need it after setup. |
| **`/speckit-*` skills** | Commands you type **in your agent's chat**. Each one does a single step (write the spec, plan, break into tasks, implement, check) and writes a Markdown file you review before the next step. |

The core idea: **decide *what* and *why* before *how*, write it down, and have the agent
build and check against what was written.**

### Why we use it for Otto

- **Intent is written down.** Requirements live in versioned files reviewed alongside the code,
  not in a chat history that disappears.
- **Ambiguity is caught early.** `/speckit-clarify` and `/speckit-analyze` catch gaps *before*
  code is written, which cuts down on "second-round PR review" rework.
- **Otto's rules are enforced.** Every plan is checked against Otto's **constitution**: core
  holds the logic, every surface and PM mode is considered, IP protection, generated files are
  never hand-edited, and the quality gates pass.
- **Everyone works the same way,** regardless of which agent or model they use.
- **It's how we learn.** We use the approach on our own product before recommending
  spec-driven practices to clients.

---

## 2. Key concepts

| Concept | Meaning |
|---|---|
| **Constitution** | The project's non-negotiable principles. For Otto: `tools/otto/.specify/memory/constitution.md`. Plans must pass its *Constitution Check*. |
| **Spec** (`spec.md`) | *What* and *why*: user stories, acceptance scenarios, requirements, success criteria. No technical design. |
| **Plan** (`plan.md`) | *How*: technical approach, files and packages touched, constitution check, research notes. |
| **Tasks** (`tasks.md`) | Ordered, checkable implementation steps (`T001`, `T002`, …) derived from the plan. |
| **Converge** | Compares the code with the spec, plan and tasks, and adds any missing work as new tasks. Repeat implement → converge until it reports **Converged**. |
| **Bug report** | A separate, lighter process: `assessment.md` → `fix.md` → `test.md`. |

---

## 3. Where everything lives

```mermaid
flowchart LR
  I["GitHub Issue<br/>(backlog item)"] --> S["tools/otto/specs/NNN-name/<br/>spec → plan → tasks"]
  S --> C["Code + tests<br/>(tools/otto/packages/…)"]
  C --> D[("Living docs<br/>DESIGN.md · DESIGN-mcp.md · README")]
  C --> PR["PR: spec + code together<br/>Closes #N"]
  PR --> R["GitHub Release vX.Y.Z"]
```

| What | Where | Lifespan |
|---|---|---|
| **Backlog / requirements** | [GitHub Issues](https://github.com/Slalom/salesforce-devops/issues), raised with the *Otto — feature / enhancement* or *Otto — bug report* forms | Closed by the PR that delivers it |
| **Principles** | `tools/otto/.specify/memory/constitution.md` | Living, versioned, amended by PR |
| **Feature spec, plan, tasks** | `tools/otto/specs/NNN-short-name/` | **Change record**, frozen after merge |
| **Bug reports** | `tools/otto/.specify/bugs/<slug>/` | Change record |
| **How Otto works *today*** | `tools/otto/DESIGN.md`, `DESIGN-mcp.md`, `README.md` | **Living source of truth**, updated in the same PR as the change |
| **Spec Kit skills** | `tools/otto/.github/skills/` (Copilot), `tools/otto/.claude/skills/` (Claude Code) | Managed by the `specify` CLI |

> **Specs are change records, not documentation.** A spec explains *one change* at *one
> point in time*. If a later feature supersedes it, the old spec is not edited; the new feature gets
> its own folder. To understand how Otto works now, read `DESIGN.md` / `DESIGN-mcp.md`, which
> every feature must keep up to date.

---

## 4. One-time setup

1. Install the tooling (Node 20+, pnpm 9+, Python 3.11+, and [uv](https://docs.astral.sh/uv/)):

   ```bash
   uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v1.0.13
   specify version        # should report 1.0.13
   ```

2. That's it. The Spec Kit project files are already committed in `tools/otto/`.

3. **Launch your agent from `tools/otto/`.** The skills look for `.specify/` in the project
   root, and the Spec Kit project is rooted at `tools/otto/`, not the repo root:

   | Agent | How |
   |---|---|
   | Copilot CLI / Claude Code | `cd tools/otto` then `copilot` or `claude` |
   | VS Code Copilot | Open `tools/otto` as the workspace folder, or add `tools/otto/.github/skills` to the `chat.agentSkillsLocations` setting |
   | GitHub Copilot app | Start a session whose working folder is `tools/otto` |

   Type `/speckit` in the chat. If the commands don't autocomplete, you're in the wrong folder.

---

## 5. Worked example: a feature

We'll use a real backlog item:
**[#86: Make PM-tool status transitions configurable (auto / confirm / off)](https://github.com/Slalom/salesforce-devops/issues/86)**.
Today the Refine, Design, Build and Test agents move JIRA/ADO items between statuses without
asking; some teams want to be asked first, or to have status left alone.

> The outputs below are **illustrative**: they show the *shape* of what each step produces,
> not the final design of #86.

### Step 0 — Issue and branch

The issue already exists (raised with the feature form). Create the branch:

```bash
git switch -c feat/GH-86-configurable-status-transitions
cd tools/otto && copilot          # or: claude
```

### Step 1 — `/speckit-specify` — what and why

```text
/speckit-specify GH #86: Let teams choose whether Otto agents change JIRA/ADO status
automatically, ask for confirmation before each change, or never change status. Default must
keep today's behaviour. Applies to Refine, Design, Build and Test transitions.
```

The agent creates `specs/001-configurable-status-transitions/spec.md` from **Otto's spec
template**, which requires:

- **GitHub Issue** `#86` and **Release Impact**: here likely **MINOR** (new optional config
  field with a backward-compatible default).
- **User stories with acceptance scenarios**, e.g.
  *Given `statusTransitions = confirm`, When Refine finishes a story, Then the agent shows the
  current and target status and waits for yes; "no" skips only that transition.*
- **Otto Surface Impact**: VS Code, Claude plugin, Copilot pack, CLI (the `/init` question);
  JIRA and ADO in scope; **LOCAL** out of scope because it never transitions status.
- **Public surface changes**: new optional `.otto/config.json` field (no migration needed).
- **Phase boundaries**: confirms only Test `execute` may still move a story to Done.
- **Verification approach**: render-test assertions for every mode × PM tool, plus a manual
  scenario per surface.

It also writes `checklists/requirements.md`, a self-check that the spec is testable and
free of implementation detail. **Review `spec.md` now.** This is the cheapest point to change
direction.

### Step 2 — `/speckit-clarify` — remove ambiguity (recommended)

```text
/speckit-clarify
```

The agent asks up to five targeted questions and writes the answers back into the spec, e.g.:

- *In a batch refine of 10 stories with `confirm`, ask once per story or once for the batch?* →
  once per story.
- *If a transition is declined, what does a re-run see?* → the old status; the summary lists
  items needing a manual move.

### Step 3 — `/speckit-plan` — how

```text
/speckit-plan Implement in @otto/core (schema, engine, templates, /init question) and expose
via the MCP otto_scaffold tool. No new dependencies.
```

Produces `plan.md` (plus `research.md` if needed). Key sections:

- **Technical context:** which packages and files are touched: `schema.ts`, `engine.ts`,
  `questions.ts`, `config-builder.ts`, the refine, design, build and test templates, and
  `mcp/src/tools.ts`.
- **Constitution Check:** e.g. *Principle I: logic in core ✅, config built only via
  `buildOttoConfig` ✅*; *Principle III: no template text leaves the bundle ✅*;
  *Principle V: render tests added for 3 modes × JIRA/ADO ✅*.
- **Complexity tracking:** only filled in if a principle has to be bent, with a justification.

### Step 4 — `/speckit-tasks` — break it down

```text
/speckit-tasks
```

Produces `tasks.md`, ordered by dependency and grouped by user story, e.g.:

```markdown
- [ ] T001 Add StatusTransitionModeSchema + workflow.statusTransitions in packages/core/src/schema.ts
- [ ] T002 Add resolveStatusTransitions() defaulting to "auto"
- [ ] T003 [P] Add statusTransitions question to QUESTIONS (when pmTool !== LOCAL)
- [ ] T004 Pass transitionPolicy fragment from engine.ts to templates
- [ ] T005 [P] Render tests: 3 modes × JIRA/ADO; existing invariants still pass
…
```

`[P]` marks tasks that can run in parallel.

### Step 5 — `/speckit-analyze` — consistency gate (recommended)

```text
/speckit-analyze
```

A **read-only** report comparing spec ↔ plan ↔ tasks ↔ constitution: requirements with no
task, tasks with no requirement, contradictions, constitution violations. Fix anything
flagged **before** implementing.

*(Optional for large features: `/speckit-github-taskstoissues` creates a GitHub issue per task.)*

### Step 6 — `/speckit-implement` — build

```text
/speckit-implement
```

The agent works through `tasks.md` in order, ticking tasks off. **Review the code diff and the
artifact diff together**, the same way you'd review a colleague's PR.

### Step 7 — `/speckit-converge` — are we done?

```text
/speckit-converge
```

Checks the code against the spec, plan and tasks. If anything is missing, e.g. *"FR-007:
summary must list items needing a manual status move — not implemented"*, it **appends new
tasks**. Run `/speckit-implement` → `/speckit-converge` again until it reports **Converged**.

### Step 8 — Quality gates, living docs, PR

From `tools/otto/`:

```bash
pnpm -r build && pnpm -r typecheck
cd packages/core && npm test && cd ../..
```

Then:

1. **Update the living docs** where behaviour changed: here, the config note in `README.md`,
   and `DESIGN.md` if the architecture changed.
2. Set the spec's **Status** to `Delivered`.
3. Commit, e.g. `feat(otto): add configurable status transitions`, and raise a PR. The
   PR template asks for the issue (`Closes #86`), the spec folder, release impact and the
   quality-gate checklist. **The spec and the code go in the same PR.**

---

## 6. Worked example: a bug

Bugs use a lighter, three-step process from Spec Kit's `bug` extension. Example:
**[#82: `/init` times out during status mapping (MCP elicitation 60s limit)](https://github.com/Slalom/salesforce-devops/issues/82)**.

```bash
git switch -c fix/GH-82-init-elicitation-timeout
cd tools/otto && claude            # or: copilot
```

### Step 1 — `/speckit-bug-assess`

```text
/speckit-bug-assess https://github.com/Slalom/salesforce-devops/issues/82 slug=init-elicitation-timeout
```

Writes `.specify/bugs/init-elicitation-timeout/assessment.md`: is it a real bug, how to
reproduce it, the suspected root cause, severity, and a proposed fix. Here it would trace
`askForm()` in `packages/mcp/src/elicit.ts` calling `elicitInput()` with no timeout, so it
inherits the MCP SDK's 60-second default. It would propose an explicit, generous timeout, and
note that VS Code isn't affected and that plugin users get the fix only after a release.
**Review the assessment before fixing.**

### Step 2 — `/speckit-bug-fix`

```text
/speckit-bug-fix slug=init-elicitation-timeout
```

Applies **only** the assessed remediation and records exactly what changed in `fix.md`.

### Step 3 — `/speckit-bug-test`

```text
/speckit-bug-test slug=init-elicitation-timeout
```

Re-runs the reproduction and any added tests, and records a verdict in `test.md`:
**verified**, **partial**, or **failed**. Only *verified* counts as done.

Then run the quality gates, commit (`fix(mcp): extend /init elicitation timeout`), and raise a PR
with the `.specify/bugs/<slug>/` folder included.

> If the assessment concludes the "bug" is really **missing behaviour**, stop and switch to
> the feature workflow.

---

## 7. When you don't need a spec

**Exempt** (an issue is still recommended): typo or docs-only changes, dependency bumps with no
code change, and CI-only tweaks. Write `Exempt — <reason>` in the PR's *Spec / bug report*
section. **When in doubt, write a spec.** A small spec takes minutes.

---

## 8. Command cheat sheet

| Command | Step | Output | Required? |
|---|---|---|---|
| `/speckit-specify` | What and why | `spec.md`, `checklists/requirements.md` | ✅ |
| `/speckit-clarify` | Resolve ambiguity | Updates `spec.md` | Recommended |
| `/speckit-plan` | How | `plan.md` (+ `research.md`, `contracts/`) | ✅ |
| `/speckit-checklist` | Extra requirements quality check | `checklists/*.md` | Optional |
| `/speckit-tasks` | Break down | `tasks.md` | ✅ |
| `/speckit-analyze` | Consistency + constitution | Report (read-only) | Recommended |
| `/speckit-github-taskstoissues` | Tasks → GitHub issues | Issues | Optional |
| `/speckit-implement` | Build | Code; ticks tasks | ✅ |
| `/speckit-converge` | Gap check | Appends tasks until **Converged** | ✅ |
| `/speckit-bug-assess` → `-fix` → `-test` | Bug workflow | `assessment.md`, `fix.md`, `test.md` | ✅ for bugs |
| `/speckit-constitution` | Amend principles (own PR) | `constitution.md` | Rare |

---

## 9. Tips and troubleshooting

- **`/speckit-*` commands don't appear:** you're not in `tools/otto/`. See §4.
- **Review every step.** Skills are designed to be run **one at a time** with human review in
  between. Don't chain them blindly.
- **Keep specs about *what*, plans about *how*.** If `spec.md` mentions file names or
  TypeScript types, move that to the plan.
- **Prompt-template behaviour is hard to unit-test.** Put manual verification scenarios in the
  spec (surface, PM mode, expected agent behaviour) and record the results in the PR.
- **`specify integration status` shows `error unsafe-multi-install … copilot`:** this is expected.
  We run Copilot and Claude side by side in *skills* mode, which don't overlap. Investigate any
  *other* finding.
- **Changing the constitution or templates:** see *Maintaining Spec Kit* in
  [`CONTRIBUTING.md`](https://github.com/Slalom/salesforce-devops/blob/main/tools/otto/CONTRIBUTING.md#8-maintaining-spec-kit).
  Customise via `.specify/templates/overrides/`, never by editing the core templates.

See also: [ADR-010: Otto is developed spec-first with GitHub Spec Kit](Architecture-Decisions#adr-010--otto-is-developed-spec-first-with-github-spec-kit).
