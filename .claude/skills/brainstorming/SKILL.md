---
name: brainstorming
description: Use when starting any new feature, design decision, or implementation approach - explores context, clarifies requirements, proposes alternatives with trade-offs, and produces an approved design before any implementation begins
---

# Brainstorming

## Overview

Turn ideas into fully-formed designs before implementation begins.

**Core principle:** Design before code. No exceptions.

**Hard Gate:** "Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it."

This applies universally, regardless of perceived project simplicity.

## The Process (9 Steps)

### Step 1: Explore Context

Review existing files, docs, and recent commits to understand the current state of the project.

### Step 2: Offer Visual Companion (if applicable)

If the topic involves visual or UI questions, offer a visual companion as a standalone message before proceeding.

### Step 3: Ask Clarifying Questions

Ask clarifying questions **one at a time** to understand:
- Purpose and goals
- Constraints and limitations
- Success criteria

Prefer multiple-choice questions when possible.

### Step 4: Propose 2-3 Approaches

Present 2-3 distinct approaches with:
- Trade-offs for each
- A clear recommendation

### Step 5: Present Design

Present design sections scaled to the complexity of the feature. Request approval after each section.

### Step 6: Write Design Document

Save the approved design to:
```
docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md
```

### Step 7: Spec Self-Review

Review the written spec for:
- Placeholder language (replace with specifics)
- Contradictions (resolve them)
- Ambiguities (clarify them)
- Scope issues (cut what's not needed)

### Step 8: Request User Review

Ask the user to review the written spec before proceeding.

### Step 9: Invoke Writing-Plans

Once design is approved, invoke the `writing-plans` skill to create an implementation plan.

## Key Design Principles

- **Break systems into isolated units** with clear purposes and well-defined interfaces
- **Follow existing patterns** in established codebases
- **Apply YAGNI ruthlessly** — eliminate features that aren't needed now
- **Present alternatives** before settling on an approach
- **Use incremental validation** at each stage

## Important Guardrails

- One question per message
- Do not proceed past design presentation without explicit user approval
- The terminal state is invoking `writing-plans` — no other implementation skills should be called
- All questions about scope or project decomposition must be resolved before detailed design work begins

## Red Flags - STOP

- About to write code before design is approved
- Skipping the clarifying questions phase
- Presenting only one approach (no alternatives)
- Proceeding without explicit user approval of the design

## The Bottom Line

Brainstorm → Design → Get approval → Then plan implementation.

Never code before design is approved.
