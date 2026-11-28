---
phase: 07-sound-reactive-animals
verified: 2026-11-28T04:10:00Z
status: human_needed
score: 2/4 must-haves verified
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
covered_digest: "v4:sha256:f0cd24c350adb1110c9d83d70997f516cbe227be11e9639e95ec6a4ec5de23bd"
behavior_unverified: 0
overrides_applied: 0
gaps: []
behavior_unverified_items: []
human_verification:
  - test: "SC1 and SC2 by eye: with the pack on the unit, look at the T3 page. Check the four animals (whale, tiger, rabbit, bird) on the dashed line at their spots. Press+turn each band's kind through its list and check each swap stays in its weight class, and that HP/LP slopes keep one animal. Boost a band over music and compare it with a silent band and a band held off."
    expected: "Each animal swaps within its class with the pop. A boosted band's animal is visibly livelier at a louder level (stronger poses, same tempo). Silent, 0 dB and held-off bands are still or absent."
    why_human: "The only unit evidence is Jonah's one line 'everything looks as expected', said of the whole run. He did not go through the items one by one, and the log cannot show a picture. A Mac sheet or test is not proof for the unit (CLAUDE.md)."
  - test: "D-06: on the unit, cut a bell or shelf (negative gain) over music and watch the band's animal."
    expected: "A cut moves the animal like a boost of the same size (the 12 dB compensation in eq_level_for)."
    why_human: "Recorded in CONTEXT.md as not shown by the log (gesture lines stop at the base's cap of 64) and not reported by Jonah. Only the Mac test V. covers it."
  - test: "D-15: on the unit, shift+turn a gain on the whale, tiger, bear, rabbit, squirrel or bird."
    expected: "While the gain readout shows, the animal stands in its larger BIG pose, then the loop resumes."
    why_human: "Recorded as not shown and not reported. Only the Mac test F. covers it."
  - test: "Second place, shift+click, hold, loaded sound: with eq on a second synth place or the master, watch the animals follow that place's sound. Shift+click a band, hold a band off and load a sound."
    expected: "The animals follow the shown place. No pop on a shift+click or a load. A held-off band has no animal."
    why_human: "The glue in eq.cpp that the Mac does not compile. The log shows only place 1 (synth 2) with the page up, and no shift+click or held: line."
  - test: "WR-01, the declared 80,000 cycles under the worst case: ask Jonah before touching the unit. With the page up, fade blue between HP24 and HP36 with red LP36 and both gain bands at +12 dB."
    expected: "The effect's most stays at or below 80,000, with 0 overs. If it does not, raise cycles toward the 84,000 ceiling from the measurement, or cut the metering's cost."
    why_human: "The log has no effect: line for 157 to 519 s, the heaviest stretch (up to 8 sections), and never ran the 10-section case. The reviewer's estimate for that case is about 82,000, over the declared figure and under the ceiling. This is a decision for the developer, not a failure shown by the evidence."
---

# Phase 7: Sound-reactive animals, verification report

**Phase goal:** Each band's animal reacts to that band's level
**Verified:** 2026-11-28
**Status:** human_needed
**Re-verification:** No, initial verification

## Goal achievement

The code for the goal exists, is wired end to end and is tested on the Mac, and the Mac tests pass when re-run. The unit run (version 9) supports the cost and frame-time criteria with figures. Whether the animals look and react right on the unit rests on one sentence from Jonah ("everything looks as expected"), which CONTEXT.md itself says is not an item-by-item report. Under this project's evidence rules that leaves SC1 and SC2 as human_needed, not passed. No requirement is FAILED.

### Observable truths (ROADMAP success criteria)

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | A whale, tiger, rabbit and bird stand on a dashed ground line and swap within their weight class on a type change | ? UNCERTAIN (needs human) | Code: `EQ_ROSTER` in `eq_react.h` maps each band and kind index to an animal (14 in all). `eq_paint_ground` draws the dashed line on row 160 (`eq_page.h:297`). `eq_animals_fill` and `eq_paint_animals` are called from `eq.cpp:539-540`. `eq_react_kind` (called at `eq.cpp:610`) does the swap, with the pop only on a press+turn. Mac tests K. (roster) and S. (the animals) pass. The unit shows it only in Jonah's one line, which was not item by item. Weight-class sizes are checked on the Mac only. |
| 2 | A boosted band's animal is visibly livelier; silent or disabled bands are still | ? UNCERTAIN (needs human) | Code: `eq_level_for` and `eq_strength` (thresholds -48, -30 and -12 dB) feed `eq_next_phase`, so a louder level gives a stronger loop. `eq_pose_now` and `eq_animals_fill` hide a held-off band, and `eq_paint_animals` hides all four when the effect is off. Mac tests V., M., H. and F. pass. On the unit the log agrees for silent bands: the metering reads 0 cycles with no section running, and no band moved at a most of -51 dB or lower. The effect was switched off twice with the page up. How lively it looked is only in Jonah's one line. |
| 3 | Metering adds a measured cost and the declared cycles still hold, with 0 overs in the log | VERIFIED (with a coverage warning) | Code: `eq_block` meters each running band (`eq_filter.h:620-630`), and `eq_meter_hand` hands over one word a band (`eq.cpp:145`). `Eq.meter_cycles` is logged as id 7, and `cost_count` has a fourth figure. The unit log has 54 metering lines at 2,356 to 2,399 cycles on average with 4 or 5 sections, and 7,000 to 8,467 at most. The effect's most was 66,058 against 80,000 declared, with 0 over in all 12 `effect:` lines. Mac tests N. to R. pass, including the sound being bit-identical to version 8's (checksum `6bd3c43c` for both). See WR-01 below: the heaviest stretch and the 10-section case were not seen on the unit. |
| 4 | The frame time with the animals is measured on the unit | VERIFIED | The log has 83 `cards: 'eq' frame call` windows wholly inside page-up stretches: 2.41 ms average against the 2.5 ms pass line (version 8 was 1.15 ms). 639 of 640 frames were at one interval (99.8 percent, from five 128-frame samples). No `paint:` line, so 0 refusals. The figures are in CONTEXT.md, and `out/eq.pack` has the SHA of the pack that ran (`b4232047...`). The criterion is "measured", and it is. The pass line is met thinly (a 0.09 ms margin; 28 of 83 windows were above 2.5 ms; the five frame-interval samples covered about 11 s and did not include the busy stretch). |

**Score:** 2/4 truths verified (SC3, SC4); 2 left for human confirmation (SC1, SC2); 0 failed.

### Required artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `eq_filter.h` | Metering in `eq_block`, `eq_meter_*` | VERIFIED | `eq_meter_take`, `eq_meter_peak` and `eq_meter_hand` at lines 513-530; wired in `eq_block` at lines 620-630; reads the sound and never writes it |
| `eq_react.h` | Thresholds, loop, fall-off, roster, `eq_animals_fill` | VERIFIED | Substantive and called from `eq.cpp` |
| `eq_page.h` | Ground line, sprite painting, `eq_paint_animals` | VERIFIED | Wired at `eq.cpp:540` |
| `eq_animals.h` (generated) | Masks for 14 animals | VERIFIED | 521,757 bytes, from `gen_animals.py`; not hand-edited per the record. Not regenerated by me |
| `eq_card.s` (generated) | Card at version 9 | VERIFIED | Present; `recipe.json` says version 9 and 80,000 cycles |
| `out/eq.pack` | Version 9 pack | VERIFIED | 178,208 bytes; SHA-256 `b4232047881fe7ae...` matches the figure in CONTEXT.md |
| `tests.cpp`, `tests_page.cpp` | Metering and page tests | VERIFIED | Re-run here: both end "0 failure(s)" |

### Key links

| From | To | Via | Status |
|------|----|-----|--------|
| `eq_block` (audio) | `levels[place][band]` | `eq_meter_hand(e, levels[now->place])` at `eq.cpp:145` | WIRED |
| `levels[]` | the reaction | `in[b].word = levels[shown][b]` then `eq_react_step(animals, in, now->ms)` at `eq.cpp:618-623` | WIRED |
| the reaction | the screen | `eq_animals_fill` and `eq_paint_animals` in `paint()` at `eq.cpp:539-540` | WIRED |
| the loop's timing | the frame function's clock | `r.tick_at` on `now->ms` (`EQ_TICK_MS` 120) | WIRED |

### Data-flow trace (level 4)

| Artifact | Data variable | Source | Real data | Status |
|----------|---------------|--------|-----------|--------|
| `eq_paint_animals` | pose per band | `levels[]` written by the audio thread from the filtered sound | Yes. The unit log's id 8 lines show levels from -75 to 0 dB and bands moving | FLOWING |

### Behavioural spot-checks

| Behaviour | Command | Result | Status |
|-----------|---------|--------|--------|
| Metering tests | `clang++ -std=c++14 -O2 -Wall tests.cpp && run` | 0 failure(s); sizeof(Eq) 2592 (limit 4096); sound checksum equals version 8's | PASS |
| Page and animal tests | `clang++ -std=c++14 -O2 -Wall tests_page.cpp && run` | 0 failure(s) | PASS |
| Pack on disk is the pack that ran | `shasum -a 256 out/eq.pack` | `b4232047...` equal to the figure recorded for the unit run | PASS |

These are Mac results. They are not proof that the unit works.

### Probe execution

Step 7c: SKIPPED. The plans declare no `probe-*.sh` scripts, and the repo has no `scripts/*/tests/probe-*.sh`.

### Requirements coverage

All five IDs appear in the PLAN frontmatter (07-01 to 07-07) and in REQUIREMENTS.md. No orphaned requirement is mapped to Phase 7.

| Requirement | Source plans | Status | Evidence |
|-------------|--------------|--------|----------|
| ANIM-01 (one animal per band on a dashed ground line: whale, tiger, rabbit, bird) | 07-01, 07-03, 07-05, 07-06, 07-07 | ? NEEDS HUMAN | Code and Mac tests present. The unit look rests on Jonah's one line |
| ANIM-02 (a type change swaps to a similar weight class) | 07-03 to 07-07 | ? NEEDS HUMAN | Roster and pop are tested on the Mac. The log has no press+turn line (gesture lines stop at 64). Reported only by the one line |
| ANIM-03 (the audio thread meters each band into one word; the effect stays within its declared cost) | 07-01, 07-02, 07-07 | SATISFIED on the log, with a warning | Word per band wired. 66,058 most, 0 overs. The worst case is not shown (WR-01) |
| ANIM-04 (a four-frame loop; louder is stronger; timing from the frame function's counter) | 07-01, 07-03 to 07-07 | ? NEEDS HUMAN | Loop and timing in code and Mac tests. The log gives levels only; the tempo's feel is not reported |
| ANIM-05 (still when silent or disabled) | 07-01 to 07-03, 07-06, 07-07 | Mostly satisfied; the eye part is human | The log agrees for silent bands and the effect off. Held-off bands were not shown (no `held:` line) |

REQUIREMENTS.md already marks all five "Complete". That marking runs ahead of this report for ANIM-01, 02, 04 and 05, which still depend on Jonah's confirmation. `ROADMAP.md` line 15 still shows Phase 7 unchecked.

### Anti-patterns

| File | Pattern | Severity | Impact |
|------|---------|----------|--------|
| `eq.cpp`, `eq_filter.h`, `eq_react.h`, `eq_page.h`, `gen_animals.py` | TBD, FIXME or XXX markers | none found | clean |

No stubs found. The sprite and roster tables are filled by the generator.

### Code review (07-REVIEW.md: 0 critical, 3 warning, 7 info; all still `open` in the disposition file)

None of the findings is a failed truth. How they bear on this phase:

- **WR-01 (the declared cycles vs the worst case).** It bears on SC3. The log's evidence meets the criterion as written (0 overs; most 66,058). The 10-section case and the 157 to 519 s stretch have no `effect:` line. The reviewer's estimate for the worst case is about 82,000, which is over 80,000 and under the 84,000 ceiling. I could not confirm or refute that without the unit. This is a human decision item above (ask Jonah first, because it touches the unit).
- **WR-02 (the frame function has a 0.09 ms margin).** It bears on SC4 and is already acknowledged as thin in CONTEXT.md. SC4 asks only that it be measured.
- **WR-03 (the anchor x is written down twice).** A maintainability issue. It does not affect behaviour.
- IN-01 to IN-07 are small cleanups (the level floor at 3, an unread field, no freshness check on the hand-over word, signed overflow at INT_MIN, an always-true test check, generator dead code, a defensive guard). None changes the goal.

### Human verification required

See `human_verification` in the frontmatter: five items. They are SC1 and SC2 by eye, D-06 (cut), D-15 (gain growth), the second place with shift+click, hold and a loaded sound, and the WR-01 worst case. D-06 and D-15 are recorded in CONTEXT.md as not shown and not reported. Items that touch the unit need Jonah's agreement first.

### Gaps summary

No gaps. No truth is failed, no artifact is missing or stubbed and no link is unwired. Mac tests pass on re-run and the pack on disk is the one that ran. The status is `human_needed` because the visual and behavioural criteria were confirmed on the unit only by Jonah's single line, the Mac does not compile the glue that the unit exercised, and the worst-case cycle figure was never measured.

---

_Verified: 2026-11-28_
_Verifier: Claude (gsd-verifier)_
