---
phase: 06-t3-page-layout-n
plan: 03
subsystem: page
tags: [readouts, gain, q, type, d-13, medium-face, layout-n, mac-sink, version-8]

requires:
  - phase: 06-02
    provides: eq_corner / eq_paint_corner / EqCorner, the LABEL and UNIT faces, the off states, tests_page.cpp with the Mac sink and corner_is
provides:
  - eq_page.h: eq_has_gain, eq_gain_after (D-13), eq_gain_text, EqReadout with a wrap-safe 1.5 s timer, eq_q_text, eq_readout_pick, EqCorner.numeral_word, the GAIN, Q and TYPE branches of eq_corner, the lit label's underline
  - eq_glyphs.h (from gen_glyphs.py): the MID face, cap 16, for the resonance words and N/A
  - eq.cpp: readout state, take_gestures(p, ms) with D-13 and write-only-on-change, freq_turned in eq_input, readouts cleared on a page or place change
  - recipe.json about text with the gain rule and the readouts (version 8 since plan 01)
  - tests_page.cpp: R. checks, extended A., previews gain, gain-greyed, q-bell, q-cut, type, two-readouts, widest
affects: [06-04, 06-05, phase-07]

actuals:
  tokens: 12300
  tasks: 2
  commits: 4
plan_head_before: c1995abe4c2e490425eb00a0a07615bebb3b621a
plan_head_after: b1f764883250a923e926a4b60f6f9431b6b8d795

tech-stack:
  added: []
  patterns:
    - "A readout is data (EqReadout { what, until }) in the frame function's own struct; the page asks eq_readout_live(r, ms) with a signed difference, so a wrapping clock does no harm"
    - "The gain rule of D-13 is one pure function (eq_gain_after) that take_gestures calls and the Mac tests check"
    - "A word in the numeral's place is painted in a second face (numeral_word) on the same baseline and alignment"

key-files:
  created: []
  modified: [eq_page.h, eq.cpp, gen_glyphs.py, eq_glyphs.h, recipe.json, tests_page.cpp]

key-decisions:
  - "Gain over Q over type when two gestures reach one band in one frame (eq_readout_pick)"
  - "Shift+click clears the band's readout; a turn of the frequency ends it at once (the input function counts turns, the frame function compares); an LFO does not"
  - "A readout wins over the off-band style, the effect switched off wins over a readout"
  - "Zero gain reads 0.0; the lit label is #ECECE6 with a 1 px underline in the band's colour two rows under the baseline; any readout, a type change too, dims the other three numerals"
  - "N/A is painted in the MID face with the words and in the band's colour like the other Q readouts; only D-13's gain is greyed (#5A5A55)"
  - "The MID face takes NUMERAL_STROKE (0.7) since its words stand in the numeral's place; cap 16, advance gap 3"
  - "eq_card.s not committed again: remade with the pack tool, it is identical to the committed card except its first comment line (which would name a scratchpad path)"

requirements-completed: [PAGE-04, PAGE-02]

coverage:
  - id: D1
    description: "Shift+turn shows the signed gain with DB in the band's colour, the other numerals dim; on a cut, notch or band-pass the remembered gain shows greyed and does not change (D-09, D-13)"
    requirement: "PAGE-04"
    verification:
      - kind: unit
        ref: "clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests tests_page.cpp && /tmp/eq_page_tests (R. gain text, eq_has_gain, eq_gain_after, gain corners)"
        status: pass
    notes: "Mac only. take_gestures itself runs only on the unit; the Mac checks the function it calls (eq_gain_after), not the gesture path"
  - id: D2
    description: "A click shows the Q (0.5 1 2 4; shelves 0.5 0.7 1 1.4; FLAT MILD STRONG EXTREME in the MID face on cuts, N/A on 6 dB/oct) with the unit Q in the band's colour"
    requirement: "PAGE-04"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests (R. eq_q_text, Q corners, ink rows 62..77 / 180..195)"
        status: pass
    notes: "Mac only"
  - id: D3
    description: "Press+turn lights the corner's type label (#ECECE6, 1 px underline in the band's colour) while the numeral stays the frequency (D-11)"
    requirement: "PAGE-04"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests (R. type corners, underline box)"
        status: pass
    notes: "The lit style is our choice; Jonah judges it on the preview (plan 04)"
  - id: D4
    description: "A readout lasts 1.5 s after the last change, timed by the frame function with a wrap-safe compare, cleared on a page or place change, ended by a frequency turn or a shift+click"
    requirement: "PAGE-04"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests (R. eq_readout_set/live/clear at 1000, 2000, 0xFFFFFC00)"
        status: pass
    human_judgment: true
    rationale: "The timer, the clearing on page change, the frequency-turn counter and the shift+click clear are in eq.cpp, which only the unit runs; the Mac checks the pure helpers. Read from Jonah's eyes and the v8 log at plan 05"
  - id: D5
    description: "With every readout each band can show, corners do not overlap and stay out of x 128..351, y 90..159; every readout's text is covered by its face; EQ_COVER is 9513 bytes"
    requirement: "PAGE-02"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests (A. 140 scenes + the all-widest scenes, R. encoding, P. over 234 scenes)"
        status: pass
    notes: "Palette: only the eight colours, no stray pixel. Whether it reads as OP-1 line art is Jonah's eye (plan 04) and the unit's screen (plan 05)"
---

# Phase 6 Plan 03: Readouts of gain, Q and type Summary

**Gain, Q and type show in a band's corner for 1.5 s after the last change, the other numerals dim, and shift+turn no longer changes the gain of a cut, notch or band-pass (D-13); the resonance words and N/A come from a new medium face of our own capitals.**

## What was built

Task 1, gain readout and D-13 (commits `bd97e33` red tests, `3040a89` code):

- `eq_page.h`: `eq_has_gain` (bell and the two shelves), `eq_gain_after(kind, gain, steps)` (held to 0..48 with gain, unchanged without), `eq_gain_text` ("+6.0", "-12.0", "-0.5", "0.0", whole numbers only, no division), the readout model (`EQ_READ_NONE/GAIN/Q/TYPE`, `EQ_READOUT_MS = 1500`, `EqReadout { what, until }`, `eq_readout_set/clear/live`, live by `(int)(ms - until) < 0`). `eq_corner` shows the gain and the unit DB in the band's colour, in #5A5A55 on a kind without gain, the label unchanged; a readout wins over the off-band style; the effect switched off wins over a readout. `eq_paint_page` sets `others_read` when any other band has a readout and the effect is on.
- `eq.cpp`: `take_gestures(u32 p, u32 ms)` works out the kind after this frame's press+turn, takes the gain through `eq_gain_after`, writes `keeps.mine`, `words` and `to_write` only when the word changed (a shift+turn on a notch writes nothing), and sets the readout; `readouts { band[4], where, freq_seen[4] }` beside `keeps`; all four readouts clear when the shown place changes or the page leaves; `paint(canvas, where, how, ms)` fills `EqCornerIn.readout` from `eq_readout_live`. The opening comment says the gain rule and the readouts. The existing gesture log line is unchanged (still under `GESTURES_SAID_MOST`); no log line was added.
- `recipe.json`: the about text says shift+turn sets the gain on a bell and the shelves only, the remembered gain shows greyed on the other kinds and stays, and the value being changed shows in its corner for a second and a half. Version stays 8.

Task 2, Q and type, the medium face, what ends a readout (commits `05500a2` red tests, `b1f7648` code):

- `gen_glyphs.py`: the MID face, cap 16 (`MID_CAP`), taking `NUMERAL_STROKE`, advance gap 3, holding the space and A D E F G I L M N O R S T X and "/". `M`, `R`, `X` and `/` are new drawings of our own (lines and arcs, not traced from any device font or picture); the others reuse `small_shape` with a per-face width table and corner radius 3. One change to `small_shape`: its middle row is now snapped to a pixel centre, which leaves the LABEL and UNIT faces byte-identical (odd caps) and keeps the even cap's bars on one row. `eq_glyphs.h` was regenerated by the generator (twice, identical): 67 glyphs, EQ_COVER 9513 bytes (the generator asserts at most 20,000). The BIG face still has only digits, ".", "+", "-" and the space.
- `eq_page.h`: `EQ_BELL_QS`, `EQ_SHELF_QS`, `EQ_RESONANCES`, `eq_q_text` ("N/A" for kinds 1 and 5), `eq_readout_pick` (gain over Q over type), `EqCorner.numeral_word`; `eq_corner` gives the Q readout the Q text and the unit Q in the band's colour (word in the MID face on cuts) and the TYPE readout the label in #ECECE6 with `label_lit`, the numeral the frequency in #ECECE6 and the unit grey; `eq_paint_corner` paints a word with `EQ_FACE_MID` on the numeral's baseline with the numeral's alignment, and a lit label's 1 px underline in the band's colour at row 36 (top) or 154 (bottom), exactly the label's ink wide.
- `eq.cpp`: the readout is set with `eq_readout_pick(gain, kind, clicks)`; the shift+click branch clears the band's readout; `freq_turned[BANDS]` is incremented in `eq_input`'s last turn case just before it answers 0 (the input function only counts, the unit still turns the frequency), and `eq_frame` clears a band's readout when its count differs from `readouts.freq_seen`, before `take_gestures`. An LFO is no turn.

## What ran, and where (nothing ran on the unit)

All on the Mac, in this worktree (`/Users/jonah/open-field-projects/zooq/.claude/worktrees/agent-a5c6a45eb37009604`):

- Red before green: the two test commits were run to a compile failure first (missing `eq_gain_text` and friends; missing `eq_q_text` and `eq_readout_pick`).
- `clang++ -std=c++14 -O2 -Wall -o <scratch>/eq_page_tests tests_page.cpp && <scratch>/eq_page_tests`: every line PASS, "0 failure(s)". The R. checks cover gain texts, eq_has_gain, eq_gain_after for every kind, the timer at 1000 / 2000 / 0xFFFFFC00, the gain corners (blue, greyed, over the off style, effect off), eq_q_text for all 13 kinds, eq_readout_pick, Q corners on every cut at every Q with ink rows and edges, the type corners and underline, two readouts at once, and the faces' coverage. A. now also paints every offered kind of every band with every readout (140 scenes) and all four corners at their widest at once: 0 faults. P. ran over 234 scenes: 0 palette faults, 0 stray pixels.
- `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp`: exit 0. `/tmp`-style filter tests (`tests.cpp`): "0 failure(s)", the audio path is untouched.
- `python3.12 -I gen_glyphs.py` twice: identical `eq_glyphs.h`; EQ_COVER[9513].
- Pack: `pack_build.py build3` against a scratchpad copy of `recipe.json` (its two source paths pointed at this worktree), output in the scratchpad: `eq.pack` **40320 bytes** ('eq' version 8, body 35020; plan 02's was 35472). The undefined symbols of `build/eq.cpp.o` are `op1f_log`, `op1f_paint_mask`, `op1f_paint_box`, `op1f_card_eq`, `op1f_riding`, `op1f_value_get`, `op1f_value_set`, `op1f_param_heard`, `op1f_param_set`: all `op1f_*`.
- `python3.12 -I tools/publish_check.py --forms-only` on the worktree: 0 refused, 63 passed, answer 0.
- Previews written to the p6-preview folder of the session scratchpad (gain, gain-greyed, q-bell, q-cut, type, two-readouts, widest, each with an @2x twin) and gain, type, q-cut and widest looked at as PNGs: blue +6.0 DB with the other three numerals dim; EXTREME and N/A in a thin medium face on the numeral's baseline; BAND PASS lit with an ochre underline. That is a look at a Mac picture; it says nothing of the unit's screen.

Not run: anything on the unit. `take_gestures`, `eq_input`'s frequency counter, the page-change clearing and the 1.5 s timer in `eq_frame` run only there; the Mac checks the pure functions they call and the painting. The gestures' feel, the readout's timing in real frames, D-13 on a real notch and the pack's frame cost are plan 05's. Assumed, not measured: one frame function call a display frame, so 1500 ms is timed to within a frame.

## Deviations from Plan

### Auto-fixed issues

None needed under Rules 1 to 3. Points to know:

**1. [Note, card] `eq_card.s` was remade but not committed.** The card command was run against the scratchpad copy of `recipe.json`; its output differs from the committed card only in the first comment line (it names the scratchpad path), and still carries `0x44524143, 64, 10, 8` (version 8). Committing a scratchpad path into the repo for no change in content seemed worse, so the committed card (version 8, first line naming the main checkout's `recipe.json`) stands. The card does not depend on the about text. If the orchestrator wants the plan's literal "remake the card", re-run the CLAUDE.md card command in the main checkout after the merge; the result will be identical.

**2. [Note, work location] Built from a worktree copy of the recipe, output in the scratchpad.** As in plans 01 and 02. `recipe.json` itself was edited (its absolute main-checkout paths kept). `out/eq.pack` was not written; the pack went to the scratchpad.

**3. [Note, face size] EQ_COVER is 9513 bytes, not the plan's estimate of about 14 KB.** The generator asserts the 20,000 limit; the table is well under it.

**4. [Note, test check] The first draft of the Q-cut check named band 0's kind LOW SHELF.** The test, not the page, was wrong; fixed in the second commit, same plan.

## Defaults of ours to show Jonah (plan 04)

Gain over Q over type in one frame; shift+click clears the readout; a frequency turn ends it, an LFO does not; a readout wins over the off-band style; zero gain reads "0.0"; the lit label is #ECECE6 with a band-coloured underline two rows below the baseline; any readout, a type change too, dims the other three numerals; N/A in the band's colour in the medium face; the greyed gain is #5A5A55; the MID capitals' shapes and widths.

## Known Stubs

None. No placeholder texts; every field of `EqCornerIn` and `EqCorner` is filled and painted.

## Threat Flags

None. No new endpoint, auth path, file access or trust-boundary surface; the page paints through the base's paint calls only, and the input function only counts.

## Issues Encountered

- The shell sandbox refused compound command lines that name git, and any script text containing the letters "git" (a word like "digits" in a heredoc); those were split or written with the edit tool. Unrelated to the plan.
- Compiling with the toolchain writes objects into the open-field checkout's ignored `build/`; nothing there is tracked or changed.

## Next Phase Readiness

Plan 04 can show Jonah the previews (gain, gain-greyed, q-bell, q-cut, type, two-readouts, widest) and the list of defaults above. Plan 05 puts version 8 on the unit: whether a readout appears while turning and goes 1.5 s later, whether D-13 leaves the gain alone on a notch, and the frame cost. No build of version 8 has reached the unit.

## Self-Check: PASSED

Files found: eq_page.h, eq.cpp, gen_glyphs.py, eq_glyphs.h, recipe.json, tests_page.cpp, eq_card.s (unchanged, version 8). Commits found in HEAD: bd97e33, 3040a89, 05500a2, b1f7648. STATE.md and ROADMAP.md not modified.
