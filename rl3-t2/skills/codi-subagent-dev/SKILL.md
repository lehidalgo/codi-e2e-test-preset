---
name: codi-subagent-dev
description: |
  Subagent-driven plan execution. Use after codi-plan-writer produces an implementation plan.
  Dispatches a fresh subagent per task with two-stage review (spec compliance, then code quality).
  Recommended over codi-plan-executor for complex or multi-file tasks.
category: Developer Workflow
compatibility: [claude-code]
managed_by: codi
version: 1
---

# codi-subagent-dev

## When to Activate

- After codi-plan-writer produces an implementation plan
- User prefers subagent isolation per task over sequential inline execution
- Tasks involve multiple files or significant complexity
- Recommended default for most implementation plans

## Prerequisites

Before executing any task:
1. A plan document must exist in docs/ (from codi-plan-writer)
2. codi-worktrees must have set up an isolated workspace
3. Confirm baseline tests pass (from worktrees setup report)

## Core Pattern

"Fresh subagent per task + two-stage review (spec compliance first, then code quality) = high quality, fast iteration."

Each subagent gets only what it needs: its specific task, the relevant design spec section, and no session history. This keeps focus sharp.

## Execution Loop

For each task in the plan (in order):

**Step 1: Prepare task context**
Extract the complete task text from the plan. Note: spec compliance reviewers need the original requirements, not your summary of them.

**Step 2: Dispatch implementer subagent**
Using the Agent tool with a prompt that includes:
- The exact task text from the plan (complete, word for word)
- The design spec section relevant to this task
- The branch and worktree path
- Explicit instruction: "Use codi-tdd. Write the test first, verify it fails, then implement."
- Explicit instruction: "Use codi-verification before reporting completion."
- What to report back: DONE | DONE_WITH_CONCERNS | NEEDS_CONTEXT | BLOCKED

**Step 3: Handle implementer status**

| Status | Response |
|--------|----------|
| DONE | Proceed to spec review |
| DONE_WITH_CONCERNS | Note the concern, proceed to spec review, include concern in review context |
| NEEDS_CONTEXT | Provide the missing information, re-dispatch the same task |
| BLOCKED | Assess root cause: supply context, decompose the task, or escalate to user |

**Step 4: Spec compliance review**
Dispatch a spec reviewer subagent:
- Provide: the original task requirements, the design spec section, the git diff of changes made
- Ask: "Do the changes fully satisfy the task requirements? Yes/No. If no, what is missing?"
- If reviewer finds gaps: dispatch implementer again with specific gap description. Re-review.

**Step 5: Code quality review**
Dispatch the codi-code-reviewer agent:
- Provide: the git diff, the task context
- Severity-ranked findings (CRITICAL/HIGH/MEDIUM/LOW)
- CRITICAL and HIGH findings must be fixed before proceeding
- MEDIUM noted; LOW noted

**Step 6: Mark task complete**
Update task tracking. Move to next task.

## Model Selection

Choose model complexity based on task:
- Simple, isolated changes (1 file, clear spec): use a faster model
- Integration changes (multiple files, coordination needed): standard model
- Architecture or design decisions: most capable model available

## What Never to Do

- Never dispatch multiple implementer subagents in parallel (review is sequential, feedback loops require order)
- Never skip a review stage because "the task was simple"
- Never proceed with a DONE_WITH_CONCERNS status without including the concern in review context
- Never let subagents read plan files directly — extract and provide the specific task text

## After All Tasks

1. Run full test suite via codi-verification
2. Dispatch codi-code-reviewer agent for the complete changeset
3. Invoke codi-branch-finish for cleanup and merge options

## Integration

- Requires: codi-worktrees (workspace), codi-plan-writer (plan)
- Uses: codi-code-reviewer agent (Step 5), codi-tdd (during implementation), codi-verification (before completion)
- Invokes: codi-branch-finish (after all tasks complete)
