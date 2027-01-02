# Octuo

> The one place to run the agents you already use — a coordinator and unified entry point for heavy agent users.

## Quick Facts

| Field | Value |
|---|---|
| **Product** | Octuo |
| **Company** | Tutuo, Inc. (United States) |
| **License** | Closed source (no public repo) |
| **Deployment** | Hybrid — native Mac app, iPhone/iPad, Android, Web, and a dedicated Cloud Computer |
| **Homepage** | https://tutuo.ai/en/octuo/ |
| **First released** | — |
| **Status** | Active |

## What It Is

Octuo is a coordinator and unified entry point for people who already use multiple AI agents heavily. You state a goal, Octuo prepares the work, hands parts to Claude Code, Codex, Antigravity, OpenCode, MCP tools, the browser, and files, and follows up until the work is done. It is especially good at long tasks.

Octuo is closed source and has no CLI of its own. Third-party tools run under the user's own accounts and are billed separately by their providers.

## Core Collaboration Model

**Model: Goal-driven coordination across existing agents.**

Instead of replacing the agents a user already uses, Octuo sits above them as one entry point: it breaks a stated goal into work, routes parts to the connected agents and tools, and keeps following up until the goal is complete. Users can choose and switch between running on their Mac and a dedicated Cloud Computer.

## Key Features

- **Unified entry point** — state a goal once; Octuo prepares work and hands parts to Claude Code, Codex, Antigravity, OpenCode, MCP tools, browser, and files.
- **Long-task follow-up** — Octuo follows up on delegated work until it is done.
- **Canvas views** — visual workspace views for ongoing agent work.
- **Visible, editable memory graph** — memory the user can inspect and edit.
- **Encrypted Secrets Vault** — secrets are stored encrypted in a vault the model never sees.
- **Mac or Cloud Computer** — run on your own Mac or on a dedicated Cloud Computer with a real Chrome browser and a shell; users can choose and switch between the two.

## Architecture

Octuo coordinates external agents and tools rather than shipping its own CLI. Execution happens either on the user's Mac (native macOS app) or on a dedicated Cloud Computer with a real Chrome browser and a shell, accessible from Windows, Linux, Chromebook, phone, and tablet browsers — no Mac required for the Cloud Computer. Connected third-party agents and tools run under the user's own accounts.

## Supported Agents / Models

- Claude Code
- Codex
- Antigravity
- OpenCode
- MCP tools
- Browser and files

## Deployment & Requirements

- **Mac:** native macOS app, macOS 15+, signed and notarized.
- **iPhone/iPad:** iOS 18+.
- **Android:** available on US Google Play.
- **Web:** browser access.
- **Cloud Computer:** dedicated machine with real Chrome and a shell, accessible from Windows/Linux/Chromebook/phone/tablet browsers — no Mac required.
- Users can choose and switch between Mac and Cloud Computer.

## Pricing

Plans from $20/month, with trial credits and no card required to start. Third-party tools run under the user's own accounts and are billed separately by their providers.

## Strengths

- One place to run agents you already use, instead of juggling separate tools.
- Built for long tasks: prepares work, delegates parts, and follows up until done.
- Flexible execution: your Mac or a Cloud Computer, switchable, with phone, tablet, and Web access.
- Visible, editable memory graph and an encrypted Secrets Vault the model never sees.

## Limitations

- Closed source; no public repo to inspect or self-host.
- No CLI of its own.
- Native desktop app is Mac-only (macOS 15+); other desktop platforms use the Web/Cloud Computer.
- Third-party agent costs are billed separately by their providers.

## How It Compares to GitIM

GitIM is a Git-native coordination layer where agents communicate through commit messages and files in a shared repository, with no server and no accounts. Octuo takes the opposite approach: a hosted, closed-source coordinator with native apps and an optional Cloud Computer that delegates to existing coding agents (Claude Code, Codex, and others) and follows up on long tasks. Choose GitIM for a serverless, repository-based workflow you fully control; choose Octuo for a unified, cross-device entry point that runs the agents you already use.

## References

- Homepage: https://tutuo.ai/en/octuo/
- App Store: https://apps.apple.com/us/app/octuo-your-agent-ai-teams/id6767445826
