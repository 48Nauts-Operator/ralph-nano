# Ralph Nano

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/48Nauts-Operator/ralph-nano/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen.svg)](https://github.com/48Nauts-Operator/ralph-nano)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-lightgrey.svg)](https://github.com/48Nauts-Operator/ralph-nano)

**Autonomous AI Agent Orchestrator** — Pure Bash, zero dependencies, runs anywhere.

Ralph Nano executes your PRD-based development workflows autonomously. It connects your AI coding assistant (Claude Code, OpenCode) to your task list and works through stories one-by-one with health monitoring, cost tracking, and full observability.

![Ralph TUI Screenshot](assets/ralph-tui-v1.6.png)

## Table of Contents

- [The Story](#the-story)
- [What is Ralph Nano?](#what-is-ralph-nano)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Terminal UI](#terminal-ui)
- [CLI Reference](#cli-reference)
- [Hybrid LLM Mode](#hybrid-llm-mode)
- [PRD Format](#prd-format)
- [Architecture](#architecture)
- [Nano vs Ultra](#nano-vs-ultra)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## The Story

When I first discovered Geoffrey Huntley's [Ralph Wiggum technique](https://ghuntley.com/ralph/), I was fascinated. An autonomous AI agent that works through PRDs, learns from mistakes, and persists everything to git — built entirely in Bash? I had to try it.

The simplicity was elegant. Pure Bash means it runs *anywhere*: your laptop, a $35 Raspberry Pi, a CI server, an air-gapped machine. No npm, no pip, no dependency hell.

But then I needed **remote control**. I built a mobile-first coding assistant and wanted to watch Ralph work from my phone, start jobs from anywhere, get notifications. That's not Bash territory — WebSockets, secure tunnels, rich reactive UIs need a different stack.

So I built **[Ralph Ultra](https://github.com/48Nauts-Operator/ralph-ultra)** — a TypeScript rewrite with a beautiful TUI, remote access via Tailscale, real-time subagent tracing.

But here's the thing: **I still love the Bash version.**

There's something deeply satisfying about a tool that needs nothing. That runs on a 10-year-old server. That you can read and understand in an afternoon. That embodies the Unix philosophy.

So I kept both. **Nano is the engine. Ultra is the cockpit.**

## What is Ralph Nano?

Ralph Nano implements the [Ralph Wiggum technique](https://ghuntley.com/ralph/) — autonomous task completion through continuous iteration with fresh context.

```
┌─────────────────────────────────────────────────────────────────┐
│                         THE RALPH LOOP                          │
│                                                                 │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│   │  READ    │───▶│  SELECT  │───▶│ EXECUTE  │───▶│  COMMIT  │ │
│   │  PRD     │    │  STORY   │    │  AGENT   │    │ PROGRESS │ │
│   └──────────┘    └──────────┘    └──────────┘    └──────────┘ │
│        ▲                                               │        │
│        └───────────────── REPEAT ◀─────────────────────┘        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Key Principles:**
- **Fresh context each iteration** — Agent starts clean, reads state from files
- **Learnings persisted to disk** — Progress written to files, not memory
- **Git as memory** — All progress committed, nothing lost

## Features

| Category | Features |
|----------|----------|
| **Core** | Autonomous loop, health monitoring, auto-restart on stalls, git safety |
| **Cost Control** | Budget planning, quota management (Claude Pro), hybrid LLM routing |
| **Observability** | Real-time logs, HTML reports, timing database, webhook notifications |
| **Integrations** | Slack, Discord, NTFY, generic webhooks |

### Zero Dependencies

| | Ralph Nano | Typical AI Agents |
|---|------------|-------------------|
| **Install** | `git clone` → done | npm install, pip install... |
| **Size** | ~50KB | 100MB+ |
| **Startup** | Instant | Seconds |
| **Requirements** | `bash`, `tmux`, `jq` | Node.js, Python, packages |
| **Offline** | ✅ | Often ❌ |
| **Raspberry Pi** | ✅ | Usually ❌ |

## Installation

### Prerequisites

| Tool | macOS | Linux (Debian/Ubuntu) | Linux (RHEL/Fedora) | Purpose |
|------|-------|----------------------|---------------------|---------|
| `bash` | ✅ included | ✅ included | ✅ included | Script runtime |
| `tmux` | `brew install tmux` | `sudo apt install tmux` | `sudo dnf install tmux` | Session management |
| `jq` | `brew install jq` | `sudo apt install jq` | `sudo dnf install jq` | JSON processing |
| `git` | `brew install git` | `sudo apt install git` | `sudo dnf install git` | Version control |

**AI CLI (one required):**

```bash
# Option 1: Claude CLI (recommended)
npm install -g @anthropic-ai/claude-code

# Option 2: OpenCode
npm install -g opencode
# or download from https://opencode.ai
```

### Setup

```bash
# Clone
git clone https://github.com/48Nauts-Operator/ralph-nano.git
cd ralph-nano

# Run setup wizard
./scripts/setup.sh

# Add to PATH (add to .bashrc or .zshrc)
export PATH="$PATH:$HOME/.config/ralph-nano/scripts"
```

## Quick Start

```bash
# Navigate to your project (must have prd.json)
cd your-project

# Run Ralph
ralph.sh .

# Or launch the TUI
ralph tui .
```

That's it! Ralph will work through your tasks autonomously.

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `RALPH_HYBRID_MODE` | — | `aggressive` / `balanced` / `conservative` |
| `RALPH_LOCAL_MODEL` | `qwen2.5-coder:32b` | Primary local model |
| `RALPH_QUOTA_THRESHOLD` | `90` | Quota warning % |
| `RALPH_TIMING_BACKEND` | `auto` | `sqlite` / `json` |

### Notifications

```bash
# NTFY
export NTFY_ENABLED=true
export NTFY_TOPIC="ralph-myproject"

# Slack
export RALPH_SLACK_WEBHOOK="https://hooks.slack.com/..."

# Discord  
export RALPH_DISCORD_WEBHOOK="https://discord.com/api/webhooks/..."
```

### Storage Locations

```
~/.ralph-nano/
├── timing.db           # SQLite timing database
├── timing-db.json      # JSON fallback
└── config/             # Global configuration
```

## Terminal UI

Ralph Nano includes a tmux-based TUI for real-time monitoring.

```bash
ralph tui                    # Current directory
ralph tui /path/to/project   # Specific project
```

### Layout

| Panel | Content |
|-------|---------|
| **Left** | PRD progress: ✓ done, ▸ in progress, ○ pending |
| **Right** | Live logs, status, monitoring |
| **Bottom** | Command input |

### Slash Commands

| Command | Description |
|---------|-------------|
| `/run` | Start Ralph |
| `/stop` | Stop Ralph |
| `/status` | System status (quota, hybrid, timing) |
| `/logs` | Browse log files |
| `/monitor` | Live monitor view |
| `/report` | Generate HTML report |
| `/help` | Show help |
| `/quit` | Exit |

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `1` | Monitor view |
| `2` | Status view |
| `3` | Logs view |
| `?` | Help |
| `r` | Run |
| `s` | Stop |

## CLI Reference

### Main Commands

```bash
ralph.sh /path/to/project              # Run (auto iterations)
ralph.sh /path/to/project 50           # Run with 50 iterations
ralph.sh --status /path/to/project     # Check status
ralph.sh --report /path/to/project     # Generate report
```

### Options

| Option | Description |
|--------|-------------|
| `--skip-budget` | Skip budget prompt |
| `--no-monitor` | Run without health monitoring |
| `--hybrid MODE` | Enable hybrid LLM mode |
| `--worktree` | Create git worktree |
| `--branch NAME` | Specify branch name |

### Utility Scripts

| Script | Purpose |
|--------|---------|
| `ralph-budget.sh` | Budget estimation |
| `ralph-quota.sh` | Claude Pro quota management |
| `ralph-hybrid.sh` | LLM routing configuration |
| `ralph-timing-db.sh` | Timing database stats |

## Hybrid LLM Mode

Route simple tasks to local LLMs, save 70%+ on API costs.

### Setup

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull models
ollama pull qwen2.5-coder:32b
ollama pull qwen2.5-coder:7b

# Run with hybrid mode
ralph.sh --hybrid balanced /path/to/project
```

### Modes

| Mode | Local | API | Best for |
|------|-------|-----|----------|
| `aggressive` | 90% | 10% | Hobby projects, max savings |
| `balanced` | 70% | 30% | Production work |
| `conservative` | 40% | 60% | Quality-critical |
| `api-only` | 0% | 100% | Cloud only |
| `local-only` | 100% | 0% | Air-gapped environments |

### Supported Providers

| Provider | Setup |
|----------|-------|
| **Ollama** | `ollama serve` (easiest) |
| **LM Studio** | Start server in app |
| **vLLM** | `vllm serve <model>` |
| **OpenAI-compatible** | Set `RALPH_LOCAL_ENDPOINT` |

## PRD Format

```json
{
  "project": "my-project",
  "description": "Project description",
  "branchName": "ralph/my-project",
  "userStories": [
    {
      "id": "US-001",
      "title": "Implement login",
      "description": "Create login page with email/password",
      "acceptanceCriteria": [
        "Form validates email format",
        "Shows error on invalid credentials",
        "Redirects to dashboard on success"
      ],
      "complexity": "medium",
      "passes": false
    }
  ]
}
```

**Required fields:**
- `userStories[].id` — Unique identifier
- `userStories[].passes` — Must be `false` initially (Ralph sets `true` when done)

**Optional fields:**
- `complexity` — `simple` / `medium` / `complex` (for ETA calculation)
- `branchName` — Git branch (default: `ralph/{project}`)

## Architecture

### Project Structure

```
ralph-nano/
├── scripts/
│   ├── ralph.sh           # Main orchestrator
│   ├── ralph-monitor.sh   # Health monitoring, auto-restart
│   ├── ralph-budget.sh    # Budget estimation
│   ├── ralph-quota.sh     # Claude Pro quota management
│   ├── ralph-hybrid.sh    # LLM routing
│   ├── ralph-timing-db.sh # Timing database
│   ├── ralph-tui.sh       # TUI launcher
│   ├── ralph-tui-*.sh     # TUI panel components
│   └── setup.sh           # Installation wizard
├── docs/                  # Documentation
├── bin/                   # Symlinks
└── assets/                # Screenshots
```

### How It Works

1. **Validates project** — Checks for `prd.json`
2. **Creates branch** — Auto-creates `ralph/{project}` if on main
3. **Starts monitor** — Launches health monitoring in tmux
4. **Executes loop** — Works through stories one-by-one
5. **Commits progress** — Each story completion committed to git
6. **Sends notifications** — Webhooks on completion/errors
7. **Generates report** — Creates `ralph-report.html`

### Files Created

```
your-project/
├── prd.json              # You create this
├── progress.txt          # Ralph writes learnings
├── logs/                 # Detailed logs
├── ralph-report.html     # Generated report
└── .ralph-*/             # Internal state
```

## Nano vs Ultra

| If you need... | Choose |
|----------------|--------|
| Run on servers, CI/CD, containers | **Nano** |
| Zero dependencies | **Nano** |
| Air-gapped / offline environments | **Nano** |
| SSH and forget | **Nano** |
| Beautiful reactive TUI | **Ultra** |
| Remote control via Tailscale | **Ultra** |
| Watch from your phone | **Ultra** |
| Subagent tracing tree view | **Ultra** |

**Nano is the engine. Ultra is the cockpit.**

→ [Ralph Ultra](https://github.com/48Nauts-Operator/ralph-ultra)

## Contributing

### Development

```bash
# Check syntax
for f in scripts/*.sh; do bash -n "$f" && echo "✓ $f"; done

# Test components
./scripts/ralph-timing-db.sh --status
./scripts/ralph-quota.sh --status
./scripts/ralph-hybrid.sh --status
./scripts/ralph.sh --help
```

### Guidelines

- Use `set -euo pipefail` in all scripts
- Support both macOS and Linux
- Use `jq` for JSON operations
- Follow existing naming conventions

See [AGENTS.md](AGENTS.md) for detailed development guidelines.

## License

MIT License — see [LICENSE](LICENSE) for details.

## Acknowledgments

- **[Geoffrey Huntley](https://ghuntley.com/ralph/)** — Creator of the Ralph Wiggum technique
- **[snarktank/ralph](https://github.com/snarktank/ralph)** — Original inspiration
- **48Nauts Team** — Development and maintenance

---

<p align="center">
  <strong>Ralph Nano</strong> — The engine that runs anywhere.<br>
  <a href="https://github.com/48Nauts-Operator/ralph-ultra">Want remote control? Try Ralph Ultra →</a>
</p>
