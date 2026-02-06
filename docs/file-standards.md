# Agent File Standards

This document defines the standard file structure for OpenClaw-compatible agents. Adhering to these standards ensures portability, continuity, and predictable behavior.

## Core Files

### `AGENTS.md`
**Status**: Mandatory
**Purpose**: The "Root" instruction file. It is the first file an agent reads (or is instructed to read) to understand its operating environment.
**Content**:
- Initialization protocols.
- Memory loading instructions.
- Safety boundaries.
- Tool usage policies.

### `SOUL.md`
**Status**: Recommended
**Purpose**: Defines the agent's persona, tone, and ethical boundaries.
**Content**:
- Personality traits (e.g., "Professional," "Witty").
- Output style (e.g., "Concise," "Verbose").
- Hard constraints (e.g., "Never lie," "Never use emojis").

### `BOOTSTRAP.md`
**Status**: Ephemeral
**Purpose**: Contains one-time setup instructions for a fresh agent instance.
**Lifecycle**:
1. Agent detects `BOOTSTRAP.md`.
2. Agent executes instructions (e.g., "Create memory folder", "Ask user for name").
3. Agent **deletes** `BOOTSTRAP.md` to mark initialization as complete.

### `SKILL.md`
**Status**: Contextual (Per Skill)
**Purpose**: Documentation for a specific tool or capability.
**Usage**: When an agent needs to use a tool (e.g., `web_search`), it should refer to the relevant `SKILL.md` to understand parameters, best practices, and limitations.

### `TOOLS.md`
**Status**: Local/Private
**Purpose**: Environment-specific configuration and "secrets" (though actual secrets should use env vars if possible).
**Content**:
- Specific paths (e.g., `/home/user/workspace`).
- Device names (e.g., "Living Room Camera").
- Personal preferences for tool usage.

### `USER.md`
**Status**: Optional
**Purpose**: Profile of the human user.
**Content**:
- User's name and bio.
- Communication preferences.
- Goals and anti-goals.

## Memory Directory (`memory/`)
**Structure**:
- `memory/YYYY-MM-DD.md`: Daily context logs.
- `MEMORY.md`: Curated long-term knowledge base.
