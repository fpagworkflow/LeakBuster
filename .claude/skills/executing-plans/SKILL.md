---
name: executing-plans
description: Use when implementing a previously written plan - loads plan, reviews critically, executes tasks sequentially with verification, stops on blockers rather than forcing through
---

# Executing Plans

## Overview

Structured implementation of written plans with sequential task execution and review checkpoints.

**Core principle:** Follow the plan exactly. Stop and ask when blocked. Don't guess.

**Announce at start:** "I'm using the executing-plans skill to implement this plan."

## Required Setup

Before executing any tasks, ensure an isolated workspace exists:
- **REQUIRED:** Use the `using-git-worktrees` skill to create an isolated branch

**Never start implementation on main/master without explicit user consent.**

## The Process

### Step 1: Load and Review Plan

1. Read the plan document completely
2. Review critically — identify questions or concerns
3. **If concerns exist:** Raise them with your human partner BEFORE proceeding
4. Proceed only when the plan is clear and unambiguous

### Step 2: Execute Tasks Sequentially

For each task:
1. Mark task as **in_progress** (use TodoWrite)
2. Follow the task steps precisely
3. Run specified verification commands
4. Confirm the output matches expected results
5. Mark task as **completed** only after verification passes

### Step 3: Complete Development

After all tasks are verified:
- Use the `finishing-a-development-branch` skill to conclude the work

## Critical Safeguards

**Stop immediately when:**
- A blocker is encountered (missing dependency, unclear instruction)
- Tests fail unexpectedly
- The plan's next step conflicts with codebase reality
- You are unsure how to proceed

**Never:**
- Force through blockers by guessing
- Skip verification steps
- Mark a task complete without running verification
- Proceed to the next task while the current one has failing tests

**Always:**
- Ask for clarification rather than guessing
- Run the exact commands specified in the plan
- Report actual output, not assumed output

## Integration

**Depends on:**
- `using-git-worktrees` — workspace isolation (REQUIRED before starting)
- `writing-plans` — creates the plan this skill executes
- `finishing-a-development-branch` — completes development after all tasks done

**Note:** Subagent-driven development produces significantly higher quality output when available. Consider the `subagent-driven-development` skill for complex plans.

## The Bottom Line

Load → Review → Execute sequentially → Verify each → Finish.

Stop and ask rather than guess. Don't force through blockers.
