---
name: codi-daily-log
description: Resume daily work context from the control log, or log today's work summary.
category: Workflow
compatibility: [claude-code, cursor, codex, windsurf, cline]
managed_by: codi
version: 1
---

# codi-daily-log

## When to Activate

- User is starting a new session and wants to resume previous context
- User is ending a session and wants to log what was done
- User asks what was worked on recently

## Operations

### Resume Context (Open Day)

**[SYSTEM]** Read `docs/CONTROL.json`:
- Read only the latest 5 entries — do NOT read the entire file
- Iteratively read more entries only if needed for additional context

**[CODING AGENT]** Summarize:
- Current state of the project from recent entries
- What was last being worked on
- Any pending tasks or blockers from previous sessions

### Log Work Summary (Close Day)

**[CODING AGENT]** Write a concise summary of the current session's work.

**[SYSTEM]** Update `docs/CONTROL.json`:
- Add a new entry at the **beginning** of the file (latest entry on top)
- Be concise and summarized — maximum 300 characters per entry
- Include details about roadmap progress or decisions made
- Reference any relevant files, PRs, or decisions

