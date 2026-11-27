---
gsd_state_version: "1.0"
current_phase: 7
current_phase_name: Sound-reactive animals
status: planning
stopped_at: Phase 06 complete, ready to plan Phase 7
last_updated: "2026-11-27T19:20:51.790Z"
last_activity: 2026-11-27
last_activity_desc: Phase 06 complete, transitioned to Phase 7
state_head: 08a5eed89b46f13d6cd07fc13ccdee0f026b92a2
progress:
  total_phases: 8
  completed_phases: 6
  total_plans: 10
  completed_plans: 10
  percent: 75
---

# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-11-26)

**Core value:** The EQ sounds right and never overruns the audio thread.
**Current focus:** Phase 06 — T3 page (layout N)

## Current Position

Phase: 7 — Sound-reactive animals
Plan: Not started
Status: Ready to plan
Last activity: 2026-11-27 — Phase 06 complete, transitioned to Phase 7

Progress: [████████░░] 75%

## Accumulated Context

### Decisions

Decisions are logged in the PROJECT.md Key Decisions table. The ones that affect current work:

- Phase 5: a 500 ms hold is timed by the frame function, and the click that ends a hold is ignored
- Phase 4: the declared cost is 80,000 cycles; the most measured is about 70k (fades), about 63k under normal use
- Phase 6 input: layout N, line-drawn numerals, no response curve; the boards are EqN and EqO in the design canvas

### Pending Todos

None yet.

### Blockers/Concerns

- No pack effect's page opens from an `fx train` wagon, for every pack, not only this one (Phase 8)
- Locally, `tools/build_all.py` builds `base.pack` 100 bytes off its kept value, so 3 tests in open-field's `tools/tests` fail on this Mac. CI matches. Suspected cause: the toolchain's open-xy commit
- The spec doc still says "design only"

## Deferred Items

| Category | Item | Status | Deferred At | Milestone |
|----------|------|--------|-------------|-----------|
| release | Catalog listing (REL-02) | v2 | onboarding | v1 |

## Session Continuity

Last session: 2026-11-27T03:25:04.413Z
Stopped at: Phase 06 complete, ready to plan Phase 7
Resume file: .planning/phases/06-t3-page-layout-n/06-CONTEXT.md
