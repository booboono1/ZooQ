---
gsd_state_version: "1.0"
current_phase: 8
current_phase_name: fx train hosting
status: planning
stopped_at: Phase 8 context gathered
last_updated: "2026-11-28T13:04:56.784Z"
last_activity: 2026-11-28
last_activity_desc: Phase 07 complete, transitioned to Phase 8
state_head: ea31fba1cddb9873d4cfcb3a2fc49077f90cbf9e
progress:
  total_phases: 9
  completed_phases: 7
  total_plans: 21
  completed_plans: 21
  percent: 78
---

# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-11-27)

**Core value:** The EQ sounds right and never overruns the audio thread.
**Current focus:** Phase 07 — Sound-reactive animals

## Current Position

Phase: 8 — fx train hosting
Plan: Not started
Status: Ready to plan
Last activity: 2026-11-28 — Phase 07 complete, transitioned to Phase 8

Progress: [████████░░] 78%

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
- [Phase 07]: 07-03: COVER_BITS 4 (the four animals and their BIG poses projected 180,863 for 14 at 8 bits, limit 160,000; 90,454 at 4 bits)
- [Phase 07]: 07-03: the bigger whale and the bigger tiger are moved 2 px apart (BIG_DX) so two bigger animals never touch; the rabbit's shadow is ry 1 on rows 158 to 161
- [Phase 07]: 07-03: ANIM-02 stays open until plans 04 and 05 draw the ten other animals and the pop
- [Phase 07]: 07-04: the pop (EQ_POP_MS 70) is set by one eq_react_turn call in take_gestures; a popping band holds its loop phase at rest so the loop begins again from rest after 210 ms; HP 6 to HP 12 pops (RESEARCH OQ5, Jonah confirms at plan 06)
- [Phase 07]: 07-04: the rhino's body drop (1, 1, 2 px) is made in the drawing with the feet fixed, not by pose dy; the bear is turned about its hips with the hind legs planted
- [Phase 07]: 07-04: COVER_BITS stays 4: nine animals 78,515 cover bytes, projected 122,135 for 14 (limit 160,000); the pack is 125,456 bytes
- [Phase 07]: 07-05: all 14 animals drawn; COVER_BITS stays 4 with 130,354 cover bytes for the roster (limit 160,000, not raised); the pack is 178,208 bytes
- [Phase 07]: 07-05: the squirrel's BIG pose sits 3 px left (BIG_DX) and the bat is scale 0.76 so grey's animals stay clear of red's fliers and within 1.5 times the bird's width
- [Phase 07]: 07-05: the generator refuses a roster with any animal or pose undrawn (REST, nine loop poses, two pops, BIG exactly for the six with gain)
- [Phase 07]: Plan 07-06: Jonah answered as-previewed on the animals; all 12 settings stay, nothing redrawn; whale/lion touch known and accepted, not fixed; version 9 is the pack to copy (178,208 bytes, SHA-256 b4232047...)
- [Phase 07]: 07-07: frame-call windows count as page-up only when wholly inside a page-up stretch; no threshold change asked for after the v9 run (EQ_T3 question offered to Jonah as a possible version 10)
- [Phase 07]: 07-08: trade only. Jonah approved the hold, T. smooth failed on the Mac (0.0701 vs 0.0413, 1.70x against 1.1x), and he chose trade-only (2026-11-28); version 10's sound is version 9's bit for bit
- [Phase 07]: 07-08: the Smoothing row is back to version 9's wording; the hold row in CONTEXT.md is marked withdrawn
- [Phase 07]: 07-09: Eq.ran counts the sections a block filtered before a fade's count moves on, so a fade's last block reads 10 where version 9's count read 8; eq_process times its whole call and the log gets an id 9 line (the most call at each section count 0 to 10), 256 at most
- [Phase 07]: 07-09: the metering is written out straight (2 and 6 instructions a frame metered against version 9's 6 and 10 by 07-02's count); the levels stay bit-identical; eq_process LINK 408, sizeof(Eq) 2,596, the pack 179,108 bytes (bf9d0af7), not tried on the unit
- [Phase 07]: 07-10: the log sent for the version 10 run (12.16.57) has no id 9 line, so it is not shown to be version 10 (metering matches version 9's); recorded in CONTEXT.md as such, no 'eq v10' row; G-07-10 neither closed nor tested; what Jonah heard at step 5 not stated
- [Phase 07]: 07-10: second run (log 12.35.36) is version 10: base most 64,489 with 0 over, the eq's own most at 10 sections 75,168 (1 window), metering 1,295 to 1,335; Jonah heard 'smooth, same as version 9 both ways'; G-07-10 not declared closed (one 10-section window, about 6 s of steps), plan 07-11 decides
- [Phase 07]: Declared cycles and overs (G-07-10): Jonah answered keep-80000-restate; 80,000 stays declared (version 10), the truth is the eq's own worst case (id 9 most 75,168 plus residual 1,004 = 76,172 within 80,000), overs in the base's lines recorded with whether the eq accounts for them; G-07-10 closed on the version 10 log

### Pending Todos

None yet.

### Blockers/Concerns

- No pack effect's page opens from an `fx train` wagon, for every pack, not only this one (Phase 8)
- Locally, `tools/build_all.py` builds `base.pack` 100 bytes off its kept value, so 3 tests in open-field's `tools/tests` fail on this Mac. CI matches. Suspected cause: the toolchain's open-xy commit
- The spec doc still says "design only"
- [Phase 6] Code review WR-01: an expired readout is never cleared, so it shows again after about 24.85 days with the page up. A one-line fix plus a test; still open (06-REVIEW-DISPOSITION.md)
- [Phase 6] The base's cap of 64 gesture log lines hid the held and shift+click lines in the v8 log
- Done outside a phase, version 11 (2026-11-28): finer, accelerated frequency turns, kind on a click, Q on press+turn. Tried on the unit (log 14.05.15): "it felt much better and more natural"
- [Phase 07] Resolved at plan 07-10's second run (log 12.35.36 shows version 10): the first log had no id 9 line. G-07-10 is not declared closed: the version 10 figures rest on one 10-section window and about 6 s of steps; plan 07-11 takes Jonah's decision on them and on the declared cycles

## Deferred Items

| Category | Item | Status | Deferred At | Milestone |
|----------|------|--------|-------------|-----------|
| release | Catalog listing (REL-02) | v2 | onboarding | v1 |

## Session Continuity

Last session: 2026-11-28T13:04:56.534Z
Stopped at: Phase 8 context gathered
Resume file: .planning/phases/08-fx-train-hosting/08-CONTEXT.md

## Performance Metrics

| Plan | Duration | Tasks | Files |
|------|----------|-------|-------|
| Phase 07 P01 | 8 min | 2 tasks | 7 files |
| Phase 07 P02 | 7 min | 2 tasks | 7 files |
| Phase 07 P03 | 35 min | 3 tasks | 5 files |
| Phase 07 P04 | about 1.5 hours | 3 tasks | 5 files |
| Phase 07 P05 | 25 min | 3 tasks | 3 files |
| Phase 07 P06 | two sessions | 3 tasks | 3 files |
| Phase 07 P07 | not timed | 2 tasks | 1 files |
| Phase 07 P08 | three sessions, 06:10 to 06:29 on the last | 3 tasks | 5 files |
| Phase 07 P09 | one session, not timed as a run | 3 tasks | 5 files |
| Phase 07 P10 | 2 tries | 2 tasks | 1 files |
| Phase 07 P11 | 15min | 2 tasks | 3 files |
