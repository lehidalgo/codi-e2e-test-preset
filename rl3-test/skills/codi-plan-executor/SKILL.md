---
name: codi-plan-executor
description: |
  Sequential plan execution with checkpoints. Use after codi-plan-writer when subagent
  orchestration is not preferred. Executes tasks inline with mandatory verification at
  each step. Use codi-subagent-dev instead when subagents are available.
category: Developer Workflow
compatibility: [claude-code, cursor, codex, windsurf, cline]
managed_by: codi
version: 1
---

# codi-plan-executor

## When to Activate

- After codi-plan-writer produces an implementation plan
- Subagents are not available or not preferred
- User wants to watch implementation happen inline
- Note: codi-subagent-dev is recommended when subagents are available

## Prerequisites

1. A plan document in docs/ (from codi-plan-writer)
2. codi-worktrees has set up a clean workspace
3. Baseline tests confirmed passing

## Execution Flow

**Step 1: Load and review the plan**
Read the plan document completely. Check for any concerns or blockers. If questions exist: raise them with the user BEFORE starting. Create a task list from the plan tasks using TaskCreate.

**Step 2: For each task (in order)**
1. Mark task in_progress in the task list
2. Execute each step in the task precisely as written
3. Do not improvise or add steps not in the task
4. Apply codi-tdd for each implementation step
5. Run the task's verification command
6. Apply codi-verification before marking the task complete
7. Commit as specified in the task
8. Mark task completed

## Stopping Conditions

STOP IMMEDIATELY and seek clarification when:
- A required file doesn't exist
- A test fails unexpectedly and it is not the intended failing test
- A verification command fails
- An instruction is ambiguous
- A dependency is missing

Do not proceed past a blocker. Report it clearly: what you were doing, what happened, what you need to continue.

## No Improvisation

If a task says "add X to file Y", add ONLY X to file Y. Do not also refactor Y. Do not also fix a nearby issue you noticed. Do not add imports not specified. Execute the plan as written.

If the plan has a mistake: stop, report the mistake, ask the user to update the plan before continuing.

## After All Tasks

1. Run full test suite via codi-verification: report pass/fail with counts
2. Invoke codi-branch-finish

## Integration

- Requires: codi-worktrees, codi-plan-writer output
- Uses: codi-tdd (each implementation step), codi-verification (each task completion)
- Invokes: codi-branch-finish (after all tasks)
