# PLAN.md

## Goal

Develop and refine `project-bootstrap.md` — the Claude Code bootstrap template that scaffolds new projects with standardised project management infrastructure.

## Milestones

To be defined.

## Tasks

| ID | Task | Status | Assigned | Notes |
|----|------|--------|----------|-------|
| 1 | Bootstrap project management infrastructure | done | claude | CLAUDE.md, PLAN.md, .claude/settings.json |
| 2 | Make per-phase commit instructions harder to skip | done | claude | Added >>> COMMIT blocks and CRITICAL preamble |
| 3 | Write a proper README | done | claude | Usage instructions, phase table, feature overview |
| 4 | Add PLAN.md update gates to bootstrap phases | done | claude | Moved PLAN.md to Phase 2, added >>> UPDATE gates, strengthened CLAUDE.md template |
| 5 | Fix chained git command permissions | done | claude | Chained patterns don't work reliably — reverted, use separate calls instead |
| 6 | Add "no chained git" instruction to CLAUDE.md template | done | claude | Added to Git section of CLAUDE.md template in Phase 4 |
| 7 | Add note about settings not hot-reloading | done | claude | Added warning to Phase 5 telling Claude to inform the user |
| 8 | Add bootstrap-state.json for resume/detection | done | claude | Created in Phase 2, updated at each checkpoint, checked in Phase 0, marked complete in Phase 7 |
| 9 | Update README to reflect recent changes | done | claude | Phase table, state file, resume feature |

## Decisions

Record key decisions here as they are made. Append only — do not delete previous entries.

| Date | Decision | Options Considered | Choice | Reasoning |
|------|----------|--------------------|--------|-----------|
| 2026-02-07 | Project bootstrapped | — | — | — |
| 2026-02-07 | No package manager | none, uv | none | This is a template/docs repo with no source code |
| 2026-02-07 | git push requires confirmation | allow freely, require confirmation | require confirmation | Safer default |

## Session State

_Updated at the end of each session or major phase._

**Last updated**: 2026-02-07
**Status**: All tasks complete. Bootstrap template refined with commit gates and PLAN.md sync gates.
**Next steps**: User to define further goals or refine the bootstrap template.
**Resume instructions**: Read this file top-to-bottom to pick up context.

## Log

| Date | Event |
|------|-------|
| 2026-02-07 | Project bootstrapped. |
| 2026-02-07 | Made commit instructions more prominent in bootstrap template. |
| 2026-02-07 | Wrote README with usage instructions and feature overview. |
| 2026-02-07 | Added PLAN.md update gates to bootstrap. Moved PLAN.md creation to Phase 2. Strengthened PLAN.md language in CLAUDE.md template. |
| 2026-02-07 | Fixed chained git command permissions — glob patterns can't reliably match chained commands. Reverted pattern, will use separate git add/commit calls instead. |
| 2026-02-07 | Added "no chained git" instruction to CLAUDE.md template so all bootstrapped projects get the fix. |
| 2026-02-07 | Added note to Phase 5 that settings don't hot-reload — user will be prompted for remaining bootstrap phases. |
| 2026-02-07 | Added .claude/bootstrap-state.json: created in Phase 2, updated at each checkpoint, resume logic in Phase 0, marked complete in Phase 7. |
| 2026-02-07 | Updated README: phase table, state file in generated files list, resume capability. |
