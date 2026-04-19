---
name: writing-skills
description: Use when creating new skills, editing existing skills, or verifying skills work before deployment - applies TDD principles to skill documentation with mandatory baseline testing before writing
---

# Writing Skills

## Overview

**Writing skills IS Test-Driven Development applied to process documentation.**

**Personal skills live in agent-specific directories (`~/.claude/skills` for Claude Code)**

You write test cases (pressure scenarios with subagents), watch them fail (baseline behavior), write the skill (documentation), watch tests pass (agents comply), and refactor (close loopholes).

**Core principle:** If you didn't watch an agent fail without the skill, you don't know if the skill teaches the right thing.

**REQUIRED BACKGROUND:** You MUST understand `superpowers:test-driven-development` before using this skill.

## What is a Skill?

A **skill** is a reference guide for proven techniques, patterns, or tools.

**Skills are:** Reusable techniques, patterns, tools, reference guides

**Skills are NOT:** Narratives about how you solved a problem once

## The Iron Law (Same as TDD)

```
NO SKILL WITHOUT A FAILING TEST FIRST
```

Write skill before testing? Delete it. Start over.

**No exceptions:**
- Not for "simple additions"
- Not for "just adding a section"
- Not for "documentation updates"
- Delete means delete

## SKILL.md Structure

**Frontmatter (YAML):**
```yaml
---
name: skill-name-with-hyphens
description: Use when [specific triggering conditions and symptoms]
---
```

- `name`: Letters, numbers, hyphens only (no parentheses or special chars)
- `description`: Third-person, starts with "Use when...", describes ONLY triggering conditions (NOT what the skill does)
- Max 1024 characters total

**Body structure:**
```markdown
# Skill Name

## Overview
What is this? Core principle in 1-2 sentences.

## When to Use
Bullet list with symptoms and use cases

## Core Pattern
Before/after or step-by-step

## Quick Reference
Table or bullets for scanning

## Common Mistakes
What goes wrong + fixes
```

## CSO: Claude Search Optimization

**Critical:** The description field determines if Claude loads your skill.

**Description = When to Use, NOT What the Skill Does**

```yaml
# BAD: Summarizes workflow (Claude follows description instead of reading skill)
description: Use when executing plans - dispatches subagent per task with code review

# GOOD: Just triggering conditions
description: Use when executing implementation plans with independent tasks in the current session
```

**Why this matters:** When description summarizes workflow, Claude may follow the description and skip reading the full skill content.

## RED-GREEN-REFACTOR for Skills

### RED: Write Failing Test (Baseline)

Run pressure scenario with subagent WITHOUT the skill. Document:
- What choices did they make?
- What rationalizations did they use (verbatim)?
- Which pressures triggered violations?

### GREEN: Write Minimal Skill

Write skill addressing those specific rationalizations. Run same scenarios WITH skill.

### REFACTOR: Close Loopholes

Agent found new rationalization? Add explicit counter. Re-test.

## When to Create a Skill

**Create when:**
- Technique wasn't intuitively obvious
- You'd reference this again across projects
- Pattern applies broadly (not project-specific)

**Don't create for:**
- One-off solutions
- Standard practices documented elsewhere
- Project-specific conventions (put in CLAUDE.md)

## Token Efficiency

**Getting-started workflows:** <150 words each

**Frequently-loaded skills:** <200 words total

**Techniques:**
- Reference `--help` instead of documenting all flags inline
- Cross-reference other skills instead of repeating their content
- One excellent example beats many mediocre ones

## Checklist (Use TodoWrite for each item)

**RED Phase:**
- [ ] Create pressure scenarios (3+ combined pressures for discipline skills)
- [ ] Run scenarios WITHOUT skill — document baseline behavior verbatim
- [ ] Identify patterns in rationalizations/failures

**GREEN Phase:**
- [ ] Name uses only letters, numbers, hyphens
- [ ] YAML frontmatter with required fields
- [ ] Description starts "Use when..." — triggering conditions only
- [ ] Address specific baseline failures
- [ ] Run scenarios WITH skill — verify agents comply

**REFACTOR Phase:**
- [ ] Add explicit counters for new rationalizations
- [ ] Build rationalization table
- [ ] Re-test until bulletproof

## The Bottom Line

**Creating skills IS TDD for process documentation.**

Same Iron Law: No skill without failing test first.

Same cycle: RED (baseline) → GREEN (write skill) → REFACTOR (close loopholes).
