---
name: codi-diagnostics
description: Diagnose errors and problems using MCP servers and structured reasoning.
category: Developer Tools
compatibility: [claude-code, cursor, codex, windsurf, cline]
managed_by: codi
version: 1
---

# codi-diagnostics

## When to Activate

- User hits an error and needs structured diagnosis
- User asks to debug or investigate a problem
- User needs root cause analysis before attempting a fix

## Workflow

### Step 1: Gather Context Using MCP Servers

**[SYSTEM]** Search multiple sources before reasoning:

**Documentation** — search the indexed knowledge base for known issues, best practices, and similar error patterns.

**Codebase Analysis** — query the code graph to understand the call chain leading to the error, find related functions, and trace dependencies.

**Web Search (last resort)** — only if indexed sources return no relevant results. Search for specific error messages and recent issues.

### Step 2: Structured Problem Solving

**[CODING AGENT]** Use sequential thinking for complex problems — break the analysis into numbered steps, evaluate each systematically.

### Step 3: Reasoning-Confirmation-Execution Loop

**[CODING AGENT]** For every action, no matter how small:
1. **Think deeply** about the implications
2. **Reason** through the decision using gathered context
3. **Explain** your thinking with references to findings
4. **Ask for confirmation** before taking any step
5. **Only proceed once explicitly confirmed**

### Step 4: Solution Validation

**[CODING AGENT]** Before implementing any fix:
- Verify it aligns with documented best practices
- Check for potential side effects on callers and dependents
- Ensure no security or performance compromises

