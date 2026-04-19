---
name: subagent-driven-development
description: Use when executing implementation plans with independent tasks in the current session - dispatches fresh subagent per task with two-stage review (spec compliance then code quality)
---

# Subagent-Driven Development

## Overview

Execute implementation plans by dispatching specialized subagents for each task, with two-stage review after each.

**Core principle:** Fresh subagent per task + two-stage review (spec then quality) = high quality, fast iteration.

## When to Use

Use when:
- You have a concrete implementation plan
- Tasks are mostly independent
- You're completing work in the current session

Don't use when:
- Tasks are tightly coupled (fix one affects others)
- Working across parallel sessions

## The Execution Cycle

For each task in the plan:

### Step 1: Dispatch Implementer Subagent

Dispatch with:
- Complete task context (exact steps from plan)
- Relevant codebase context (file paths, existing patterns)
- Clear deliverable: "Implement task N from the plan"
- Constraint: "Report status as DONE, DONE_WITH_CONCERNS, NEEDS_CONTEXT, or BLOCKED"

**Model selection:**
- Mechanical tasks → economical model
- Integration work → standard model
- Architectural decisions → most capable model

### Step 2: Handle Subagent Status

| Status | Action |
|--------|--------|
| DONE | Proceed to spec review |
| DONE_WITH_CONCERNS | Address concerns, then spec review |
| NEEDS_CONTEXT | Provide missing information, re-dispatch |
| BLOCKED | Escalate to human partner or restructure task |

**Never ignore BLOCKED status. Never force retry without substantive changes.**

### Step 3: Spec Compliance Review

Dispatch code-reviewer subagent:
- Does implementation match the plan requirements?
- Are all specified behaviors present?

If issues found → implementer fixes → re-review.

### Step 4: Code Quality Review

Dispatch code-reviewer subagent:
- Correctness, clarity, edge cases
- No unnecessary complexity
- Follows existing codebase patterns

If issues found → implementer fixes → re-review.

### Step 5: Next Task

Mark task complete. Proceed to next task.

### Step 6: After All Tasks Complete

Use the `finishing-a-development-branch` skill.

## Critical Red Flags

**Never:**
- Skip review stages
- Proceed with unresolved issues
- Dispatch multiple implementer subagents concurrently (causes conflicts)
- Manually correct subagent output (re-dispatch instead)

**Always:**
- Spec review before quality review (order matters)
- Fresh subagent per task (prevents context pollution)
- Two-stage review for every task

## Integration

**Requires:**
- `using-git-worktrees` — REQUIRED before starting
- `writing-plans` — creates the plan this skill executes
- `requesting-code-review` — used in Steps 3 and 4
- `finishing-a-development-branch` — called after all tasks complete

## The Bottom Line

Fresh subagent per task. Two reviews per task. No shortcuts.

Spec compliance first, then code quality. Stop on BLOCKED.
