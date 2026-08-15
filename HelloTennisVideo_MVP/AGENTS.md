# AGENTS.md

## Project
Hello Tennis Video — local tennis match timeline labeler, scorer, auto-editor, and future AI event-understanding engine.

## Working rules
- Read `CODEX_HANDOFF.md` before major changes.
- Favor robust incremental MVP improvements over large rewrites.
- Windows is the primary current target.
- Preserve real FFmpeg progress reporting and watchdog/fallback behavior.
- Do not commit media, generated proxies, model weights, cache, exports, or personal project state.
- Keep AI dependencies optional and installable from the UI.
- Add regression tests for bugs fixed.
- Keep the user-facing UI in Korean unless there is a strong reason not to.

## Architecture principles
Formation-first, Dataset-first, Temporal-reasoning-first, Score-consistency-first, Selective Automation.
