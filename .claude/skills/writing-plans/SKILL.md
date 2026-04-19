---
name: writing-plans
description: Use when creating an implementation plan after design is approved - produces bite-sized tasks with complete code, exact file paths, and verification steps; no placeholders allowed
---

# Writing Plans

## Overview

Create detailed implementation plans with bite-sized tasks that include complete code examples, exact file paths, and testable verification steps.

**Core principle:** Plans must be complete enough that an engineer with codebase context but no feature context can execute them without questions.

**Document Location:** `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`

## Plan Structure

### File Map

List all files to be created or modified, with a one-line description of each file's role in the feature.

### Tasks

Each task must:
- Take **2-5 minutes** to complete
- Follow TDD patterns: test → run → implement → verify → commit
- Include **complete code** — no placeholder language like "add validation" or "handle edge cases"
- Specify **exact file paths** — never "the user file" or "the component"
- Specify **exact commands** and expected outputs

## Critical Rules

**Completeness:**
- No "TBD," "TODO," or similar gaps
- No references to undefined types or functions
- No "implement the logic here" placeholders
- Every step includes actual code, not descriptions of code

**Consistency:**
- Type consistency across all tasks
- DRY — don't repeat information already in the codebase
- YAGNI — don't plan features that aren't required

**Granularity:**
- Each task = one small, committable unit of work
- If a task would take more than 5 minutes, break it down further

## Task Format

```markdown
## Task N: <Verb> <Noun>

**File:** `path/to/file.ts`

**Test (RED):**
```typescript
// Write this test first
it('should do X when Y', () => {
  // complete test code here
});
```

**Run:** `npm test path/to/file.test.ts` → expect: 1 failing

**Implement (GREEN):**
```typescript
// Write this code to make the test pass
export function doX(y: Y): Result {
  // complete implementation here
}
```

**Run:** `npm test path/to/file.test.ts` → expect: all passing

**Commit:** `git commit -m "feat: add X for Y"`
```

## Quality Assurance (Self-Review)

Before completing the plan:
- [ ] Re-read the spec — does each task map to a requirement?
- [ ] Scan for placeholder language — replace all of it
- [ ] Check type/method consistency across tasks
- [ ] Verify no undefined symbols are referenced
- [ ] Confirm task granularity (each ≤ 5 minutes)

## Execution Options

After completing the plan, offer two paths:
1. **Subagent-driven** (recommended) — dispatches fresh agents per task with two-stage review
2. **Inline execution** — batched with checkpoints

## The Bottom Line

No placeholders. No ambiguity. Complete code at every step.

Plans enable execution without clarification.
