---
phase: 07-sound-reactive-animals
plan: 02
subsystem: metering-release
tags: [metering, mac-tests, bit-identical, cost-log, version-9, card, docs]

requires:
  - phase: 07-sound-reactive-animals
    provides: plan 07-01's metering in eq_block, eq_meter_hand, Eq.meter_cycles, gen_animals.py and eq_animals.h
provides:
  - tests.cpp N. to R. (the metering against the double reference, what reads 0, tones at fs/4 and fs/8, four +12 dB bands on noise, sizeof(Eq) and the version 8 checksum, the 16-block window) and EQ_V8_SUM
  - cost_count's fourth figure (the metering's cycles) and its own log line (op1f_log id 7), the version 8 cost line unchanged
  - recipe.json version 9 (about "eq, step 7:"), the card remade at version 9, cycles still 80000
  - CLAUDE.md, CONTEXT.md and TESTING.md: eq_animals.h and gen_animals.py, the Files here rows, "How the version moves:"
affects: [07-03, 07-04, 07-05, 07-06, 07-07]

actuals:
  tokens: 6600         # chars/4 over the added lines of the seven files (26,313 characters)
  tasks: 2
  commits: 3
plan_head_before: 72cb6ec770c1e4b363f077e2f87fdfc7c18537b9
plan_head_after: 767efceb79ab3f882e72b7620d7d365d679d8b4e

tech-stack:
  added: []
  patterns:
    - "a checksum of the sound kept in the test as a constant (EQ_V8_SUM), made by the same routine built against the old sources in the scratchpad"
    - "the metering's reference is the double chain with the hold, compared per block at the same frames (j x 4 + block & 3)"

key-files:
  created: []
  modified: [tests.cpp, eq.cpp, recipe.json, eq_card.s, CLAUDE.md, CONTEXT.md, .planning/codebase/TESTING.md]

key-decisions:
  - "Version 9 is set here and kept to the unit run at the end of phase 7; plan 07-01's builds were compile and link checks (the reading of the version rule is written in CONTEXT.md; Jonah keeps or changes it at plan 07-06)"
  - "The band-pass is metered on a sine an octave above its corner in N.: at its own corner it passes the sound whole and removes nothing, so its level there is about 0"
  - "The metering's loops were not changed: in eq_process they are plain branch loops, not hardware loops (see the instruction counts); the cost is for plan 07 to measure"

requirements-completed: [ANIM-03, ANIM-05]

coverage:
  - id: D1
    description: "A band's level is the most of |out - in| over its metered frames, equal to the double-precision reference for every kind each band offers, with neighbours reading only their own change after the hold, linear in the sound"
    requirement: "ANIM-03"
    verification:
      - kind: unit
        ref: "/tmp/eq_tests#N. (26 kinds and gains, neighbours at 0.25 and 0.6, 0.25 against 0.5)"
        status: pass
    human_judgment: false
  - id: D2
    description: "What is not running, silent, switched off, idle at 0 dB, all four off or a block of 32 frames reads 0; the window keeps the most of 16 blocks in any order and each Eq its own; the tones at fs/4 and fs/8 are seen; four +12 dB bands on noise do not wrap"
    requirement: "ANIM-03"
    verification:
      - kind: unit
        ref: "/tmp/eq_tests#O., P., R."
        status: pass
    human_judgment: false
  - id: D3
    description: "The sound is unchanged: eq_block's output checksum equals the one of the version 8 sources (6bd3c43c), sizeof(Eq) is 2,592 (at most 4,096)"
    requirement: "ANIM-03"
    verification:
      - kind: unit
        ref: "/tmp/eq_tests#Q."
        status: pass
    human_judgment: false
  - id: D4
    description: "The metering's cycles reach the unit's log on a line of their own (id 7) and the version 8 cost line keeps its text; the pack builds as version 9 with only op1f_* undefined names"
    requirement: "ANIM-05"
    verification:
      - kind: other
        ref: "build3 and bfin-elf-objdump (UND list, LINK 0x198); grep of both log texts in eq.cpp"
        status: pass
    human_judgment: true
    rationale: "What the metering costs on the unit, and whether the declared 80,000 holds with 0 overs, is shown only by a unit log (plan 07); eq.cpp is not compiled on the Mac"
  - id: D5
    description: "Version 9 for the phase, the card remade, the new files and commands written down, and how the version moves"
    requirement: "ANIM-05"
    verification:
      - kind: other
        ref: "pack_build.py card ('0x44524143, 64, 10, 9'), publish_check --forms-only (answer 0), greps of the five documents"
        status: pass
    human_judgment: true
    rationale: "Whether Jonah wants one version a step (the reading written down) or a version a plan is his call at plan 07-06"

duration: 7 min
completed: 2026-11-28
status: complete
---

# Phase 7 Plan 02: the metering tested against the reference, version 9 and its records Summary

**The per-band metering matches the double-precision reference for every kind each band offers, leaves eq_block's output bit-identical to version 8's (checksum 6bd3c43c from the version 8 sources), has its cycles on its own log line (id 7), and the pack and card are version 9 with 80,000 cycles unchanged, all on the Mac only.**

## What was built

- **tests.cpp, N. to R.** (`/tmp/eq_tests`: 39 PASS lines, 0 failures).
  - N.: for 26 kinds and gains (each band's offers, bells and shelves at -12 and +12 dB) one band alone on a sine of 0.25 of full scale at its corner, `e.peak` equals the reference's most |out - in| at the frames `j x 4 + (block & 3)`, worst excess over 0.1 percent of the level well under 1e-5 of full scale (it reads 0 at the figure's resolution; a first run with the check at the sine's frequency printed 1.2e-7). Two +12 dB bells on step 100 at 0.25 and at 0.6 of full scale (the second goes over twice full scale, so the hold cuts it): both bands equal their own reference. A sine of 0.5 reads twice the level of one of 0.25 (error 1.4e-7 relative, limit 1 percent).
  - O.: an idle 0 dB shelf and bell, a switched-off band, a silent block through a +12 dB bell on a fresh start, the same bell after two seconds of silence following sound, all four bands off (with the peaks set to junk beforehand), and a 32-frame block all read 0 with `meter_cycles` 0 and `meter_at` unmoved; `eq_meter_hand` with no destination writes nothing and still turns the window over.
  - P.: 11,025 Hz through a +12 dB bell at step 219 and 5,512.5 Hz at step 195: the window equals the full-rate peak (0.7405 and 0.7429 of full scale; limit: at least half). Four +12 dB bands (blue low shelf, ochre and grey bells, red high shelf) on full-scale noise: levels 0.229, 1.067, 2.237 and 3.646 of full scale equal the reference's, no wrap.
  - Q.: `sizeof(Eq)` 2,592 (limit 4,096) and the checksum of the output of 66 runs of 40 blocks each (every kind each band offers at three gains, then all four together) equals `EQ_V8_SUM` = `6bd3c43c`. The checksum was made by the same routine (kept in the scratchpad as `p7-v8/sum_routine.inc`) built against `bfe1e10:eq_filter.h` and `bfe1e10:eq_tables.h` (unchanged since), and also against the current headers: the same number.
  - R.: the window publishes the most of 16 blocks on the 16th call (nothing on calls 1 to 15), the same in reversed order, a new window carries nothing of the old, two Eq states interleaved (the second starting after 5 blocks of the first) each publish at their own 16th with their own figures, and `eq_clear` empties a half-gathered window.
  - A mutation check (a copy in the scratchpad with the start offset fixed at 0, not rotating): N., P. (both tones) and P. noise fail, so the checks do see the rotation.
- **eq.cpp.** `cost_count(set_up, filtering, sections, metering)`: `cost_sums`, `cost_most`, `cost_average` and `cost_highest` are arrays of 4; `eq_process` passes `e.meter_cycles`. `METER_SAID_MOST` (256) and a counter of its own; `say_cost` writes `op1f_log(3, LOG_FILE, 7, "eq: metering, 1024 calls: %u cycles on average, %u most", ...)` right after the existing line. The text of the `eq: 1024 calls: setting up ...` line is unchanged (grep finds it once); its comment says its filtering figure now includes the metering. Nothing is logged from the audio thread.
- **Version 9.** `recipe.json`: `"version": 9`, about text begins "eq, step 7:" and tells the animals after the page's corners, `"cycles": 80000`. `eq_card.s` remade with `pack_build.py card` after `rm -f` (it carries `0x44524143, 64, 10, 9`). `build3` makes a 48,196-byte pack, "'eq' version 9".
- **Records.** CLAUDE.md: `eq_animals.h` in the generated-files rule, the `gen_animals.py` command with its `ANIMAL_STROKE`, `WHALE_LIFT` and `COVER_BITS` line and the `--preview` animal sheets (the version rule left as it was). CONTEXT.md Files here: rows for `gen_animals.py`, `eq_animals.h` and `eq_react.h`, additions to the `eq_filter.h`, `eq.cpp` and `tests.cpp` rows, and the `recipe.json` row with the sentence beginning "How the version moves:" (one version a step until its unit run, plan 07-01's builds were compile and link checks, the first change after the unit run is version 10). TESTING.md: `gen_animals.py` and its `cmp`, the projection line, N. to R. and S., and that a Mac pass says nothing of the unit. The unit-run table was not touched; I avoided writing the phrases `not yet on the unit` and `This is not proof` into CONTEXT.md (plan 07-06 and 07-07 count them).

## Task commits

1. **Task 1, tests:** `3171658` (test): N. to R. and EQ_V8_SUM. The metering was built in plan 07-01, so these pass at once; there was no RED to show for the metering itself (the mutation check above is the evidence they can fail).
2. **Task 1, cost line:** `e52c495` (feat): cost_count's fourth figure and the id 7 line.
3. **Task 2:** `767efce` (feat): version 9, the card and the records.

**Plan metadata:** the commit that adds this file, then one for STATE.md, ROADMAP.md and REQUIREMENTS.md.

## What ran on the Mac, and what did not

Ran, with results:

- `clang++ -std=c++14 -O2 -Wall` of `tests.cpp`, `/tmp/eq_tests`: 39 PASS lines, N., O., P., Q. and R. each present, last line `0 failure(s)`. `clang++ -std=c++11 -Wall -fsyntax-only tests.cpp` exits 0.
- `tests_page.cpp`: c++11 `-Wall -Werror -fsyntax-only` exits 0; c++14 build and `/tmp/eq_page_tests`: `0 failure(s)`.
- `pack_build.py build3` (twice: before version 9, and as version 9): builds, 48,196 bytes. `bfin-elf-objdump -t build/eq.cpp.o | grep '\*UND\*' | grep -v ' op1f_'`: empty (all undefined names are `op1f_*`). `eq_process`'s `LINK` is 0x198, **408 bytes** (limit 512; the plan's guard value was 396 for version 8).
- `pack_build.py card` after `rm -f`: `eq_card.s` carries `0x44524143, 64, 10, 9`.
- `python3.12 -I tools/publish_check.py --forms-only /Users/jonah/open-field-projects/zooq`: `98 file(s): 0 refused, 97 passed, 1 not judged`, answer 0.
- `python3.12 -I gen_animals.py` again: `eq_animals.h` byte-identical to the copy kept in the scratchpad; last line `cover: 4524 bytes, 1 of 14 animals drawn, projected for 14: 63336 (limit 160000), COVER_BITS 8`.
- The listing of `build/eq.cpp.o` (`/private/tmp/claude-501/-Users-jonah-open-field-eq/504019db-5300-4e15-88dc-20e29211ba3d/scratchpad/p7-listing/`) and the checksum program (`.../scratchpad/p7-v8/`) are in the scratchpad only, in neither repository.

**The compiled metering loops (from the listing), as the plan asks:**

- `eq_process`: `LINK 0x198` = 408 bytes. `LSETUP` count inside `eq_process`: **19** (version 8 at `bfe1e10`: 15; the plan's bound: at least 17). But the count is not because the two meter loops are hardware loops: inside `eq_process` they are not. Alongside the band, section and sample loops that already hold the two hardware loop counters, the compiler laid both out as branch loops. The take loop (`eq_meter_take`) is **6 instructions a frame metered** (add to the address, load, store with post-increment, compare with the end pointer, branch), the peak loop (`eq_meter_peak`) is **10 instructions a frame metered** (the address add, two loads, subtract, `ABS`, an unsigned compare, a conditional move, then the end-pointer compare and branch). Compiled alone, the same functions do become hardware loops with 3 and 6 instructions a frame, so the cost is a matter of what surrounds them in `eq_process`.
- That is at least (6 + 10) x 16 = 256 instructions a band a side, 512 with both sides, up to about 2,050 for four running bands, before stalls; RESEARCH's A1 guessed 1,200 to 1,500 cycles. **This is an estimate from the listing, not a measurement.** The real figure is on the `eq: metering, 1024 calls:` line of a unit log in plan 07. I did not change the loops (the plan only asks for the counts, and both its bounds hold); if the unit shows the metering too dear, the straight or hardware-looped forms are the place to look (a `#pragma GCC unroll 16` was tried in a standalone compile and did not take effect with this GCC 8).

**Did not run, and nothing here is proof it works on the unit:**

- **Nothing ran on the unit.** The metering's cycles (`meter_cycles` is 0 on the Mac, so N. to R. check values, not cost), whether the declared 80,000 holds with 0 overs, the id 7 line itself (`eq.cpp` is compiled only by the pack build, never on the Mac) and the version 9 pack on the screen are all unmeasured.
- The version 9 pack was built, not sent anywhere. `out/eq.pack` (git-ignored) is now this version 9 build, 48,196 bytes.

## Decisions made

- Version 9 is set in this plan, as the plan says, and kept to the unit run at the end of phase 7 (CONTEXT.md writes the reading down; plan 07-06 asks Jonah).
- N. meters the band-pass an octave above its corner: at the corner it passes the sound whole and removes nothing, so a reference level there is about 3e-10 of full scale and the check would prove nothing (a "too small to mean much" check caught it).

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug in my test] N. met the band-pass at its own corner, where it removes nothing**
- **Found during:** Task 1 (first run of N.)
- **Issue:** the plan's N. says each kind "on a sine at its corner". A band-pass has unity gain at its centre, so |out - in| there is about 0 and the comparison proves nothing (and my extra "level too small" check failed for the two band-pass cases).
- **Fix:** the sine for a band-pass is one octave above its corner; every other kind is at its corner as written.
- **Files modified:** tests.cpp
- **Verification:** 26 of 26 cases then have a reference level of at least 0.177 of full scale, and the worst figure stays under 1e-5.
- **Commit:** 3171658

### Order of work

- The tests (N. to R.) pass on the first commit because the metering came from plan 07-01 (see Task commits); the cost line follows in its own commit. The plan's behavior list gave no RED to demonstrate beyond that; the mutation check stands in for it.

---

**Total deviations:** 1 auto-fixed (Rule 1, in my own test). **Impact:** none on the product; no change to `eq_filter.h`, which met every check unchanged.

## Known Stubs

None added by this plan. The two from plan 07-01 (`eq_animals_fill` hides bands 1 to 3, `drawing` draws only the whale) stand and are already in `.planning/WINDOWS.md`.

## Open items for later plans

- The metering's cost and the 80,000 declared are measured in plan 07 from the `eq: metering, 1024 calls:` and `eq: 1024 calls:` lines; the two loops' branch form (above) is the first thing to look at if it is dear.
- Jonah keeps or changes the version reading (one version a step) at plan 07-06.
- `/Users/jonah/open-field` has an untracked `eq-handoff.md` that is not mine and was not touched.

## Self-Check: PASSED

- Files found: tests.cpp, eq.cpp, recipe.json, eq_card.s, CLAUDE.md, CONTEXT.md, .planning/codebase/TESTING.md.
- Commits found as ancestors of HEAD: 3171658, e52c495, 767efce; `git rev-list --count` from the plan's start (72cb6ec) to HEAD is 3.
- Acceptance checks run after the last code commit: `/tmp/eq_tests` PASS for N., O., P., Q., R. and `0 failure(s)`; `EQ_V8_SUM` 3 times in tests.cpp; the id 7 text once and the version 8 cost line once in eq.cpp; `LSETUP` 19; `LINK` 408; the card, `"version": 9`, `eq, step 7:`, `"cycles": 80000`, `How the version moves:` (once), `version 10`, `eq_animals.h` and `ANIMAL_STROKE` in CLAUDE.md, `gen_animals.py` in CONTEXT.md and TESTING.md all found; the checksum program and the listing exist only in the scratchpad.
