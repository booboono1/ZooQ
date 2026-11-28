---
phase: 07-sound-reactive-animals
plan: 07
subsystem: unit-run
tags: [unit-run, version-9, metering-cost, frame-time, levels, context-md]

requires:
  - phase: 07-sound-reactive-animals
    provides: plan 07-06's version 9 pack (out/eq.pack, 178,208 bytes) and the frame-time pass line
provides:
  - CONTEXT.md: the "eq v9 (step 7, animals, synth 2, 632 s in the log)" row, "## Step 7" now "on the unit 2026-11-27" with the measured figures, the levels per band, a version 10 proposal (not built) and what Jonah said, the out/eq.pack row and the opening line
affects: []

actuals:
  tokens: 3614         # chars/4 over the added text of CONTEXT.md (14,456 characters); no source file changed
  tasks: 2
  commits: 1
plan_head_before: 73b3fbd1435a11c6102202b43d8abe2b1ff550ee
plan_head_after: e9d802a9dbde081a7497d04dc4f0220ea6f0d97b

tech-stack:
  added: []
  patterns:
    - "log figures derived by a script kept outside the unzipped folder (scratchpad p7-scripts), run with python3.12 -I on the log paths as arguments"

key-files:
  created: []
  modified: [CONTEXT.md]

key-decisions:
  - "A frame-call window counts as 'with the page up' only when it lies wholly inside a stretch with the page up (it starts at the previous frame-call line), as at version 8"
  - "No threshold change is asked for: Jonah reported 'everything looks as expected'; the one value the levels question (EQ_T3, -12 dB) is offered to him as a possible version 10, not built"

requirements-completed: [ANIM-03]

coverage:
  - id: D1
    description: "The v9 row and the unit results are in CONTEXT.md in the fixed form, from the log's own lines"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "grep -c of the row-form pattern in CONTEXT.md prints 1; grep -c 'not yet on the unit' prints 1 (the Step 4 heading only); git status lists only CONTEXT.md and .planning/state.json; no file of the zip in either repository"
        status: pass
    human_judgment: false
  - id: D2
    description: "ANIM-01, ANIM-02, ANIM-04, ANIM-05, D-06, D-15 and the two eq.cpp-glue behaviours as Jonah saw them"
    requirement: "ANIM-01"
    verification:
      - kind: other
        ref: "Jonah's one line: 'everything looks as expected'; the log shows none of the per-step items beyond the levels and the effect switched off twice"
        status: pass
    human_judgment: true
    rationale: "Only the unit's screen and Jonah's eyes show the look and the feel; he gave one line, not an item-by-item account, so each item is recorded as reported as expected by that line, or not shown"

duration: not timed (Jonah's unit run between two sessions)
completed: 2026-11-27
status: complete
---

# Phase 7 Plan 07: the version 9 unit run Summary

**Jonah ran version 9 on the unit and said "everything looks as expected". The log shows the effect's most at 66,058 cycles (declared 80,000) with 0 overs, the metering at 2,356 to 2,399 cycles on average with four sections running, the eq frame call at 2.41 ms on average with the page up (pass line 2.5 ms; version 8 was 1.15 ms), 99.8 percent of the sampled frames at one interval, and no paint refusal. All three pass lines are met, the frame-time one narrowly; the log has holes that are named below.**

## What was done

- **Task 1** (checkpoint, no commit): Jonah copied `out/eq.pack` (178,208 bytes, SHA-256 `b4232047881fe7ae6330735e0e2125cb51a03de70dda368b082a3a4145782fe1`) and sent the zip. His words: "everything looks as expected". He did not describe steps 2 to 8 one by one.
- **Task 2** (`e9d802a`): the zip was copied into a new empty folder in the session scratchpad (`.../scratchpad/v9-log`) and unzipped there; the figures were derived with a script kept in `.../scratchpad/p7-scripts/v9log.py` (run with `python3.12 -I` on the two log files of the version 9 session). CONTEXT.md got the v9 row (fixed form, the plan's grep prints 1), the Step 7 results, the out/eq.pack row and the opening line. Nothing of the log is in either repository; the original zip in `~/Downloads` is untouched.

## What the log shows against each pass line

| Pass line | Measured | Result |
| --- | --- | --- |
| ANIM-03: effect's most under 80,000, 0 over | `effect: 'eq' this period`, 12 lines: most **66,058**, 0 over in every line; averages 3,228 to 42,403 | **Met on the lines the log has.** The base wrote none between 157 s and 519 s, which is the heaviest use (up to 8 sections). For that stretch eq's own `eq: 1024 calls` lines give filtering up to 68,335 most; the largest sum of setting-up most and filtering most in one line is 76,983 (about 80,000 only if the base's own ~3,000 is added and both peaks fall in one call, which no line shows). The 10-section worst case was not seen. |
| The metering's cost (D-08) | `eq: metering` lines (54): 0 with no section running, 431 to 1,889 with fewer than 4, **2,356 to 2,399 on average with 4 or 5 sections** (36 lines); most 788 to 8,467 (spikes of 7,000 to 8,467 in 15 lines) | Measured. RESEARCH guessed 1,200 to 1,500; plan 07-02's listing bound was about 2,050. The real figure is about 1.6 to 2.0 times the guess and 15 percent above the bound; 3 percent of the declared 80,000. |
| Frame time: eq frame call at most 2.5 ms on average | 83 `cards: 'eq' frame call` windows wholly inside a page-up stretch: 51,298,287 us over 83 lines of 256 calls = **2.41 ms**, least 984 us, most 32,950 us | **Met, narrowly** (margin 0.09 ms). Version 8: 1.15 ms average, 548 us least, 10.1 ms most. About 1.26 ms more than version 8, above RESEARCH's guess of 0.4 to 0.8 ms. Four animals at rest cost about 1.5 ms a call (1,526 to 1,533 us in the quietest windows); with the animals working it reaches 2.5 to 4.1 ms (28 of the 83 windows are above 2.5 ms, 21 above 3 ms): the average passes because quiet windows pull it down. |
| At least 99 percent of frames at one interval | `frame cost:` lines wholly inside a page-up stretch: 5 lines, **639 of 640 frames (99.8 percent)** | **Met, on 640 frames only** (about 11 s of 388 s with the page up, at 38 to 59 s and 318 s). The base wrote 18 `frame cost:` lines in the whole session; none covers the busy stretch, so the share at one interval while the animals work hard is not measured. |
| No paint refusal | no `paint:` line in the session | **Met** (0). No `is left out` line either. |

So neither ANIM-03 nor the frame-time pass is left open by the figures. Neither gap plan (`/gsd-plan-phase 7 --gaps`) is needed on this evidence. If a longer, busier run puts the frame call over 2.5 ms, RESEARCH's fallbacks are the trimmed boxes, no accent call for a still animal and base 33's held page.

## What the log could not show

- **That `eq` loaded at version 9.** Boot 2's log file begins mid-line at 10.09 s, so the loader's and the cards' lines for `eq` are not in it. Version 9 is shown by the id 7 and id 8 lines (only version 9 writes them), by `effect: 'eq' has 4096 bytes`, and by the door's move of the 178,208-byte file in the file of the boot before.
- **Jonah's per-step observations.** Everything below is "reported as expected, by his one line" or "not shown", not seen item by item: ANIM-01 (four on the line), ANIM-02 (swaps, slopes one animal, the pop), ANIM-04 (louder bigger, the tempo's feel, whether 120 ms is right), ANIM-05 (silent and 0 dB bands still, a band held off, the effect off), D-06 (a cut moves like a boost), D-15 (the gain growth) and the two glue behaviours (no pop on a shift+click or a loaded sound; the animals following the shown place's sound). The gesture lines stop at 64 (the base's cap), all shift+turn on band 4, kind 0; no `held:` and no `shift+click:` line. The log shows the effect switched off twice with the page up (330.5 s and 516.7 s). Only place 1 (synth 2) ever shows eq's page, so a second place was not tried, or left no trace. D-06, D-15 and the second place are "not reported" in CONTEXT.md.
- **Whether the screen felt slow.** Jonah did not say; "everything looks as expected" is all there is.

## Levels and the version 10 proposal (not built)

Per band over 55 `eq: 256 frames` lines (a line exists only when a band moved), most level in dB below full scale, frames moved (of 14,080) and frames at strength 3: blue -75 to -12, moved 20.6 percent, strength 3 in 2 windows (11 frames); ochre -45 to 0, 46.1 percent, strength 3 in 12 windows (993 frames); grey -57 to -12, 26.1 percent, 1 window (6 frames); red -75 to -24, 16.6 percent, none. Where a band's most was -51 dB or lower (62 band-windows) it moved in none of its frames, as `EQ_T1` (-48 dB) says. Proposal: keep `EQ_T1`, `EQ_T2`, the 120 ms tick, the fall-off and the pop. The one value the figures question is `EQ_T3` (-12 dB): strength 3 belongs to ochre with this material. If Jonah wants all four to reach it, try -18 dB (windows at -18 or louder: blue 3, ochre 17, grey 1, red 0) or -24 dB (4, 24, 2, 2); red would still rarely show it. The log does not say what was playing, so this may be the sound and not the threshold. Jonah said everything looks as expected; nothing here is a request.

## Deviations from Plan

None - plan executed exactly as written. (The loader line for version 9 is missing from the log; the plan's verification text expected one, and CONTEXT.md says so instead of recording it as shown.)

## Auth gates

None. Task 1's checkpoint was a human action (Jonah's unit run), done.

## Known Stubs

None. No source file changed.

## Threat Flags

None. Only CONTEXT.md changed.

## Self-Check: PASSED

- CONTEXT.md: FOUND, carries the v9 row (the plan's grep prints 1) and "on the unit 2026-11-27" in the Step 7 heading and the out/eq.pack row; `grep -c 'not yet on the unit'` prints 1 (the Step 4 heading).
- Commit `e9d802a`: FOUND in HEAD's history.
- `git status --porcelain` lists only `.planning/state.json` before this summary (no log or file of the zip in either repository).
