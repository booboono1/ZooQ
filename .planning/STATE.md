---
gsd_state_version: "1.0"
current_phase: 07
current_phase_name: Sound-reactive animals
status: executing
stopped_at: Phase 7 context gathered
last_updated: "2026-11-27T21:55:09.668Z"
last_activity: 2026-11-27
last_activity_desc: Phase 06 complete, transitioned to Phase 7
state_head: bfe1e10e52346714c1c72c3b552015e58e1e420a
progress:
  total_phases: 8
  completed_phases: 6
  total_plans: 17
  completed_plans: 10
  percent: 59
---

# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-11-27)

**Core value:** The EQ sounds right and never overruns the audio thread.
**Current focus:** Phase 7, sound-reactive animals

## Current Position

Phase: 07 (Sound-reactive animals) — READY TO EXECUTE
Plan: Not started
Status: Ready to execute
Last activity: 2026-11-27 — Phase 06 complete, transitioned to Phase 7

Progress: [██████░░░░] 59%

## Accumulated Context

### Decisions

Decisions are logged in the PROJECT.md Key Decisions table. The ones that affect current work:

- Phase 5: a 500 ms hold is timed by the frame function, and the click that ends a hold is ignored
- Phase 4: the declared cost is 80,000 cycles; the most measured is about 70k (fades), about 63k under normal use
- Phase 6: the page text is our own cover masks from `gen_glyphs.py` (NUMERAL_STROKE 0.7), painted with `op1f_paint_mask`; v8 on the unit averages 1.15 ms a frame call
- Phase 6: D-13 keeps the gain on kinds without gain; readouts last 1.5 s; Jonah kept all ten page defaults as previewed
- Phase 7 input: the board EqO ("N with sound") in the design canvas is the sound-reactive version of layout N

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

Last session: 2026-11-27T19:54:34.075Z
Stopped at: Phase 7 context gathered
Resume file: .planning/phases/07-sound-reactive-animals/07-CONTEXT.md
