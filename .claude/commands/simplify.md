---
description: Review changed code for reuse, quality, and efficiency, then fix any issues found
---

## Context

- Current git diff (staged and unstaged changes): !`git diff HEAD`
- Current git status: !`git status`

## Your task

Review the changed code in the current diff and improve its quality:

1. **Analyze** the changed code for:
   - Redundant or duplicated logic that could be reused
   - Unnecessary complexity or deep nesting
   - Poor naming that hurts readability
   - Inefficiencies or missed optimizations
   - Violations of project coding standards (check CLAUDE.md if present)

2. **Fix** any issues found by editing the relevant files:
   - Eliminate redundant code and unnecessary abstractions
   - Simplify complex logic (prefer if/else over nested ternaries)
   - Improve variable and function names for clarity
   - Consolidate related logic
   - Remove comments that merely describe obvious code

3. **Preserve** all existing functionality:
   - Never change what the code does, only how it does it
   - Ensure all features, outputs, and behaviors remain intact
   - Do not remove helpful abstractions that improve organization

4. **Scope**: Focus only on code that appears in the current diff, unless instructed otherwise

Do all edits in a single pass. After editing, briefly summarize what was changed and why.
