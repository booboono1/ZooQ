---
phase: 07-sound-reactive-animals
verified: 2026-11-28T12:00:00Z
status: passed
score: 4/4 must-haves verified
covered_files:
  - .planning/phases/07-sound-reactive-animals/07-01-PLAN.md
  - .planning/phases/07-sound-reactive-animals/07-01-SUMMARY.md
  - .planning/phases/07-sound-reactive-animals/07-02-PLAN.md
  - .planning/phases/07-sound-reactive-animals/07-02-SUMMARY.md
  - .planning/phases/07-sound-reactive-animals/07-03-PLAN.md
  - .planning/phases/07-sound-reactive-animals/07-03-SUMMARY.md
  - .planning/phases/07-sound-reactive-animals/07-04-PLAN.md
  - .planning/phases/07-sound-reactive-animals/07-04-SUMMARY.md
  - .planning/phases/07-sound-reactive-animals/07-05-PLAN.md
  - .planning/phases/07-sound-reactive-animals/07-05-SUMMARY.md
  - .planning/phases/07-sound-reactive-animals/07-06-PLAN.md
  - .planning/phases/07-sound-reactive-animals/07-06-SUMMARY.md
  - .planning/phases/07-sound-reactive-animals/07-07-PLAN.md
  - .planning/phases/07-sound-reactive-animals/07-07-SUMMARY.md
  - .planning/phases/07-sound-reactive-animals/07-08-PLAN.md
  - .planning/phases/07-sound-reactive-animals/07-08-SUMMARY.md
  - .planning/phases/07-sound-reactive-animals/07-09-PLAN.md
  - .planning/phases/07-sound-reactive-animals/07-09-SUMMARY.md
  - .planning/phases/07-sound-reactive-animals/07-10-PLAN.md
  - .planning/phases/07-sound-reactive-animals/07-10-SUMMARY.md
  - .planning/phases/07-sound-reactive-animals/07-11-PLAN.md
  - .planning/phases/07-sound-reactive-animals/07-11-SUMMARY.md
  - CONTEXT.md
  - eq.cpp
  - eq_animals.h
  - eq_card.s
  - eq_filter.h
  - eq_page.h
  - eq_react.h
  - gen_animals.py
  - recipe.json
  - tests.cpp
  - tests_page.cpp
covered_digest: "v4:sha256:e924ff258d95f9fdef246085ee8224d1239b86ffb4a05dde200b0fd7f379f982"
behavior_unverified: 0
overrides_applied: 0
re_verification:
  previous_status: human_needed
  previous_score: 2/4
  gaps_closed:
    - "G-07-10: the eq's worst-case cycles over the declared 80,000 (closed by plans 07-08 to 07-11; criterion 3 restated by Jonah's decision, see SC3)"
    - "SC1 and SC2 (animals look and react right): the earlier human items were answered by Jonah's pass on UAT tests 1 to 8 and 11"
  gaps_remaining: []
  regressions: []
gaps: []
behavior_unverified_items: []
---

# Phase 7: Sound-reactive animals, verification report (re-verification)

**Phase goal:** Each band's animal reacts to that band's level
**Verified:** 2026-11-28
**Status:** passed
**Re-verification:** Yes, after gap closure (plans 07-08 to 07-11 for G-07-10 in 07-UAT.md)

## Goal achievement

The goal holds. Each band's animal is driven by that band's metered level, the code is wired end to end, and the unit evidence in CONTEXT.md and 07-UAT.md supports each success criterion. The one open gap of the first verification, G-07-10 (the eq's worst case over the declared 80,000 cycles), was closed by four plans: the Mac code for it is in the tree and passes, the version 10 pack ran on the unit, the log shows no over and an own-most call of 75,168 at 10 sections, and Jonah chose to keep 80,000 declared and restate the truth. The restatement was his decision, not the verifier's or the executor's; it is recorded in three places and checked below. What the version 10 run did not cover is listed under "Accepted coverage limits" so nobody reads the status as more than it is.

### Observable truths (ROADMAP success criteria, with PLAN must-haves merged)

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | A whale, tiger, rabbit and bird stand on a dashed ground line and swap within their weight class on a type change | VERIFIED | Code and Mac tests as in the first report (roster K., animals S., page tests: `tests_page.cpp` re-run now ends 0 failure(s)). Unit: 07-UAT.md tests 1, 2 and 3 are `pass` (Jonah, version 9 pack; the animals' code is unchanged since, and the version 10 sound and levels are bit-identical to version 8's and 9's in tests N. to U.). The first report's only evidence was one line, "everything looks as expected"; the UAT is the item-by-item answer it lacked. Only the result word is recorded for each test, not Jonah's wording. |
| 2 | A boosted band's animal is visibly livelier; silent or disabled bands are still | VERIFIED | Code: `eq_level_for`, `eq_strength`, `eq_next_phase`; held-off and effect-off hide the animal. UAT tests 4 (louder is livelier; silent, 0 dB, held off still or absent), 5 (a cut, D-06), 6 (BIG pose, D-15), 7 (second place) and 8 (shift+click, hold, load) are `pass`. These were the first report's five human items bar the cycle one; each is now a recorded answer. Mac tests V., M., H., F. pass. |
| 3 | Metering adds a measured cost and the declared cycles still hold: under the worst case the eq's own most call plus the quiet residual stays within the declared 80,000, and overs in the base's lines are recorded with whether the eq's figures account for them (as revised 2026-11-28, Jonah) | VERIFIED (restated; coverage limits below) | Metering cost is measured: id 7 line, 1,295 to 1,335 cycles on average in the version 10 log (version 9: 1,803 to 2,402). The worst case: log 12.35.36 (scratchpad, read here) has 12 id 9 lines; the 10-section window at 262.98 s reads 75,168 (the 9-section windows 72,006 to 73,323); the quiet residual was 701 to 1,004; 75,168 + 1,004 = 76,172, at or below 80,000. The base spoke 0 overs in its 10 periods (largest most 64,489). The `effect: 'eq'` lines in that log read 59,705 to 64,489, all `0 over`; I re-read them. The restated wording is the same in ROADMAP.md criterion 3, 07-CONTEXT.md D-08 ("as revised 2026-11-28, Jonah: keep-80000-restate") and CONTEXT.md's Decisions row. `recipe.json` still declares 80,000 (version 10), `eq_card.s` says level 10, version 10, and `out/eq.pack` (SHA-256 `bf9d0af7...`, 179,108 bytes) is the pack the log shows installed. |
| 4 | The frame time with the animals is measured on the unit | VERIFIED | Version 9: 2.41 ms average over 83 windows (CONTEXT.md). Version 10, log 12.35.36: 9 windows wholly with the page up, average 2.23 ms, most 10,181 us, no paint refusal, no `is left out` (CONTEXT.md, the eq v10 row). The criterion asks for a measurement and two exist. |

**Score:** 4/4 truths verified; 0 present-but-behavior-unverified; 0 failed.

Truth 3's wording changed since the roadmap was first written: the earlier form promised the effect's most with 0 overs; the new form promises the eq's own work. That is a weaker promise. It is Jonah's recorded choice (answer `keep-80000-restate` at plan 07-11, with his exact word in the summary), made with the reason in front of him: the base times the whole call in wall-clock cycles, so outside spikes (version 9's 87,599 was at least 12k from outside the eq; log 04.27.53 has 80,407 with about 23.7k from outside) cannot be ruled out by any declaration up to the 84,000 ceiling. I accept the restated truth as the contract. Verified against it, not against the old form.

### Behavior-dependent items (state transitions, cleanup and ordering)

The gap closure's behavioral claims each have a named Mac test that passes on re-run here:

| Claim | Test (run here) | Result |
|-------|-----------------|--------|
| `eq_trade` hands a band's two filters over at a fade start, sound unchanged | S.: output checksum `d7f52b74` and levels `63f8ec29` equal version 9's; blue's flips work out 3 0 0 0 0 sections (version 9: 5 each); 42 fade starts, 0 over bound; no-fade `28c073b4` | PASS |
| Same, with every knob moving | T.: `glide_run` noise with fades `bd1b8fd0`, equal to version 9's | PASS |
| `Eq.ran` counts a fade's last block with both kinds; idle and off count 0 | U. fades (10, 10, 8, 7), idle, off | PASS |
| Metering rewritten straight reads the same levels | N. to R.: output checksum `6bd3c43c` equals version 8's; `sizeof(Eq)` 2,596 (limit 4,096) | PASS |

`tests.cpp` ends `0 failure(s)`; `tests_page.cpp` ends `0 failure(s)` (re-run here). These are Mac results: they back the sound and the counts, not the unit's cycles.

### Required artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `eq_filter.h` | `eq_trade`, `Eq.ran`, straight `eq_meter_take` and `eq_meter_peak` | VERIFIED | `eq_trade` (line 505) swaps `b.c` with `b.o` and `c_at` with `o_at` word by word, called at the fade start (line 653); `e.ran` zeroed in `eq_clear` (539) and at the block head (663), filled before the fade count moves on (681 to 682); 16 frames written out behind `static_assert(EQ_METER_N == 16)` |
| `eq.cpp` | whole-call timing, `cost_by`, id 9 line | VERIFIED | `t_in` read first after the early return (126); `cost_count(..., e.ran, e.meter_cycles, t2 - t_in)` (141); `cost_by[11]` handed as `cost_by_highest` (98 to 118); the id 9 `op1f_log` at line 581. The unit log shows the id 9 lines, so it runs |
| `eq_card.s` (generated) | card at version 10 | VERIFIED | `.long 0x44524143, 64, 10, 10`, `op1f_level_10`; matches `recipe.json` |
| `recipe.json` | version 10, cycles 80,000 | VERIFIED | `"version": 10`, `"cycles": 80000`, `"state_bytes": 4096` |
| `out/eq.pack` | the pack that ran | VERIFIED | 179,108 bytes, SHA-256 `bf9d0af7091a1683...`, equal to the record in 07-09 and 07-11 and the install lines in CONTEXT.md; `out/eq-v9.pack` (`b4232047...`) kept as the way back |
| `eq_react.h`, `eq_page.h`, `eq_animals.h`, `gen_animals.py` | the animals | VERIFIED | Unchanged in the gap closure; as in the first report |
| `tests.cpp`, `tests_page.cpp` | metering, page and animal tests | VERIFIED | Both re-run: 0 failure(s) |

### Key links

| From | To | Via | Status |
|------|----|-----|--------|
| `eq_block` (audio) | `levels[place][band]` | `eq_meter_hand(e, levels[...])` at `eq.cpp:142` | WIRED |
| `levels[]` | the reaction and the screen | `eq_react_step`, `eq_animals_fill`, `eq_paint_animals` (as the first report) | WIRED |
| `eq_block`'s fade start | `eq_trade` | `eq_filter.h:653` | WIRED |
| `e.ran` | the id 5 and id 9 lines | `cost_count(...)` at `eq.cpp:141`, `say_cost` | WIRED, and on the unit |

### Data-flow trace

| Artifact | Data | Source | Real data | Status |
|----------|------|--------|-----------|--------|
| `eq_paint_animals` | pose per band | `levels[]` from the filtered sound | Yes: id 8 lines in the unit logs carry real levels | FLOWING |
| id 9 line | most whole call by section count | `t2 - t_in` on the audio thread | Yes: 12 lines in log 12.35.36, figures from 58,830 to 75,168 | FLOWING |

### Behavioral spot-checks (Mac)

| Behavior | Command | Result | Status |
|----------|---------|--------|--------|
| Filter and metering tests | `clang++ -std=c++14 -O2 -Wall tests.cpp && run` | 0 failure(s) | PASS |
| Page and animal tests | `clang++ -std=c++14 -O2 -Wall tests_page.cpp && run` | 0 failure(s) | PASS |
| Forms check | `python3.12 -I tools/publish_check.py --forms-only` | 125 files, 0 refused, 123 passed, 2 not judged, answer 0 | PASS |
| Pack on disk | `shasum -a 256 out/eq.pack` | `bf9d0af7...` | PASS |

These are Mac results. They are not proof that the unit works. The unit evidence is the CONTEXT.md records of the version 9 and 10 runs and Jonah's UAT answers.

### Probe execution

Step 7c: SKIPPED. No plan declares a `probe-*.sh`, and the repo has none.

### Requirements coverage

Every ID in the plans' `requirements:` (ANIM-01 to ANIM-05, across 07-01 to 07-11) is in REQUIREMENTS.md and mapped to Phase 7. No orphans.

| Requirement | Source plans | Status | Evidence |
|-------------|--------------|--------|----------|
| ANIM-01 (one animal per band on a dashed line: whale, tiger, rabbit, bird) | 07-01, 03, 05, 06, 07 | SATISFIED | Code and Mac tests; UAT 1 to 3 pass |
| ANIM-02 (a type change swaps within a weight class) | 07-03 to 07-07 | SATISFIED | Roster, pop and weight-class tests; UAT 2 pass |
| ANIM-03 (levels in one word a band; the effect stays within its declared cost) | 07-01, 02, 07, 08 to 11 | SATISFIED as restated | Own most 75,168 plus residual 1,004 within 80,000 on the version 10 log; the "declared cost" is read as Jonah restated it. See the coverage limits |
| ANIM-04 (four-frame loop; louder is stronger; timing from the frame counter) | 07-01, 03 to 07 | SATISFIED | Tests; UAT 4 pass |
| ANIM-05 (still when silent or disabled) | 07-01 to 03, 06, 07 | SATISFIED | Tests; UAT 4 and 8 pass |

### Anti-patterns

`TBD`, `FIXME` and `XXX` were searched in `eq.cpp`, `eq_filter.h`, `eq_react.h`, `eq_page.h`, `tests.cpp`, `tests_page.cpp`, `gen_animals.py` and `recipe.json`: none. No stubs. Nothing in the gap closure's code is a placeholder.

### Code review round 2 (07-REVIEW.md: 0 critical, 2 warning, 3 info; all `open` in the disposition file)

None of the five findings fails a truth. How each bears on this phase:

- **WR-01 (dead caps `WHOLE_SAID_MOST`, `METER_SAID_MOST`).** Confirmed in the source: `cost.lines` is checked first and the other counters rise in lockstep, so the second and third compares never fire (`eq.cpp:575 to 580`). It is dead code on the frame path and a misleading comment. It changes no behavior and no figure, so no truth is affected. Warning for cleanup, not a blocker.
- **WR-02 ("worst window always shows" is not unconditional).** The claim in the `say_cost` comment is too strong: one outlier raises `whole_high`. It bears on how far the id 9 line can be trusted in later runs, not on this run: in log 12.35.36 the 10-section window (75,168) was written, and I read it. Because truth 3 rests on that line, a later unit run should not lean on the comment. A fix is cheap (weaken the comment or keep a high per section count).
- **IN-01 to IN-03.** The id 5 `sections` figure counts a fade's last block with both kinds, so it is not comparable with version 8 and 9 logs; one snapshot inconsistency in a diagnostic; the version 9 constants cannot be rebuilt from the repo (they were made in the scratchpad, as the record says). None changes the sound or a criterion.

### Accepted coverage limits (not open items)

These are things the version 10 run did not show. Jonah saw them stated at plan 07-11 and chose to close on this log, so I record them and do not turn them into gaps or human items:

1. **One 10-section window.** The 75,168 comes from one window at 262.98 s; the plan asked for three stretches of about 30 s. The run has about 6 s of worst-case steps in a 37 s stretch.
2. **No frequency turn shown at 10 sections.** The log has no line that shows a turn during a fade (the 47 turns at 270.2 s equal the 47 in the gesture lines). A turn makes every running section work its coefficients out again each block. In this same log the setting-up most reached 13,917 at 7 sections (242.2 s), and the 10-section window had a filtering most of 69,722 and a setting-up most of 8,292. Adding the larger setting-up of a turn at 10 sections to that filtering could reach about 80k or more. This is my arithmetic from the log's own figures, not a measurement, and it is the one place where the declaration of 80,000 might not hold. Jonah heard the fade "smooth, same as version 9 both ways", with and without a turn; that is heard, not measured.
3. **About 8 periods after 257.1 s are not spoken by the base.** It speaks a period with an over, so none had one, but their own most is not read.
4. **Outside spikes are not excluded.** Under the restated truth one landing in the base's lines is recorded with whether the eq's figures account for it, and it does not reopen the gap.

If a later phase (Phase 8 sets the train's budget on 80,000) wants the figure firm, a unit run with frequency turns during a HP24/HP36 fade at the worst-case settings is the way to get it. That touches the unit, so it needs Jonah's say first. It is not required for this phase under the decision he took.

### Human verification required

None open. Every human item of the first report has an answer: SC1, SC2, D-06, D-15, the second place and shift+click, hold and load by Jonah's UAT passes; the worst case by the version 10 run and his decision at plan 07-11.

### Gaps summary

No gaps. No truth is failed, no artifact missing or stubbed, no link unwired; both Mac test programs pass on re-run; the pack on disk is the pack on the unit; the gap G-07-10 is closed by measured figures and a recorded decision.

---

_Verified: 2026-11-28_
_Verifier: Claude (gsd-verifier)_
