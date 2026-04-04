---
name: codi-plan-writer
description: |
  Implementation plan generator. Use after brainstorming produces an approved design spec.
  Breaks the spec into atomic 2-5 minute TDD tasks with exact file paths, complete code,
  and verification commands. Produces an executable plan document.
category: Developer Workflow
compatibility: [claude-code, cursor, codex, windsurf, cline]
managed_by: codi
version: 1
---

# codi-plan-writer

## When to Activate

- After codi-brainstorming produces an approved design spec
- User asks to break a spec or requirements into atomic implementation tasks
- User provides a design document and wants an execution plan

## Iron Law

> **NO PLACEHOLDERS. Every task must contain executable code, exact file paths, and runnable verification commands. A task with "handle edge cases here" is not a task — it is a failure.**

## Input

Read the design spec document from docs/ (provided by codi-brainstorming). If no spec exists, ask the user to provide requirements or run codi-brainstorming first.

## Plan Structure

The plan is saved to `docs/YYYYMMDD_HHMMSS_[PLAN]_<feature-name>-impl.md`.

Each task follows this exact structure:

```
### Task N: <imperative title>

**Files**: `path/to/file.ts`, `path/to/test.ts`
**Est**: 2-5 minutes

**Steps**:
1. Write failing test in `path/to/test.ts`:
   ```typescript
   // Complete, runnable test code here
   ```
2. Verify test fails: `pnpm test path/to/test.ts` — expected: "X failing"
3. Implement in `path/to/file.ts`:
   ```typescript
   // Complete, runnable implementation code here
   ```
4. Verify test passes: `pnpm test path/to/test.ts` — expected: "X passing"
5. Commit: `git add <files> && git commit -m "feat(scope): description"`

**Verification**: `pnpm test` — expected: all tests passing
```

## Task Granularity Rules

- Each task is one logical unit: write test, implement, verify, commit
- 2-5 minutes per task
- Writing a test IS a task. Verifying it fails IS a step. Implementing IS a task. These are never combined.
- If a task feels big, split it. A task should touch at most 2-3 files.
- Commit at the end of each task — never accumulate uncommitted changes

## What "Complete Code" Means

- Every code block must be copy-pasteable and runnable
- No "// ... existing code ..." — show the actual lines
- No "add import for X" — show the exact import statement
- No "update the Y function to handle Z" — show the updated function
- No "similar to the above" — repeat the pattern explicitly
- Types must be consistent across tasks (if Task 1 defines a type, Task 2 uses the exact same name)

## Pre-Write Self-Review

Before saving the plan, check each task:
1. Does it have a real test with actual assertions?
2. Does it have the exact files to edit?
3. Does it have runnable verification commands?
4. Does it follow TDD order (test first, then implementation)?
5. Is the commit message conventional (`feat:`, `fix:`, `test:`, `refactor:`)?

If any task fails these checks: rewrite it before saving.

## Execution Options

After writing the plan, present two options:
1. **codi-subagent-dev** (recommended) — fresh subagent per task, two-stage review after each
2. **codi-plan-executor** — execute tasks sequentially in this session with checkpoints

Ask the user which they prefer.

## Integration

- Consumes: output spec from codi-brainstorming
- References: codi-tdd cycle in every task structure
- Invokes: codi-subagent-dev or codi-plan-executor (user's choice)
- Both execution skills require codi-worktrees as a prerequisite
