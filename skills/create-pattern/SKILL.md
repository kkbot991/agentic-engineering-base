# Create Pattern
> **Standard:** Vercel Agent Skills

## Description
Guides the agent through creating a new Agentic Engineering pattern document that adheres to the repository's strict standards.

## When to use
- User asks to "document a new pattern".
- User wants to "add a workflow".
- User provides a link to a new framework (e.g., "Add patterns from LangChain").

## Instructions
1.  **Analyze the Input**: Determine if it's a *Workflow*, a *File Standard*, or an *Architecture*.
2.  **Select Template**:
    - **Workflow**: Use `patterns/workflow-tdd.md` as reference.
    - **Standard**: Use `patterns/distribution-standard.md` as reference.
3.  **Draft Content**:
    - Must include `> **Status:** Draft` header.
    - Must include `> **Source:** [Origin]` header.
    - Must have a "How to Implement" section.
4.  **Save**: Write to `patterns/<kebab-case-name>.md`.
