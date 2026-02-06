# Distribution Standard: Agent Skills

> **Status:** Draft
> **Source:** Adapted from Vercel `skills` ecosystem

## Overview

For agent skills to be universally discoverable and installable, they must follow a standardized packaging format. This allows tools like `npx skills add` to function.

## Structure

A valid Skill Package looks like this:

```text
my-skill/
├── package.json       # Metadata & Dependencies
├── index.ts          # Entry point (optional, if programmatic)
└── skills/
    └── my-capability/
        ├── SKILL.md   # The "Prompt" / Instructions
        └── scripts/   # Executable scripts (Shell/Python/JS)
```

## The `SKILL.md` Standard

This is the interface for the *Agent*. It must contain:

1.  **Description:** What this skill does.
2.  **Triggers:** When the agent should use it (Semantic triggers).
3.  **Usage:** Exact syntax or API calls.
4.  **Examples:** Few-shot examples of correct usage.

### Example `SKILL.md`

```markdown
# Deploy to Production

## Description
Deploy the current project to the production environment using the Vercel CLI.

## When to use
- User asks to "deploy"
- User asks to "go live"

## Instructions
1. Check if `vercel` CLI is installed.
2. Run `vercel --prod`.
3. Return the URL to the user.
```

## Publishing

1.  **Registry:** Publish to `npmjs` (or private registry).
2.  **Discovery:** Add `agent-skill` keyword in `package.json`.
3.  **Manifest:** Ensure `/.well-known/agent.json` points to this package (for ACDP).
