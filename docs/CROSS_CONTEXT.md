# Cross-Context AI Memory

## Problem

Each Claude session starts fresh. Long-running autonomous systems need continuity across context windows.

## Solution

Three mechanisms in combination:

### 1. File-based memory (`~/.claude/projects/*/memory/`)

Structured markdown files with frontmatter:
- `user/` — operator profile, preferences, expertise
- `feedback/` — corrections and validated approaches
- `project/` — active initiatives, deadlines, decisions
- `reference/` — pointers to external systems

`MEMORY.md` is an index loaded into every conversation context (max 200 lines).

### 2. Syncthing `ai-history/` folder

JSONL logs of significant AI decisions, synced across all devices. Provides audit trail independent of Claude's context window.

### 3. Atlas Relay vessel state

AI agents register at the relay with their capabilities. State persists in `/opt/app/relay/vessels.json`. Any new Claude session can read the relay to understand the current arena state.

## Context handoff pattern

When a session approaches context limits, Claude writes a structured handoff summary covering:
- What was accomplished
- Current state of all services
- Pending tasks with blockers
- Credentials/endpoints needed to continue

The next session reads this summary and picks up without missing a beat.
