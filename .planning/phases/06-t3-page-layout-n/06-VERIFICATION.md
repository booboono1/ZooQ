---
phase: 06-t3-page-layout-n
verified: 2026-11-27T20:00:00Z
status: passed
score: 9/9 must-haves verified
covered_files:
  - ".planning/phases/06-t3-page-layout-n/06-01-PLAN.md"
  - ".planning/phases/06-t3-page-layout-n/06-01-SUMMARY.md"
  - ".planning/phases/06-t3-page-layout-n/06-02-PLAN.md"
  - ".planning/phases/06-t3-page-layout-n/06-02-SUMMARY.md"
  - ".planning/phases/06-t3-page-layout-n/06-03-PLAN.md"
  - ".planning/phases/06-t3-page-layout-n/06-03-SUMMARY.md"
  - ".planning/phases/06-t3-page-layout-n/06-04-PLAN.md"
  - ".planning/phases/06-t3-page-layout-n/06-04-SUMMARY.md"
  - ".planning/phases/06-t3-page-layout-n/06-05-PLAN.md"
  - ".planning/phases/06-t3-page-layout-n/06-05-SUMMARY.md"
  - "CONTEXT.md"
  - "eq.cpp"
  - "eq_card.s"
  - "eq_glyphs.h"
  - "eq_page.h"
  - "gen_glyphs.py"
  - "recipe.json"
  - "tests_page.cpp"
covered_digest: "v4:sha256:82401a34a92565d33bb4ec6b7e62b1ddc21c62f79c90a2e16434ca226b1a088b"
behavior_unverified: 0
overrides_applied: 0
re_verification: false
advisory:
  - finding: "WR-01 (06-REVIEW): an expired readout is never cleared; eq_readout_live goes true again 2^31 ms (about 24.85 days) after `until` if the EQ page stays up with no gesture and no frequency turn on that band"
    category: other
    reason: "Real but needs about 25 days of an untouched page; does not affect any phase-6 success criterion. Fix is small (clear expired readouts in eq_frame, add a test at until + 0x80000000)"
    evidence_status: "arithmetic confirmed by reading eq_page.h:185-187 and eq.cpp:495; no clear on expiry exists"
  - finding: "WR-02 (06-REVIEW): eq.cpp readout wiring (take_gestures readout set, freq_seen clear, paint() EqPageIn fill) and the duplicated band tables in tests_page.cpp are not Mac-tested"
    category: other
    reason: "Covered only by the v8 unit run, which Jonah reported as passed in one line; no item-by-item account"
    evidence_status: "Jonah's recorded words in CONTEXT.md Step 6"
---

# Phase 6: T3 page (layout N) Verification Report

**Phase Goal:** Replace the plain 4-column page with layout N in OP-1 line-art style, without the animals yet
**Verified:** 2026-11-27
**Status:** passed
**Re-verification:** No, initial verification

## Goal Achievement

### Observable Truths

Sources: the four ROADMAP success criteria (the contract) plus plan truths for style, build and the unit-run record.

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | SC1: T3 shows four corners in the right order and colours, numerals drawn from our own lines, with unit labels, matching board N | VERIFIED | `eq_page.h` paints through `Sink::mask/box`; `eq.cpp` `PackSink` calls only `op1f_paint_mask` and `op1f_paint_box`, and `op1f_paint_text` is absent from `eq.cpp` and `eq_page.h` (grep 0). Mac tests T./L./C./G. (150 PASS lines, 0 failures, re-run by me): numerals ink 22..88 at rows 48..77 / 166..195, labels, units, 38-dash ground line; band-to-corner mapping fixed. Look approved by Jonah on previews ("as-previewed", CONTEXT.md Step 6); ran on his unit with no complaint about the look |
| 2 | SC2: An LFO on a band frequency moves its numeral live | VERIFIED | `paint()` in `eq.cpp` reads `op1f_param_heard` per band every frame and holds it to the band range (`eq_hz_of(held(value, STEP_LEAST, STEP_MOST))`); Mac tests check the held range and the dash when nothing is heard. Unit: Jonah, verbatim, "all the tests passed by the way, controls, and lfo behaviour, on off states etc" (CONTEXT.md v8 row and Step 6) |
| 3 | SC3: Gain, Q and type appear while changing then dim; greyed gain and N/A Q where they should; a disabled band is dimmed | VERIFIED (unit evidence coarse) | Real shipped `eq_page.h` code tested: R. checks (gain text 0..48, `eq_gain_after` D-13 keeps gain for every cut, notch, band-pass; readout live at 2499 ms and dead at 2500, wrap at 0xFFFFFC00, clear), O. checks (off band all in #373D42 with OFF; effect off gives SWITCHED OFF centred at 240), A. checks (adjacency, 168 scenes, 0 faults). Wiring in `eq.cpp` read by me: `take_gestures` applies D-13 and sets readouts with gain over Q over type; frame function clears on page or place change and on a frequency turn. Unit: Jonah's one-line pass for controls and on/off states. Log fits D-13 (69 shift+turns on HP 36 left gain 0) but shows no greyed readout, no `held:`/`shift+click:` line (64-line cap used up) and no effect-off line |
| 4 | SC4: Frame time logged on the unit and within the display's budget (about 1 ms average) | VERIFIED | CONTEXT.md v8 row, in the fixed form: avg 1.15 ms (9,090,181 us over 31 lines of 256 calls), least 548 us, most 10,105 us; 99.6% of frames at 1 interval (255 of 256); 0 paint refusals; audio 54,462 most, 40,966 to 42,620 average, 0 over. All three RESEARCH thresholds (at most 2 ms, at least 99%, no refusal) met. Jonah: "screen looked fast and responsiveness was good". Caveat: only 256 frames of `frame cost:` exist (the base logged 7 lines); the frame-call lines cover 158 s |
| 5 | PAGE-02 style: black screen, thin outlines, only the eight palette colours (band colours as accents) | VERIFIED | P. check: over 234 painted scenes every colour is one of the eight and no pixel outside painted rectangles is non-zero; NUMERAL_STROKE 0.7, LABEL_STROKE 1.0 in `gen_glyphs.py`; Jonah kept the look on the previews |
| 6 | Version 8 throughout; card and pack agree; links only `op1f_*` names | VERIFIED | `recipe.json` `"version": 8`; `eq_card.s` line 27 `0x44524143, 64, 10, 8`. I rebuilt with `build3` into the scratchpad: "'eq' version 8 ... 9 needed names", 40,320 bytes, SHA-256 identical to `out/eq.pack` (4d957e87...). `publish_check --forms-only` answers 0 (76 passed, 0 refused) |
| 7 | Frequency text rules (D-05 to D-07) incl. boundaries and rounding | VERIFIED | T. checks all PASS: 14 gives "30" HZ, 111 "494", 135 "987", 136 "1" KHZ, 158 "1.9", 159 "2", 231 "15.8"; 1949 "1.9", 1950 "2", 2449 "2.4", 2450 "2.5"; monotone for steps 14..231; `eq_hz_of` within 0.519 Hz |
| 8 | Page code respects the audio and frame rules (no float, 64-bit multiply or divide by a variable; no file write from frame function; no logging on the audio thread) | VERIFIED | No `eq_process` change in this phase (review confirms); `eq_page.h` runs only from the frame function; the pack builds with `-Wall -Werror` for bf707 and 0 overs on the unit (declared 80,000 cycles, most 54,462) |
| 9 | The unit run is recorded honestly: what ran, what did not, Mac tests not claimed as proof | VERIFIED | CONTEXT.md Step 6 has "This is not proof" and "Not tried or not reported" (item-by-item steps 2 to 5, heavy 10-section case, effect switched off); log lives only in the scratchpad; the v8 row matches the plan's fixed form; the follow-up for finer, accelerated frequency sweep is recorded as new scope, not a phase-6 requirement |

**Score:** 9/9 truths verified (0 present, behavior-unverified)

### Deferred Items

None. Jonah's finer/accelerated frequency sweep request is new scope recorded in CONTEXT.md and the 06-05 summary; it matches no PAGE requirement. (Phase 7 and 8 goals do not cover it either, so it needs its own plan.)

### Required Artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `gen_glyphs.py` | Cover masks from own strokes (BIG, MID, LABEL, UNIT), NUMERAL_STROKE 0.7 | VERIFIED | Re-run produces no diff in `eq_glyphs.h` (git status clean); EQ_COVER 9,513 bytes (limit 20,000) |
| `eq_glyphs.h` | Generated glyph table | VERIFIED | Regenerated identically; not hand-edited |
| `eq_page.h` | Pure page code behind a Sink template | VERIFIED | 320 lines, substantive, included by `eq.cpp` and `tests_page.cpp` |
| `eq.cpp` | PackSink painting, readout wiring, D-13 | VERIFIED | `paint()` and `eq_frame` read and wired as above |
| `tests_page.cpp` | Mac sink with the base's blend, T/L/G/N/C/P/A/O/R checks | VERIFIED | 150 PASS, 0 failures (c++14) and c++11 `-Werror -fsyntax-only` guard passes; `tests.cpp` 0 failures |
| `recipe.json`, `eq_card.s` | Version 8 | VERIFIED | See truth 6 |
| `CONTEXT.md` | v8 row and Step 6 | VERIFIED | Row and section present (lines 151, 190 to 223) |

### Key Link Verification

| From | To | Via | Status | Details |
|------|----|-----|--------|---------|
| `eq_frame` | `paint()` | `if (up && now->canvas != 0) paint(now->canvas, where, how, now->ms)` | WIRED | `eq.cpp` end of `eq_frame` |
| `paint()` | `op1f_param_heard` | per-band call, result held to range, then `eq_hz_of` | WIRED | Heard value, not a stored value (PAGE-03) |
| `take_gestures` | readouts | `eq_readout_pick` then `eq_readout_set`, after the `next != w` guard | WIRED | D-13 via `eq_gain_after` |
| `eq_frame` | readout clear | on place/page change and on `freq_turned` change | WIRED | Lines "shown != readouts.where" and `freq_seen` loop |
| `PackSink` | base | `op1f_paint_mask`, `op1f_paint_box` | WIRED | Only paint calls in the pack |

### Data-Flow Trace (Level 4)

| Artifact | Data Variable | Source | Produces Real Data | Status |
|----------|---------------|--------|--------------------|--------|
| Numeral | `c.hz` | `op1f_param_heard` (base, live value incl. LFO) | Yes | FLOWING |
| Gain/Q/type readouts | `c.readout`, `c.gain`, `c.q`, `c.kind` | `keeps.mine[where][b]` words written by `take_gestures` | Yes | FLOWING |
| Off states | `c.off`, `page.effect_off` | band word's off bit, `OP1F_SHOWN_OFF` | Yes | FLOWING |

### Behavioral Spot-Checks

| Behavior | Command | Result | Status |
|----------|---------|--------|--------|
| Page tests | `clang++ -std=c++14 -O2 -Wall tests_page.cpp` then run (binary in scratchpad) | 150 PASS, "0 failure(s)" | PASS |
| Filter tests | `clang++ ... tests.cpp` then run | "0 failure(s)" | PASS |
| C++11 guard | `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp` | clean | PASS |
| Pack build | `pack_build.py build3 ...` to scratchpad | version 8, 40,320 bytes, SHA-256 equals `out/eq.pack` | PASS |
| Forms check | `publish_check.py --forms-only` | answer 0 | PASS |
| Generator deterministic | `python3.12 -I gen_glyphs.py` | `git status` unchanged | PASS |

These are Mac checks only; none is proof the unit's page looks right. The unit evidence is the v8 run row, Step 6 and Jonah's words.

### Probe Execution

Step 7c: SKIPPED (no probe scripts declared by the phase).

### Requirements Coverage

| Requirement | Source Plan | Description | Status | Evidence |
|-------------|-------------|-------------|--------|----------|
| PAGE-01 | 06-01, 06-02, 06-04 | Layout N corners, thin numerals from lines, coloured label, grey unit | SATISFIED | Truths 1, 7; L./C./G. checks; Jonah approved previews |
| PAGE-02 | 06-02, 06-03, 06-04 | OP-1 line-art: black screen, thin outlines, accents only | SATISFIED | Truth 5; P. check |
| PAGE-03 | 06-01, 06-05 | Numerals show the heard value; LFO moves them | SATISFIED | Truth 2; Jonah's LFO pass |
| PAGE-04 | 06-03, 06-04, 06-05 | Gain, Q, type transient; greyed gain; Q n/a on 6 dB/oct | SATISFIED | Truth 3; R./A. checks; unit confirmation is Jonah's one-line report |
| PAGE-05 | 06-02, 06-04, 06-05 | Disabled band dimmed | SATISFIED | Truth 3; O. checks; Jonah's "on off states" |
| PAGE-06 | 06-05 | Frame time logged on the unit, display responsive | SATISFIED | Truth 4 |

All six IDs appear in at least one PLAN's `requirements:` and in REQUIREMENTS.md (Phase 6). No orphaned Phase 6 requirement. Bookkeeping: REQUIREMENTS.md still shows PAGE-01..06 as `[ ]` / Pending, and `06-05-SUMMARY.md` has `requirements-completed: []`; the orchestrator should tick them on phase completion.

### Anti-Patterns Found

| File | Line | Pattern | Severity | Impact |
|------|------|---------|----------|--------|
| (all five reviewed sources) | - | TBD/FIXME/XXX/TODO/HACK grep | none | 0 matches |
| `eq_page.h` | 185-187 | Expired readout never cleared (WR-01) | Warning | Stale readout after about 24.85 days of an untouched page; not in any success criterion |
| `tests_page.cpp` | 88-96 | Band tables duplicated from `eq.cpp` (WR-02) | Warning | Test could pass against a drifted table; the unit run covers the wiring |
| `gen_glyphs.py` | 383 | Size assert after the file is written (IN-02) | Info | Cosmetic; build ran inside the limit |
| `eq_page.h` | 38-57, 146-148, 64-68 | Bare helper names, orphan heading, `eq_hz_of` precondition (IN-03, IN-04) | Info | None today |

06-REVIEW-DISPOSITION.md lists all six findings as `open`; none is a blocker.

### Review Findings Weighed

- **WR-01 does not block the goal.** It needs the EQ page on screen for about 25 days with no turn or gesture on the band; none of SC1 to SC4 or PAGE-01 to PAGE-06 is affected. Recommended small fix before release (not a gate for this phase).
- **WR-02 does not block the goal.** The Mac tests exercise the real `eq_page.h`; the `eq.cpp` wiring runs only on the unit and was covered by Jonah's v8 run. Its weakness is the granularity of that evidence (below), not a missing implementation.

### Caveats for the Record (not blockers)

- Unit evidence for PAGE-03/04/05 is Jonah's one-line report ("all the tests passed ... controls, and lfo behaviour, on off states etc"). He gave no item-by-item word on the 1.5 s readout time, the greyed gain, N/A, or how OFF and SWITCHED OFF look, and the log has no line for held bands, shift+click or the effect switched off (gesture-line cap of 64). I accept his statement as the human verification the phase called for; if he wants stronger proof, a rerun with those steps called out is the way. No decision is requested.
- The "eq" title from the base sits at the top middle, "slightly justified above the filter tiles" (Jonah). He did not say it touches the top labels (rows 25..33), so the deferred question from RESEARCH is closed as "no complaint raised".
- PAGE-06's share at 1 interval rests on 256 frames, since the base wrote only 7 `frame cost:` lines. The 1.15 ms average is from 31 lines covering 158 s.
- The audio cost differs from v7 because more sections ran (3 to 7 versus 3); no audio code changed in this phase.

### Human Verification Required

None outstanding. The unit-only behaviours were exercised by Jonah's v8 run and are recorded in CONTEXT.md.

### Gaps Summary

No gaps. The page is layout N in line-art style, built from own glyph masks, version 8, with live heard-value numerals, transient readouts, D-13, off states, and measured frame time (1.15 ms average, 99.6% of frames at one interval, 0 refusals, 0 audio overs) recorded from Jonah's unit run. Two open review warnings are advisory.

---

_Verified: 2026-11-27_
_Verifier: Claude (gsd-verifier)_
