# Release Runbook

> **Track B · Building the Tool.**

How to release `tools/slalom-sdlc` and how its version numbers work. Run everything from
`tools/slalom-sdlc/` unless noted.

## 0. Pre-flight

```bash
cd tools/slalom-sdlc
pnpm install
pnpm typecheck                 # must be green — the primary correctness gate
cd packages/core && npm test   # render tests: all templates × JIRA/ADO/LOCAL
cd ../..
```

If typecheck fails on a feature branch, see [Troubleshooting](Troubleshooting) (usually a rebase).

## 1. Releasing is tag-driven — there is no version to bump and no packaging script to run

Every release ships the same four assets together from a single tag: the VS Code extension
(`.vsix`), the standalone CLI binaries, the instruction bundle (`instructions.zip` +
`manifest.json`), and the Claude Code plugin. `.github/workflows/release.yml` does all of the
building and packaging.

1. Merge your changes into `main` as normal.
2. Decide the right version per the [conventions below](#2-what-to-bump--majorminorpatch-conventions), then tag the merged commit and push the tag:

```bash
git tag v1.2.3
git push origin v1.2.3
```

3. The workflow picks up the tag, verifies it's reachable from `main`, builds and typechecks every
   package, stamps `v1.2.3` into each package's `package.json` and `TOOL_VERSION` (only in the CI
   working tree — nothing is committed back to the repo), packages the VSIX / CLI binaries /
   instruction bundle / plugin, **republishes the `plugin-dist` branch**, and publishes the
   assets as one GitHub Release.
4. All consultants with the extension installed pick up new instructions within 24 hours
   automatically (see [Architecture Decisions → ADR-003](Architecture-Decisions)). Claude Code
   users get the update — plugin *and* instructions together — on their next
   `claude plugin update slalom-sdlc@slalom`. Anyone installing a fresh `.vsix` or CLI binary
   gets `v1.2.3` baked in.

> **`plugin-dist` is CI-owned.** It's a generated branch holding only the assembled plugin —
> never commit to it, merge it into `main`, or delete it. Deleting it breaks
> `claude plugin install`/`update` for everyone until the next release recreates it. See
> [Architecture Decisions → ADR-007](Architecture-Decisions).

If a release run fails for an infrastructure reason (not a code problem), re-run it without
re-tagging via **Actions → Release → Run workflow**, supplying the existing tag.

> Tags must look like `vX.Y.Z` (e.g. `v1.2.3`) and must point to a commit on `main` — the
> workflow rejects anything else.

**Every `package.json` in the workspace stays checked in at a fixed placeholder, `0.0.0`.** That's
not a "current version" — it's an intentionally-fake sentinel so a locally-built artifact can
never be mistaken for an official release. Never hand-edit it. **Version continuity lives
entirely in your tag history** — check `git tag -l` (or the repo's Releases page) before cutting a
new one, and bump from whatever the last real tag was.

> This repo's release history predates this scheme: earlier releases used an `instructions-v*`
> tag (e.g. `instructions-v0.5.0`) and only shipped the instruction bundle, with each package's
> version bumped and committed by hand. Those old tags stay as-is; the current workflow only
> triggers on the new `vX.Y.Z` pattern and continues the same numeric sequence (e.g. the release
> after `instructions-v0.5.0` was `v0.6.0`, not `v0.1.0`).

### Dry-running a release before merging

To validate the exact same pipeline against an unmerged commit (a feature branch, an open PR),
tag it with a semver pre-release suffix instead of a plain version:

```bash
git tag v1.3.0-rc.1
git push origin v1.3.0-rc.1
```

Any tag matching `vX.Y.Z-<suffix>` skips the "must be on main" check and runs the full pipeline,
publishing a real but **prerelease** GitHub Release (not marked "latest") — so it's never picked
up by the extension's background sync or by anyone grabbing "latest". For the same reason it
**skips republishing `plugin-dist`** — the plugin is assembled and verified, but a dry run must
never become what Claude Code users install. These tags don't count against the numeric
sequence; the next *real* release still picks up from the last plain `vX.Y.Z` tag.

## 2. What to bump — MAJOR.MINOR.PATCH conventions

The version is a promise about the tool's **public surface**: `.sdlc/config.json` schema, the
scaffolded `artifacts/` layout, phase commands and their menus, CLI flags, and MCP tool
signatures. Judge every release against that surface, not against lines-of-code changed.

| Tier | Bump when… | Examples |
|------|------------|----------|
| **MAJOR** | An existing project or integration breaks — someone must edit config, migrate files, or relearn a command to keep working | Rename/remove a `config.json` field; remove or rename a phase command; change an MCP tool signature; a scaffold/path change with no migration path for already-scaffolded projects |
| **MINOR** | New capability, backward-compatible — existing projects keep working untouched | A new sub-command or menu option (e.g. `data-dictionary`); a new optional config field with a sensible default; a new CLI flag; additive template behavior |
| **PATCH** | Fix or polish, no interface change | Prompt wording fixes; bug fixes; typo corrections in an instruction; a purely mechanical, scaffold-only path change with no behavioral effect |

**While the tool is pre-1.0 (`0.y.z`):** there is no stability guarantee — by SemVer convention,
any `0.y` release is allowed to include a breaking change. To keep that honest without freezing
progress, this repo treats `0.y.z` as:

- **MINOR (`0.y.0`)** — "may include a breaking change" (per the MAJOR criteria above), called
  out explicitly in the release notes.
- **PATCH (`0.y.z`)** — "safe, no breaking change."

Don't cut `v1.0.0` by accident. Do it deliberately, once `.sdlc/config.json`'s schema and the set
of phase commands are stable enough to promise "no breaking change without a major bump" going
forward.

**Keep two things separate from the product version:**
- `manifest.json`'s `schemaVersion` field (currently `"1"`) versions the **instructions-sync
  protocol** between the extension and the instruction bundle — bump it only if the bundle's
  *format or validation* changes, never for content changes. Conflating it with the product
  version risks breaking older extensions' auto-sync.
- Pre-release dry-run tags (`vX.Y.Z-rc.N`) validate the pipeline and don't count against the
  sequence — see above.

## 3. Which artifacts does my change require?

The release workflow always builds and publishes all four assets together, but knowing which
ones actually changed helps you sanity-check a release and write accurate release notes:

| Change touches… | VSIX changes | CLI binaries change | Instructions bundle changes | Plugin changes |
|---|:---:|:---:|:---:|:---:|
| `packages/vscode/**` only | ✅ | — | — | — |
| `packages/core/**` | ✅ | ✅ | if templates/instructions changed | ✅ |
| `packages/cli/**` | — | ✅ | — | — |
| `packages/mcp/**` | — | — | — | ✅ |
| `plugin/**` (manifest, slash commands) | — | — | — | ✅ |
| `devops/instructions/*.md` or phase templates | ✅ | ✅ | ✅ | ✅ |
| `.github/prompts/**` (Copilot markdown) | — | — | — (read from repo at runtime) | — |

> **Front-end asymmetry:** only the VS Code extension performs the daily instructions sync, and
> only the CLI never syncs at all — it runs whatever was bundled at its last build, so a fix
> under `devops/instructions/` or the templates reaches CLI users only at their **next** release.
> The Claude Code plugin sits in between: no background sync, but `claude plugin update` picks
> up the same fix immediately, because the plugin's server bundle is rebuilt with current
> templates on every release. See [Architecture Decisions](Architecture-Decisions).

## Salesforce deployment (client delivery side)

```bash
sf project deploy start --source-dir force-app/
sf apex run test --test-level RunLocalTests --result-format human
```

Bitbucket CI tiers live in `pipeline-scripts/` (`bronze/`, `silver/`, `gold/`).
