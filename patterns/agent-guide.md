# Pattern: The `AGENT_GUIDE.md`

> **Status:** Draft
> **Concept:** Documentation for Machines

## The Problem
`README.md` files are written for humans (marketing, high-level overview, screenshots). Agents struggle to extract exact usage patterns, configuration details, and tool definitions from them.

## The Solution
An `AGENT_GUIDE.md` (or `AGENTS.md` in some conventions) is a file specifically optimized for **Context Window Efficiency** and **LLM Comprehension**.

## Key Components

### 1. Semantic Capability Map
Instead of "Features", list "Capabilities" mapped to user intents.

```markdown
- **Intent:** "Verify security" -> **Action:** Run `bin/verify.sh`
- **Intent:** "Install" -> **Action:** Run `npm install` (Node >= 18 required)
```

### 2. Context-Free Examples
Provide self-contained code snippets that an agent can copy-paste without needing to "read around" the edges.

### 3. State Awareness
Explain how to check the state of the system.

```markdown
## State Check
To check if the system is running:
`curl -f http://localhost:8080/health`
Expected output: `{"status": "ok"}`
```

## Placement
Place this file in the root of your repository. Reference it in your system prompt or `BOOTSTRAP.md` so agents know to look for it immediately.
