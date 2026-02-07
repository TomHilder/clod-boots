# Claude Code Project Bootstrap

This file contains instructions for Claude Code to interactively set up a new managed project. To use it, open Claude Code in an empty (or near-empty) directory and say:

> Follow the instructions in /path/to/project-bootstrap.md

Claude will ask you a series of questions and then scaffold the project with a CLAUDE.md, PLAN.md, git repo, package manager, and management infrastructure.

---

## Instructions for Claude

You are bootstrapping a new project. Follow these phases in order. Do not skip phases.

**CRITICAL — commit after every phase.** Each phase that produces file changes ends with a `>>> COMMIT` block. You MUST run the commit command before moving to the next phase. Do not batch phases together. Do not "come back and commit later." The commit is part of the phase — the phase is not complete until the commit succeeds.

**CRITICAL — keep PLAN.md in sync.** Once PLAN.md exists (created in Phase 2), you MUST update it at every phase checkpoint. Each `>>> COMMIT` block also says `>>> UPDATE PLAN.md` — add what you did to the Tasks table and Log. This applies during the bootstrap AND during all subsequent work in the project. PLAN.md is the single source of truth. If you did something but PLAN.md doesn't reflect it, you aren't done.

### Phase 0: Detect existing state

Before asking any questions, check what already exists in the current directory:

- Is there a `.claude/bootstrap-state.json`? If so, read it.
- Is there already a git repo?
- Is there a `pyproject.toml`, `package.json`, `Cargo.toml`, or similar?
- Is there already a `CLAUDE.md` or `PLAN.md`?
- Are there existing source files?

**If `.claude/bootstrap-state.json` exists:**

- If `"status": "in-progress"`: the bootstrap was interrupted. Report which phases completed and which phase to resume from. Skip all completed phases and continue from the next incomplete one. The user's answers from Phase 1 should be recoverable from PLAN.md (if it exists) or CLAUDE.md (if it exists).
- If `"status": "complete"`: the bootstrap already finished. Tell the user. Ask whether they want to re-run (update/replace existing files) or abort. If they want to work on the project normally, tell them CLAUDE.md already has all the conventions and they don't need the bootstrap.

**If no state file exists:** this is a fresh bootstrap. Report what else you found to the user. If a CLAUDE.md or PLAN.md already exists without a state file, ask whether to update or replace it.

### Phase 1: Gather project information

Ask the user the following questions interactively. Use the AskUserQuestion tool. Do not assume answers. Skip questions where Phase 0 already provided the answer (e.g. don't ask about git init if a repo already exists).

1. **Project name** and **short description** (1-2 sentences of what this project is about).
2. **Package manager**: Which package manager to use? Default is `uv` (Python). Other options: npm, cargo, etc. If uv, ask what Python packages to install.
3. **Git setup**:
   - Should a git repo be initialised here? (Default: yes)
   - Any repositories to clone or add as submodules? If so, get URLs and branch names.
   - Commit author name and email (for `--author` flag). Commits should be authored as the user, not as Claude. Do not include `Co-Authored-By: Claude` in commit messages.
4. **Key dependencies or examples**: Are there key dependencies or example codebases that Claude should explore and write a report on? If so, get details.
5. **Anything else**: Ask if there's anything else specific to this project that should be captured in CLAUDE.md.

### Phase 2: Initialise the project

Based on the answers from Phase 1:

1. Initialise the package manager (e.g. `uv init`, `npm init`).
2. Install requested packages.
3. Initialise git if requested. Set up submodules/clones if requested.
4. Create a `.gitignore` appropriate for the project type.
5. Create a skeleton `PLAN.md` (use the template from Phase 6). This must exist now so all subsequent phases can update it.
6. Create `.claude/bootstrap-state.json` (create the `.claude/` directory if it doesn't exist):

   ```json
   {
     "bootstrapped_with": "clod-boots",
     "started": "<today's date>",
     "last_completed_phase": 2,
     "completed_phases": [0, 1, 2],
     "status": "in-progress"
   }
   ```

7. >>> UPDATE PLAN.md: add task "Initial project setup", mark done.
8. >>> COMMIT now. Message: "Initial project setup". Do not proceed to Phase 3 until this commit succeeds.

### Phase 3: Explore and document key dependencies

If the user identified key dependencies or example codebases in Phase 1:

1. Use a sub-agent (Task tool, `subagent_type=Explore`) to thoroughly explore each one.
2. Write a report for each as a markdown file at the project root (e.g. `<dependency-name>-report.md`).
3. >>> UPDATE `.claude/bootstrap-state.json`: set `last_completed_phase` to 3, add 3 to `completed_phases`.
4. >>> UPDATE PLAN.md: add a task entry for each report, mark done.
5. >>> COMMIT now. Message: "Add dependency/example reports". Do not proceed to Phase 4 until this commit succeeds.

### Phase 4: Create CLAUDE.md

Write a `CLAUDE.md` at the project root. It must include all of the following sections. Adapt the content to match the answers from Phase 1, but always include every section.

```markdown
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

<Project name> — <short description from Phase 1>. <Any notes about key dependencies, submodules, etc.>

## Code Style

- Always place import statements at the top of files.
- Before writing a new function or utility, search the existing codebase first. Do not reimplement something that already exists.

## Package Management (<manager name>)

<Instructions for the specific package manager: how to sync/install, add/remove packages, run commands in the environment. Always prefer `<manager> run` over bare commands when applicable.>

## Git

Commit frequently to checkpoint progress — after completing any meaningful step, not just at the end of a task. Use small, incremental commits. If you notice changes are getting large (many files or hundreds of lines), stop and commit what you have before continuing.

Commits must be authored as <user name>, not as Claude:
\```
git commit --author="<User Name> <<user@email.com>>"
\```

Do not include `Co-Authored-By: Claude` in commit messages.

Never chain `git add` and `git commit` with `&&`. Run them as separate sequential tool calls. Chained commands don't match the individual permission patterns in `.claude/settings.json` and will prompt the user for approval every time.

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

## Reference

<Links to any reports generated in Phase 3, with short descriptions.>
```

>>> UPDATE `.claude/bootstrap-state.json`: set `last_completed_phase` to 4, add 4 to `completed_phases`.
>>> UPDATE PLAN.md: add task "Create CLAUDE.md", mark done.
>>> COMMIT now. Message: "Add CLAUDE.md". Do not proceed to Phase 5 until this commit succeeds.

### Phase 5: Set up permissions

Create `.claude/settings.json` with default permissions so the user doesn't have to approve every action. Adapt the allowed commands to match the package manager and tools chosen in Phase 1.

**Note:** Claude Code loads settings at session startup and does not hot-reload `.claude/settings.json`. Since this file is being created mid-session, the permissions will NOT take effect until the next conversation. Tell the user this — they will need to approve tool calls for the remaining phases of this bootstrap, but everything will work automatically from the next session onwards.

The general pattern:

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Edit",
      "Write",
      "Glob",
      "Grep",
      "Bash(git status*)",
      "Bash(git log*)",
      "Bash(git diff*)",
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(git checkout *)",
      "Bash(git branch *)",
      "Bash(git -C *)",
      "Bash(git submodule *)",
      "Bash(ls *)",
      "Bash(rm -rf *)"
    ],
    "deny": [
      "Bash(git push --force *)",
      "Bash(git reset --hard *)",
      "Read(.env*)",
      "Edit(.env*)"
    ]
  }
}
```

Add package-manager-specific rules to the `allow` list based on Phase 1 answers:

- **uv**: `"Bash(uv *)"`
- **npm**: `"Bash(npm run *)"`, `"Bash(npm test *)"`, `"Bash(npm install *)"`, `"Bash(npx *)"`
- **cargo**: `"Bash(cargo *)"`

Ask the user if they want to allow `WebFetch` for any specific domains (e.g. `github.com`, `arxiv.org`, `pypi.org`, `docs.python.org`). Add those as `"WebFetch(domain:<domain>)"`.

Ask the user if `Bash(git push *)` should be allowed or require confirmation (default: require confirmation via `ask`).

>>> UPDATE `.claude/bootstrap-state.json`: set `last_completed_phase` to 5, add 5 to `completed_phases`.
>>> UPDATE PLAN.md: add task "Set up permissions", mark done. Log any permission decisions.
>>> COMMIT now. Message: "Add .claude/settings.json". Do not proceed to Phase 6 until this commit succeeds.

### Phase 6: Finalise PLAN.md

PLAN.md was created as a skeleton in Phase 2 and should have been updated at each phase checkpoint. Now review it and ensure it is complete:

1. Verify the Goal section matches what was discussed in Phase 1.
2. Verify all bootstrap tasks (init, reports, CLAUDE.md, permissions) appear in the Tasks table and are marked done.
3. Verify key decisions (package manager, git author, permission choices) appear in the Decisions table.
4. Update the Session State section to reflect that the bootstrap is complete.
5. Verify the Log has an entry for each phase that produced output.

If any of the above are missing, add them now — earlier phases should have done this, but this is the safety net.

The PLAN.md template (used in Phase 2 to create the skeleton) is:

```markdown
# PLAN.md

## Goal

<Project goal from Phase 1, or "TBD — to be defined with user.">

## Milestones

<To be defined.>

## Tasks

| ID | Task | Status | Assigned | Notes |
|----|------|--------|----------|-------|
|    |      |        |          |       |

## Decisions

Record key decisions here as they are made. Append only — do not delete previous entries.

| Date | Decision | Options Considered | Choice | Reasoning |
|------|----------|--------------------|--------|-----------|
| <today> | Project bootstrapped | — | — | — |

## Session State

_Updated at the end of each session or major phase._

**Last updated**: <today>
**Status**: Project just bootstrapped.
**Next steps**: Define project plan with user.
**Resume instructions**: Read this file top-to-bottom to pick up context.

## Log

| Date | Event |
|------|-------|
| <today> | Project bootstrapped. |
```

>>> UPDATE `.claude/bootstrap-state.json`: set `last_completed_phase` to 6, add 6 to `completed_phases`.
>>> COMMIT now. Message: "Finalise PLAN.md". Do not proceed to Phase 7 until this commit succeeds.

### Phase 7: Confirm

1. Update `.claude/bootstrap-state.json`: set `status` to `"complete"`, set `last_completed_phase` to 7, add 7 to `completed_phases`, add `"completed": "<today's date>"`.
2. >>> COMMIT now. Message: "Bootstrap complete".
3. Tell the user the bootstrap is complete. Provide a summary of what was created, what was updated (if re-running), and what was left unchanged.
4. Remind the user that `.claude/settings.json` permissions won't take effect until the next session (see Phase 5 note).
5. Ask if they want to start defining the project plan in PLAN.md now.
