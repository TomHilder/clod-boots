# clod-boots

A bootstrap template for [Claude Code](https://claude.ai/code) that scaffolds new projects with structured project management out of the box.

Point Claude at the template file in any directory and it will interactively set up:

- **CLAUDE.md** — coding conventions, git authoring, package manager instructions, and a full project management workflow built around a central PLAN.md
- **PLAN.md** — planning, task tracking, decisions log, and session state for resuming across conversations
- **.claude/settings.json** — pre-approved permissions so you aren't prompted for every file read and git commit
- **Package manager** — initialised and configured (uv, npm, cargo, etc.)
- **Git repo** — initialised with .gitignore, optional submodules/clones

## Usage

1. Open Claude Code in your project directory (empty or existing).
2. Run:
   ```
   Follow the instructions in /path/to/project-bootstrap.md
   ```
3. Answer the interactive questions (project name, package manager, git author, dependencies).
4. Claude runs through 7 phases, committing after each one:

   | Phase | What happens |
   |-------|-------------|
   | 0 | Detects existing state (git, package manager, CLAUDE.md, etc.) |
   | 1 | Gathers project info interactively |
   | 2 | Initialises package manager, git, .gitignore |
   | 3 | Explores and documents key dependencies (if any) |
   | 4 | Creates CLAUDE.md |
   | 5 | Creates .claude/settings.json |
   | 6 | Creates PLAN.md |
   | 7 | Confirms and summarises |

The bootstrap is idempotent — safe to re-run on an existing project. It will detect what already exists and ask whether to update or replace.

## What you get

The generated CLAUDE.md establishes a workflow where Claude:

- **Commits frequently** — small, incremental commits authored as you (not as Claude)
- **Uses PLAN.md as the single source of truth** — reads it at the start of every conversation, updates it after every action
- **Delegates to sub-agents** via the Task tool for scoped work, keeping the main conversation lean
- **Handles errors explicitly** — fixes what it can, reports blockers clearly, never loops on unfixable problems
- **Manages context** — compacts between phases and preserves session state for pickup across conversations

## License

MIT
