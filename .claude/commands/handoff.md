---
name: handoff
description: Generate a structured handoff document for seamless context transfer to another AI coding agent or teammate.
---

# Handoff Command

Generate a comprehensive handoff document so work can continue without losing context. The goal is for the next agent or teammate to understand the project, recent decisions, changed files, current state, and exact next steps without repeating discovery work.

Write the handoff to `docs/handoff/current.md`.

## Principles

- Be specific. Use real file paths, real commands, real errors, and real next steps.
- Preserve reasoning, not just outcomes. Capture why decisions were made.
- Make the next step executable.
- Never include secrets. Environment variable names are okay; values are not.
- If information is unavailable, say what you checked and what was missing.

## Steps

### 1. Read Git State

Run and inspect:

```bash
git log --oneline -20
git diff HEAD
git status --short
```

Read every changed file that appears in the diff.

### 2. Check Build State

Run the most appropriate local verification command for the repo. Prefer the project's documented command when available.

Common examples:

```bash
npm run typecheck
npx tsc --noEmit
npm test
pnpm test
pytest
go test ./...
cargo test
```

If no build/test command is obvious, state that clearly in the handoff.

### 3. Capture Environment Variable Names Only

List environment variable names without values.

Examples:

```bash
grep "^[A-Z_]" .env 2>/dev/null | cut -d= -f1
grep "^[A-Z_]" .env.local 2>/dev/null | cut -d= -f1
```

Never paste environment variable values.

### 4. Read Project Context

Read whichever of these files exist:

```bash
AGENTS.md
CLAUDE.md
README.md
docs/handoff/current.md
docs/tasks/TASK_LIST.md
```

If `docs/plans/` exists, list recent plans and read the most relevant one or two:

```bash
ls -lt docs/plans/
```

Extract:

- Project name and purpose
- Tech stack
- Critical conventions
- Commands
- Current task or next task
- Known constraints

### 5. Read Relevant Code

Read:

- Every file changed in `git diff HEAD`
- Any file explicitly mentioned by the user
- Any nearby pattern file needed to continue safely
- Schema/model files if the work touches data

For database work, inspect the relevant schema only. Examples:

```bash
prisma/schema.prisma
db/schema.sql
supabase/migrations/
```

### 6. Write `docs/handoff/current.md`

Create `docs/handoff/current.md` with the template below. Every section should contain real content. Do not leave placeholders such as `TBD`.

## Handoff Template

```markdown
# Handoff - {YYYY-MM-DD HH:MM}

## Project

{Project name, one-sentence description, repo URL if known}

## Stack

{Frameworks, language, database, test tools, deployment target}

## Critical Conventions

- {Convention 1}
- {Convention 2}
- {Convention 3}

## Current User Goal

{What the user is trying to accomplish right now}

## Conversation Context

{Briefly summarize the reasoning flow. Include decisions, tradeoffs, and why the current direction was chosen.}

## What Was Done This Session

- `{path/to/file}` - {what changed and why}
- `{path/to/file}` - {what changed and why}

## What Was Rejected

- Rejected: {approach} - Reason: {why it was ruled out}

## Decisions To Preserve

- Decision: {what} - Reason: {why}

## Current State

{What is complete, what is half-finished, what is known broken, what has not been touched}

## Verification

Command(s) run:

```bash
{commands}
```

Result:

{Pass/fail summary. Include exact errors if failing.}

## Environment Variable Names

Values were not copied.

```text
{ENV_VAR_NAME}
{ENV_VAR_NAME}
```

## Files Changed

```text
{git status --short output}
```

## Next Task

**Goal:** {one sentence}

**Suggested steps:**

1. {Step}
2. {Step}
3. {Step}

## Implementation Notes

{Concrete notes for the next agent. Include exact file paths and code patterns to follow.}

## Gotchas

- {Potential issue and how to avoid it}

## Commands

```bash
{useful project commands}
```
```

### 7. Quality Check

Before finishing, verify:

- No secrets are included.
- No section is blank.
- The next task is concrete.
- Changed files are listed.
- Verification status is honest.
- The handoff can stand alone without the chat history.

### 8. Confirm

After writing the file, say:

```text
Handoff written to `docs/handoff/current.md`.
```

If there were verification failures or unknowns, mention them briefly.
