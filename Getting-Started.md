# Getting Started

Day-1 orientation for developers and consultants joining a project on this repo.

## 1. Clone and install hooks

```bash
git clone git@github.com:Slalom/salesforce-devops.git
cd salesforce-devops
sh devops/scripts/install-hooks.sh   # registers .hooks/ via core.hooksPath — run once
```

The pre-commit hook blocks `System.debug` and trigger-file logic; the commit-msg hook
validates Conventional Commits and warns if there is no JIRA/PM reference.

## 2. Authenticate a Salesforce org

```bash
sf org login web --alias my-org --set-default
```

## 3. Common Salesforce commands

```bash
sf project deploy start --source-dir force-app/                     # deploy metadata
sf apex run test --test-level RunLocalTests --result-format human   # Apex tests
npm run test:unit                                                   # LWC JEST tests
npm run lint        # ESLint
npm run lintFix     # ESLint autofix
```

## 4. Build the SDLC tooling (`tools/slalom-sdlc/`)

```bash
cd tools/slalom-sdlc
pnpm install
pnpm build        # builds all packages (core → mcp/vscode/cli)
pnpm typecheck    # tsc --noEmit across all packages — this is the correctness gate
```

> There is **no automated test suite** in `tools/slalom-sdlc` — `pnpm typecheck` is the
> gate. Always run it after editing `packages/core`, since `vscode`, `mcp`, and `cli`
> all depend on it via `workspace:*`.

Package a single front end:

```bash
cd packages/vscode && pnpm package   # → slalom-sdlc-x.x.x.vsix (install in VS Code)
cd packages/cli    && pnpm package   # → native binaries (macOS/Windows/Linux)
```

## 5. Run the SDLC agents

In VS Code with GitHub Copilot, use the chat participant **`@slalom-sdlc`** and invoke
phases with `#sdlc/<phase>`:

```
#sdlc/init  →  #sdlc/discover  →  #sdlc/refine  →  #sdlc/design  →  #sdlc/build  →  #sdlc/test  →  #sdlc/release
```

Each phase has an entry and exit gate driven by the story's status in the PM tool.
See the phase table in `AGENTS.md` and the [Glossary](Glossary) for the full flow.

## 6. Before you write any Apex

Verify the framework classes exist in `force-app/main/default/classes/`
(`TriggerHandler`, `TriggerSettingSelector`, `Logger`, `UnitOfWork`, `StubBuilder`) and the
supporting metadata (`TriggerConfiguration__mdt`). If missing, generate them first from the
patterns in `devops/standards/apex.md`. **Read the relevant `devops/standards/*.md` before
generating any code.**

## Next steps

- Hitting an error? → [Troubleshooting](Troubleshooting)
- Shipping a release? → [Release Runbook](Release-Runbook)
