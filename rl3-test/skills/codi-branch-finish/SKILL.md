---
name: codi-branch-finish
description: |
  Development branch completion. Use when implementation is complete and the branch
  needs to be merged, submitted as a PR, kept, or discarded. Verifies tests, presents
  four deterministic options, and cleans up worktrees.
category: Developer Workflow
compatibility: [claude-code]
managed_by: codi
version: 1
---

# codi-branch-finish

## When to Activate

- After codi-subagent-dev or codi-plan-executor completes all tasks
- User says implementation is done and wants to merge or submit
- User wants to clean up a worktree after development

## Hard Gate: Tests Must Pass

Before presenting any options, run the full test suite:

```bash
pnpm test   # or appropriate test command for this project
```

Use codi-verification: read the full output, confirm all tests pass.

If tests fail: "Cannot proceed. Tests are failing: <list failing tests>. Fix the failures before finishing the branch."
Do NOT offer merge or PR options with failing tests.

## The Four Options

After tests pass, present EXACTLY these four options to the user — no others:

```
Tests passing. How would you like to finish this branch?

1. Merge locally — integrate into <base-branch> and delete the feature branch
2. Create PR — push branch and open a pull request for review
3. Keep as-is — preserve the branch and worktree for later
4. Discard — permanently delete the branch and all changes
```

Wait for the user's choice. Do not proceed until a choice is made.

## Option 1: Merge Locally

```bash
git checkout <base-branch>
git merge --no-ff <feature-branch> -m "feat(scope): description"
git branch -d <feature-branch>
```

Then remove the worktree:

```bash
git worktree remove <worktree-path>
```

Invoke codi-commit if the merge message needs refinement. Report: "Merged into <base-branch>. Worktree cleaned up."

## Option 2: Create PR

```bash
git push origin <feature-branch>
gh pr create --title "<title>" --body "<body>"
```

Follow codi-git-workflow conventions for PR title (conventional commit format, under 70 chars).
Body should include: Summary (3 bullet points), Test plan (checklist), and relevant design spec link.
Do NOT remove the worktree (user may need to continue work after review feedback).
Report: PR URL.

## Option 3: Keep As-Is

No git operations. Do NOT remove the worktree.
Report: "Branch <name> preserved at <worktree-path>."

## Option 4: Discard

This is destructive and irreversible. Require explicit confirmation:

> "This will permanently delete the branch and all changes. Type 'discard' to confirm."

Wait for the user to type "discard" (exact word). If they type anything else: "Aborted. Branch preserved."

Only after "discard" confirmation:

```bash
git checkout <base-branch>  # if currently on feature branch
git worktree remove <worktree-path>
git branch -D <feature-branch>
```

Report: "Branch discarded. All changes deleted."

## Integration

- Called by: codi-subagent-dev, codi-plan-executor
- Uses: codi-verification (test gate), codi-commit (merge commit refinement)
- codi-git-workflow rule governs branch naming and PR conventions
