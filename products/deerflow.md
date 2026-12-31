# DeerFlow

> ByteDance's self-hosted SuperAgent harness uses subagents, sandboxes, memory and skills for long-running research, coding and content creation.

## Overview

| Field | Value |
|-------|-------|
| **Homepage** | [deerflow.tech](https://deerflow.tech/) |
| **Repository** | [github.com/bytedance/deer-flow](https://github.com/bytedance/deer-flow) |
| **Status** | `Active` |
| **Openness** | `Open source (MIT)` |
| **Deployment** | `Self-hosted` — local processes or Docker, with configurable sandbox providers |
| **First release** | 2025-05 (original research assistant) |
| **Last release / commit** | 2026-12 (main branch) |
| **Language / Stack** | Python, LangGraph, LangChain, TypeScript |
| **License** | MIT |

## What It Does

DeerFlow turns a request such as “compare these libraries and deliver a report” into a set of tasks. A lead agent can send independent research questions to subagents, run code against the results and assemble a document in the thread's workspace. The user can inspect the files alongside the conversation.

## Key Mechanisms

- **Scoped delegation** — The lead sets each child's task and tools. A child normally receives just its assignment and returns a structured result, keeping intermediate tool calls out of the main conversation.
- **Sandbox execution** — Operators can choose local workspace access, Docker containers, Kubernetes pods or a remote sandbox provider.
- **Skills and memory** — Skills package instructions and scripts for recurring work. Long-term memory carries selected facts and preferences across conversations.

## Agent Architecture

- **Agent model** — A lead agent with specialist subagents.
- **Coordination mechanism** — LangGraph runs delegated tasks and returns their results to the lead for verification and synthesis.
- **Human oversight** — Users can inspect subtasks and outputs. Operators can enable runtime tool approvals, which are off by default.

## Data & Storage Model

- **Primary store** — SQLite by default for runs, thread metadata and checkpoints. PostgreSQL supports multi-node deployments. DeerMem stores long-term memory locally by default.
- **Data portability** — Outputs are ordinary files. Restoring a conversation also requires the deployment's stored state.
- **Offline capability** — Local models can handle local files. Web research, hosted models and remote tools need connectivity.
- **Vendor lock-in risk** — Low for deliverables and model choice. Checkpoints depend on the runtime.

## Pricing

| Tier | Price | Limits |
|------|-------|--------|
| Self-hosted | $0 | Operators supply compute, inference, search and any paid sandbox services |

## vs GitIM

DeerFlow works well when a single request should produce a finished artifact and one agent owns the synthesis. [GitIM](gitim.md) gives independent participants a shared Git history of messages and tasks when the discussion itself needs to outlive the deliverable.

## Ecosystem & Integrations

- **Models** — OpenAI-compatible endpoints and local providers such as Ollama.
- **Tools** — MCP servers, reusable skills and custom sandbox providers.
- **Channels** — Slack, Feishu, Telegram, Discord and DingTalk.

## Screenshots / Demo

- [Interactive workflow examples](https://deerflow.tech/)

## References

- [Subagent delegation](https://github.com/bytedance/deer-flow/blob/main/docs/guide/subagents.md)
- [Sandbox modes](https://github.com/bytedance/deer-flow/blob/main/docs/guide/sandbox.md)
- [Long-term memory](https://github.com/bytedance/deer-flow/blob/main/docs/guide/memory.md)
- [Configuration and storage](https://github.com/bytedance/deer-flow/blob/main/config.example.yaml) · [Releases](https://github.com/bytedance/deer-flow/releases)
