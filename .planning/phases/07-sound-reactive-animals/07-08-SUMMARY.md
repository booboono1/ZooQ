---
phase: 07-sound-reactive-animals
plan: 08
subsystem: eq-filter
tags: [version-10, fade, eq_trade, cycles, g-07-10, trade-only, mac-tests]

requires:
  - phase: 07-sound-reactive-animals
    provides: plan 07-07's version 9 unit run and the gap G-07-10 (the worst case was 11 over the declared 80,000 in 6 of 15 periods)
provides:
  - eq_filter.h: eq_trade swaps a band's two filters (b.c with b.o, b.c_at with b.o_at) at a fade start, so the kind that played the block before is not worked out again; eq_sections_of and the Mac-only count eq_worked
  - tests.cpp: S. checks against version 9's checksums (EQ_V9_FADE_SUM, EQ_V9_FADE_LEVELS, EQ_V9_NOFADE_SUM) and the T. check EQ_V9_GLIDE_SUM (glide_run's noise with fades and moving knobs equals version 9's)
  - recipe.json version 10 (cycles stay 80000) and the card remade
  - CONTEXT.md: the Smoothing row as in version 9; the row of the hold of the old kind's filter, withdrawn, with both of Jonah's answers and the figures
affects: [07-09, 07-10, 07-11]

actuals:
  tokens: 3542         # chars/4 over the text added to eq_filter.h, tests.cpp, recipe.json, eq_card.s and CONTEXT.md between plan_head_before and plan_head_after (14,168 characters); the tried hold's code is not counted, it never landed
  tasks: 3
  commits: 3           # measured: git rev-list --count aedf65e..HEAD, at the time this file was written (the SUMMARY's own commit and the docs commit come after)
plan_head_before: aedf65e77d0ec79de0462b8ddba46542cc18004d
plan_head_after: 3ecb10167dad5c083f627050385d85327d36d2ab

tech-stack:
  added: []
  patterns:
    - "version 9's figures made by the same shared text (the lines between '// g10 shared begin' and '// g10 shared end' in tests.cpp) built against commit 1f73737's sources in the session scratchpad, then written into tests.cpp as constants"
    - "a gated scratchpad comparison (confine.py on v9-glide.raw and a v10 raw file) with G10_CHOICE telling the gate what to demand"

key-files:
  created: []
  modified: [eq_filter.h, tests.cpp, recipe.json, eq_card.s, CONTEXT.md]

key-decisions:
  - "The trade alone, not the hold: Jonah first answered approve-hold, then, shown the T. smooth failure of the built hold, answered trade-only (2026-11-28). The sound of version 10 is version 9's bit for bit in every case the Mac checks cover"
  - "The Smoothing row in CONTEXT.md is back to version 9's wording (both kinds' filters follow the glide during a fade); the hold row stays as a record, marked withdrawn"
  - "The cycle saving of this plan is the trade only: blue's flips work out 3, 0, 0, 0, 0 sections where version 9 worked out 5 each; the glide routine's worst block stays at 10 sections, as in version 9"

requirements-completed: [ANIM-03]

coverage:
  - id: D1
    description: "At a fade start the band's two filters trade places with their cache keys; a kind that played the block before is not worked out again (G-07-10 root cause 1)"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "tests.cpp S.: sections worked out at blue's flips 3 0 0 0 0 (version 9: 5 each); parts 2 to 4: 42 fade starts, 0 over the bound (version 9: 34)"
        status: pass
    human_judgment: false
  - id: D2
    description: "The sound is version 9's bit for bit: fades with knobs still, moving knobs without a fade, and moving knobs with fades"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "tests.cpp S. (EQ_V9_FADE_SUM d7f52b74, EQ_V9_FADE_LEVELS 63f8ec29, EQ_V9_NOFADE_SUM 28c073b4) and T. (EQ_V9_GLIDE_SUM bd1b8fd0) all PASS; confine.out reads 'confined before=0 settled=0 fade=0'"
        status: pass
    human_judgment: false
  - id: D3
    description: "The pack builds with only op1f_* undefined and eq_process's frame stays at most 512 bytes; the cycles the unit will show"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "build3: 178,320 bytes, 'eq' version 10, no undefined name but op1f_*, LINK 408 (bound 512)"
        status: pass
    human_judgment: false
    rationale: "The cycles are not measured here. Whether the worst case is now under 80,000 on the unit is for plan 07-09's pack and Jonah's run; nothing here ran on the unit"

duration: not timed as one run (three sessions with two answers of Jonah's between them; first commit 06:10, last task commit 06:29 on 2026-11-28)
completed: 2026-11-28
status: complete
---

# Phase 7 Plan 08: the two filters trade places at a fade start (version 10) Summary

**Version 10 swaps a band's two filters at a fade start instead of working the kind that just played out again: blue's flips in the worst-case settings work out 3, 0, 0, 0, 0 sections where version 9 worked out 5 each, and the sound is version 9's bit for bit, with knobs still or moving. A hold of the old kind's filter during a fade was built and tried on the Mac, failed its smoothness check, and Jonah chose the trade alone. Nothing of this ran on the unit.**

## What was done

- **Task 1** (`757e4fd`, a tracer): `eq_trade` in `eq_filter.h` swaps `b.c` with `b.o` and `b.c_at` with `b.o_at` word by word (no `EqFilt` on the stack), `eq_sections_of` and the Mac-only count `eq_worked` were added, `recipe.json` went to version 10 and `eq_card.s` was remade (`0x44524143, 64, 10, 10`). `tests.cpp` got the S. checks against version 9's figures. Version 9's figures were made by the same shared text in `tests.cpp` built against commit 1f73737's `eq_filter.h` and `eq_tables.h` in the session scratchpad.
- **Task 2** (`b9968c9`, a decision checkpoint): the hold of the old kind's filter changes the Smoothing decision, so it was asked. Jonah answered `approve-hold`, and CONTEXT.md's Smoothing row was amended and a row for the hold added.
- **Task 3** (`3ecb101`): the hold was built (`eq_filter.h`, T. checks in `tests.cpp`) and `T. smooth` failed, as set out under Deviations. Shown the figures, Jonah answered `trade-only`. The hold was dropped: `eq_filter.h` is as `757e4fd` left it (`git diff 757e4fd -- eq_filter.h` is empty). `tests.cpp` got `EQ_V9_GLIDE_SUM` and one T. check. CONTEXT.md's Smoothing row went back to version 9's wording and the hold row is marked withdrawn with both answers and the figures.

## What was measured on the Mac

Version 9's and version 10's (trade) printed output of the scratchpad program, which is the same text as `tests.cpp`'s `fade_sum` and `glide_run`:

```
v9.out
fade_sum: sound d7f52b74 levels 63f8ec29
part 1 sections worked out at blocks 50, 58, 66, 140, 220: 5 5 5 5 5; other blocks after block 0: 0
parts 2 to 4: 42 fade starts, 34 over the bound
glide_run noise, fades: checksum bd1b8fd0, most sections in a block 10
glide_run sine, fades: largest step 0.0413445, most sections worked out in a block 10
glide_run noise, no fades: checksum 28c073b4

v10-trade.out
fade_sum: sound d7f52b74 levels 63f8ec29
part 1 sections worked out at blocks 50, 58, 66, 140, 220: 3 0 0 0 0; other blocks after block 0: 0
parts 2 to 4: 42 fade starts, 0 over the bound
glide_run noise, fades: checksum bd1b8fd0, most sections in a block 10
glide_run sine, fades: largest step 0.0413445, most sections worked out in a block 10
glide_run noise, no fades: checksum 28c073b4
```

- **The sound.** The output and levels checksums, the no-fade checksum and the glide-with-fades checksum are the same for both. The raw output files of the glide run are byte-identical (`cmp`), and the largest frame-to-frame step is the same, 0.0413445 of full scale. `confine.out` (the gated comparison of `v9-glide.raw` against `v10-trade-glide.raw`, region by region, in LSB31, rerun with a program built from this checkout's `tests.cpp` text and `eq_filter.h`): `confined before=0 settled=0 fade=0`.
- **The cycles' cause, as far as the Mac shows it.** Fade starts that work out more than their bound: 34 of 42 in version 9, 0 of 42 in version 10. Blue's five flips: 5 5 5 5 5 against 3 0 0 0 0. The most sections worked out in one block of the glide routine did not fall (10 in both): the trade removes the fade-start repeat, not the case of every corner moving. That figure is a count of sections on the Mac, not a cycle figure of the unit.
- **Build.** `pack_build.py card` gives `0x44524143, 64, 10, 10`. `build3` writes `out/eq.pack`, 178,320 bytes, 'eq' version 10, SHA-256 `c1eb1375e328f51c3b53b667ce51dbf6dcfc3424ef1c7b1a6c44854347ed2421` (first 8 hex `c1eb1375`), no undefined name but `op1f_*`, eq_process's LINK 408 (bound 512; version 9 was 408). The way back to version 9 is `out/eq-v9.pack` (SHA-256 `b4232047...`).
- **Tests.** `tests.cpp` ends `0 failure(s)` with 6 passing S. lines and 1 passing T. line, no S. or T. line failing. `tests_page.cpp` ends `0 failure(s)`, and the `c++11 -Werror -fsyntax-only` guard on it passes. `publish_check.py --forms-only` reports 120 files, 0 refused, 118 passed, 2 not judged (a pack's bytes, no stock image), answer 0.

## Deviations from Plan

### The hold was built and failed its smoothness check (the plan's own stop)

**[Plan-sanctioned branch, reported as the plan says] T. smooth failed.**
- **Found during:** Task 3, after Jonah's first answer, `approve-hold`.
- **What happened:** the hold was built in `eq_filter.h` with its T. checks in `tests.cpp` (the diff is kept only in the session scratchpad, `g10-v9/hold-wip.patch`). On `glide_run`'s sine with fades and every knob moving, the largest frame-to-frame step after block 20 was **0.0701201** of full scale against version 9's **0.0413445**: 1.696 times, where the plan's bound is 1.1 times. It happens only at blocks 58 and 66, where blue flips again inside its own fade while knobs move. A scratch variant that worked the old kind out afresh in every fade's first block still gave 0.0640 against 0.0420, so the jump came from the hold itself and not from the stale key.
- **The hold's other figures** (Mac, nothing on the unit): at most 8 sections in a block (version 9: 10); the glide routine's noise checksum `dd215bc9` (version 9's `bd1b8fd0`); `confine.out` `before=0 settled=992 fade=128726816` (the settled difference was within the 2,048 bound; the fade blocks differed by up to 128,726,816 LSB31, about 6 percent of full scale); LINK 412.
- **Action:** as the plan says, the bound was not widened and nothing was adjusted: the figures were put to Jonah, who answered **`trade-only`** (2026-11-28). The hold's code was removed and the trade-only branch followed.
- **Files:** none of the hold remains in `eq_filter.h`, `tests.cpp` or the pack.

### Jonah's two answers

1. `approve-hold` (task 2, 2026-11-28), with no words for the Smoothing row. The row was amended in commit `b9968c9`.
2. `trade-only` (after the T. smooth failure, 2026-11-28). The Smoothing row was put back to version 9's wording in `3ecb101` and the hold row marked withdrawn. The record of the hold's cost and the figures above is in CONTEXT.md's row of the hold.

### Not auto-fixed

None. No Rule 1, 2 or 3 fix was needed; the only deviation is the one above.

## Authentication gates

None.

## Known Stubs

None.

## Threat Flags

None: no new network, auth or file surface; the change is one condition-free swap in `eq_block`'s fade start.

## What this is not

This is not proof that the unit's worst case is now under 80,000 cycles. The Mac shows the repeat work at a fade start gone (blue's flips 3 0 0 0 0; 0 of 42 starts over the bound) and the sound unchanged, and the glide routine's worst block still works out 10 sections, as version 9 did. Whether that is enough on the unit is for the next pack (plan 07-09) and Jonah's run; `requirements-completed: [ANIM-03]` repeats what plan 07-07 recorded from the unit's figures and is not a new claim from this plan. Nothing here ran on the unit; no pack was copied by anyone; the unit was not touched.

## Self-Check: PASSED

- `eq_filter.h`: no difference to `757e4fd` (`git diff 757e4fd -- eq_filter.h` empty), FOUND.
- `tests.cpp` `EQ_V9_GLIDE_SUM` appears 3 times, FOUND. `CONTEXT.md` row withdrawn, FOUND.
- Commits `757e4fd`, `b9968c9`, `3ecb101`: each an ancestor of HEAD, FOUND.
- `out/eq.pack` 178,320 bytes, `c1eb1375...`, FOUND (ignored by git, as before).
