---
phase: 07-sound-reactive-animals
plan: 09
subsystem: eq-filter
tags: [version-10, cost-lines, metering, g-07-10, mac-tests, log-id-9]

requires:
  - phase: 07-sound-reactive-animals
    provides: plan 07-08's eq_trade and version 10 in recipe.json (trade only; the hold was withdrawn)
provides:
  - eq_filter.h: Eq.ran (the sections a block filtered, counted in eq_block before a fade's count moves on); eq_meter_take and eq_meter_peak written out straight
  - eq.cpp: eq_process times its whole call; cost_count keeps the most whole call at each section count 0 to 10; say_cost writes op1f_log id 9; the quiet rule also writes a window with a new high
  - tests.cpp: check U. (fade, idle, off); e.ran in place of the tests' own section count
  - CONTEXT.md and TESTING.md: version 10 recorded
affects: [07-10, 07-11]

actuals:
  tokens: 5005         # chars/4 over the lines added to eq.cpp, eq_filter.h, tests.cpp, CONTEXT.md and TESTING.md between plan_head_before and plan_head_after (20,022 characters)
  tasks: 3
  commits: 3           # measured: git rev-list --count 1658013..HEAD at the time this file was written (the SUMMARY's own commit and the docs commit come after)
plan_head_before: 1658013ddb3a63236d06e57f1628016232e018bb
plan_head_after: b108b361997395159c78cad2f5ab6d56f7162815

tech-stack:
  added: []
  patterns:
    - "a counter set in the setting-up loop (Eq.ran) so a fade's last block counts both kinds, in place of a count taken after the block"
    - "a per-section-count most kept in static arrays on the audio thread and handed over in volatile words, logged only by the frame function"

key-files:
  created: []
  modified: [eq_filter.h, eq.cpp, tests.cpp, CONTEXT.md, .planning/codebase/TESTING.md]

key-decisions:
  - "The id 9 line sits after the id 7 line under its own cap (WHOLE_SAID_MOST 256); the id 7 cap ending no longer stops it, and the id 5 and id 7 texts are unchanged"
  - "The U. checks live outside tests.cpp's 'g10 shared' marks, so the shared text still builds against the version 9 sources in the scratchpad"
  - "The metering keeps its signed difference and magnitude (the compiler makes it an ABS); IN-04's unsigned form was not taken, it would not have been shorter"

requirements-completed: [ANIM-03]

coverage:
  - id: E1
    description: "eq_block counts the sections it filtered (Eq.ran) before a fade's count moves on; a fade's last block counts both kinds; idle and off bands count 0 (G-07-10 root cause 2)"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "tests.cpp U.: blocks 66 to 81 and 140 to 155 read 10 (last blocks 10, 10), 82 reads 8, 156 reads 7; part 2's blocks 0 to 23 read 0; four bands off read 0. A mutation (the old kind not counted in a fade's last block) fails U. with the last blocks reading 8 and 7"
        status: pass
    human_judgment: false
  - id: E2
    description: "The unit's log can show the eq's own worst call at each section count (id 9), and the quiet rule writes a window with a new high"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "build3 with the text of the id 9 line present, the id 5 and id 7 texts unchanged (grep); the line's first reading is on the unit at plan 07-10"
        status: pass
    human_judgment: false
    rationale: "eq.cpp does not compile on the Mac; only the Blackfin build and the greps check it. Nothing of the line has been read on the unit"
  - id: E3
    description: "The metering is written out straight and takes fewer instructions a frame metered, reading the same levels bit for bit"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "meter-counts.txt: take-before=6 peak-before=10 take-after=2 peak-after=6 (gate passes); N. to R. and S. pass, EQ_V8_SUM 6bd3c43c and EQ_V9_FADE_LEVELS 63f8ec29 match"
        status: pass
    human_judgment: false
    rationale: "Instructions are counted from the listing, not cycles; the unit's id 7 line measures the cycles at plan 07-10"
  - id: E4
    description: "The pack builds as version 10 with only op1f_* undefined, LINK at most 512, publish_check answers 0, both Mac test programs end 0 failure(s)"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "build3: 179,108 bytes, 'eq' version 10, no undefined name but op1f_*, LINK 0x198 = 408; publish_check --forms-only: 122 files, 0 refused, answer 0; tests.cpp, tests_page.cpp 0 failure(s); c++11 guard passes"
        status: pass
    human_judgment: false

duration: one session, not timed as a run (task commits 06:33, 06:35 and 06:36 on 2026-11-28)
completed: 2026-11-28
status: complete
---

# Phase 7 Plan 09: the eq's own worst call on the log, and a cheaper metering (version 10) Summary

**Version 10's log gets a line (id 9) with the most whole call of 1024 at each section count 0 to 10, the sections a block filtered are counted before a fade's count moves on (a fade's last block now reads 10 where version 9's count read 8), and the metering is written out straight: 2 and 6 instructions a frame metered in `eq_process`'s listing where version 9's count was 6 and 10. The levels and the sound are unchanged bit for bit. Nothing of this ran on the unit.**

## What was done

- **Task 1** (`3c1ecb9`, the tracer): `Eq.ran` in `eq_filter.h`, zeroed in `eq_clear` and at the head of `eq_block`'s setting-up loop, adding `eq_sections_of(b.c)` (and `b.o` when fading) for every band that runs, before the last line of `eq_block` moves the fade's count on. In `eq.cpp`, `sections_of` and `sections_run` are gone and `e.ran` goes to `cost_count`; `eq_process` reads `t_in` as its first line after the early return and passes `t2 - t_in` as `cost_count`'s fifth figure; `cost_by[11]` (static, audio thread) holds the most whole call at each section count, handed over as `cost_by_highest[11]` every 1024 calls; `say_cost` writes the id 9 line under `WHOLE_SAID_MOST` 256, after the id 7 line, whose cap ending no longer returns past it; the quiet rule also writes a window whose largest figure is above every earlier window's (`cost.whole_high`). `tests.cpp`: its own `sections_of` and `sections_run` replaced by `e.ran` (run_eq's most sections, K.), and check U. added.
- **Task 2** (`3d92be8`): `eq_meter_take` and `eq_meter_peak` written out frame by frame (frames `off + 4 j`, j 0 to 15) with no loop, behind a `static_assert(EQ_METER_N == 16)`; a small `eq_peak_of` keeps the signed difference and magnitude. Same frames, stride, window and most.
- **Task 3** (`b108b36`): CONTEXT.md (Files here rows for recipe.json, eq.cpp, eq_filter.h, tests.cpp and out/eq.pack; a Filter design bullet; the "Version 10 (gap G-07-10), built 2026-11-28, not yet on the unit." paragraph at the end of Step 7) and TESTING.md (S., T., U.; how the version 9 constants were made; the id 9 line).

## What was measured on the Mac (and the build)

- **U.** (3 lines, pass): blocks 66 to 81 and 140 to 155 of part 1 read 10 each (the last blocks too), 82 reads 8, 156 reads 7; part 2's blocks 0 to 23 (every band idle at 0 dB) read 0; all four bands off read 0. A throwaway mutation in the scratchpad (the old kind skipped in a fade's last block, which is version 9's reading) turned U. fades to FAIL with the last blocks reading 8 and 7, so the check can fail.
- **Unchanged and passing:** K. (most sections 10, now from `e.ran`), N. to R. (`EQ_V8_SUM` 6bd3c43c still matches), S. (`EQ_V9_FADE_SUM` d7f52b74, `EQ_V9_FADE_LEVELS` 63f8ec29, `EQ_V9_NOFADE_SUM` 28c073b4; blue's flips 3 0 0 0 0), T. (`EQ_V9_GLIDE_SUM` bd1b8fd0). `tests.cpp` and `tests_page.cpp` both end `0 failure(s)`; the `c++11 -Werror -fsyntax-only` guard on `tests_page.cpp` passes.
- **`sizeof(Eq)`: 2,596 bytes** (limit 4,096; 4 bytes more than version 9's 2,592).
- **`eq_process`'s `LINK`: 0x198 = 408 bytes** (limit 512). After task 1 alone it read 0x1a0 = 416; after task 2 it is 408 again.
- **Pack:** `out/eq.pack` 179,108 bytes (version 10 after plan 07-08: 178,320), SHA-256 `bf9d0af7091a16837877bfdc5dc84dfe213ef9bf64273719e2e8b7a8a7b92d5f` (first 8 hex `bf9d0af7`), 'eq' version 10, no undefined name but `op1f_*`, card `0x44524143, 64, 10, 10`, `"cycles": 80000` and `"version": 10` once each in recipe.json. `publish_check.py --forms-only`: 122 files, 0 refused, 120 passed, 2 not judged (a pack's bytes, no stock image), answer 0. The way back is `out/eq-v9.pack` (git-ignored, SHA-256 `b4232047...`, checked).
- **The id 9 line's text:** `eq: 1024 calls, the most a call by sections 0 to 10: %u %u %u %u %u %u %u %u %u %u %u`. The id 5 and id 7 texts are as they were (grep checks). `eq.cpp` does not compile on the Mac: the Blackfin build and the greps are its checks.
- **The metering's instructions a frame metered, from the listing** (`$SCRATCH/g10-listing/meter-counts.txt`): `meter take-before=6 peak-before=10 take-after=2 peak-after=6`. The take is a load and a store a frame (32 instructions for the 16 frames); the peak is 6 a frame (load of x, load of the kept value, subtract, `ABS`, unsigned compare, conditional move), 100 instructions for the 16 frames with the block's own setup and merge. The gate (the after sum, 8, below the before sum, 16) passes, and the advisory target of at most 8 for the two together is met exactly. The before figures are the plan's, from 07-02-SUMMARY (version 9's listing). Counted with the same rule on version 10's trade-only listing before this task (the loops' own instructions), I read 5 and 9; so by my own count the drop is from 14 to 8, not 16 to 8. Either way it is a count of instructions in a listing, not cycles.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 3 - Blocking] `$SCRATCH/g10-listing` was a file, not a directory**
- **Found during:** Task 2, when writing `g10-listing/meter-counts.txt`.
- **Issue:** plan 07-08 left the disassembly as a single file at that name; the plan's gate reads `g10-listing/meter-counts.txt` and `ls -A g10-listing`.
- **Fix:** in the session scratchpad only, the file was moved to `g10-listing/v10-trade-before-task2.lst` and the new listings (`after-task1.lst`, `after-task2.lst`, `eq_process-v10.lst`) and `meter-counts.txt` written beside it. Nothing of this is in a repository.
- **Files modified:** none in the checkout.

### Plan assumption recorded, not a code change

The brief for this plan said to follow the trade-only reality where the plan assumes the hold was built. The plan's text asked for conditional wording only in CONTEXT.md and TESTING.md ("if Jonah approved it"); those are written for trade-only (the hold is named as tried and withdrawn, the sections-worked-out figure is the glide routine's 10, not the hold's 8, T. is "moving knobs with fades, version 9's bit for bit", and `EQ_V9_GLIDE_SUM` is the constant). No code or test change was needed.

### Judgment calls inside the plan's room

- IN-04's unsigned form of the magnitude was not taken (the plan said "may"): the compiler already makes the signed form an `ABS`, a single instruction, and the unsigned form needs a compare and a conditional negate.
- The U. checks sit outside tests.cpp's "g10 shared" marks, because that text is built unchanged against the version 9 sources in the scratchpad, which have no `Eq.ran`.

## Authentication gates

None.

## Known Stubs

None.

## Threat Flags

None: no new network, auth or file surface. The id 9 line is written from the frame function only; the audio thread writes single words into static arrays, as it already did for the id 5 and id 7 lines.

## What this is not

This is not proof that the unit's worst case is under 80,000 cycles, nor that the metering is cheaper on the unit, nor that the id 9 line reads as intended there: a Mac test and a build say nothing of that, `eq_cycles` answers 0 on a computer, and instructions in a listing are not cycles. The saving estimated from the listing is about 1.2k to 1.4k cycles a call (the plan's figure, not measured). The id 9 figure counts whatever the unit serves during the call, so an outside spike can raise one window's figure; plan 07-10 reads it across several windows at one section count. Nothing here ran on the unit; no pack was copied by anyone; the unit was not touched. `requirements-completed: [ANIM-03]` repeats what plan 07-07 recorded from the unit's figures and is not a new claim from this plan.

## Self-Check: PASSED

- `eq.cpp`, `eq_filter.h`, `tests.cpp`, `CONTEXT.md`, `.planning/codebase/TESTING.md`: FOUND, each changed in the three commits.
- Commits `3c1ecb9`, `3d92be8`, `b108b36`: each an ancestor of HEAD (checked below).
- `out/eq.pack` 179,108 bytes, `bf9d0af7...`, FOUND (git-ignored); `out/eq-v9.pack` `b4232047...`, FOUND.
- `git status --porcelain` before the SUMMARY lists only `.planning/state.json`, untracked and not this plan's.
