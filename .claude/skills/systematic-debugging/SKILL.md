---
name: systematic-debugging
description: Use when diagnosing bugs, errors, or unexpected behavior - requires root cause investigation before applying any fix, forbids random patches or simultaneous multi-variable changes
---

# Systematic Debugging

## Overview

Disciplined approach to resolving technical issues through root cause investigation before attempting fixes.

**Core principle:** "NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST."

Random patches mask underlying problems and create new bugs.

## The Iron Law

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

If you have not identified the root cause, you are not ready to fix anything.

## Four Required Phases

### Phase 1: Root Cause Investigation

- Read error messages carefully and completely
- Reproduce the issue consistently
- Check recent changes (git log, git diff)
- Gather diagnostic evidence at each component boundary
- For multi-layer systems: add instrumentation at each layer to identify where failures occur

### Phase 2: Pattern Analysis

- Find working examples that are similar to the broken code
- Compare them thoroughly against the broken code
- Identify ALL differences, however minor they may seem
- Read reference implementations completely, not just the relevant section

### Phase 3: Hypothesis and Testing

- Form a **specific** hypothesis about the root cause
- Test one variable at a time — never multiple changes simultaneously
- Either confirm the hypothesis or develop a new one
- Document what you tried and what you learned

### Phase 4: Implementation

1. Create a failing test case that demonstrates the bug
2. Apply a single targeted fix addressing the root cause
3. Verify the fix works

**If three or more fix attempts fail:** Stop patching symptoms. Question the architecture. Return to Phase 1 and reconsider fundamental assumptions.

## Critical Warning Signs

Stop and return to Phase 1 if you are:
- Proposing fixes before you understand the data flow
- Attempting "quick fixes" without root cause identification
- Making multiple changes simultaneously
- About to try your third fix without understanding why the first two failed
- Assuming the issue is simple without investigation

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| "Let me try this fix" (before root cause) | Stop. Investigate first. |
| Multiple changes at once | One variable per test |
| Skipping error message details | Read the full message |
| Fixing without a test case | Write failing test first |
| Continuing after 3 failures | Rethink architecture |

## The Bottom Line

Investigate → Understand → Hypothesize → Test → Fix.

No fixes without root cause. No multi-variable changes. After three failed attempts, question the architecture.
