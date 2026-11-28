---
gsd_state_version: "1.0"
current_phase: 07
current_phase_name: Sound-reactive animals
status: executing
stopped_at: Completed 07-02-PLAN.md
last_updated: "2026-11-28T01:39:52.515Z"
last_activity: 2026-11-27
last_activity_desc: Phase 07 execution started
state_head: 767efceb79ab3f882e72b7620d7d365d679d8b4e
progress:
  total_phases: 8
  completed_phases: 6
  total_plans: 17
  completed_plans: 12
  percent: 71
---

# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-11-27)

**Core value:** The EQ sounds right and never overruns the audio thread.
**Current focus:** Phase 07 — Sound-reactive animals

## Current Position

Phase: 07 (Sound-reactive animals) — EXECUTING
Plan: 3 of 7
Status: Ready to execute
Last activity: 2026-11-27 — Phase 07 execution started

Progress: [███████░░░] 71%

## Accumulated Context

### Decisions

Decisions are logged in the PROJECT.md Key Decisions table. The ones that affect current work:

- Phase 5: a 500 ms hold is timed by the frame function, and the click that ends a hold is ignored
- Phase 4: the declared cost is 80,000 cycles; the most measured is about 70k (fades), about 63k under normal use
- Phase 6: the page text is our own cover masks from `gen_glyphs.py` (NUMERAL_STROKE 0.7), painted with `op1f_paint_mask`; v8 on the unit averages 1.15 ms a frame call
- Phase 6: D-13 keeps the gain on kinds without gain; readouts last 1.5 s; Jonah kept all ten page defaults as previewed
- Phase 7 input: the board EqO ("N with sound") in the design canvas is the sound-reactive version of layout N
- [Phase 07]: The whale's peak sinks by min(strength - 1, WHALE_LIFT) px: on the line it does not sink, so no ink reaches row 160
- [Phase 07]: The metering lives in eq_block (every fourth frame, rotating start, 16-block window, one volatile word a band a place); the sound stays bit-identical to version 8's; eq_process LINK 408
- [Phase 07]: Cover budget: the whale alone 4,524 bytes, projection 63,336 for 14 animals (limit 160,000), COVER_BITS stays 8; the 4-bit remedy is built and tested
- [Phase 07]: Phase 7 commits are on the branch phase-07-sound-reactive-animals: the commit guard refuses main
- [Phase 07]: Version 9 is set by plan 07-02 and kept to the unit run at the end of phase 7; plan 07-01's builds were compile and link checks (Jonah keeps or changes this reading at plan 07-06)
- [Phase 07]: The metering's loops stay as they are: in eq_process they are branch loops of 6 and 10 instructions a frame metered, not hardware loops; their cost is measured in plan 07

### Pending Todos

None yet.

### Blockers/Concerns

- No pack effect's page opens from an `fx train` wagon, for every pack, not only this one (Phase 8)
- Locally, `tools/build_all.py` builds `base.pack` 100 bytes off its kept value, so 3 tests in open-field's `tools/tests` fail on this Mac. CI matches. Suspected cause: the toolchain's open-xy commit
- The spec doc still says "design only"
- [Phase 6] Code review WR-01: an expired readout is never cleared, so it shows again after about 24.85 days with the page up. A one-line fix plus a test; still open (06-REVIEW-DISPOSITION.md)
- [Phase 6] The base's cap of 64 gesture log lines hid the held and shift+click lines in the v8 log
- Jonah's request: finer frequency turns with acceleration, for every band and type. Not yet in a phase

## Deferred Items

| Category | Item | Status | Deferred At | Milestone |
|----------|------|--------|-------------|-----------|
| release | Catalog listing (REL-02) | v2 | onboarding | v1 |

## Session Continuity

Last session: 2026-11-28T01:39:52.393Z
Stopped at: Completed 07-02-PLAN.md
Resume file: None

## Performance Metrics

| Plan | Duration | Tasks | Files |
|------|----------|-------|-------|
| Phase 07 P01 | 8 min | 2 tasks | 7 files |
| Phase 07 P02 | 7 min | 2 tasks | 7 files |
