# Workflow Pattern: Superpowered TDD

> **Status:** Draft
> **Source:** Adapted from `obra/superpowers`

## The Loop

Agentic Engineering requires strict discipline to prevent "drift." The Superpowered TDD workflow enforces a specific state machine for all development tasks.

### 1. Brainstorming (State: `DESIGN`)
**Trigger:** New feature request or complex bug report.
**Rules:**
- NO code is written.
- The agent must ask clarifying questions.
- Output: A unified "Design Document" agreed upon by the human.

### 2. Planning (State: `PLAN`)
**Trigger:** Approved Design Document.
**Rules:**
- Break work into **Atomic Tasks** (2-5 minutes execution time).
- Each task must have:
  - Exact file paths.
  - Verification steps (what command proves it works?).
  - Dependency order.
- **Output:** A `plan.md` file.

### 3. Execution (State: `BUILD`)
**Trigger:** A task from `plan.md`.
**Rules:**
- **RED:** Write the failing test first. Verify it fails.
- **GREEN:** Write the minimal code to pass the test. Verify it passes.
- **REFACTOR:** Clean up the code while keeping tests green.
- **COMMIT:** Git commit after *every* single task.

### 4. Verification (State: `VERIFY`)
**Trigger:** All tasks complete.
**Rules:**
- Run full test suite.
- Perform integration check.
- **Output:** Ready for PR.

## Implementation Guide

To implement this pattern in your agent:
1. Create a `SKILL.md` for each state (`brainstorming`, `writing-plans`, `test-driven-development`).
2. Use a "Router" skill (or root prompt) that detects the current state and forces the agent into the correct workflow.
