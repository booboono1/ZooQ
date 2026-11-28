---
phase: 07-sound-reactive-animals
reviewed: 2026-11-28T00:00:00Z
depth: standard
files_reviewed: 4
files_reviewed_list:
  - eq_filter.h
  - eq.cpp
  - tests.cpp
  - recipe.json
findings:
  critical: 0
  warning: 2
  info: 3
  total: 5
  necessity: 1
status: issues_found
---

# Phase 7: Code Review Report

This file supersedes the earlier round's 07-REVIEW.md (2026-11-27); 07-REVIEW-DISPOSITION.md recorded that round's findings.

**Reviewed:** 2026-11-28
**Depth:** standard
**Files Reviewed:** 4
**Status:** issues_found

## Summary

Scope: `git diff 3d69ce8..HEAD` over `eq_filter.h`, `eq.cpp`, `tests.cpp` and `recipe.json`. That covers plan 07-08 (`eq_trade` at a fade start), plan 07-09 (`Eq.ran`, the whole-call timing, `cost_by`, the id 9 line, the straight-line metering) and the version bump to 10. `eq_card.s` was not reviewed by hand. Nothing was run: this is a read of the source and the summaries. No Mac test or Blackfin build was repeated.

The audio-thread code is sound. I traced the following and found no defect:

- **`eq_trade`.** It swaps `b.c` with `b.o` and `c_at` with `o_at` together, so each filter keeps the key it was worked out for. The key is `(kind, pos, rpos, gpos)` and `eq_filt_at` is a pure function of it, so a stale or idle filter that is traded can only miss the cache and be worked out again. It can never be used wrongly.
  - `EqFilt` holds only `int`/`u32` members: `EqCoef` is three `int`, `EqSvf`, `EqPole` and `EqMix` are built from `EqCoef`, and `kind` and `sections` are `u32`. There is no padding and no aliasing hazard in the word-wise swap.
  - It puts no `EqFilt` temporary on the frame.
- **`Eq.ran`.** It is zeroed in `eq_clear` and at the head of each block, and filled in the same loop and under the same skip condition as the one the filtering loop uses (`(OFF && !fading) || idle` against `(OFF && fade >= BLOCKS) || idle`), so the two agree. It is counted before `++fade`, so a fade's last block counts both kinds. The maximum is 10 (HP36 or LP36 fading to a 2-section kind, 5, plus two bells and the other band's 3), so the `at = sections > 10 ? 10 : sections` clamp and the 11-entry arrays are in bounds.
- **`state_bytes`.** `sizeof(Eq)` is 2,596 bytes against `state_bytes` 4096 and `static_assert(sizeof(Eq) <= 4096)`.
- **The straight-line metering.** The offsets `p[4j]` for j = 0 to 15 with `p = x + off`, off <= 3, reach `x[63]` at most, and the metering runs only when `n == 64`. It matches the loop it replaced.
- **`cost_by` and `whole`.** The wrap of the 32-bit CYCLES counter is handled by unsigned subtraction.
- **The id 9 line.** 11 `%u` against 11 arguments. It is about 130 characters, inside the logger's roughly 260 cut (docs/base.md).

What is left is a dead cap that the new code adds and its comment misdescribes, a "worst window always shows" rule that one outlier defeats, and three minor points.

## Warnings

### WR-01: `WHOLE_SAID_MOST` and `whole_lines` (and `METER_SAID_MOST`) are caps that can never fire

**Category:** necessity
**File:** `eq.cpp:553, 575-582` (enums at `eq.cpp:34-35`)
**Issue:** `say_cost` increments `cost.lines` and returns past 256. `cost.metering_lines` and `cost.whole_lines` are incremented only after that return, once per line and in lockstep with `lines`, so `whole_lines == lines <= 256 == WHOLE_SAID_MOST` at every test. The same holds for `metering_lines` against `METER_SAID_MOST`, which was already dead before this change. The new `if (++cost.whole_lines <= (u32)WHOLE_SAID_MOST)` is therefore always true, and the comment's "under a cap of its own" and 07-09's claim that "the id 7 cap ending no longer stops it" describe a state that cannot occur. The id 7 cap never ended earlier than the id 5 cap, so the early `return` the plan removed never fired separately either. This is a phantom requirement and a cargo-culted copy of the id 7 guard: two counters, two enums and two compares on the frame path that guard nothing. It also misleads a reader into thinking the id 9 volume is bounded independently of the id 5 line.
**Fix:** Drop `metering_lines`, `whole_lines`, `METER_SAID_MOST` and `WHOLE_SAID_MOST`, and say once that the three lines share `COST_SAID_MOST`.
```cpp
    if (++cost.lines > (u32)COST_SAID_MOST) return;      // the three lines share this cap: 256 windows
    op1f_log(3, LOG_FILE, 5, "...", ...);
    op1f_log(3, LOG_FILE, 7, "eq: metering, 1024 calls: %u cycles on average, %u most", cost_average[3], cost_highest[3]);
    op1f_log(3, LOG_FILE, 9, "eq: 1024 calls, the most a call by sections 0 to 10: ...", by[0], ...);
```
If a separate cap is wanted (say a smaller one for id 9), give it its own count that is not tied to `lines`.

### WR-02: One outlier window disables the "worst window always shows" rule

**File:** `eq.cpp:553-572` (comment at `eq.cpp:555-559`)
**Issue:** The comment says a window above every earlier window's whole-call figure is always written, "so the worst window always shows, and a run of quiet windows after a first one cannot hide it". `cost.whole_high` is a running maximum over every window since start, and the whole-call figure includes whatever the unit does during the call, as 07-09 says: an interrupt, a preempting thread, and the first call after `fresh` (`eq_clear`). The first window, or any later one with a spike, sets `whole_high` to a figure that real worst-case windows may never reach again. After that, a window whose genuine worst case is higher than all its genuine predecessors but lower than the spike is written only by a change in `highest[2]` or by the one-in-16 sampling. Plan 07-10 and 07-11 read these lines to judge the declared 80,000 cycles, so an unlogged real maximum is the very figure this rule was added to keep. The first window also always logs (`whole > 0`), which is harmless. The guarantee is stated as unconditional and is not.
**Fix:** Either weaken the comment to what holds ("a window above the largest of all earlier windows is written"), or track the high per section count so a spike at one count cannot mask another's rise.
```cpp
// in cost: u32 whole_high_by[11];
u32 higher = 0;
for (u32 i = 0; i < 11u; ++i)
    if (by[i] > cost.whole_high_by[i]) { cost.whole_high_by[i] = by[i]; higher = 1; }
```
A per-count high writes more lines early on, which the 256 cap already bounds.

## Info

### IN-01: The id 5 `sections` figure changed meaning while the comment says the line "stays as it was"

**File:** `eq.cpp:553-558, 576`
**Issue:** `cost_highest[2]` and the `sections` average now come from `e.ran`, which counts a fade's last block with both kinds (10 where version 9's after-the-block count read 8). The id 5 text is unchanged, and the comment says it "stays as it was" for the version 8 unit-run parsers. The text is the same but the figure is not comparable with version 8 and 9 logs at fade ends. The `cost.sections` change test also fires at different moments than before. 07-09's SUMMARY says so; the code comment does not.
**Fix:** Add a half-line in the comment above `say_cost`: "its sections figure counts a fade's last block with both kinds, as e.ran does, so it can read 2 more than version 9's at a fade's end".

### IN-02: `say_cost` takes only part of its figures in one snapshot, and writes three lines in one frame

**File:** `eq.cpp:561-582`
**Issue:** `by[]` is copied from `cost_by_highest` at the top, but `cost_average`, `cost_highest` and `cost_average[3]` are read later, as the `op1f_log` arguments. The audio thread may hand over a new window between the two reads, though that is a 1.5 s cadence against a frame function that runs every 17 ms and the chance is tiny. The reader would see an id 9 line from one window beside the id 5 line of the next. The frame function also now makes up to three `op1f_log` calls in one frame where it made two (CLAUDE.md: the frame function returns quickly). Both are an inconsistency in a diagnostic, not a defect in the sound.
**Fix:** Copy `cost_average[0..3]` and `cost_highest[0..3]` into locals beside `by[]` before the first `op1f_log`, and re-read `cost_handed` after the copy: if it moved, skip the line and take the next one.

### IN-03: The tests' version 9 figures cannot be reproduced from the repository, and test-only counting sits in a production header

**File:** `tests.cpp:288-292, 419-428`; `eq_filter.h:476-487`
**Issue:** `EQ_V9_FADE_SUM`, `EQ_V9_FADE_LEVELS`, `EQ_V9_NOFADE_SUM` and `EQ_V9_GLIDE_SUM` were made against commit 1f73737's sources "in the session scratchpad, never in a repository", with one line added to count sections. They are pinned constants that can only be regenerated by redoing that rebuild, and the file's own comment is the only record. If a later change to the sound is intended, nobody can tell a fault from the intent without the scratchpad. Separately, `eq_worked` is a mutable file-scope counter inside `eq_filt_cached` under `#ifndef __bfin__`, so the Mac tests run a different `eq_filt_cached` from the unit's. It is one add and cannot change the sound, but S. and `fade_part`'s bound check depend on it, and the Blackfin build, which does not define it, is the only build of the unit's path.
**Fix:** Record in CONTEXT.md or TESTING.md the exact command and sources (commit, the one added line) that make the four constants, as 07-09 started to. For `eq_worked`, a `#define EQ_COUNT_WORKED` set by `tests.cpp` before the include would keep the header's unit path free of the `#ifndef __bfin__` branch.

---

_Reviewed: 2026-11-28_
_Reviewer: Claude (gsd-code-reviewer)_
_Depth: standard_
