# Alma

> A local-first manager for coding agents that runs tasks in parallel Git worktrees and checks progress against written goals or executable tests.

## Overview

| Field | Value |
|-------|-------|
| **Homepage** | [alma.now](https://alma.now/) |
| **Repository** | [github.com/yetone/alma](https://github.com/yetone/alma) |
| **Status** | `Active` |
| **Openness** | `Open source (MIT)` |
| **Deployment** | `Local-first` — desktop host with optional mobile clients and remote workspaces |
| **First release** | 2025-12 (desktop v0.0.1), source published in 2026-12 |
| **Last release / commit** | 2026-12 |
| **Language / Stack** | Go, TypeScript, Node.js, SQLite, Swift and Kotlin |
| **License** | MIT |

## What It Does

Alma turns coding sessions managed by [Herdr](herdr.md) into chats that a developer can follow from a desktop or phone. On a project board, each active card gets its own chat. A developer can separate the cards into Git worktrees, limit how many run at once and send unfinished work back from Review.

## Key Mechanisms

- **Thread goals** — A user describes the acceptance condition in plain language. A separate model evaluates the transcript against that condition and can send the worker another turn with feedback.
- **Board Autopilot** — A verification command can trigger rework when a test fails. For optimization tasks, a measured improvement can be kept and a regression reverted.
- **Parallel tracks** — Several workers can try different solutions in isolated worktrees and record the outcome of each attempt.

## Agent Architecture

- **Agent model** — Alma has a built-in agent and manages external coding sessions through Herdr.
- **Coordination mechanism** — A board schedules independent cards. Lead mode lets a coordinator start child threads, send follow-ups and collect reports.
- **Human oversight** — Users set concurrency and verification criteria, inspect individual attempts and return a card to its original chat for changes.

## Data & Storage Model

- **Primary store** — Local application data includes SQLite and board files. Project boards can also live in `.alma/boards.json` inside the project folder.
- **Data portability** — Code and branches use Git. The project board file carries card state, while full conversations depend on the relevant agent's session data.
- **Offline capability** — Worktrees and local checks run on the host. Hosted models and remote access require connectivity.
- **Vendor lock-in risk** — Low for code and verification commands. Board automation and thread goals use Alma-specific state.

## Pricing

| Tier | Price | Limits |
|------|-------|--------|
| Open source | $0 | Users supply the coding tools, model accounts and compute |

## vs GitIM

Alma can run a benchmark after each edit and keep the best attempt on a branch. [GitIM](gitim.md) is useful when the team needs shared channels and card history in Git and wants to choose its own execution and verification tools.

## Ecosystem & Integrations

- **Coding agents** — Claude Code, Codex and Pi via Herdr.
- **Tools** — Git worktrees, CLI, skills, MCP and a built-in browser.
- **Clients** — macOS, Windows, Linux, iOS and Android.

## Screenshots / Demo

- [Desktop and mobile session views](https://alma.now/)

## References

- [Project boards and scheduling](https://github.com/yetone/alma/blob/main/docs/board.md)
- [Board commands and Autopilot](https://github.com/yetone/alma/blob/main/electron/skills/bundled/board/SKILL.md)
- [Thread goal evaluation](https://github.com/yetone/alma/blob/main/electron/goal.ts)
- [Lead mode](https://github.com/yetone/alma/blob/main/docs/lead.md) · [App releases](https://github.com/yetone/alma-releases/releases)
