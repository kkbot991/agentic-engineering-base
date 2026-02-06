# Skill Architecture

In Agentic Engineering, "Skills" are the bridge between the LLM's reasoning capabilities and the external world.

## The Skill Unit
A Skill is a self-contained unit of capability. It typically consists of:
1. **Executable/Interface**: The actual code (CLI tool, API wrapper, server).
2. **Definition (`SKILL.md`)**: The instruction manual for the agent.
3. **Manifest**: A machine-readable definition (JSON/YAML) exposing the tool signature to the LLM (function calling).

## Consumption Model
How an agent "learns" a skill:

1. **Discovery**: The agent sees the tool in its available tool definition list (system prompt).
2. **Reference**: If the agent is unsure how to use it, it reads `SKILL.md`.
3. **Execution**: The agent calls the tool via its tool-use API (e.g., `web_search(query="...")`).
4. **Feedback**: The tool returns output (text, JSON, error), which becomes part of the conversation history.

## The Model Context Protocol (MCP) Connection
OpenClaw and modern frameworks increasingly adopt MCP or similar standards to decouple *tools* from *agents*.
- **MCP Servers**: Standalone services that expose tools.
- **MCP Clients**: The agent runtime (OpenClaw) that connects to servers and presents tools to the LLM.

## Best Practices
- **Atomic Tools**: One tool should do one thing well (`read_file`, not `manage_filesystem`).
- **Human-Readable Output**: Tool output should be concise and easy for the LLM to parse (Markdown or JSON).
- **Error Handling**: Tools should return descriptive errors, allowing the agent to self-correct.
