---
name: dispatching-parallel-agents
description: Use when multiple independent failures or tasks exist across different subsystems - dispatches one focused agent per problem domain to work concurrently rather than investigating sequentially
---

# Dispatching Parallel Agents

## Overview

When multiple independent problems exist, sequential investigation wastes time. Dispatch one agent per independent problem domain to work concurrently.

**Core principle:** Dispatch one agent per independent problem domain. Let them work concurrently.

## When to Use

**Use when:**
- 3+ test files failing with different root causes
- Multiple subsystems broken independently
- Each problem can be understood without context from others
- No shared state between investigations

**Don't use when:**
- Failures are related (fixing one might fix others)
- You need to understand the full system state first
- Agents would interfere with each other's changes

## The Pattern

### 1. Identify Independent Domains

Group failures by what's broken:
```
File A tests: Tool approval flow
File B tests: Batch completion behavior
File C tests: Abort functionality
```

Each domain is independent — fixing tool approval doesn't affect abort tests.

### 2. Create Focused Agent Tasks

Each agent gets:
- **Specific scope:** One test file or subsystem
- **Clear goal:** Make these tests pass
- **Constraints:** Don't change other code
- **Expected output:** Summary of what you found and fixed

### 3. Dispatch in Parallel

All agents run concurrently — send them in a single message.

### 4. Review and Integrate

When agents return:
- Read each summary
- Verify fixes don't conflict
- Run full test suite
- Integrate all changes

## Agent Prompt Structure

Effective prompts are:
- **Focused** on one problem domain
- **Self-contained** with all necessary context (error messages, test names)
- **Explicit** about deliverables

```
Fix failing tests in path/to/file.test.ts.

Failing tests:
- "test name 1" — error: <exact error message>
- "test name 2" — error: <exact error message>

Constraints:
- Do NOT change other test files
- Do NOT just increase timeouts — find the real issue

Return: Summary of root cause and what you changed.
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Overly broad scope ("fix all tests") | Specific, focused assignments |
| Missing necessary context | Provide error messages and test names |
| No constraints specified | Define boundaries for agent changes |
| Unclear expectations | Request explicit summaries of findings |
| Increasing timeouts as a fix | Find the real issue |

## Verification

After agents return:
1. Review each summary
2. Check for conflicts in edits
3. Run full test suite
4. Spot check for systematic errors

## Real Example

**Scenario:** 6 test failures across 3 files after major refactoring

**Approach:** Dispatch 3 parallel agents, one per file

**Result:** 3 problems solved simultaneously with zero conflicts between agent changes

## The Bottom Line

Independent problems → parallel agents → faster resolution.

One agent per domain. Self-contained prompts. Verify integration after.
