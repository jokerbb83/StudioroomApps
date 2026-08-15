# Codex Handoff — Hello Tennis Video

## Start here
The complete current source snapshot is committed as `source_bundle.zip` in this directory. Unpack it into this directory before editing, keeping the existing `AGENTS.md` and this handoff note. The archive already contains `server.py`, `web/`, `core/`, `analysis/`, tests, README, requirements and the v0.3 strategy document.

## Goal
Continue implementation of **Hello Tennis Video**, a local tennis-video analysis/editor. The product should eventually detect point boundaries, infer winners/scores, and render broadcast-style score overlays.

## Current MVP
- Multi-file video selection
- FFprobe metadata
- Proxy generation with FFmpeg
- Real FFmpeg progress/ETA and watchdog/fallback
- Court 4-point calibration
- Manual point START/END labeling
- Manual Team A/B winner labeling
- Rule-based tennis scoring, server rotation, change ends, tie-break basics
- Gameplay-only export and broadcast-overlay export
- Optional Formation baseline (YOLO + ruptures)
- In-app AI dependency install flow with progress UI

## Product direction
Read `docs/strategy_v0.3.md` after unpacking. Architecture principles:
1. Formation-first
2. Dataset-first
3. Temporal reasoning first
4. Score/process consistency as constraints
5. Selective prediction: auto-confirm only high-confidence points, review the rest

## Immediate priorities
1. Make the current MVP robust on Windows.
2. Fix and verify the AI dependency installer and API version/endpoint compatibility.
3. Make Formation analysis reproducible with visible progress and useful errors.
4. Add proper labeling dataset export: POINT_START, POINT_END, WINNER, metadata.
5. Add the first Formation-feature + change-point baseline and benchmark hooks.
6. Keep the UI simple and avoid requiring terminal commands from the user.

## Known issues from recent testing
- Old server/browser-version mismatches caused `unknown endpoint`. Preserve explicit backend version checks and clearer restart messaging.
- FFmpeg progress previously stalled at 0%. Preserve nonblocking stdout/stderr reading and watchdog/fallback.
- AI install progress is now expected to show package/stage progress in the same status area.
- The primary workflow is Windows double-click via `run_windows.bat`.

## Constraints
- Do not commit user videos, generated proxies, model weights, cache, exports, or per-user project state.
- Prefer local/offline processing where practical.
- Heavy AI modules should remain optional.
- Keep model-specific code replaceable where feasible.
- Preserve `Point Winner` as the scoring source of truth; recompute score from the winner sequence.
- User-facing UI should remain Korean.

## Tests
Run:
```bash
python -m unittest discover -s tests
```
Add regression tests whenever fixing a bug.

## Handoff branch
`codex/hello-tennis-video-mvp`
