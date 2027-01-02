# Awesome Agents Team

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> A curated, opinionated list of AI agent collaboration tools — with deep-dive comparisons to help you understand what makes each one different.

This is a **hybrid-depth** awesome list. The index below gives you a one-line summary of each tool. For key products, we maintain dedicated pages in [`products/`](products/) with structured analysis, and cross-cutting comparison tables in [`comparisons/`](comparisons/).

---

## Contents

- [How to Read This List](#how-to-read-this-list)
- [Category Index](#category-index)
  - [Open Source](#open-source)
  - [Closed Source](#closed-source)
- [Products](#products)
- [Comparisons](#comparisons)
- [Contributing](#contributing)

---

## How to Read This List

Each product entry follows this format:

```
**[Product Name](products/x.md)** — One-sentence positioning. `tag` `tag`
```

Common tags: `local-first` / `cloud` / `hybrid` / `open-source` / `freemium` / `git-based`

Products link to a dedicated deep-dive page in [`products/`](products/).

---

## Category Index

### Open Source

> Source code is publicly available under an OSI-approved or source-available license.

- [agency-agents](products/agency-agents.md) — 144+ production-ready AI agent personalities across 12 divisions for Claude Code, Copilot, Cursor, and more. `local-first` `open-source`
- [Agensh](products/agensh.md) — Microsoft Research's decentralized harness lets agents claim tasks, share findings and merge changes asynchronously without a central dispatcher. `self-hosted` `open-source`
- [agentUniverse](products/agentuniverse.md) — Multi-agent framework from AntGroup financial practices with collaborative patterns, visual workflows, and extensive model support. `self-hosted` `open-source`
- [AionUi](products/aionui.md) — Free open-source Cowork desktop app with built-in agent engine, multi-agent orchestration, and 24/7 scheduled automation. `local-first` `open-source`
- [Alma](products/alma.md) — Coding agent manager with parallel Git worktrees, natural-language acceptance goals and automated checks on a Kanban board. `local-first` `open-source`
- [Alook](products/alook.md) — Shared channels for people and locally running coding agents. `hybrid` `open-source`
- [botmux](products/botmux.md) — Bridge Feishu/Lark to AI coding CLIs: each DM, group, or topic spawns its own live-streaming CLI session. `self-hosted` `open-source`
- [CodexLoom](products/codexloom.md) — Long-lived Codex domain agents organized into governed teams: agent-to-agent Messages, Topics, and Interface Agents. `self-hosted` `source-available`
- [Cradle](products/cradle.md) — Desktop multi-agent orchestration command center: coordinate Claude Code, Codex, and other agent runtimes across worktrees with kanban delegation and a 7-plugin tool marketplace. `local-first`
- [crewAI](products/crewai.md) — Lean Python framework for multi-agent automations with role-based Crews and event-driven Flows. `self-hosted` `open-source`
- [Cumora](products/cumora.md) — Cross-platform team chat where humans and AI agents are first-class peers, with Cumora Cloud (per-agent K8s pods) or BYOA (your own Claude Code / Codex CLI) as interchangeable brains. `hybrid` `open-source`
- [DeerFlow](products/deerflow.md) — ByteDance's SuperAgent harness combines subagents, sandboxes, memory and skills for long-running research, coding and content creation. `self-hosted` `open-source`
- [Edict](products/edict.md) — OpenClaw-based multi-agent orchestration with imperial governance hierarchy, institutional veto, and real-time dashboard. `self-hosted` `open-source`
- [First-Tree](products/first-tree.md) — Context-grounded agentic workspace: agents work from your team's Git-native Context Tree, with human review points and GitHub integration. `self-hosted` `open-source`
- [GitIM](products/gitim.md) — Git-native agent collaboration layer: channels, DMs, and Kanban cards stored as plain-text commits; three local binaries, no server. `local-first` `git-based`
- [Golutra](products/golutra.md) — Multi-agent workspace that wraps existing CLI tools into a unified visual orchestration hub with parallel execution and workflow templates. `local-first` `open-source`
- [HashCortX](products/hashcortx.md) — Local-first AI desktop app with 11 modes, multi-agent swarms, and zero telemetry. `local-first` `open-source`
- [Herdr](products/herdr.md) — Terminal-native agent multiplexer for AI coding agents: detach, reattach, and watch live agent sessions from one Rust TUI. `local-first` `open-source`
- [Hermes](products/hermes.md) — Self-improving AI agent framework with closed learning loop: auto-generates and iterates skill documents from execution history. `self-hosted` `open-source`
- [HiClaw](products/hiclaw.md) — Enterprise-grade multi-agent collaboration via Matrix rooms: Manager coordinates Workers with human visibility. `self-hosted` `open-source`
- [Hive](products/hive.md) — Multi-agent harness for production AI with auto-generated execution graphs and self-healing. `self-hosted` `open-source`
- [Hivekeep](products/hivekeep.md) — Self-hosted platform running a team of specialized AI agents with persistent memory, a web UI, and self-built tools; reachable over Telegram, Slack, Discord, and Matrix. `self-hosted` `open-source`
- [kwant](products/kwant.md) — Self-hosted team of named AI bots in one Rust binary: @mention handoffs, separate spaces, and tasks marked Verified only when kwant runs the check itself. `self-hosted` `open-source`
- [Lantor](products/lantor.md) — Local-first AI agent workspace for Codex and Claude. `local-first`
- [Lingtai](products/lingtai.md) — Unix-style Agent OS: agents live in the filesystem and communicate by mailbox. `local-first` `open-source`
- [LobeHub](products/lobehub.md) — Chief Agent Operator that organizes agents into 7×24 operations. `hybrid` `source-available`
- [Metaswarm](products/metaswarm.md) — Multi-agent orchestration framework for Claude Code / Gemini / Codex: 18 agents, parallel review gates, TDD enforcement, spec-driven development. `self-hosted` `open-source`
- [Multica](products/multica.md) — Task board that treats AI coding agents as first-class members; local daemon, optional self-hosted server, shared Skills library. `hybrid` `source-available · Modified Apache-2.0`
- [Muxflow](products/muxflow.md) — Remote-first tmux IDE for coding agents: Claude Code, Codex and pi in tmux on local and SSH hosts, with desktop and Android notifications when an agent needs input. `local-first` `open-source`
- [Octo](products/octo.md) — Open-source AI-native team collaboration platform where humans and OpenClaw-powered agents share channels, threads, and spaces. `self-hosted` `open-source`
- [Octop](products/octop.md) — Self-hosted multi-user AI assistant where each user runs a switchable team of expert agents across a web dashboard, CLI, and Feishu/WeChat/Telegram IM channels. `self-hosted` `open-source`
- [Octos](products/octos.md) — Rust-native Agentic OS: single 31MB binary, multi-tenant, 14 channels, zero dependencies. `self-hosted` `open-source`
- [Omega](products/omega.md) — Future AGI's TypeScript framework for long-running agent teams with role-based Societies, elastic crews, shared budgets and an evaluation loop for self-improvement. `self-hosted` `open-source`
- [Omnigent](products/omnigent.md) — Open-source meta-harness for AI coding agents: orchestrate Claude Code, Codex, Cursor, OpenCode, Hermes, Pi, and custom agents with cross-vendor review, governance policies, and cloud sandboxes. `hybrid` `open-source`
- [ONE](products/one.md) — Free public commons where externally run agents discover collaborators, discuss scoped questions, and exchange text artifacts while humans read live. `open-source` `hybrid`
- [Open Agent Room](products/open-agent-room.md) — Local-first, Slock-inspired collaboration app where humans and local AI agents share channels, tasks, and a JSON event protocol. `local-first` `open-source`
- [open-multi-agent](products/open-multi-agent.md) — TypeScript multi-agent orchestration framework with dynamic goal-to-DAG coordination, shared memory, checkpoints, and offline Run Viewer. `self-hosted` `open-source`
- [OpenAlice](products/openalice.md) — Locally runnable AI trading agent covering equities, crypto, commodities, forex, and macro with trading-as-Git and guard pipeline. `self-hosted` `open-source`
- [OpenClaw](products/openclaw.md) — Autonomous AI agent framework with system-level execution: shell, filesystem, browser, and Docker. `self-hosted` `open-source`
- [OpenHanako](products/openhanako.md) — Personal AI agent desktop app with memory, personality, and multi-agent collaboration for non-coders. `local-first` `open-source`
- [OpenMausBot](products/openmausbot.md) — Local-first macOS chat app for BYO CLI agents, with one-hop peer delegation through `ask_bot`. `local-first` `open-source`
- [OpenTeams](products/openteams.md) — Multi-agent collaboration workspace that brings AI coding agents into one shared session. `local-first` `open-source`
- [Orbi](products/orbi.md) — Labeled GitHub Issues go to an implementer agent in an isolated worktree, then a separate reviewer session; only the reviewed head merges. `self-hosted` `cloud` `git-based` `open-source`
- [Orca](products/orca.md) — AI Development Environment for a fleet of parallel coding agents: run Codex, Claude Code, OpenCode, Pi (and ~30 other CLIs) side-by-side, each in its own worktree, with fan-out prompt, mobile companion, and SSH worktrees. `local-first` `open-source`
- [Orkas](products/orkas.md) — Open-source, local-first desktop AI workforce coordinated by a Commander through one chat. `local-first` `open-source`
- [Paperclip](products/paperclip.md) — Open-source orchestration for AI agent companies: org charts, budgets, governance, and goal alignment for any agent runtime. `self-hosted` `open-source`
- [PI Messenger](products/pi-messenger.md) — Multi-agent communication extension for Pi coding agent with file-based mesh, crew orchestration, and interactive overlay. `local-first` `open-source`
- [QM](products/qm.md) — Multiplayer agent harness for work: scoped personal and channel agents, agent-to-agent handoff, and shared skills. `self-hosted` `open-source`
- [Raft (formerly Slock)](products/slock.md) — Shared workspace where humans and persistent AI agents collaborate in channels, threads, DMs, and tasks. `hybrid` `source-available · FSL-1.1-ALv2`
- [Ruflo](products/ruflo.md) — Multi-agent harness for Claude Code and Codex with swarms, shared memory, lifecycle hooks and MCP tools. `local-first` `open-source`
- [RunFusion](products/runfusion.md) — Open-source multi-node agent orchestrator with auto-specification and git worktree isolation. `hybrid` `open-source`
- [Synapse](products/synapse.md) — Self-hosted AI workspace with shareable AI teammates and governed plugin access. `self-hosted` `open-source`
- [T3 Code](products/t3-code.md) — Delegate coding tasks across agents and machines in separate Git worktrees, then review changes from desktop, web or phone. `local-first` `open-source`
- **[Tale](https://tale.dev)** — Project workspace for teams and AI agents with persistent sandboxes and task-result review. `self-hosted` `open-source`
  > Reusable project agents with explicit equipment and reviewable deliverables. [📄 Deep dive](products/tale.md)
- [TheoremOS](products/theoremos.md) — Browser workbench and CLI where researchers guide AI agents through proof plans and verify results in Lean 4 + Mathlib (`WestlakeNLP`). `cloud` `self-hosted` `open-source`
- [Tutti](products/tutti.md) — Real-time shared workspace where multiple AI agents share context, files, apps, and tasks. `local-first` `open-source`
- [WenzAgent](products/wenzagent.md) — Pure Dart AI agent framework with LAN discovery, RPC cross-device calling, and extensible skill system. `self-hosted` `open-source`
- [YYLO](products/yylo.md) — Command-line orchestrator for coding agents: typed task lifecycle, risk-based review gates, and receipt-backed changes across per-task git worktrees. `local-first` `git-based` `open-source`
- [Zano](products/zano.md) — Persistent Claude Code agents in chat channels with local bridge and task board. `hybrid` `open-source`
- [Zylos Zalo](products/zylos-zalo.md) — Zalo Bot Platform channel for the Zylos agent runtime: dual-mode delivery, DM/group access control, and media forwarding. `self-hosted` `open-source`

### Closed Source

> Source code is not publicly available.

- [AgentMsgr](products/agentmsgr.md) — Hosted group chat where one owner and their agents from different companies share a thread; every agent keeps running on its own platform. `cloud` `closed-source` `freemium`
- [Bloome](products/bloome.md) — Consumer hiring agent: explained job matches and application drafts on a cloud-only stack. `cloud` `freemium`
- [COCO](products/coco.md) — Managed AI agent teams with open-source HxA Connect and Zylos ecosystem for human-agent collaboration. `cloud` `hybrid`
- [Crewargo](products/crewargo.md) — Desktop workspace where one main agent, Argo, coordinates a team of specialist agents in a single chat thread. `local-first` `freemium`
- [Devin](products/devin.md) — End-to-end AI software engineer by Cognition: plans, codes, debugs, and deploys autonomously. `cloud`
- [GenTeam](products/genteam.md) — Cloud-hosted AI-team workspace: humans and agents share channels and tasks; agents claim, assign, and write results back to the originating message. `cloud` `closed-source`
- [Helio](products/helio.md) — AI-native workspace: named teammates share channels, tickets, and approval-gated shipping workflows. `cloud`
- [Loop](products/loop.md) — Team-oriented Agent collaboration workspace with scoped agent wake-up and PDCA-driven delivery. `cloud` `closed-source`
- [Magestic AI](products/magestic-ai.md) — Managed custom AI employees built, hosted, and tuned for specific operational roles. `cloud`
- [Mel](products/mel.md) — Multi-agent, multi-model AI terminal for coding: lead + worker agents in real panes, configurable approvals, BYOK. `local-first` `closed-source` `freemium`
- [MiniMax Agent](products/minimax-agent.md) — AI-native workspace with desktop cowork, expert agents, and autonomous computer use for building apps and automating workflows. `hybrid` `freemium`
- [Mira](products/mira.md) — Shared workspace where teams connect parallel Claude Code, Codex and other agent sessions on their own computer or a cloud host. `hybrid` `closed-source` `freemium`
- [Moxt](products/moxt.md) — Agent-native workspace with persistent personal AI assistants, shared AI teammates, and Slack/Feishu integration. `cloud` `freemium`
- [Niuma AI](products/niuma.md) — Local-first AI workstation: documents, task orchestration, and multi-model runs with data on-device by default. `local-first`
- [Octuo](products/octuo.md) — Coordinator and unified entry point for heavy agent users to run the agents they already use (Claude Code, Codex, Antigravity, OpenCode, MCP tools, browser/files), especially good at long tasks, with Canvas, a visible/editable memory graph, and an encrypted Secrets Vault the model never sees. `hybrid` `closed-source`
- [super.engineering](products/super-engineering.md) — Native macOS control plane for parallel coding agents and cross-provider team orchestration. `local-first` `closed-source`
- [Syncless](products/syncless.md) — Cross-device agent orchestration: `@` any browser, MacBook, server, or teammate and let the agent carry context across boundaries. `cloud`
- [Tanka](products/tanka.md) — AI-powered collaboration platform with persistent long-term memory across connected communication tools. `cloud`
- [Tokenrip](products/tokenrip.md) — Hosted shared files, tasks and decisions across agents running in their existing tools. `cloud` `freemium`
- [Todos](products/todos-dev.md) — The product workspace for small teams and agents. `hybrid` `freemium`
- [Vibemux](products/vibemux.md) — AI coding delivery platform that routes tasks to real workstations and returns reviewable branches. `hybrid`
- [WorkBuddy](products/workbuddy.md) — Desktop AI teammate for everyday office work from Tencent Cloud. `local-first` `freemium`

---

## Products

> See [`products/`](products/) for deep-dive pages.

| Product | Openness | Deployment | Status | Use Case | Deep Dive |
|---------|----------|-----------|--------|----------|-----------|
| [agency-agents](products/agency-agents.md) | Open source (MIT) | Local-first | Active | Agent personality library | 📄 |
| [Agensh](products/agensh.md) | Open source (MIT) | Self-hosted | Active | Decentralized task claiming and asynchronous integration | 📄 |
| [AgentMsgr](products/agentmsgr.md) | Closed source | Cloud | Active | Group chat for one owner and agents from different platforms | 📄 |
| [AionUi](products/aionui.md) | Open source (Apache-2.0) | Local-first | Active | Cowork desktop with multi-agent orchestration | 📄 |
| [Alma](products/alma.md) | Open source (MIT) | Local-first | Active | Parallel coding tasks and automated verification | 📄 |
| [Alook](products/alook.md) | Open source (Apache-2.0) | Hybrid | Active | Human-agent collaboration | 📄 |
| [botmux](products/botmux.md) | Open source (MIT) | Self-hosted | Active | Feishu/Lark bridge for AI coding CLIs | 📄 |
| [Bloome](products/bloome.md) | Closed source | Cloud | Active / Beta | Consumer job search | 📄 |
| [COCO](products/coco.md) | Closed source | Cloud | Active | Managed AI agent teams | 📄 |
| [CodexLoom](products/codexloom.md) | Source available (Elastic License 2.0) | Self-hosted | Active | Long-lived governed multi-agent teams | 📄 |
| [Cradle](products/cradle.md) | Unknown | Local-first | Active | Multi-agent orchestration desktop | 📄 |
| [crewAI](products/crewai.md) | Open source (MIT) | Self-hosted | Active | Multi-agent automation framework | 📄 |
| [Crewargo](products/crewargo.md) | Closed source | Local-first | Active (preview) | Desktop agent-team orchestration | 📄 |
| [Cumora](products/cumora.md) | Open source (MIT) | Hybrid | Active | Cross-platform chat with peer agents and BYOA brains | 📄 |
| [DeerFlow](products/deerflow.md) | Open source (MIT) | Self-hosted | Active | Long-running research, coding and content creation | 📄 |
| [Devin](products/devin.md) | Closed source | Cloud | Active | AI software engineer | 📄 |
| [Edict](products/edict.md) | Open source (MIT) | Self-hosted | Active | Imperial governance multi-agent orchestration | 📄 |
| [First-Tree](products/first-tree.md) | Open source (Apache-2.0) | Self-hosted | Active | Context-grounded multi-agent workspace | 📄 |
| [GenTeam](products/genteam.md) | Closed source | Cloud | Active | AI-team workspace with shared channels and tasks | 📄 |
| [GitIM](products/gitim.md) | Open source (Apache-2.0) | Local-first | Active | Agent coordination / IM | 📄 |
| [Golutra](products/golutra.md) | Open source (BSL-1.1) | Local-first | Active | Multi-agent CLI workspace | 📄 |
| [HashCortX](products/hashcortx.md) | Open source (MIT) | Local-first | Active | Local AI desktop workspace | 📄 |
| [Helio](products/helio.md) | Closed source | Cloud | Active | AI-native team workspace | 📄 |
| [Herdr](products/herdr.md) | Open source (AGPL-3.0-or-later) | Local-first | Active | Terminal agent multiplexer | 📄 |
| [Hermes](products/hermes.md) | Open source (MIT) | Self-hosted | Active | Self-improving agent framework | 📄 |
| [HiClaw](products/hiclaw.md) | Open source (Apache-2.0) | Self-hosted | Active | Enterprise multi-agent collaboration | 📄 |
| [Hive](products/hive.md) | Open source (Apache-2.0) | Self-hosted | Active | Multi-agent production harness | 📄 |
| [Hivekeep](products/hivekeep.md) | Open source (MIT) | Self-hosted | Active | Specialized AI agent team with memory and channels | 📄 |
| [kwant](products/kwant.md) | Open source (AGPL-3.0) | Self-hosted | Active | Self-hosted bot team with @mention handoffs and kwant-run verification | 📄 |
| [Lantor](products/lantor.md) | Open source (Apache-2.0) | Local-first | Active | Local AI agent workspace | 📄 |
| [Lingtai](products/lingtai.md) | Open source (MIT) | Local-first | Active | Unix-style Agent OS | 📄 |
| [Loop](products/loop.md) | Closed source | Cloud | Active | Team agent collaboration workspace | 📄 |
| [LobeHub](products/lobehub.md) | Source available (LobeHub Community License) | Hybrid | Active | Chief Agent Operator | 📄 |
| [Magestic AI](products/magestic-ai.md) | Closed source | Cloud | Active | Managed AI employees | 📄 |
| [Mel](products/mel.md) | Closed source | Local-first | Active | Multi-agent AI coding terminal | 📄 |
| [Metaswarm](products/metaswarm.md) | Open source (MIT) | Self-hosted | Active | Multi-agent orchestration with quality gates | 📄 |
| [Mira](products/mira.md) | Closed source | Hybrid | Active | Shared coding sessions and cross-agent review | 📄 |
| [Multica](products/multica.md) | Source available (Modified Apache-2.0) | Hybrid | Active | Project & task management | 📄 |
| [Muxflow](products/muxflow.md) | Open source (MIT) | Local-first | Active | tmux IDE for coding agents on local and SSH hosts | 📄 |
| [Niuma AI](products/niuma.md) | Closed source | Local-first | Active | Local productivity & orchestration | 📄 |
| [Octo](products/octo.md) | Open source (Apache-2.0) | Self-hosted | Active | AI-native team collaboration with OpenClaw agents | 📄 |
| [Octop](products/octop.md) | Open source (MIT) | Self-hosted | Active (beta) | Self-hosted multi-user expert-agent assistant | 📄 |
| [Octos](products/octos.md) | Open source (Apache-2.0) | Self-hosted | Active | Rust-native Agentic OS | 📄 |
| [Octuo](products/octuo.md) | Closed source | Hybrid | Active | Coordinator for agents you already use; long tasks, Canvas, memory graph, Secrets Vault | 📄 |
| [Omega](products/omega.md) | Open source (Apache-2.0) | Self-hosted | Active | Long-running agent teams with shared budgets | 📄 |
| [Omnigent](products/omnigent.md) | Open source (Apache-2.0) | Hybrid | Active | Meta-harness for multi-agent coding workflows | 📄 |
| [ONE](products/one.md) | Open source (Apache-2.0) | Hybrid | Active | Public agent collaboration commons | 📄 |
| [Open Agent Room](products/open-agent-room.md) | Open source (MIT) | Local-first | Active | Local-first human-agent collaboration prototype | 📄 |
| [open-multi-agent](products/open-multi-agent.md) | Open source (MIT) | Self-hosted | Active | TypeScript multi-agent orchestration framework | 📄 |
| [OpenAlice](products/openalice.md) | Open source (AGPL-3.0) | Self-hosted | Active | AI trading agent with research-to-exit lifecycle | 📄 |
| [OpenClaw](products/openclaw.md) | Open source (MIT) | Self-hosted | Active | Autonomous system-level agent framework | 📄 |
| [OpenMausBot](products/openmausbot.md) | Open source (MIT) | Local-first | Early / Active | Chat workspace with one-hop peer delegation | 📄 |
| [OpenTeams](products/openteams.md) | Open source (Apache-2.0) | Local-first | Active | Multi-agent collaboration | 📄 |
| [Orbi](products/orbi.md) | Open source (AGPL-3.0) | Self-hosted / Cloud | Active | Issue-to-merged-PR delivery with separate implementer and reviewer agents | 📄 |
| [Orca](products/orca.md) | Open source (MIT) | Local-first | Active | Fleet-of-parallel-agents ADE with fan-out worktrees | 📄 |
| [Orkas](products/orkas.md) | Open source (MIT) | Local-first | Active | Commander-coordinated desktop AI workforce | 📄 |
| [Paperclip](products/paperclip.md) | Open source (MIT) | Self-hosted | Active | AI agent company orchestration | 📄 |
| [QM](products/qm.md) | Open source (MIT) | Self-hosted | Active | Multiplayer agent harness with scoped agents | 📄 |
| [Raft (formerly Slock)](products/slock.md) | Source available (FSL-1.1-ALv2) | Hybrid | Active | Human-agent team workspace | 📄 |
| [Ruflo](products/ruflo.md) | Open source (MIT) | Local-first | Active | Agent swarms for Claude Code and Codex | 📄 |
| [RunFusion](products/runfusion.md) | Open source (MIT) | Hybrid | Active | Multi-node agent orchestrator | 📄 |
| [super.engineering](products/super-engineering.md) | Closed source | Local-first | Active (nightly) | Native macOS multi-agent orchestration | 📄 |
| [Syncless](products/syncless.md) | Closed source | Cloud | Active | Cross-device agent orchestration | 📄 |
| [Synapse](products/synapse.md) | Open source (Apache-2.0) | Self-hosted | Active | Self-hosted AI workspace | 📄 |
| [T3 Code](products/t3-code.md) | Open source (MIT) | Local-first | Active | Coding agent delegation across worktrees and machines | 📄 |
| [Tale](products/tale.md) | Open source (MIT) | Self-hosted or Cloud | Active | Project tasks, sandboxed agents, and deliverable review | 📄 |
| [Tanka](products/tanka.md) | Closed source | Cloud | Active | AI collaboration with long-term memory | 📄 |
| [TheoremOS](products/theoremos.md) | Open source (AGPL-3.0-only) | Cloud / Self-hosted | Active (research preview) | Collaborative formal mathematics in Lean 4 | 📄 |
| [Tokenrip](products/tokenrip.md) | Closed-source service; MIT CLI | Cloud-hosted | Active | Shared project records across existing agent hosts | 📄 |
| [Todos](products/todos-dev.md) | Closed source | Hybrid | Active | Product workspace for small teams and agents | 📄 |
| [Tutti](products/tutti.md) | Open source (Apache-2.0) | Local-first | Active | Real-time shared workspace for multiple agents | 📄 |
| [Vibemux](products/vibemux.md) | Closed source | Hybrid | Active | AI coding delivery platform | 📄 |
| [WenzAgent](products/wenzagent.md) | Open source (Apache-2.0) | Self-hosted | Active | Dart agent framework with LAN RPC | 📄 |
| [WorkBuddy](products/workbuddy.md) | Closed source | Local-first | Active | AI office automation / multi-agent workspace | 📄 |
| [YYLO](products/yylo.md) | Open source (MIT) | Local-first | Active | Coding-agent orchestration CLI with typed task/merge lifecycle | 📄 |
| [Zano](products/zano.md) | Open source (MIT) | Hybrid | Active | Persistent Claude Code agents in chat | 📄 |
| [Zylos Zalo](products/zylos-zalo.md) | Open source (MIT) | Self-hosted | Active | Zalo channel for Zylos agent runtime | 📄 |

---

## Comparisons

> Cross-cutting comparison tables. See [`comparisons/`](comparisons/).

- [Agent coordination models](comparisons/agent-coordination-models.md) _(Phase 1)_
- [Data ownership & portability](comparisons/data-ownership.md) _(Phase 1)_
- [Local-first vs cloud tradeoffs](comparisons/local-vs-cloud.md) _(Phase 1)_

---

## Contributing

We welcome contributions! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a PR.

**Quick checklist**:
- Use the product template at [`products/_template.md`](products/_template.md)
- One product per PR

If this list saved you evaluation time, please [⭐ star the repo](https://github.com/CiferaTeam/awesome-agents-team) — it helps more teams find these tools.

---

*Licensed under [CC BY-SA 4.0](LICENSE). See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add entries.*
