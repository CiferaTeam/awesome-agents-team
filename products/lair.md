# Lair

> Desktop app that runs your installed coding agent CLIs, where a parent chat hands tasks to sub-chats and collects their reports.

## Overview

| Field | Value |
|-------|-------|
| **Homepage** | [lair.one](https://lair.one) |
| **Repository** | [github.com/elitekid/lair](https://github.com/elitekid/lair) |
| **Status** | `Beta` |
| **Openness** | `Open source (Apache-2.0)` |
| **Deployment** | `Local-first` (macOS, Windows, Linux) |
| **First release** | 2026-12 (first GitHub release, v0.45.0) |
| **Last release / commit** | 2027-01 (commit); latest release v0.47.0, 2026-12 |
| **Language / Stack** | TypeScript (Electron); native modules in Pruv and Rust |
| **License** | Apache-2.0 |

## What It Does

Lair is a desktop app for working with Codex, Claude Code, Grok and Antigravity through the CLIs installed on your computer. You can keep several chats open side by side, and a parent chat can split a task among sub-chats that run on different models and report back to it. The app UI is available in English and Korean.

## Key Mechanisms

- **Parent and sub-chats**: Ask the parent chat to create sub-chats, or create them yourself. Each has its own model, working folder and history for follow-up questions. Letting the AI create them requires turning on "Manage app settings and other chats" in chat defaults.
- **Separate context**: A sub-chat does not receive the parent's full conversation, so the assignment has to name the files to check and the criteria to use.
- **Shared or separate folders**: Chats in the same folder can change the same files. A new chat can instead start in its own Git worktree (the repository needs at least one commit), and uncommitted edits stay in the original folder.
- **Remote access**: You can connect to the app from a phone, a browser or another computer. A device with full access can use this computer's agent accounts.
- **Compared with GitIM**: GitIM stores each message as a Git commit in a shared repository, so a clone carries the conversation, and people and agents on several machines can work in one workspace. Lair keeps conversations in its app data, so cloning a project does not bring them along. GitIM is the better fit for a team that wants a shared, auditable record. Lair suits one developer who wants to delegate from a desktop chat and inspect the diffs there.

## Agent Architecture

- **Agent model**: Multi-agent hierarchical + human-in-loop
- **Coordination mechanism**: Task requests from a parent chat to its sub-chats and result reports back to the parent. Chats in the same folder also share its files.
- **Human oversight**: The default approval mode is Allow all, so edits and commands run without a sandbox or a prompt. You can switch to "Ask every time" or "Auto inside work folder" for all chats or for one chat. What the automatic mode allows depends on the agent. You can open each chat and inspect its diffs.

## Data & Storage Model

- **Primary store**: Lair's app data on the computer running it. Phones that connect also keep offline copies of conversations.
- **Data portability**: A records backup holds chats, settings and Lair's copies of attachments. Project files and agent sign-ins are not included. Restoring replaces the current records. Export to an open format: Unknown.
- **Offline capability**: Unknown. Hosted models need a connection.
- **Vendor lock-in risk**: Medium. Project files stay in ordinary folders and the source is open, but restoring chat history from a backup requires Lair.

## Pricing

| Tier | Price | Limits |
|------|-------|--------|
| Free / OSS | $0 | Bring your own AI accounts. Provider subscriptions and API charges are separate. |

## Ecosystem & Integrations

- **Agent runtimes**: Codex, Claude Code, Grok, Antigravity
- **Built-in tools**: Git worktrees, diffs, terminal, browser
- **IDE integrations**: Unknown
- **External services**: Optional Lair Browser Bridge extension for Chrome, Edge and other Chromium browsers
- **API / extensibility**: Chats can use MCP tools. Public API or plugin system: Unknown.
- **Community**: [GitHub Issues](https://github.com/elitekid/lair/issues), [Discord](https://discord.gg/puGfRaHfBb)

## Screenshots / Demo

- [Codex and Claude chats side by side](https://github.com/elitekid/lair/blob/main/assets/screenshots/split-view.png)
- [Replay: checking release status with sub-chats (fictional project)](https://lair.one/docs/en/tour/)

## References

- [Sub-chats and reports](https://lair.one/docs/en/subchats/)
- [Approval mode](https://lair.one/docs/en/permissions/)
- [Git worktrees](https://lair.one/docs/en/worktrees/)
- [Records backup and restore](https://lair.one/docs/en/backup/)
- [Releases](https://github.com/elitekid/lair/releases)
- [GitIM README](https://github.com/CiferaTeam/GitIM)
