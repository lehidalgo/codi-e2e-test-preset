---
name: codi-worktrees
description: |
  Git worktree management for isolated feature development. Use before executing an
  implementation plan. Creates an isolated workspace on a new branch, installs
  dependencies, and verifies a clean test baseline.
category: Developer Workflow
compatibility: [claude-code]
managed_by: codi
version: 1
---

# codi-worktrees

## When to Activate

- Required before codi-plan-executor and codi-subagent-dev begin task execution
- User wants to work on a feature without touching the main working tree
- User has multiple features in parallel that need isolation

## Step 1: Directory Selection

Check in this priority order:
1. Does `.worktrees/` exist in the project root? Use it (verify it is gitignored first)
2. Does `worktrees/` exist? Use it (verify gitignored)
3. Is there a worktree directory preference in `CLAUDE.md`? Use that
4. Otherwise: ask the user to choose between `.worktrees/<branch>` (project-local, hidden) or `~/.config/worktrees/<project>/<branch>` (global)

## Step 2: Safety Verification

For project-local directories (`.worktrees/`, `worktrees/`):
```bash
git check-ignore -q .worktrees 2>/dev/null || echo "NOT IGNORED"
```
If NOT ignored: add to `.gitignore` immediately and commit that change before creating the worktree. This prevents worktree artifacts from polluting the repo.

## Step 3: Create the Worktree

```bash
git worktree add <path> -b <branch-name>
cd <path>
```
Branch naming: follow codi-git-workflow rule conventions (`feature/`, `fix/`, `chore/` prefix).

## Step 4: Project Setup

Auto-detect and run the project setup command:
```bash
# Node.js / pnpm (check pnpm-lock.yaml)
pnpm install

# Node.js / npm (check package-lock.json)
npm install

# Rust
cargo build

# Python / uv (check pyproject.toml)
uv sync

# Python / pip (check requirements.txt)
pip install -r requirements.txt

# Go
go mod download
```

## Step 5: Baseline Verification

Run the test suite to confirm a clean starting point:
```bash
pnpm test   # or npm test / cargo test / pytest / go test ./...
```
Report results. If tests fail:
- Do NOT proceed
- Report failures to the user
- Ask: "The baseline has failing tests. Do you want to fix them first, or proceed knowing the baseline is broken?"

Only proceed if the user explicitly says to continue with a broken baseline.

## Status Report

After successful setup:
```
Worktree ready at <full-path>
Branch: <branch-name>
Tests: <N> passing, 0 failing
Ready to execute the implementation plan.
```

## Cleanup

Worktrees are cleaned up by codi-branch-finish after work is complete:
- Merge/discard: worktree removed
- Keep branch / create PR: worktree preserved

## Common Mistakes

- Creating a worktree in a directory that is not gitignored (pollutes the repo)
- Skipping baseline test verification (can't distinguish new failures from existing ones)
- Hardcoding the setup command (always auto-detect from project files)
