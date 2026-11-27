---
phase: 07-sound-reactive-animals
plan: 01
subsystem: page-animals
tags: [metering, eq_block, hand-over, eq_react, gen_animals, eq_animals, whale, cover-budget, 4-bit-cover, mac-tests]

requires:
  - phase: 06-t3-page-layout-n
    provides: eq_page.h's sink pattern, the palette, the ground line, tests_page.cpp's MacSink and preview
provides:
  - the per-band metering inside eq_block (|out - in|, every fourth frame, rotating start) and eq_meter_hand's one word a band a place
  - eq_react.h: thresholds, the 120 ms four-phase loop on the frame clock, eq_animals_fill (the one decision paint() and the Mac checks share)
  - gen_animals.py and eq_animals.h: the two-layer rasteriser, the whale in full, the cover budget's projection gate and its 4-bit remedy
  - eq_paint_animals, eq_paint_animal and eq_unpack4 in eq_page.h (eq_paint_page and EqPageIn unchanged)
  - the S. end to end, S. whale and S. unpack checks and the whale's preview sheets
affects: [07-02, 07-03, 07-04, 07-05, 07-06, 07-07]

actuals:
  tokens: 20500        # chars/4 over the added lines of the seven files: 13,387 hand-written, 7,140 generated (eq_animals.h)
  tasks: 2
  commits: 3
plan_head_before: 458ad29d5cb125472878a67470b8d5e1ba9ea4c6
plan_head_after: ec742b5d72b2e32dd076da9fdfdc010cf5e9daaf

tech-stack:
  added: []
  patterns:
    - "metering reads the sound and never writes it: take 16 values, run the band, take the peak of the difference; state in Eq, no stack"
    - "one volatile u32 a band a place handed over every 16 blocks (the cost_count pattern)"
    - "eq_animals_fill in eq_react.h is the only place that decides what each spot shows; eq.cpp keeps glue only"
    - "generated sprite tables hold offsets, never pointers; the cover is kept at 8 bits or at 4 (COVER_BITS)"

key-files:
  created: [eq_react.h, gen_animals.py, eq_animals.h]
  modified: [eq_filter.h, eq.cpp, eq_page.h, tests_page.cpp]

key-decisions:
  - "The whale's peak sinks by min(strength - 1, WHALE_LIFT) pixels: a whale on the line (WHALE_LIFT 0) does not sink, so no ink reaches row 160; the plan's +1 and +2 px sink would break its own row-160 assertion"
  - "The spray is drawn before the body, so the body's fill and outline take away what is under them and the ink is one mask shared by every pose (874 bytes), not ten"
  - "COVER_BITS stays 8: the whale alone gives 4,524 cover bytes and a projection of 63,336 for 14 (limit 160,000)"
  - "Phase 7 work is on the branch phase-07-sound-reactive-animals, not main: the commit guard refuses the protected default branch"

requirements-completed: [ANIM-03, ANIM-01, ANIM-04, ANIM-05]

coverage:
  - id: D1
    description: "Blue's change to the sound is measured inside eq_block, handed over as one word, takes the whale out of rest within two ticks and paints it at x 172 through eq_animals_fill and eq_paint_animals; a flat band leaves it still"
    requirement: "ANIM-03"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#S. end to end"
        status: pass
    human_judgment: false
  - id: D2
    description: "The metering does not change the sound: eq_block's output is bit-identical to version 8's, and tests.cpp passes"
    requirement: "ANIM-03"
    verification:
      - kind: unit
        ref: "/tmp/eq_tests (25 checks, 0 failures); a scratchpad checksum of 60 random four-band runs equal between v8's eq_filter.h and this one"
        status: pass
    human_judgment: false
  - id: D3
    description: "The pack builds with only op1f_* undefined names and eq_process's stack frame is 408 bytes; the metering's cycles and the declared 80,000 holding are not shown by any Mac run"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "build3 and bfin-elf-objdump (UND list, LINK 0x198)"
        status: pass
    human_judgment: true
    rationale: "The cycles the metering takes, and 0 overs, are measured only in a unit log (plan 07)"
  - id: D4
    description: "The whale in full (fill, belly lines, a spray at three strengths in a four-frame loop), standing on the ground line, in our own drawing"
    requirement: "ANIM-01"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#S. whale (6 lines), S. unpack"
        status: pass
    human_judgment: true
    rationale: "Whether the drawing looks right, its weight, the floating or standing height and the spray are Jonah's call on the preview (plan 06)"
  - id: D5
    description: "The cover budget's projection gate and the 4-bit remedy: a projection for 14 animals is printed from the first one and refused above 160,000; 4-bit cover was switched on, built and tested"
    requirement: "ANIM-01"
    verification:
      - kind: other
        ref: "python3.12 -I gen_animals.py | tail -n 1; a copy with the limit at 5,000 refuses with the remedy named; COVER_BITS = 4 run through tests_page, build3 and the UND check"
        status: pass
    human_judgment: false

duration: 8 min
completed: 2026-11-27
status: complete
---

# Phase 7 Plan 01: the tracer, blue's sound moves our own whale Summary

**Blue's change to the sound is metered inside eq_block (the most of |out - in| over every fourth frame, 16 blocks to a word), handed over as one volatile word a band, turned by the frame clock into a four-pose loop at three strengths, and painted as our own whale from generated masks at x 172, on the Mac; the cover budget for all 14 animals is projected from the first one and its 4-bit remedy works.**

## Performance

- **Duration:** 8 min
- **Started:** 2026-11-27T22:02:39Z
- **Completed:** 2026-11-27T22:10:43Z
- **Tasks:** 2 (Task 2 as RED and GREEN commits)
- **Files modified:** 7 (3 new: eq_react.h, gen_animals.py, eq_animals.h)

## What was built

- **Metering (eq_filter.h).** `Eq` gained `peak[4]`, `meter_at`, `meter_cycles`, `ref[16]`, `window[4]`, `window_n`. `eq_block` zeroes the peaks and `meter_cycles` after the fresh/fade branch, and on a 64-frame block takes the band's input at every fourth frame (start offset `meter_at & 3`, rotating from block to block) after the hold, runs `eq_band_run`, and keeps the larger of the old peak and every `|x - ref|`, left and right together, in the EQ's own units (full scale 2^26). A band that is skipped is not metered and reads 0. `eq_meter_hand` keeps the most of each band over 16 blocks and writes the four words to `out`. `sizeof(Eq)` is 2,592 bytes (2,484 in version 8; the recipe asks 4,096).
- **Hand-over (eq.cpp).** `static volatile u32 levels[PLACES][BANDS]`, written by `eq_process` after `eq_block` for places below 17 (nothing for a hosted place). `eq_frame` fills `EqReactIn` from `levels[shown]` and the place's word, calls `eq_react_step` with `now->ms`, and clears the reaction state in the branch that clears the readouts. `paint()` fills `index[]` with each band's place in its list, calls `eq_animals_fill` and then `eq_paint_animals` after `eq_paint_page`.
- **Reaction (eq_react.h).** `EQ_T1`, `EQ_T2`, `EQ_T3` (267,165, 2,122,169, 16,856,984: -48, -30, -12 dB), `EQ_TICK_MS` 120, `eq_strength`, `eq_next_phase`, `eq_pose_strength`, `eq_pose_of`, `eq_react_clear`, `eq_react_step` (one step a frame at most, signed clock difference), `eq_animals_fill` (for now the whale at blue's spot and the other three hidden; plans 07-03 to 07-05 change its body, not its signature).
- **Painting (eq_page.h).** `EQ_SPOT_X`, `EqAnimalIn`, `EqAnimalsIn`, `eq_unpack4`, `eq_unpacked[EQ_ANIMAL_UNPACK_MOST]`, `eq_paint_sprite`, `eq_paint_animal` (8-bit cover from the table, or 4-bit unpacked into the frame-side buffer), `eq_paint_animals` (nothing while the effect is off). `eq_paint_page`, `EqPageIn` and `eq_glyphs.h` are unchanged.
- **Generator (gen_animals.py -> eq_animals.h).** Strokes (lines, polylines, quadratic and cubic Beziers, circles, ellipses with rotation, closed paths), fills by 4 x 4 supersampling (nonzero winding), the black fill's knock-out of the ink and accent layers, the accent fill, a shadow layer, group transforms and opacity, identical masks stored once, offsets never pointers, a ground animal's rest pose shifted so its lowest ink row is 159. The whale: black fill, outline of 1.5 px, mouth, eye, two belly lines, and a spray at three strengths for build (small Y; stem and a drop; stem and two drops), peak (stem to -21, -26, -31 with two curved branches and 3, 6, 9 drops) and settle (2, 4, 5 drops).
- **Budget.** `python3.12 -I gen_animals.py` ends with `cover: 4524 bytes, 1 of 14 animals drawn, projected for 14: 63336 (limit 160000), COVER_BITS 8` and refuses a total or a projection above the limit before writing anything. The 4-bit form is packed and unpacked in Python on every run and asserted equal to the mask at 16 levels. At `COVER_BITS = 4` the whale's cover is 2,262 bytes (projection 31,668), `EQ_ANIMAL_UNPACK_MOST` 874.

## Task Commits

1. **Task 1 (tracer): end to end, blue's sound moves our own whale** - `d4249dc` (feat)
2. **Task 2: the whale in full, the budget gate and the 4-bit remedy** - RED `18e442e` (test: S. whale and S. unpack, S. whale failing as intended), GREEN `ec742b5` (feat)

**Plan metadata:** the commit that adds this file and `.planning/WINDOWS.md`, then one for STATE.md, ROADMAP.md and REQUIREMENTS.md.

## What ran on the Mac, and what did not

Ran, with results:

- `python3.12 -I gen_animals.py`: twice, `eq_animals.h` byte-identical (cmp); last line as above.
- `clang++ -std=c++14 -O2 -Wall` of `tests_page.cpp` and `/tmp/eq_page_tests`: **0 failure(s)**. `S. end to end`: a +12 dB low shelf (step 56, Q 1) on a sine of 0.25 of full scale at 101 Hz; first hand-over at 1023 ms with word 32,098,426 (EQ_T3 is 16,856,984), strength 3; the whale left rest at 1136 ms (113 ms after the hand-over, under two ticks); pose 6 (peak at strength 3) at 1255 ms, with ink in x 140 to 204 above row 160; with the shelf at 0 dB the most word is 0 and all 71 of 71 frames are in rest. `S. whale` (six lines) and `S. unpack` pass. The Phase 6 checks all still pass.
- `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp`: exits 0.
- `clang++ -std=c++14 -O2 -Wall` of `tests.cpp` and `/tmp/eq_tests`: 25 checks, **0 failure(s)**.
- Bit identity of the sound (extra to the plan's checks, a throwaway program in the session scratchpad): 60 trials of 120 blocks, random four-band settings changed half way, noise and sine inputs, a checksum of every output sample is `4a83d94f9e005223` for both version 8's `eq_filter.h` (from commit bfe1e10) and this one. Plan 07-02's checksum check Q. is still to come and is the one that stays in the repository.
- `python3.12 -I gen_glyphs.py`: `eq_glyphs.h` and `gen_glyphs.py` unchanged against the commit.
- `build3` (the pack build): builds, 48,024 bytes (version 8 was 40,320; the recipe's version is still 8, plan 07-02 sets 9). Undefined names in `build/eq.cpp.o`: only `op1f_*`. `eq_process`'s `LINK` is 0x198, **408 bytes** (version 8: 396; limit 512).
- The 4-bit remedy was switched on for one run (`COVER_BITS = 4`, regenerated): `tests_page` 0 failures, c++11 guard 0, `build3` 45,860 bytes, only `op1f_*` undefined names, LINK 408. It was switched back to 8 and `eq_animals.h` is byte-identical to the 8-bit one.
- A copy of the generator with the limit at 5,000 refuses, naming the remedy.
- `python3.12 -I tools/publish_check.py --forms-only` on this repository: answer 0 (95 files, 0 refused).
- `tests_page --preview` into the scratchpad: `animal-whale`, `playing` and `silent`, each with an `@2x` twin, at `/private/tmp/claude-501/-Users-jonah-open-field-eq/504019db-5300-4e15-88dc-20e29211ba3d/scratchpad/p7-preview/` (outside any repository). I looked at the whale's sheet and the playing page as pictures: the spray grows with the strength and the whale stands on the ground line.

**Did not run, and nothing here is proof it works on the unit:**

- **Nothing ran on the unit.** The metering's real cost in cycles (`meter_cycles` is 0 on the Mac), whether the declared 80,000 holds with 0 overs, the frame time with the whale, the look on the real screen, the thresholds and the 120 ms tempo against real sounds are all unmeasured. The Mac test shows only that the code and numbers are as written. `eq.cpp` itself is not compiled on the Mac: its glue (decoding the words, the hand-over, the call sites) is seen only in the pack build and, later, on the unit.
- The Blackfin instruction counts of the new loops were not looked at in this plan (the research compiled them); only the pack build, the undefined names and the stack frame were checked.
- `eq_card.s` was not regenerated and no version was set: the pack's card still says version 8. The cost line and version 9 are plan 07-02's.

## Decisions Made

- The whale's PEAK sink is `min(strength - 1, WHALE_LIFT)` pixels (see Deviations).
- The spray is drawn first in each pose so the ink mask is identical across poses and stored once (874 bytes); only the accent (belly lines plus spray) differs.
- `COVER_BITS` stays 8; the figures at 8 and at 4 are above.
- The metering takes its readings after the `eq_hold` between bands, as the plan says, so the reference is what the band actually gets.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug in the plan] The whale's peak sink contradicts the ground assertion**
- **Found during:** Task 1 and 2 (the generator's design)
- **Issue:** the plan sinks the whale by +1 px at strength 2 and +2 px at strength 3 in PEAK, but also puts its rest pose's lowest ink on row 159 with WHALE_LIFT 0 and asserts that no ink or accent of a ground animal reaches row 160 in any pose. A sink of 1 or 2 px from row 159 breaks that assertion.
- **Fix:** the pose dy is `min(strength - 1, WHALE_LIFT)`: with the whale on the line the PEAK poses do not sink; if Jonah chooses a floating whale at plan 06 the sink returns, up to the lift. Both of the plan's hard rules (row 159 and nothing on row 160 or lower) hold.
- **Files modified:** gen_animals.py (`pose_dy`)
- **Verification:** `S. whale` "no ink or accent of any pose reaches row 160 or lower (0 sprites do)" passes; the generator's own assertion passes.
- **Committed in:** d4249dc and ec742b5

**2. [Rule 3 - Blocking] The commit guard refuses the protected default branch**
- **Found during:** before the first commit
- **Issue:** the working tree was on `main`, which the pre-commit HEAD assertion treats as protected (`git.allow_default_branch_commits` is not set, and I did not change the project's configuration).
- **Fix:** created and switched to the branch `phase-07-sound-reactive-animals` from `458ad29` (the HEAD at the start) and made all commits there. `main` is untouched. The uncommitted `.planning/STATE.md` change and the untracked `.planning/state.json` that were there at the start came along unstaged.
- **Verification:** `gsd_run query git.base-branch --is-protected phase-07-sound-reactive-animals` answers `false`.
- **Impact:** the orchestrator and Jonah decide how this branch reaches `main`; nothing was pushed.

### Order of work

- `eq_unpack4`, `eq_unpacked` and the 4-bit path of `eq_paint_animal` were written with the rest of `eq_page.h` in Task 1's commit, not Task 2's. So `S. unpack` already passed when the Task 2 RED commit was made; only `S. whale` failed there (4 failures, as intended). The unpack's behaviour is tested all the same, and the 4-bit path was run end to end (see above).

---

**Total deviations:** 2 auto-fixed (1 Rule 1, 1 Rule 3), 1 note on order. **Impact:** no change to what the plan delivers; the sink is the only visible difference to the plan's text, and plan 06 can bring it back by choosing a lift.

## Known Stubs

| Where | What |
|---|---|
| eq_react.h `eq_animals_fill` (line 80) | bands 1 to 3 are hidden and have no animal; plans 07-03 to 07-05 pick every band's animal and draw the roster |
| gen_animals.py `drawing` (line 450) | only the whale's REST and poses 1 to 9 are drawn; the 13 other animals and the whale's squash, overshoot and big poses are `EQ_SPRITE_NONE` and paint nothing (plans 07-03 to 07-05) |

Both are intentional and are in `.planning/WINDOWS.md` as open stubs.

## Open items for later plans

- Jonah decides on plan 06's preview: `ANIMAL_STROKE` 1.5, the whale on the line (`WHALE_LIFT` 0) or floating (board O: about 34), the rest pose with no spout (the small Y is strength 1's BUILD).
- `EQ_T1` to `EQ_T3` and the 120 ms tick are first guesses, tuned from a unit run.
- Version 9, the cost line for `meter_cycles` (`Eq.meter_cycles` is filled and nothing reads it yet), the checksum check Q. and the docs are plan 07-02's.

## Self-Check: PASSED

- Files found: eq_filter.h, eq.cpp, eq_react.h, gen_animals.py, eq_animals.h, eq_page.h, tests_page.cpp.
- Commits found as ancestors of HEAD: d4249dc, 18e442e, ec742b5; `git rev-list --count` from the plan's start (458ad29) to HEAD is 3.
- Every acceptance check of both tasks was run after the last code commit and passed (greps, determinism, c++11 guard, builds, UND list, LINK 408, previews).
