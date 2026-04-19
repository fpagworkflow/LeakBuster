---
name: requesting-code-review
description: Use after completing tasks in subagent-driven development, after major features, or before merging to main - dispatches code-reviewer subagent with focused context for spec compliance and quality review
---

# Requesting Code Review

## Overview

Systematic approach to requesting code reviews using a code-reviewer subagent with precisely crafted context.

**Core principle:** Review early, review often. Reviewer receives focused context about the work product — never your full session history.

## When Reviews Are Required

**Mandatory:**
- After completing tasks in subagent-driven development
- After major feature implementations
- Before merge to main

**Recommended:**
- When stuck on a problem
- Before refactoring
- After complex bug fixes

## The Process

### Step 1: Get Git SHAs

```bash
# Get base commit (where feature branch diverged)
git merge-base HEAD main

# Get current HEAD
git rev-parse HEAD
```

### Step 2: Dispatch Code-Reviewer Subagent

Dispatch with this template:

```
You are reviewing code changes. Please evaluate:

**What was implemented:** <brief description>

**Requirements/Plan:** <link to plan doc or paste key requirements>

**Base commit:** <SHA from merge-base>
**Current commit:** <HEAD SHA>

**Description:** <1-2 sentences on the approach taken>

Review for:
1. Spec compliance — does the implementation match requirements?
2. Code quality — correctness, clarity, edge cases, potential bugs

Report findings as: Critical / Important / Minor
```

### Step 3: Handle Feedback

| Severity | Action |
|----------|--------|
| Critical | Fix immediately before proceeding |
| Important | Fix before moving to next task |
| Minor | Note for later resolution |

## Key Principles

- **Reviewer receives precisely crafted context** — never your session's accumulated history
- **Respectful pushback is allowed** — if feedback is technically incorrect, say so with evidence
- **Don't skip reviews** — even "simple" changes benefit from review

## Red Flags

**Never:**
- Skip reviews because the change "seems simple"
- Ignore Critical findings
- Proceed to the next task with unfixed Important issues
- Dismiss valid technical feedback without cause

**If disagreeing with reviewer:**
- Provide technical reasoning
- Show evidence the code works correctly
- Involve your human partner if architectural

## Integration

**Called by:**
- `subagent-driven-development` — after each task completes
- Manual invocation before merging to main

**Uses:**
- `receiving-code-review` — for handling the review response

## The Bottom Line

Get the git SHAs. Dispatch reviewer with focused context. Act on findings.

Don't skip. Don't ignore Critical issues.
