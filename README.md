# AI Handoff Command

A reusable Claude command for writing structured handoffs between AI coding agents, such as Claude, Codex, Cursor, or any teammate picking up the same repository.

The command reads the current git state, project context, task docs, changed files, build status, and environment variable names. It then writes a detailed handoff to `docs/handoff/current.md` so the next agent can continue without re-discovering everything from scratch.

## Why This Exists

AI coding work often breaks down when context moves between tools. One agent knows the conversation, the code decisions, the rejected paths, and the half-finished state. The next agent sees only the repo.

This command turns that hidden context into a durable handoff file.

## Install

Copy the command into any repo that uses Claude commands:

```bash
mkdir -p .claude/commands
cp .claude/commands/handoff.md /path/to/your-repo/.claude/commands/handoff.md
```

Or copy the raw contents of `.claude/commands/handoff.md` into your own repository.

## Use

In Claude:

```text
/handoff
```

The command will write:

```text
docs/handoff/current.md
```

Commit that file before handing the repo to another AI agent or teammate.

## What The Handoff Captures

- Recent git history
- Full current diff
- Git status
- Build/typecheck state
- Environment variable names only, never values
- Project conventions from common project docs
- Current task state
- Decisions made in conversation
- Rejected approaches
- Exact files changed
- Next task and implementation steps
- Known gotchas

## Recommended Repo Docs

The command works best if your repo has at least one of these:

- `AGENTS.md`
- `CLAUDE.md`
- `README.md`
- `docs/tasks/TASK_LIST.md`
- `docs/plans/`

It is written to degrade gracefully when a file does not exist.

## Example

See `examples/docs/handoff/current.md` for a sample output shape.

## Safety

The command asks the agent to list environment variable names only, not values.

Still, always review generated handoffs before publishing them publicly.

## License

MIT
