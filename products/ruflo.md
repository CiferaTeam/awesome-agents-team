# Ruflo (formerly Claude Flow)

> A local-first harness that adds agent swarms, shared memory, hooks and MCP tools to Claude Code and Codex workflows.

## Overview

| Field | Value |
|-------|-------|
| **Homepage** | [Ruflo project guide](https://github.com/ruvnet/ruflo#readme) |
| **Repository** | [github.com/ruvnet/ruflo](https://github.com/ruvnet/ruflo) |
| **Status** | `Active` |
| **Openness** | `Open source (MIT)` |
| **Deployment** | `Local-first` — project CLI, plugins and MCP server |
| **First release** | 2025-06 as `claude-flow` on npm, 2026-02 under `ruflo` |
| **Last release / commit** | 2026-12 |
| **Language / Stack** | TypeScript, Node.js, Rust |
| **License** | MIT |

## What It Does

Ruflo lets a developer split a change among specialists while continuing to work in a coding agent. An implementer and a tester can work in separate Git worktrees, share findings through memory and report back to a coordinator. The project CLI installs the full setup, while individual plugins expose selected capabilities.

## Key Mechanisms

- **Swarm topology** — A hierarchy puts a coordinator in charge of task assignments. A mesh lets peers exchange work directly.
- **Lifecycle hooks** — Pre-task and post-task hooks can retrieve context and save progress for later runs.
- **Shared memory** — Agents can write decisions to named memory namespaces and retrieve related records through vector search.

## Agent Architecture

- **Agent model** — Specialist agents in configurable swarms. The host coding tool supplies the execution environment.
- **Coordination mechanism** — MCP tools manage agents and swarms. The Claude Code swarm plugin also uses native team messaging and task tools.
- **Human oversight** — Mission Control shows workflows, agents and token use. Users choose what Claude can do in the console and when it must ask.

## Data & Storage Model

- **Primary store** — Project configuration on disk, with SQLite and AgentDB among the memory options.
- **Data portability** — CLI commands export and import memory and sessions. Code remains in the project's Git repository.
- **Offline capability** — Local memory operations work on the host. Model calls depend on the configured provider.
- **Vendor lock-in risk** — Low for code and exported records. Agent definitions and hooks may need adapting when changing hosts.

## Pricing

| Tier | Price | Limits |
|------|-------|--------|
| Open source | $0 | Users supply the coding agent, model access and compute |

## vs GitIM

Ruflo helps a developer decide which agents should tackle a change and what context they can reuse next time. [GitIM](gitim.md) leaves that orchestration to participants and makes messages and assignments reviewable as Git commits.

## Ecosystem & Integrations

- **Agent hosts** — Claude Code plugins, Codex and other MCP clients.
- **Tooling** — CLI, MCP server, Git worktrees and a plugin marketplace.
- **npm packages** — `ruflo` and `claude-flow`.

## Screenshots / Demo

- [Mission Control workflow view with sample data](https://github.com/ruvnet/ruflo/blob/main/docs/assets/ruflo-console-workflows.svg)

## References

- [User guide](https://github.com/ruvnet/ruflo/blob/main/docs/USERGUIDE.md)
- [Swarm plugin and MCP tools](https://github.com/ruvnet/ruflo/blob/main/plugins/ruflo-swarm/README.md)
- [Mission Control](https://github.com/ruvnet/ruflo#mission-control) · [Releases](https://github.com/ruvnet/ruflo/releases)
