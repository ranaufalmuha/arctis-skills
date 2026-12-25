# Arctis Architecture

[![Version](https://img.shields.io/badge/version-1.1.0-blue)](.claude-plugin/plugin.json)
[![Skills](https://img.shields.io/badge/skills-5-informational)](skills/architecture)
[![Executable validators](https://img.shields.io/badge/executable%20validators-2-success)](skills/architecture)
[![Bundled dependencies](https://img.shields.io/badge/bundled-pstack%20%2B%20ecc-purple)](#bundled-dependencies-claude-code)
[![License](https://img.shields.io/badge/license-MIT-green)](.claude-plugin/plugin.json)

**Structure your code. Enforce your rules.**

Arctis is a plugin for Codex and Claude Code that applies consistent frontend, backend, game, and smart contract architecture across projects. It includes five skills: `frontend`, `backend`, `game`, `contracts`, and `monorepo`.

| Skill | Use it for |
| --- | --- |
| `frontend` | Framework-aware React, Next.js, Vue, Nuxt, SvelteKit, and Angular architecture; Vite/Tauri use the hosted framework adapter |
| `backend` | TypeScript backend implementation, refactoring, and review, especially Hono APIs with explicit module and layer boundaries |
| `game` | Game implementation, refactoring, and review with Unity, Godot, Unreal Engine, Bevy, or an explicit mapping for another engine |
| `contracts` | EVM, SVM/Solana, and Stellar contract layout: chain-first build roots, product-owned contract folders, generic shared code, mirrored tests |
| `monorepo` | Coordination of architecture work across applications and shared packages |

## At a glance

| Metric | Count |
| --- | --- |
| Architecture skills | 5 |
| Reference documents | 38 |
| Executable validators | 2 (frontend, backend) |
| Validator tests | 26 |
| Bundled Claude Code dependencies | 2 (`pstack`, `ecc`) |
| Supported harnesses | Claude Code, Codex |

```mermaid
pie showData
  title Reference documents by skill
  "Frontend" : 16
  "Game" : 13
  "Backend" : 6
  "Contracts" : 3
```

## Installation

Choose the commands for your agent. Both install the same `frontend`, `backend`, `game`, `contracts`, and `monorepo` skills; Claude Code also installs the `pstack` and `ecc` dependencies. To install only one skill, use manual installation below.

### Claude Code

Run these commands in your terminal:

```sh
claude plugin marketplace add ranaufalmuha/arctis-skills
claude plugin install arctis@arctis-skills
```

Inside a Claude Code session, the equivalent commands are `/plugin marketplace add ranaufalmuha/arctis-skills` and `/plugin install arctis@arctis-skills`. Start a new session, then use `/skills` to check the installation or `/arctis:frontend` to invoke a skill. Choose the `user` or `project` scope during installation as appropriate.

Installing `arctis` on Claude Code also installs and enables its declared dependencies: `pstack` and `ecc`. See [Bundled dependencies](#bundled-dependencies-claude-code).

### Codex

Run these commands in your terminal:

```sh
codex plugin marketplace add ranaufalmuha/arctis-skills
codex plugin add arctis@arctis-skills
```

Inside a Codex session, the equivalent commands are `/plugin marketplace add ranaufalmuha/arctis-skills` and `/plugin add arctis@arctis-skills`. Start a new session, then use `/skills` to check the installation or ask it to use the `frontend`, `backend`, `game`, `contracts`, or `monorepo` skill for the relevant task. Choose the `user` or `project` scope during installation as appropriate. Codex does not auto-install companion plugins; install pstack and ecc from their own marketplaces if you want the same bundled workflow.

## Bundled dependencies (Claude Code)

The `arctis` plugin declares two dependencies in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json), resolved through entries in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json). Installing or enabling `arctis` installs and enables both at the same scope.

| Dependency | What it adds | Upstream |
| --- | --- | --- |
| `pstack` | Rigorous agent workflows, verification principles, and subagents (`poteto-mode`, `prove-it-works`, and more) | [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack) |
| `ecc` | Engineering skills, agents, and hooks | [affaan-m/ECC](https://github.com/affaan-m/ECC) |

Run `/pstack:setup-pstack` once if you want to pick pstack's model roles. Disable a dependency only if you accept losing that companion workflow; `claude plugin prune` removes auto-installed dependencies that are no longer needed.

```mermaid
flowchart TD
  Install["claude plugin install arctis@arctis-skills"] --> Arctis["arctis"]
  Install --> Pstack["pstack"]
  Install --> ECC["ecc"]
  Arctis --> FE["frontend + validator"]
  Arctis --> BE["backend + validator"]
  Arctis --> Game["game"]
  Arctis --> Contracts["contracts"]
  Arctis --> Mono["monorepo"]
  Pstack -.->|upstream| CursorPlugins["cursor/plugins"]
  ECC -.->|upstream| EccRepo["affaan-m/ECC"]
```

## Manual installation

To use the skills without a plugin, copy each entire leaf skill directory, including its references and validator assets, into your agent's skill directory.

Exclude any local `node_modules` when copying, then run `npm ci` inside each validator skill directory to install the pinned dependency.

### Claude Code (project scope)

```sh
mkdir -p /path/to/project/.claude/skills
cp -R skills/architecture/frontend skills/architecture/backend skills/architecture/game skills/architecture/contracts skills/architecture/monorepo \
  /path/to/project/.claude/skills/
```

### Claude Code (user scope)

```sh
mkdir -p ~/.claude/skills
cp -R skills/architecture/frontend skills/architecture/backend skills/architecture/game skills/architecture/contracts skills/architecture/monorepo \
  ~/.claude/skills/
```

After copying, restart Claude Code and run `/skills` to verify the skills loaded.

### Codex (project scope)

Codex uses `.agents/skills/` instead of `.claude/skills/`:

```sh
mkdir -p /path/to/project/.agents/skills
cp -R skills/architecture/frontend skills/architecture/backend skills/architecture/game skills/architecture/contracts skills/architecture/monorepo \
  /path/to/project/.agents/skills/
```

For user scope, copy the same directories into `~/.agents/skills/`. See the [Codex skills documentation](https://developers.openai.com/codex/skills) for supported locations.

## Architecture validators

The `frontend` and `backend` skills include optional static architecture validators for local checks and CI. They require Node.js 20 or newer and their pinned TypeScript dependency. After copying a skill manually, or when its installed plugin path is known, follow its enforcement guide to install dependencies and run it against each supported application (frontend coverage is React SPA/Next.js only):

- [Frontend enforcement](skills/architecture/frontend/references/enforcement.md)
- [Backend enforcement](skills/architecture/backend/references/enforcement.md)

## Repository layout

```text
arctis-skills/
├── .agents/plugins/marketplace.json      # Codex marketplace
├── .claude-plugin/                        # Claude Code plugin, marketplace, bundled deps
├── .codex-plugin/plugin.json              # Codex plugin
├── skills/architecture/
│   ├── frontend/                          # Skill, references, validator, tests
│   ├── backend/                           # Skill, references, validator, tests
│   ├── game/                              # Skill and engine-specific references
│   ├── contracts/                         # Chain-first smart contract layout skill
│   └── monorepo/SKILL.md
├── templates/AGENTS.md
├── AGENTS.md
└── README.md
```

## What each skill enforces

- **Frontend (SPA profile)**: every `src/` contains exactly `pages/`, `feat/`, and `shared/`. Pages compose, features own behavior, and shared stays feature-agnostic. Dependencies flow `pages → feat → shared` with no cross-feature, reverse, or circular imports.
- **Backend**: every module owns `api/`, `schemas/`, `services/`, and `repositories/`. Dependencies flow inward to `db/generated`; cross-module imports, reverse-layer imports, direct persistence access from API/services, and circular dependencies fail validation.
- **Game**: composition connects, features own gameplay and state, and shared provides primitives. Map those roles onto native engine layouts; declared public cross-feature contracts are allowed, internal access and cyclic module dependencies are not.
- **Contracts**: chain-first build roots (`contracts/evm`, `contracts/svm`, `contracts/stellar`), product-owned folders inside each root, `shared/` only for code imported by at least two products, and tests mirroring the owner.
- **Monorepo**: coordinate the frontend, backend, game, and contracts skills per application without prescribing a monorepo tool or directory layout.

Each skill is independently usable. The monorepo skill coordinates them; it does not replace the domain skills.

## Frontend framework adapters

Frontend mirrors the game skill's engine-adapter approach: one common ownership policy with [framework-specific mappings](skills/architecture/frontend/references/structure.md). Official conventions come first; adapters distinguish Arctis choices from framework requirements. Vite is tooling, not a UI framework. Read only the selected framework's reference.

The bundled validator covers React SPA and Next.js profiles. Vue, Nuxt, SvelteKit, and Angular currently have documented mappings and native-tool/manual-review workflows, not executable architecture validators. Test placement follows each adapter; Angular allows colocated tests.

## Game architecture

The `game` skill is one independently installable folder. Read its [entrypoint](skills/architecture/game/SKILL.md), [common structure](skills/architecture/game/references/structure.md), and only the matching adapter: [Unity](skills/architecture/game/references/engines/unity.md), [Godot](skills/architecture/game/references/engines/godot.md), [Unreal Engine](skills/architecture/game/references/engines/unreal.md), [Bevy](skills/architecture/game/references/engines/bevy.md), or [other engines](skills/architecture/game/references/engines/other.md).

The references cover dependency/state ownership, lifecycle, assets, multiplayer, testing, migration, and enforcement. Engine adapters record official sources and distinguish native guidance from Arctis choices. Where reviewed official guidance leaves folder taxonomy open, use a Unity-like asset-type fallback within native roots. Engine trees are concrete placement guides, not application scaffolds: create only occupied folders and preserve an existing equivalent layout. These are documented mappings, not runtime-tested engine integrations. See [validation scope](skills/architecture/game/references/enforcement.md).

To install **only game** manually for Codex in a target project:

```sh
mkdir -p /path/to/project/.agents/skills
cp -R skills/architecture/game /path/to/project/.agents/skills/
```

For Claude Code use `.claude/skills/` instead. To install only frontend, copy `skills/architecture/frontend` instead of `game`, including its complete folder. Full plugin installation currently includes all five skills; there is no separate game plugin in this repository yet. Game references are loaded when relevant to a game task, not as frontend rules.

## AGENTS.md

In a target repository, adapt [`templates/AGENTS.md`](templates/AGENTS.md) into its root `AGENTS.md`. It carries the essential constraints even when a skill is not automatically selected. For an existing codebase, ask the agent to assess current structure and import violations before making broad moves.

## Philosophy

The rules make ownership and dependency direction visible so code stays easy to audit and maintain. Each domain skill is independently usable. Frontend and backend have executable validators; game and contracts use explicit ownership rules and native toolchain checks, with no bundled executable validator.

## Enforcement and extension

Skills and `AGENTS.md` guide agent behavior. Frontend and backend skills include executable validators for structural and resolved import boundaries; both reject `*.test.*` and `*.spec.*` files under `src/`. They run only when a project invokes them locally or in CI. Keep the project's lint, type-check, build, and test tooling alongside them.

To extend the collection, add a focused skill directory with a spec-compliant `SKILL.md` under the relevant category, keep its entrypoint concise, and place detailed rules in linked references. Preserve established constraints unless a new architecture decision explicitly changes them.
