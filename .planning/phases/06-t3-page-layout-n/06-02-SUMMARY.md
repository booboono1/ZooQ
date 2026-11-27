---
phase: 06-t3-page-layout-n
plan: 02
subsystem: page
tags: [glyphs, capitals, labels, units, ground-line, off-states, layout-n, mac-sink]

requires:
  - phase: 06-01
    provides: gen_glyphs.py with the BIG face, eq_page.h with the Sink template, EqCornerIn / EqPageIn, tests_page.cpp with the Mac sink
provides:
  - LABEL face (cap 9) and UNIT face (cap 7) in the generated eq_glyphs.h, from our own capital drawings
  - eq_page.h: EQ_KIND_NAMES, eq_kind_name, EqCorner, eq_corner, eq_paint_corner, the dashed ground line, EQ_SWITCHED_OFF
  - board N's rest frame whole, a band switched off by a hold and the effect switched off, drawn from our own glyphs
  - tests_page.cpp: C., P., A., G. and O. checks, previews rest, board, off-band, effect-off (each with an @2x twin)
affects: [06-03, 06-04, 06-05, phase-07]

actuals:
  tokens: 10300
  tasks: 2
  commits: 2
plan_head_before: 5fb8a2f53ad382fd70f5de9a1ce84b6899b3359b
plan_head_after: 2e0879591aee59d4cecc6aaa066f7278ede4cec1

tech-stack:
  added: []
  patterns:
    - "Small faces built from one shape function (rounded corners, per-face width table) and rasterised with the same cover rule as the BIG face"
    - "A corner is worked out into an EqCorner on the stack (field by field) and then painted: the model and the painting are separate"
    - "Every scene the tests paint goes through a palette and stray-pixel check (note_scene)"

key-files:
  created: []
  modified: [gen_glyphs.py, eq_glyphs.h, eq_page.h, tests_page.cpp]

key-decisions:
  - "LABEL_STROKE = 1.0 (a named parameter, asserted 0.4 to 1.0): the 9 px and 7 px capitals are full hairlines, the 30 px numerals stay at NUMERAL_STROKE 0.7"
  - "One shape function for all capitals and the five digits of the LABEL face, with the corner radius per face (2 px LABEL, 1 px UNIT) and a per-face width table (the one per-glyph adjustment: A, T, I, W, O, 1 in LABEL; I, W in UNIT)"
  - "'LOW SHELF' in LABEL is 72 px of ink wide (board: about 70); 'SWITCHED OFF' in UNIT is 80 px (ink columns 200..279, centred on 240)"
  - "An off corner (band off by a hold, or any corner while the effect is off) is drawn whole in #373D42 with the unit OFF; its numeral still follows hz; others_read never dims it further"
  - "SWITCHED OFF is painted in EQ_DIM_INK (#8A8A84) at baseline 212, replacing v7's bottom line; the ground line stays while the effect is off (defaults of ours, for Jonah at plan 04)"

requirements-completed: [PAGE-01, PAGE-02, PAGE-05]

coverage:
  - id: D1
    description: "Each corner shows its type label in the band's colour, the numeral in #ECECE6 and the grey unit, in our own capitals, at D-03's rows and edges"
    requirement: "PAGE-01"
    verification:
      - kind: unit
        ref: "clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests tests_page.cpp && /tmp/eq_page_tests (checks C., G.)"
        status: pass
    notes: "Mac only; nothing ran on the unit"
  - id: D2
    description: "No corner overlaps another, each stays in its quadrant and none enters x 128..351, y 90..159, for every kind each band offers at its narrowest and widest frequency"
    requirement: "PAGE-01"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests (check A., 40 scenes, 0 faults)"
        status: pass
    notes: "Mac only"
  - id: D3
    description: "Only the eight palette colours are handed to the sink and the rest of the screen stays 0"
    requirement: "PAGE-02"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests (check P., every scene painted in the run; 37 without the preview, 41 with it)"
        status: pass
    notes: "Whether it reads as OP-1 line art is Jonah's eye at plan 04 and the unit at plan 05; the base's stand-in page being black is assumed"
  - id: D4
    description: "A band switched off by a hold, and the whole effect switched off, are drawn as D-14 and D-15 say"
    requirement: "PAGE-05"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests (checks O.)"
        status: pass
    notes: "Mac only; that #373D42 reads as dimmed on the unit's screen is assumed and left to Jonah (plan 05)"
  - id: D5
    description: "The pack builds with the LABEL and UNIT tables and links only op1f_* names"
    requirement: "PAGE-01"
    verification:
      - kind: other
        ref: "pack_build.py build3 (scratchpad copy of recipe.json) and bfin-elf-objdump -t build/eq.cpp.o | grep UND"
        status: pass
    notes: "A build is not proof the unit works"
---

# Phase 6 Plan 02: Labels, units, ground line and the two off states Summary

**Board N's rest frame whole: type labels in the band's colour and grey units in our own 9 px and 7 px capitals, the dashed ground line, a band switched off by a hold and the effect switched off, all painted from cover masks through the Sink template.**

## What was built

- `gen_glyphs.py`: `LABEL_STROKE = 1.0` (asserted 0.4 to 1.0, separate from `NUMERAL_STROKE`). Our own stroke drawings, from straight segments and quarter arcs of rounded corners, never traced from any device font or picture, of the capitals A B C D E F G H I K L N O P Q S T W Z and the digits 1 2 3 4 6 (one `small_shape` function). Two faces: LABEL, cap 9 (space, A B C D E F G H I L N O P S T W, 1 2 3 4 6; corner radius 2; space advance 4) and UNIT, cap 7 (space, B C D E F H I K O Q S T W Z; corner radius 1; space advance 3). Proportional advance, gap 2 px in both. A per-face width table is the one place a glyph is adjusted (LABEL: A, T 6, I 4, W 10, O 6, 1 4 and the rest 5; UNIT: I 2, W 8 and the rest 4). Q's tail ends on the baseline row; every glyph keeps dy >= -cap and dy + h <= 0 (the generator's existing assert). The face comment in the header now names each face's own stroke constant. `eq_glyphs.h` was regenerated by running the generator (run twice: byte-identical, `cmp`); it now has 51 glyphs and 7145 cover bytes.
- `eq_page.h`: `EQ_KIND_NAMES[EQ_KINDS][11]` and `eq_kind_name` ("" for kind 0 and out of range); `struct EqCorner { label, label_ink, label_lit, numeral[8], numeral_ink, unit, unit_ink }`; `eq_corner` (filled field by field, no struct copy) and template `eq_paint_corner`; the ground line (`EQ_GROUND_Y` 160, `EQ_GROUND_LEFT` 128, `EQ_GROUND_RIGHT` 352, `EQ_DASH` 2, `EQ_DASH_STEP` 6, template `eq_paint_ground`: 38 dashes of 2 x 1 in #5A5A55, the last covering 350 and 351); `EQ_SWITCHED_OFF`; `eq_paint_page` now builds an `EqCorner` for each band, paints it, paints the ground line and, when `effect_off` is 1, paints SWITCHED OFF in the UNIT face centred on x 240 (`240 - ((ink_left + ink_right) >> 1)`, no division) at baseline 212 in #8A8A84. The off rule in `eq_corner`: `effect_off || in.off` makes label, numeral and unit #373D42 with the unit "OFF"; the numeral is still the heard value's text ("-" when not heard); `others_read` never dims an off corner. `others_read` is still 0 until plan 03; `label_lit` is 0 at rest.
- `tests_page.cpp`: `C.` (each corner's label, numeral and unit compared mask for mask, with colour, against the same text painted alone; label rows 25..33 / 143..151, unit rows 87..93 / 205..211, left edges 22, right edges 458; the ground line is exactly 38 boxes of 2 x 1 at y 160, x = 128 + 6k, and the page paints no other box), `A.` (four lines, one per band: each offered kind at its narrowest and widest frequency, the other corners at their widest label and numeral; 40 scenes, quadrant, no overlap, nothing in x 128..351 y 90..159), `G.` (every face's glyphs inside its cap rows, caps 9 and 7, every kind-name byte in LABEL, HZ KHZ DB Q OFF SWITCHED OFF in UNIT, LABEL's H with two peak columns over at least 7 of 9 rows, "LOW SHELF" 60 to 80 px, the table's highest cover the highest face peak), `O.` (seven lines), and `P.` (a palette and stray-pixel check run on every scene painted through `paint()`). The earlier N. and L. checks now look at the numeral rows only (`ink_of(band, part)`). Previews `rest`, `board`, `off-band`, `effect-off`, each with an `@2x` twin.

## What ran, and where (nothing ran on the unit)

All on the Mac, in this worktree:

- `python3.12 -I gen_glyphs.py` run twice: identical `eq_glyphs.h`.
- `clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests tests_page.cpp && /tmp/eq_page_tests`: every line PASS, "0 failure(s)" (98 PASS lines with the preview run).
- `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp`: exit 0.
- `clang++ -std=c++14 -O2 -Wall -o /tmp/eq_tests tests.cpp && /tmp/eq_tests`: "0 failure(s)" (the filters are untouched).
- Pack: `pack_build.py build3` against a scratchpad copy of `recipe.json` (its two source paths pointed at this worktree), output in the scratchpad: `eq.pack` **35472 bytes** ('eq' version 8, body 30808, zeroed 784; plan 01's was 31692, so the LABEL and UNIT faces and the new painting add 3780 bytes). Undefined symbols of `build/eq.cpp.o`: `op1f_log`, `op1f_paint_mask`, `op1f_paint_box`, `op1f_card_eq`, `op1f_riding`, `op1f_value_get`, `op1f_value_set`, `op1f_param_heard`, `op1f_param_set`: all `op1f_*`, `op1f_paint_mask` and `op1f_paint_box` present, no `memcpy` / `memset` / division / float routine, `op1f_paint_text` absent.
- `python3.12 -I tools/publish_check.py --forms-only` on the worktree: 0 refused, 62 passed, 0 not judged; answer 0.
- Previews written to the p6-preview folder of the session scratchpad and looked at as PNGs (board, off-band, effect-off): the board example reads as the board's rest frame (coloured labels, thin numerals, grey units, a dashed line at the bottom middle); the off-band picture has the blue corner dim with OFF; the effect-off picture has all corners dim with OFF and SWITCHED OFF at the bottom. That is a look at a Mac picture; it says nothing of the unit's screen.

Not run: anything on the unit. The page's frame cost, the colours on the unit's screen and whether #373D42 reads as dimmed there are not known (plan 05). The "C." and "O." checks compare against our own constants, so they show the code does what the plan says; they do not show the page looks right.

## Measured sizes

- LABEL face: cap 9, 22 glyphs; "LOW SHELF" is **72 px** of ink wide as drawn (the board's is about 70). Widest kind-name text in a corner: "HIGH SHELF"; left corners with their labels reach at most x 22 + about 76 and right corners at most 458 - about 76, well clear of x 128..351.
- UNIT face: cap 7, 15 glyphs; "SWITCHED OFF" is 80 px wide, ink columns 200..279, rows 205..211, centre 240.0.
- The pack is 35472 bytes.

## Deviations from Plan

### Auto-fixed issues

None needed under Rules 1 to 3. Points to know:

**1. [Note, work location] Built from a worktree copy of the recipe, output in the scratchpad.** As in plan 01, the pack build used a copy of `recipe.json` in the scratchpad with the two source paths pointed at this worktree, and wrote `eq.pack` to the scratchpad instead of `out/eq.pack` (so nothing untracked lands in the worktree and the primary checkout is not touched). `recipe.json` and `eq_card.s` are not changed by this plan.

**2. [Note, test change that follows from the new faces] The "G." check "highest cover byte of the table is the BIG peak" became "the highest face peak".** With LABEL and UNIT at 255 the table's highest byte is 255; the BIG peak stays 217 and "BIG peak below 255" still holds.

**3. [Note] Task 1 draws the rest frame with `eq_corner` ignoring `effect_off`; Task 2 adds the off rule.** The commits follow the plan's two tasks.

## Known Stubs

None that stop the plan's goal. `EqCorner.label_lit` is always 0 and `others_read` always 0 until plan 03 (readouts); nothing wrong is drawn meanwhile. No placeholder texts.

## Threat Flags

None. No new endpoint, auth path, file access or trust-boundary surface; the page paints through the base's paint calls only (`op1f_paint_mask`, `op1f_paint_box`).

## Defaults of ours to show Jonah (plan 04)

SWITCHED OFF in #8A8A84 on the bottom unit line; the ground line stays while the effect is off; the LABEL and UNIT capitals' shapes and widths.

## Issues Encountered

- The shell sandbox refused compound shell lines that name git; they were split. Unrelated to the plan.
- Importing `gen_glyphs.py` from a scratch script (to print the glyphs as text) left a `__pycache__` folder in the worktree once; it was removed before the first commit and never committed.

## Next Phase Readiness

Plan 03 (readouts) can fill `others_read` and `label_lit` in `eq_corner`, and add the off band's readout where the comment in `eq_corner` says. No build of version 8 has reached the unit; none should before plan 05.

## Self-Check: PASSED

Files found: gen_glyphs.py, eq_glyphs.h, eq_page.h, tests_page.cpp. Commits found in HEAD: 094875b, 2e08795. STATE.md and ROADMAP.md not modified.
