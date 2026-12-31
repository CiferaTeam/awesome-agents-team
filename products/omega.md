# Omega

> Future AGI's TypeScript framework coordinates long-running agent teams with shared budgets, durable work and an evaluation loop for improving agents.

## Overview

| Field | Value |
|-------|-------|
| **Homepage** | [futureagi.com](https://futureagi.com/) |
| **Repository** | [github.com/future-agi/omega](https://github.com/future-agi/omega) |
| **Status** | `Active` |
| **Openness** | `Open source (Apache-2.0)` |
| **Deployment** | `Self-hosted` — embedded libraries, CLI or server with Omega Studio |
| **First release** | 2026-12 |
| **Last release / commit** | 2026-12 |
| **Language / Stack** | TypeScript, Node.js, optional Python client |
| **License** | Apache-2.0 |

## What It Does

Omega lets developers build teams that can take on a goal, pause for an external event and resume from a checkpoint. An incident response team, for example, can have specialists inspect a recent deployment and an error trace in parallel, then call in another specialist if the evidence points to a dependency. The team shares a spending limit across those branches.

## Key Mechanisms

- **Societies and elastic crews** — Agents bid for roles in a Society. An elastic crew adjusts the worker count to the number of independent tasks.
- **Durable workflows and Memory** — Checkpoints record where a run stopped. Omega Memory separately retains facts that future runs can recall by scope and owner.
- **Self-improvement** — The SDK can propose a change to an agent specification from recorded failures. A configurable check compares evaluation results on held-out tasks before accepting the change.

## Agent Architecture

- **Agent model** — Role-based teams, peer review and nested teams with verifiers.
- **Coordination mechanism** — A planner splits a goal into subtasks and schedules work as dependencies clear. Teams can share time and spending budgets.
- **Human oversight** — Operators can inspect runs in Studio, steer ongoing work and require approval for selected tools.

## Data & Storage Model

- **Primary store** — File-backed run and memory stores are available for local use. Deployments can use SQLite or PostgreSQL for durable runs.
- **Data portability** — File-based memory records can be read as JSON. Resuming a workflow requires compatible checkpoint data.
- **Offline capability** — The quickstart includes a local echo model. Live tasks depend on the models and connectors selected.
- **Vendor lock-in risk** — Low for model and storage choices. Applications using Societies and durable workflows depend on the Omega runtime.

## Pricing

| Tier | Price | Limits |
|------|-------|--------|
| Self-hosted framework and Studio | $0 | Operators cover infrastructure, model calls and external services |

## vs GitIM

Omega fits applications that must enforce a shared budget and resume partially finished work after a restart. [GitIM](gitim.md) fits teams whose shared record is a set of conversations and assignments that anyone with a clone can inspect.

## Ecosystem & Integrations

- **Development** — TypeScript SDK, CLI, HTTP server, Studio and a Python client.
- **Events and tools** — Webhooks, schedules, Slack, WhatsApp and MCP servers.
- **Deployment** — Docker Compose can run the server and Studio together.

## Screenshots / Demo

- [Incident response demo with scripted model replies](https://github.com/future-agi/omega#readme) · [Demo source](https://github.com/future-agi/omega/blob/main/examples/docs/readme/hero-demo.ts)

## References

- [Omega documentation](https://docs.futureagi.com/docs/omega/)
- [Societies and elastic crews](https://github.com/future-agi/omega/blob/main/docs/public-docs/orchestration/society.md)
- [Durable workflows](https://github.com/future-agi/omega/blob/main/docs/public-docs/concepts/durability.md)
- [Self-improvement](https://github.com/future-agi/omega/blob/main/docs/public-docs/concepts/self-improvement.md) · [Releases](https://github.com/future-agi/omega/releases)
