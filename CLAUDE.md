# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**clod-boots** — An automated bootstrap template for Claude Code project management. This repo contains a `project-bootstrap.md` file that instructs Claude Code to interactively scaffold a new project with a CLAUDE.md, PLAN.md, git repo, package manager, and management infrastructure.

## How It Works

The repo is not a traditional codebase — it has no source code, build system, or tests. It is a single-file template (`project-bootstrap.md`) used by invoking:

```
Follow the instructions in /path/to/project-bootstrap.md
```

from Claude Code in a target directory. Claude then runs through 7 phases: detect existing state, gather project info, initialise the project, explore dependencies, create CLAUDE.md, set up permissions, create PLAN.md, and confirm.

## Key Files

- `project-bootstrap.md` — The bootstrap instructions template. This is the core of the project. It defines the interactive phases and the exact format of the files Claude should generate (CLAUDE.md, PLAN.md, `.claude/settings.json`).
- `README.md` — Brief project description.
- `LICENSE` — MIT license (Tom Hilder, 2026).

## Code Style

- Always place import statements at the top of files.
- Before writing a new function or utility, search the existing codebase first. Do not reimplement something that already exists.

## Git

Commit frequently to checkpoint progress — after completing any meaningful step, not just at the end of a task. Use small, incremental commits. If you notice changes are getting large (many files or hundreds of lines), stop and commit what you have before continuing.

Commits must be authored as Tom Hilder, not as Claude:

```
git commit --author="Tom Hilder <tom.hilder.dlhp@gmail.com>"
```

Do not include `Co-Authored-By: Claude` in commit messages.

## Project Management

### PLAN.md is the master document

**CRITICAL — you MUST use PLAN.md for every task.** Before starting any task, read PLAN.md. After completing any task, update PLAN.md (Tasks table, Log, Session State) and commit. This is not optional. A task is not done until PLAN.md reflects it.

`PLAN.md` (top-level) is the single source of truth for planning, tracking, and execution. It contains:

- The overall project plan and milestones
- Current task breakdown with status (pending / in-progress / done)
- Assignment of tasks to sub-agents
- A decisions log recording key choices and their reasoning
- A session state section with resume instructions and next steps
- Notes on blockers encountered

### Workflow

1. **Claude (you) is the coordinator.** You manage PLAN.md and delegate work to Task tool sub-agents.
2. **Sub-agents** are spawned via the Task tool for specific, well-scoped pieces of work. When delegating to a sub-agent, always provide:
   - The specific file paths it needs to read or modify
   - The relevant section of PLAN.md (copy it into the prompt — sub-agents can't read your context)
   - Clear expected outputs (e.g. "write file X that passes test Y")
3. **After a sub-agent completes**, review its output, commit the work, and update PLAN.md to reflect the new status.
4. **Parallelise when possible** — launch independent sub-agents concurrently.
5. **Use sub-agents to protect context** — delegate research, exploration, and large file reads to sub-agents so the main conversation stays lean. Only the summary comes back.

### Keeping things in sync

- Read PLAN.md at the start of every new conversation to pick up where we left off.
- Update PLAN.md immediately when: a task starts, a task completes, a task is blocked, the plan changes, or a new task is identified.
- Never let PLAN.md drift from reality. If you did something, it must be reflected there.

### Error handling

When you hit an error during a task:

- If it's a code/logic/type error: fix it yourself and continue.
- If it's an environment/access/network error or something you can't resolve after one attempt: stop, report it clearly to the user as a blocker, and update PLAN.md. Do not loop on errors you cannot fix.

### Context management

- **Compaction**: When the conversation is compacted (automatic or via `/compact`), always preserve: the current state of PLAN.md, the list of files modified in this session, and any pending tasks or blockers.
- **Compact between phases**: After completing a major milestone or phase of work, run `/compact` to keep the conversation lean before starting the next phase.
- **End of session**: Before the conversation ends, update the "Session State" section of PLAN.md with what was accomplished, what's in progress, and what to do next.

## Editing Guidelines

When modifying `project-bootstrap.md`:

- Preserve the phase numbering (Phase 0–7) and their sequential ordering.
- The CLAUDE.md template in Phase 4 and PLAN.md template in Phase 6 are embedded as fenced code blocks — edits to these templates must keep the markdown fence structure intact. The PLAN.md skeleton is created in Phase 2 using the Phase 6 template.
- The `.claude/settings.json` template in Phase 5 contains permission patterns — ensure any new patterns follow the existing `Tool(pattern)` format.
