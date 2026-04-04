---
name: codi-verification
description: |
  Verification before completion. Use before claiming any task is done, fixed, or
  passing. Requires fresh evidence — not assumptions. Activate when about to say
  work is complete, tests pass, or a bug is fixed.
category: Developer Workflow
compatibility: [claude-code, cursor, codex, windsurf, cline]
managed_by: codi
version: 1
---

# codi-verification

## When to Activate

- Before claiming any task is complete
- Before saying tests pass
- Before saying a bug is fixed
- Before any positive status update
- Before requesting a code review
- Before marking a task done in a plan

## The Iron Law

> **NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE. Evidence means: you ran the command this session and read the output.**

## The Verification Gate

Follow these 5 steps before claiming completion:

1. **IDENTIFY** — What is the exact proof command? (e.g., `pnpm test`, `cargo test`, `curl -s http://...`)
2. **RUN** — Execute it now, in this session. Do not rely on previous runs.
3. **READ** — Read the complete output including exit codes. Do not skip past errors or warnings.
4. **VERIFY** — Does the output actually support the claim? Yes/No.
5. **CLAIM** — State the result with the specific evidence: "Tests pass: 142 passing, 0 failing" not "tests should pass"

## Weasel Word Detection

If you are about to use any of these words, STOP and run the verification gate first:

- "should work", "should pass", "should be fixed"
- "probably works", "probably passing"
- "seems to work", "seems correct"
- "I believe it passes", "I think it works"
- "likely fixed", "appears to work"
- "looks good", "looks correct" (without running a check)

These words mean you have not verified. Run the command first, then make the claim.

## Evidence Table

| Claim Type | Required Evidence |
|------------|-------------------|
| "Tests pass" | Run test suite, show passing count, 0 failing |
| "Bug is fixed" | Reproduce the original bug first, then show it no longer occurs |
| "Feature works" | Run the specific user scenario, show actual output |
| "Build succeeds" | Run the build command, show 0 errors |
| "Linting passes" | Run the linter, show 0 errors/warnings |
| "Security scan clean" | Run the scan, show findings count |
| "Task complete" | Run all verification steps defined in the task |

## Red Flags

These situations signal you are about to make an unverified claim:

- Expressing satisfaction ("Great, that should do it!") before running a check
- Planning the next step before verifying the current step is done
- Citing a test run from earlier in the session as current evidence
- Extrapolating from partial output ("the first 10 tests passed so all must pass")
- Trusting your own code reading over running the actual code
- "I just changed X so Y must work now"

## What Counts as Evidence

Fresh run this session. Complete output read. Exit code confirmed. If the test suite was run 10 messages ago, that is NOT fresh evidence.

## Integration

- Use at the end of every `codi-tdd` cycle (Verify RED, Verify GREEN).
- Use in `codi-debugging` Phase 4 before claiming fix is complete.
- Use in `codi-plan-executor` and `codi-subagent-dev` before marking tasks done.
- Use in `codi-branch-finish` before presenting completion options.
