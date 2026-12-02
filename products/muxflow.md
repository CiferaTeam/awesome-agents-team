# Muxflow

> Remote-first tmux IDE for coding agents: run Claude Code, Codex and pi in tmux on local and SSH hosts, and get desktop and Android notifications when an agent needs input.

## Overview

| Field | Value |
|-------|-------|
| **Homepage** | [gal064.github.io/muxflow](https://gal064.github.io/muxflow/) |
| **Repository** | [github.com/gal064/muxflow](https://github.com/gal064/muxflow) |
| **Status** | `Active` |
| **Openness** | `Open source (MIT)` |
| **Deployment** | `Local-first`: desktop app on macOS (Apple Silicon) and Linux, Android client; agents run in tmux on the local machine or on SSH hosts |
| **First release** | 2026-09 |
| **Last release / commit** | 2026-11 (v0.1.42) |
| **Language / Stack** | Rust; native GPUI desktop app, React Native Android app |
| **License** | MIT |

## What It Does

Muxflow is a desktop and Android front end for tmux, built for running coding agents. Each agent runs in a tmux pane on the local machine or on a remote host over SSH, so sessions stay on the host when the app is closed and can be reattached from another machine. Muxflow tracks each Claude Code, Codex and pi agent through agent hooks and notifies the desktop and phone when an agent blocks on a question or finishes. The phone can read an agent's terminal, type or speak a reply, and start new agents.

## Key Mechanisms

- **tmux as the source of truth**: tmux sessions are workspaces and windows are tabs, renames flow both ways, and every pane survives an app restart or a laptop reboot.
- **Multi-host over SSH**: attaches through the user's OpenSSH config; a small helper talks over SSH and a private Unix socket, never a TCP port, and several hosts can be shown side by side.
- **Agent attention tracking**: lifecycle adapters for Claude Code, Codex and pi report blocked, working and done states from reviewable agent hooks; other CLI agents run as ordinary tmux windows.
- **Phone access**: Android notifications open straight into the agent's terminal; voice mode sends a spoken reply and plays the agent's answer back.
- **Screenshot paste over SSH**: a screenshot or file copied locally is uploaded over the same SSH connection and its path dropped into the remote pane, so the agent sees it as a local file.
- **Files, Git and ports**: file browser and editor, diff/stage/commit/push, and one-click port forwarding on the host.
- **Optional chat view**: a chat UI on top of the tmux pane, rendered on the client.
- **Automations**: scheduled agent runs.

## Agent Architecture

- **Agent model**: Multi-agent peer: independent CLI agents side by side in tmux panes, with the human in the loop
- **Coordination mechanism**: tmux sessions on each host plus agent lifecycle hooks; a Muxflow skill lets Claude Code, Codex and OpenCode start, read and message other agents
- **Human oversight**: The human watches every agent's state, gets notified when one needs input, and answers from the desktop or phone

## Data & Storage Model

- **Primary store**: tmux sessions and files on the user's own machines; no Muxflow cloud service
- **Data portability**: High: sessions are plain tmux and the agents' own files
- **Offline capability**: Works on a local machine without internet; remote hosts need an SSH connection. Model calls depend on each agent's provider
- **Vendor lock-in risk**: Low: MIT source, plain tmux and OpenSSH, and the agents are the user's existing CLIs

## Pricing

| Tier | Price | Limits |
|------|-------|--------|
| Open source | $0 | MIT; bring your own agent CLIs and their accounts |

## Ecosystem & Integrations

- **Install**: `curl -fsSL https://github.com/gal064/muxflow/releases/latest/download/install.sh | bash`; DMG and Android APK on the releases page. Needs tmux 3.3+ on each host
- **Agent runtimes**: Claude Code, Codex and pi with lifecycle adapters; any other CLI agent as a plain tmux window
- **API / extensibility**: Agent hooks for adding other agents; Muxflow skill for agents to drive other agents
- **Community**: [GitHub Issues](https://github.com/gal064/muxflow/issues)

## Screenshots / Demo

- [Demo video on the homepage](https://gal064.github.io/muxflow/)
- [README feature GIFs](https://github.com/gal064/muxflow#features)

## References

- [SSH hosts](https://github.com/gal064/muxflow/blob/main/docs/remote-host.md)
- [Agent hooks](https://github.com/gal064/muxflow/blob/main/docs/agent-hooks.md)
- [Automations](https://github.com/gal064/muxflow/blob/main/docs/automations.md)
- [Moving the desktop app to GPUI](https://galvered.com/blog/muxflow-gpui-migration/)
- [The chat UI](https://galvered.com/blog/muxflow-chat-ui/)
- [Releases](https://github.com/gal064/muxflow/releases)
