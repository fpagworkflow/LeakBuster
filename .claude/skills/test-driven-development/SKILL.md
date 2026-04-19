---
name: test-driven-development
description: Use when implementing any feature or bugfix, before writing implementation code - enforces red-green-refactor cycle where failing tests must precede all production code
---

# Test-Driven Development (TDD)

## Overview

TDD requires writing tests before implementation code. The fundamental principle: write the test first. Watch it fail. Write minimal code to pass.

**Core principle:** "If you didn't watch the test fail, you don't know if it tests the right thing."

## The Iron Law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

Code written before tests must be **deleted and rewritten from scratch**. No exceptions.

## The Three-Phase Cycle

### RED: Write a Failing Test

1. Write a minimal test that demonstrates the desired behavior
2. Run the test suite
3. **Watch it fail** — this is not optional

### GREEN: Write Minimal Code

1. Write only the simplest code necessary to make the test pass
2. Do not over-engineer
3. Run tests — they must pass

### REFACTOR: Clean Up

1. Improve code clarity and remove duplication
2. Keep tests passing throughout

## Why Tests Must Come First

Tests written after implementation pass immediately, proving nothing. They may:
- Test implementation details rather than behavior
- Miss edge cases
- Verify incorrect functionality

Test-first development forces requirement discovery before coding.

## Common Rationalizations Rejected

| Excuse | Reality |
|--------|---------|
| "I manually tested it" | Manual testing doesn't replace systematic automated verification |
| "Deleting code is wasteful" | Sunk-cost thinking. Unverified code is waste. |
| "Tests after achieve the same goals" | Tests-after answers what code does. Tests-first answers what it should do. |
| "This is too simple to test" | Simple code breaks. Test takes 30 seconds. |
| "I'll add tests after I get it working" | You won't. And they won't prove correctness. |
| "This is different because..." | It isn't. |

## Red Flags - STOP and Start Over

If you find yourself:
- Writing code before tests
- Using existing code as "reference" while writing tests
- Believing "this time is different"
- Writing tests that pass immediately without watching them fail first

**Delete everything. Start the TDD cycle properly.**

**No exceptions:**
- Not for "simple additions"
- Not for "just a quick fix"
- Not for "I already know it works"
- Don't keep untested code as "reference"
- Delete means delete

## Verification Checklist

Work is complete only when:
- [ ] Each test was watched failing first
- [ ] Minimal code was written for each test
- [ ] All tests pass
- [ ] Output contains no errors or warnings
- [ ] Tests use real code, not just mocks

## The Bottom Line

Write test first. Watch it fail. Write minimal code. Watch it pass. Refactor.

No rationalization justifies skipping this cycle.
