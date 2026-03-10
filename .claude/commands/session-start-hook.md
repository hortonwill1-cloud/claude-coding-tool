---
description: Set up a SessionStart hook for Claude Code on the web to run tests and linters at session start
---

Help the user set up a `SessionStart` hook for their repository so Claude Code on the web runs tests and linters automatically at the start of each session.

## What is a SessionStart Hook?

A `SessionStart` hook is a script that runs every time a Claude Code session begins. For Claude Code on the web (cloud sessions), this hook is commonly used to:

- Run the project's test suite to establish a health baseline
- Execute linters and type checkers to surface existing issues
- Load project-specific context into Claude's environment
- Set environment variables for the session

## Step 1: Understand the Project

Gather information about the repository:

1. Check what package manager is used: look for `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, etc.
2. Identify test commands: check `package.json` scripts, `Makefile`, `README.md`
3. Identify lint/typecheck commands: ESLint, TypeScript, Ruff, mypy, etc.
4. Check if `.claude/settings.json` already exists

## Step 2: Create the Hook Script

Create a shell script at `.claude/hooks/session-start.sh`:

```bash
#!/bin/bash
set -euo pipefail

# Run tests (non-blocking - report results but don't fail session)
echo "Running tests..."
if npm test 2>&1; then
  echo "✓ Tests passed"
else
  echo "⚠ Tests failed - review before making changes"
fi

# Run type checking
echo "Running type check..."
if npx tsc --noEmit 2>&1; then
  echo "✓ Type check passed"
else
  echo "⚠ Type errors found - review before making changes"
fi

# Run linter
echo "Running linter..."
if npm run lint 2>&1; then
  echo "✓ Lint passed"
else
  echo "⚠ Lint issues found - review before making changes"
fi
```

**Adapt the commands to match the project's actual test/lint scripts.**

Make the script executable:
```bash
chmod +x .claude/hooks/session-start.sh
```

## Step 3: Register the Hook in Settings

Add the hook to `.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "bash .claude/hooks/session-start.sh",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

If `.claude/settings.json` already exists, merge the `SessionStart` key into the existing `hooks` object.

## Step 4: Verify the Setup

After creating the files:

1. Check that `.claude/hooks/session-start.sh` exists and is executable
2. Check that `.claude/settings.json` has valid JSON with the `SessionStart` hook
3. Summarize what commands will run at session start and what the user should expect

## Important Notes

- **Non-blocking**: Use `|| true` or `if ... ; then` patterns so test/lint failures don't prevent the session from starting — just report the status
- **Timeout**: Set `timeout` to accommodate slow test suites (default is 60s, increase for large projects)
- **Output**: All stdout from the hook script is shown in the session transcript
- **Restart required**: Hook changes take effect after restarting Claude Code
- **Adapted to project**: Always check actual test/lint commands — don't assume `npm test` or `npm run lint` exist

## Example for Different Project Types

**Python project:**
```bash
#!/bin/bash
python -m pytest --tb=short 2>&1 || echo "⚠ Tests failed"
python -m ruff check . 2>&1 || echo "⚠ Lint issues found"
python -m mypy . 2>&1 || echo "⚠ Type errors found"
```

**Rust project:**
```bash
#!/bin/bash
cargo test 2>&1 || echo "⚠ Tests failed"
cargo clippy 2>&1 || echo "⚠ Clippy warnings found"
```

**Go project:**
```bash
#!/bin/bash
go test ./... 2>&1 || echo "⚠ Tests failed"
go vet ./... 2>&1 || echo "⚠ Vet issues found"
```
