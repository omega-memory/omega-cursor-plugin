# OMEGA — Cursor Plugin

Persistent memory for AI coding agents. Give your Cursor agent the ability to remember decisions, learn from past sessions, and coordinate across workflows.

## What it does

- **Remembers across sessions** — Decisions, preferences, and lessons persist automatically
- **Semantic search** — Find relevant context from past work using natural language
- **Auto-capture** — Key decisions and debugging lessons are stored without manual effort
- **Multi-agent coordination** — File locking, task queues, and session management for parallel agents
- **Local-first** — Everything runs on your machine with SQLite + ONNX embeddings. No cloud, no API keys

## Prerequisites

Install OMEGA before enabling this plugin:

```bash
pip install omega-memory[server]
omega setup
omega doctor
```

Requires Python 3.11+. See [full installation guide](https://github.com/omega-memory/omega-memory#quick-install).

## What's included

| Component | Description |
|-----------|-------------|
| **MCP Server** | Connects Cursor to OMEGA's 25 memory tools |
| **Rule** | Guides the AI agent on when and how to use memory |
| **Skill** | Provides structured memory operations (query, store, checkpoint) |

## How it works

Once installed, your Cursor agent will:

1. Load context from previous sessions when starting new work
2. Search past decisions before suggesting approaches
3. Store important decisions and lessons automatically
4. Checkpoint session state for seamless handoffs

## Links

- [OMEGA GitHub](https://github.com/omega-memory/omega-memory)
- [Documentation](https://omegamax.co)
- [PyPI](https://pypi.org/project/omega-memory/)
