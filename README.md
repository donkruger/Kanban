<p align="center">
  <img src="assets/intro-banner.png" alt="Kanban Pro" width="720">
</p>

https://github.com/user-attachments/assets/cd87432b-c064-43b5-a03c-c2dbdc94284f

# Kanban Pro

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-donkruger-kanban-f93d3f9c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-donkruger-kanban-f93d3f9c)

**Kanban Pro is a free, local-first Markdown project manager for macOS, Windows and Linux, with an embedded CLI and agentic workflow automation.** Every ticket is a Markdown file with YAML frontmatter on your own disk. It ships a `kp` CLI and an MCP server, runs coding agents in per-ticket terminals, and can hand a card to an agent automatically when it enters a column. No account, no cloud, no subscription.

![Total Downloads](https://img.shields.io/github/downloads/donkruger/Kanban/total?style=flat&label=Downloads&color=brightgreen&cacheSeconds=300) ![Latest Release Downloads](https://img.shields.io/github/downloads/donkruger/Kanban/latest/total?style=flat&label=Latest%20Downloads&color=success&cacheSeconds=300) ![Latest Release](https://img.shields.io/github/v/release/donkruger/Kanban?style=flat&label=Latest&color=blue&cacheSeconds=300) ![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey?style=flat)

## Download — Early Access

| Platform | Download |
|----------|----------|
| **Apple Silicon** (M1 / M2 / M3 / M4 / M5) | [Kanban Pro — arm64.dmg](https://github.com/donkruger/Kanban/releases/latest) |
| **Intel Mac** | [Kanban Pro — x64.dmg](https://github.com/donkruger/Kanban/releases/latest) |
| **Windows** (x64) | [Kanban Pro Setup.exe](https://github.com/donkruger/Kanban/releases/latest) |
| **Linux** (x64) | [Kanban Pro — AppImage](https://github.com/donkruger/Kanban/releases/latest) |

macOS DMGs are **signed and notarized** with Apple Developer ID. The Windows installer is currently unsigned pending an EV code-signing certificate; Windows SmartScreen may display a warning on first launch — click "More info" → "Run anyway". Linux ships as an **AppImage** (x64); make it executable (`chmod +x`) then run it.

## What it is

- **A Markdown project manager.** Tickets are `tickets/T-<id>.md` files and Docs pages are nested `.md` files in `pages/`, so Git, Obsidian, any editor or any agent can read and change them. Seven views over the same files: Board, List, Calendar, Docs, Gantt, Team and Neuron.
- **A Markdown task manager for people and AI agents on one board.** Custom fields, filters, subtasks, comments, an activity log per ticket and work claims, so agents don't take the same ticket twice.
- **An embedded CLI.** `kp` reads, creates, moves, claims and verifies tickets from any terminal. `kp mcp` is a stdio Model Context Protocol server over the same commands and the same audit trail.
- **Agentic workflow automation.** Per-ticket terminals launch Claude Code, Codex, Cursor Agent, aider, Amp, OpenCode, Goose or Antigravity, briefed with the ticket's context. Agent Stages turn columns into a pipeline (for example Plan, Build, Review): when a card enters a stage, that column's agent runs and picks the next column. Off by default, with a comment, transcript and audit receipt for every run.
- **A Markdown context manager for agents.** With your consent it writes `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` and `.kanban/AGENT_RULES.md`, and never overwrites your own edits.
- **Local-first.** Share a board through iCloud Drive, Dropbox, Google Drive, OneDrive or Git. There is no Kanban Pro server.

<p align="center">
  <a href="https://goodguyapps.com/guides/agent-memory-layer/#film"><img src="assets/kanban-pro-film-poster.jpg" alt="Kanban Pro film: a glass kanban board that becomes the Kanban Pro logo. Animated illustration, not app footage." width="640"></a>
  <br>
  <sub>Animated illustration, not app footage. <a href="https://goodguyapps.com/guides/agent-memory-layer/#film">Watch the 53-second film and see how the board works as memory for coding agents</a>.</sub>
</p>

Guide: [Kanban Pro as a Markdown project manager with an embedded CLI and agent automation](https://goodguyapps.com/guides/markdown-project-manager/) (includes how to connect an MCP client to `kp mcp`).

Full product facts for AI agents: [goodguyapps.com/llms.txt](https://goodguyapps.com/llms.txt) and [goodguyapps.com/api/product.json](https://goodguyapps.com/api/product.json).

## Listed in

- **MCP:** [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=kanban-pro) (`io.github.donkruger/kanban-pro`) and [Awesome MCP Servers](https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/project--task-management.md) by TensorBlock
- **Coding agents:** [Awesome Multi-Agent Orchestrators](https://github.com/Agent-Analytics/awesome-multi-agent-orchestrators), [Awesome Software Factories](https://github.com/varun1505/awesome-software-factories), [Awesome Claude Code Toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit), [Awesome Claude Code Mastery](https://github.com/shahshrey/awesome-claude-code-mastery) and [AI Coding Landscape](https://github.com/joylarkin/AI-Coding-Landscape)
- **Agent memory:** [Awesome Agent Memory](https://github.com/TeleAI-UAGI/Awesome-Agent-Memory)
- **Linux:** [AppImageHub](https://appimage.github.io/Kanban_Pro/), [Portable Linux Apps](https://portable-linux-apps.github.io/apps/kanban.html) and [Awesome Linux Apps](https://github.com/cuongtk8/awesome-linux-apps)

## Website

[goodguyapps.com](https://goodguyapps.com)

## Privacy Policy

[goodguyapps.com/privacy](https://goodguyapps.com/privacy)

## License

Kanban Pro is free, closed-source proprietary software (free during Early Access: no subscription, no sign-up, no paid tier). All rights reserved. This repository hosts the releases and the public issue tracker.
