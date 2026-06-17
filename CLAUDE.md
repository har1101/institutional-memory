# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A hackathon project (Partner Basecamp 2026) that builds an **Institutional Memory Agent** using Claude Managed Agents API. The agent persists knowledge across sessions via a Memory Store mounted at `/mnt/memory/` in the cloud container. The demo: ask the same question in two sessions with contradicting documents — the agent's answer visibly sharpens.

## Setup and commands

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY="sk-ant-..."

# Run in order:
python create_agent.py       # provisions Agent + Environment + Memory Store
python run_session_1.py      # baseline session with round1 docs
python inspect_memory.py     # check what the agent remembered (--full for full content)
python run_session_2.py      # second session with contradicting round2 docs
python inspect_memory.py     # see how memory was updated

# Stretch: memory curator sub-agent
python stretch_memory_curator.py
```

No test suite. No build step. No linter configured.

## Architecture

All scripts use the Anthropic Python SDK **beta** APIs (`client.beta.agents`, `client.beta.sessions`, `client.beta.environments`, `client.beta.memory_stores`).

**Provisioning flow** (`create_agent.py`):
- Creates a Managed Agent with `agent_toolset_20260401` and a system prompt defining the memory protocol
- Creates a cloud Environment with unrestricted networking
- Creates a Memory Store for cross-session persistence
- Saves IDs to dotfiles (`.agent_id`, `.environment_id`, `.memory_store_id`) — all other scripts read from these

**Session flow** (`run_session_1.py`, `run_session_2.py`):
- Creates a Session attached to the agent + environment + memory store (read_write access)
- Inlines synthetic-data markdown docs into the user message
- Streams events via `client.beta.sessions.events.stream()` / `.send()`
- Writes final agent text to `outputs/session1.txt` or `session2.txt`

**Key event types in the streaming loop**: `agent.message` (text output), `agent.tool_use` (tool calls), `session.status_idle` (agent finished).

**`memory_backend.py` is deprecated** — the project switched from client-side filesystem memory to server-side `memory_stores`. Safe to delete.

## Synthetic data

- `synthetic-data/round1/` — baseline docs (onboarding handbook, access policy, team directory)
- `synthetic-data/round2/` — updates that contradict round1 (policy change, team re-org)

The default scenario is "New-Hire Onboarding Agent" (Card A in `scenario-cards.md`). The test question is hardcoded in both session scripts as `TEST_QUESTION`.

## Stretch goals

Defined in `stretch-goals.md`. `stretch_memory_curator.py` implements the Tier 1 "Memory Curator sub-agent" pattern — a second agent (Haiku model) that curates the main agent's memory store.
