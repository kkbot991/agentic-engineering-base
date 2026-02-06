# Workflow Patterns

Agentic engineering requires structured patterns to handle asynchronous events, user interactions, and system maintenance.

## 1. The Heartbeat Pattern
**Problem**: Agents are typically reactive (waiting for user input).
**Solution**: A periodic "Heartbeat" event triggers the agent to check for background tasks.
**Flow**:
1. System sends a `HEARTBEAT` prompt (e.g., every 15-30 mins).
2. Agent reads `HEARTBEAT.md` (checklist).
3. Agent checks:
   - Email/Messaging inboxes.
   - Calendar events.
   - System health.
4. **Decision**:
   - If nothing new: Reply `HEARTBEAT_OK`.
   - If action needed: Perform action and notify user.

## 2. Event-Driven Hooks
Agents rely on specific file triggers to manage their lifecycle:
- **Startup Hook**: Triggered by the presence of `BOOTSTRAP.md` or the instruction to read `AGENTS.md`.
- **Session Start**: The routine of reading `memory/YYYY-MM-DD.md` ensures the agent "wakes up" with context.

## 3. Chat-Ops & Slash Commands
Control the agent's behavior directly through the chat interface.

### Slash Commands
Standardized inputs that bypass natural language processing for deterministic actions.
- `/status`: Check agent health and runtime info.
- `/clear`: Reset short-term context.
- `/help`: List available tools and commands.

### Inline Capabilities
Modern agents can use UI elements within the chat:
- **Buttons**: For binary choices (Yes/No, Approve/Reject).
- **Forms**: For structured data entry.

## 4. Sub-Agent Delegation
**Pattern**: "Manager-Worker"
- **Manager**: The main agent communicating with the user.
- **Worker**: An ephemeral agent spawned to handle a specific, long-running, or complex task.
- **Mechanism**: The Manager uses a tool (e.g., `nodes.run`) to spin up a Worker with a specific `system_prompt` and goal.
