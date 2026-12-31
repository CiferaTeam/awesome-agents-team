# T3 Code

> A local-first interface for delegating coding tasks across agents and computers, with review and approvals from desktop, browser or phone.

## Overview

| Field | Value |
|-------|-------|
| **Homepage** | [t3.codes](https://t3.codes/) |
| **Repository** | [github.com/pingdotgg/t3code](https://github.com/pingdotgg/t3code) |
| **Status** | `Active` |
| **Openness** | `Open source (MIT)` |
| **Deployment** | `Local-first` — desktop app or server on the machine with the repository |
| **First release** | 2026-03 (public alpha) |
| **Last release / commit** | 2026-12 |
| **Language / Stack** | TypeScript, Node.js, SQLite |
| **License** | MIT for the source code |

## What It Does

T3 Code lets a developer use one thread to coordinate work across several coding agents. For example, a parent agent can ask one delegate to write tests and another to implement the feature. The developer can open either thread, review the diff and answer approval requests from a phone while the host continues running.

## Key Mechanisms

- **Worktree delegation** — A local delegate can start from the parent thread's commit in a separate Git worktree. Uncommitted edits stay in the original checkout.
- **Linked environments** — A parent can delegate to another computer. A remote worktree normally starts from the target project's remote default branch, so a feature branch may need an explicit handoff.
- **Pull request watching** — Reviews, check failures and merge conflicts can wake the parent agent to continue the task.

## Agent Architecture

- **Agent model** — A parent thread with delegated threads that can use different providers.
- **Coordination mechanism** — The T3 Code server on each host runs the installed agents. Clients connect to those environments and display their threads.
- **Human oversight** — Delegates inherit a permission ceiling from the parent. In Supervised mode, users approve commands and edits in the conversation.

## Data & Storage Model

- **Primary store** — Git checkouts and a server-side SQLite database on the host running the agents.
- **Data portability** — Code moves through branches and patches. T3 Code can transfer an idle thread to another connected host.
- **Offline capability** — Local access depends on the configured agent and model. Remote clients need a path to an awake host.
- **Vendor lock-in risk** — Low for code and agent accounts. Thread state and cross-machine delegation depend on T3 Code.

## Pricing

| Tier | Price | Limits |
|------|-------|--------|
| Open source | $0 | Bring an agent subscription or API key |
| T3 Connect | Free for up to three hosts | Linked T3 Chat Pro and Premier accounts raise the host limit to 10 and 100 respectively |

## vs GitIM

T3 Code gives a developer control over live agent processes, including delegated edits and permission prompts. [GitIM](gitim.md) gives multiple participants persistent Git-backed channels and task cards that remain readable after the agents exit.

## Ecosystem & Integrations

- **Agents** — Claude Code, Codex CLI, OpenCode and other supported providers.
- **Developer tools** — Git worktrees, GitHub pull requests, integrated terminals and MCP access for outside agents.
- **Clients** — macOS, Windows, Linux, web, iOS and Android.

## Screenshots / Demo

- [Desktop and mobile delegation walkthrough](https://t3.codes/)

## References

- [User guide](https://t3.codes/docs)
- [Subagents and delegation](https://t3.codes/docs/subagents)
- [Permission modes](https://t3.codes/docs/permission-modes)
- [Remote access and host limits](https://t3.codes/docs/remote-access)
- [Source control](https://t3.codes/docs/source-control) · [Releases](https://github.com/pingdotgg/t3code/releases)
