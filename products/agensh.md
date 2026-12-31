# Agensh

> Microsoft Research's decentralized harness lets agents claim tasks, exchange findings and merge work asynchronously without a central dispatcher.

## Overview

| Field | Value |
|-------|-------|
| **Homepage** | [Agensh research project](https://agens-harness.github.io/project/) |
| **Repository** | [github.com/microsoft/Agensh](https://github.com/microsoft/Agensh) |
| **Status** | `Active` |
| **Openness** | `Open source (MIT)` |
| **Deployment** | `Self-hosted` on Linux |
| **First release** | 2026-10 (v1.0) |
| **Last release / commit** | 2026-12 (v1.6) |
| **Language / Stack** | Python, Gitea, Mattermost, PostgreSQL |
| **License** | MIT |

## What It Does

Agensh starts a team on one task. Each worker decides what to pick up next by reading the shared board, repository and other workers' messages. In a report-writing run, one worker can merge an outline while others research sections, check each other's claims and integrate the final text.

## Key Mechanisms

- **Self-assignment** — Workers discover gaps, claim a piece of work, verify their changes and repeat without waiting for a planner to reassign them.
- **Asynchronous integration** — A task gets its own Gitea repository. Issues track unresolved problems and pull requests show what is ready to merge.
- **Shared context** — A common board summarizes progress across workers. Mattermost carries discussions that need a response from a peer.

## Agent Architecture

- **Agent model** — Peer sessions backed by individual coding agents. The launcher starts and monitors the team.
- **Coordination mechanism** — Workers share a repository, board and messaging service. The research team ran up to 1,024 agents on the Pandoc task in its six-hour ProgramBench experiment.
- **Human oversight** — Users can inspect issues and changes in Gitea, send guidance with `agensh tell` or end a run with `agensh stop`.

## Data & Storage Model

- **Primary store** — The local Gitea service keeps task repositories across runs. Each run has a Mattermost instance backed by PostgreSQL.
- **Data portability** — Git preserves merged files and commits. Reconstructing the full discussion also requires the messaging and board data.
- **Offline capability** — The collaboration services run locally. Provisioning and model access depend on available packages and the chosen backend.
- **Vendor lock-in risk** — Low for the finished work. Reproducing a team run requires the harness and its supporting services.

## Pricing

| Tier | Price | Limits |
|------|-------|--------|
| Self-hosted | $0 | Operators supply the host and model access. Each concurrent worker consumes inference capacity. |

## vs GitIM

Both tools use Git. Agensh gives each task a repository and lets workers decide which part to tackle next, with chat and coordination in separate services. [GitIM](gitim.md) stores the messages and cards themselves as commits, so a clone also contains the team's discussion.

## Ecosystem & Integrations

- **Worker backends** — Claude Code, Codex, GitHub Copilot CLI and Pi.
- **Entry points** — A CLI and an agent skill for launching teams from Claude Code, Codex or Copilot.
- **Evaluation** — Reproduction scripts for ProgramBench and DeepSWE-Hard.

## Screenshots / Demo

- [Interactive replay of the 1,024-agent experiment](https://agens-harness.github.io/project/replay.html)
- [Report produced by three agents](https://github.com/microsoft/Agensh/blob/main/demo/ai_development_2026.md)

## References

- [Agensh research paper](https://arxiv.org/abs/2609.26781)
- [Architecture and operator guide](https://github.com/microsoft/Agensh/blob/main/agensh/README.md)
- [Experiment reproduction guide](https://github.com/microsoft/Agensh/blob/main/REPRODUCE.md) · [Releases](https://github.com/microsoft/Agensh/releases)
