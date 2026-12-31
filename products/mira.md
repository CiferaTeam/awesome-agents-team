# Mira

> A shared workspace where people can run Claude Code, Codex and other agents in parallel, connect their sessions and review the results together.

## Overview

| Field | Value |
|-------|-------|
| **Homepage** | [mira.pro](https://mira.pro/) |
| **Repository** | Closed source |
| **Status** | `Active` |
| **Openness** | `Closed source` / `Freemium` |
| **Deployment** | `Hybrid` — personal computer, shared host or managed cloud space |
| **First release** | 2026-08 (earliest public changelog entry as Mirasim, renamed Mira in 2026-12) |
| **Last release / commit** | 2026-12 |
| **Language / Stack** | Desktop, web and mobile clients with native agent CLIs. Implementation language unknown. |
| **License** | Proprietary |

## What It Does

A developer can ask Claude Code to implement a change in one Git worktree and have Codex review it from a second session. Mentioning the first session gives the reviewer a way to ask the author questions. Teammates can join the space to inspect files, follow the exchange and steer the next step.

## Key Mechanisms

- **Session messaging** — Sessions start isolated. An `@` mention connects two sessions so the agents can read recent activity, exchange messages or wait for a reply.
- **Parallel worktrees** — Separate checkouts let agents try different implementations of the same feature without editing the same files.
- **Mira Bot** — A user can give the bot a work item to delegate to an assistant, then open the underlying session to follow the work.

## Agent Architecture

- **Agent model** — Independent CLI sessions with optional delegation through Mira Bot.
- **Coordination mechanism** — Connected sessions exchange messages and can start further sessions with their own transcripts.
- **Human oversight** — Users choose the host, agent and working folder, steer or stop a run, and inspect the Git diff before committing.

## Data & Storage Model

- **Primary store** — The selected host holds the project files. Agents keep their transcripts, and Mira stores settings and usage records under `~/.mirasim`.
- **Data portability** — Project files and branches move through normal Git workflows. A complete space export is undocumented.
- **Offline capability** — Local models are supported. Sign-in, cloud spaces and remote providers need connectivity.
- **Vendor lock-in risk** — Medium. Repositories and agent accounts are portable, while shared spaces and session links depend on Mira.

## Pricing

| Tier | Price | Limits |
|------|-------|--------|
| Free | $0 | Up to three people on a user-hosted space, using their own model access |
| Personal Plus | $19/month | Account benefits include extra credits on token packs and networking for up to ten personal computers |
| Space Plus | From $19/space/month | Six people included on a user-hosted space, with workspace permissions |
| Cloud space | From $49/month | Managed host with Space Plus included |

## vs GitIM

Mira lets a teammate step into a live coding session and see the files it is changing. [GitIM](gitim.md) suits teams that want to clone the conversation and task history with Git and inspect that history independently of a running host.

## Ecosystem & Integrations

- **Agents** — Claude Code, Codex, DeepSeek Harness, OpenCode, Pi and others.
- **Tools** — GitHub, MCP servers, skills and a terminal interface.
- **Clients** — macOS, Windows, Linux, web, iOS and Android.

## Screenshots / Demo

- [Workbench demo and parallel sessions](https://mira.pro/)

## References

- [Quickstart and supported agents](https://mira.pro/docs/quickstart)
- [Session messaging](https://mira.pro/docs/messaging)
- [Team spaces](https://mira.pro/docs/cloud-hosts)
- [Host storage and privacy](https://mira.pro/docs/privacy)
- [Pricing](https://mira.pro/pricing) · [Changelog](https://mira.pro/changelog) · [Terms of service](https://mira.pro/terms-of-service)
