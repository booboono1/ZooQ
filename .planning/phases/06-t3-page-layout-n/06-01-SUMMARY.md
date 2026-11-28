---
phase: 06-t3-page-layout-n
plan: 01
subsystem: page
tags: [glyphs, cover-masks, op1f_paint_mask, layout-n, frequency-text, mac-sink, version-8]

requires:
  - phase: 05
    provides: eq.cpp with the plain 4-column page, hz_of, op1f_param_heard use, recipe version 7
provides:
  - gen_glyphs.py and the generated eq_glyphs.h (BIG face: digits, dot, plus, minus, space; cover masks from our own strokes)
  - eq_page.h: palette, layout constants, frequency text (D-05 to D-07), eq_text / eq_text_at, EqCornerIn / EqPageIn, eq_paint_page behind a Sink template
  - eq.cpp painting through PackSink (op1f_paint_mask / op1f_paint_box) with no call of the base's 5x7 text
  - tests_page.cpp: a Mac sink with the base's blend, T. L. G. N. checks, --preview writer
  - recipe.json version 8 (the whole phase's version) and the remade card
affects: [06-02, 06-03, 06-04, 06-05, phase-07]

actuals:
  tokens: 16300
  tasks: 3
  commits: 3
plan_head_before: 67f3ce766db126d1c14c84c9d6dbba234873c2bf
plan_head_after: 7e46866c3d9ce36f516dddc32e8836c0fcf4ae52

tech-stack:
  added: []
  patterns:
    - "Build-time cover masks from our own stroke definitions (lines and arcs), painted with op1f_paint_mask"
    - "Pure shared header painting through a Sink template: PackSink on the unit, MacSink with the base's blend on the Mac"
    - "Every non-template function in a shared header is static inline (an unused plain static fails -Werror)"

key-files:
  created: [gen_glyphs.py, eq_glyphs.h, eq_page.h, tests_page.cpp]
  modified: [eq.cpp, recipe.json, eq_card.s, CLAUDE.md, .planning/codebase/TESTING.md]

key-decisions:
  - "Glyphs are rasterised at build time into one cover table; one mechanism for every face, no per-pixel call on the unit"
  - "The numerals' weight is the named constant NUMERAL_STROKE = 0.7 in gen_glyphs.py (peak cover 217); changing that one line and running the generator is all a new weight takes"
  - "Digit design width 0.62 gives 19 px of ink with the middle column on a pixel centre, so a 0's arc extremes and the 1's stem are crisp single pixels at the peak"
  - "The dot is a point drawn as a small disc (DOT_STROKE 2.4), its cover capped at the face's peak so it matches the strokes"
  - "Build and card commands run against a worktree copy of recipe.json (sources by absolute path), see Notes"

requirements-completed: [PAGE-01, PAGE-03]

coverage:
  - id: D1
    description: "The four frequency numerals are painted from our own glyph masks (op1f_paint_mask), at x = 22 / 458 and rows 48..77 / 166..195"
    requirement: "PAGE-01"
    verification:
      - kind: unit
        ref: "clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests tests_page.cpp && /tmp/eq_page_tests (checks N.2, L.)"
        status: pass
    notes: "Mac only; nothing ran on the unit"
  - id: D2
    description: "Frequency text follows D-05 to D-07 for every step, shown from the heard value held to the band's range"
    requirement: "PAGE-03"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests (checks T., L. held range)"
        status: pass
    notes: "Mac only; paint() reading op1f_param_heard is by code reading and the pack build, not run on the unit"
  - id: D3
    description: "The pack builds as version 8 and links only op1f_* names, op1f_paint_mask in, op1f_paint_text out"
    requirement: "PAGE-01"
    verification:
      - kind: other
        ref: "pack_build.py build3 and bfin-elf-objdump -t build/eq.cpp.o | grep UND"
        status: pass
    notes: "A build is not proof the unit works"
---

# Phase 6 Plan 01: Frequency numerals of layout N from our own glyphs Summary

**The four frequency numerals of layout N, painted from cover masks of our own stroke drawings through a shared page header and a Sink template, with a Mac sink that blends as the base does; version 8 for the phase.**

## What was built

- `gen_glyphs.py` (new, python3.12 -I, standard library only). Our own stroke drawings for the BIG face: the digits 0 to 9, '.', '+', '-' and the space. Strokes are straight segments and arcs given by their extremes and angles (at most 10 degrees a segment), snapped to pixel centres, rasterised with `cover = clamp(W/2 + 0.5 - distance, 0, 1) * 255`, covers under `COVER_FLOOR = 8` dropped, each glyph trimmed to its ink box. It writes `eq_glyphs.h`. The shapes are our own geometric drawings, made from lines and arcs, not traced from any device font or picture (PAGE-01 says "drawn from lines": the masks are made from our own line and arc definitions). The research session's prototype was used as a reference for the approach only; the drawings here are new and the weight is lighter.
- `eq_glyphs.h` (generated, never edited by hand; running the generator twice leaves it byte-identical, checked with `cmp`).
- `eq_page.h` (new): `EQ_COLOUR` and the palette, the layout enum (22, 458, 240, 34, 78, 94, 118), `eq_corner_right` / `eq_corner_bottom`, `put_text` / `put_digits` / `put_int` and `EQ_STEP_RATIO` / `eq_hz_of` moved from eq.cpp unchanged in behaviour, `eq_hz_text`, `eq_glyph`, `eq_ink_left` / `eq_ink_right`, templates `eq_text`, `eq_text_at`, `EqCornerIn`, `EqPageIn`, template `eq_paint_page` (numerals only for now).
- `eq.cpp`: includes `eq_page.h`; the old 4-column paint, its centring helper, `hz_text`, `gain_text`, `KIND_NAMES`, `BELL_QS`, `SHELF_QS`, `RESONANCES`, `BAND`, `LIGHT_GREY`, `GREY`, `DARK_GREY`, the layout enum, `MIDDLES`, `STEP_RATIO`, `hz_of` and the three `put_*` helpers are gone or moved; `static_assert` that `EQ_COLOUR` equals `OP1F_COLOUR`; `PackSink`; a new `paint()` filling one `EqPageIn` field by field (no whole-struct copy or clear), reading `op1f_param_heard` for every band and holding the value to the band's range before `eq_hz_of` (D-08, as v7 did). The opening comment now says step 6.
- `tests_page.cpp` (new, Mac only): `MacSink` with the base's blend and a record of every call; N. (first settings: texts "101", "494", "2", "7.9" and their ink boxes; a dash alone for nothing heard), T. (text at the boundary steps and raw hertz, no letters, monotone, `eq_hz_of` within 1 Hz of 20 x 2^(s/24)), L. (narrowest and widest numeral of each band at the corner's edge and rows, out-of-range heard values held, one band unheard, no overlap of corners at the widest), G. (glyphs within the cap rows, the 1's crisp stem, the 0's arcs at the peak, peak below 255), P. (`--preview DIR` writes `rest.ppm` and `rest@2x.ppm`).
- `recipe.json` version 8, "about" begins "eq, step 6:", the blue range reads "30 to 494 Hz", one sentence on the page's corners; `eq_card.s` remade (version 8).
- `CLAUDE.md` and `.planning/codebase/TESTING.md`: the page test command, `--preview` (scratchpad only), the `gen_glyphs.py` command and the `NUMERAL_STROKE` note, `eq_glyphs.h` in the generated-files rule, the C++11 guard line.

## What ran, and where (nothing ran on the unit)

All on the Mac, in this worktree:

- `python3.12 -I gen_glyphs.py` run twice: byte-identical `eq_glyphs.h` (cmp). 14 glyphs, 5471 cover bytes.
- `clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests tests_page.cpp && /tmp/eq_page_tests`: every line PASS, "0 failure(s)" (63 lines with the preview run).
- `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp`: exit 0.
- Generator weights 0.4, 0.55 and 1.0 tried in a scratch copy: all checks hold except G.'s "peak below 255" at 1.0, as intended.
- `clang++ -std=c++14 -O2 -Wall -o /tmp/eq_tests tests.cpp && /tmp/eq_tests`: "0 failure(s)" (the filters are untouched).
- Pack: `pack_build.py build3` (gnu++11 `-Wall -Werror` of the base's toolchain) built `out/eq.pack`, 31692 bytes, "'eq' version 8". The undefined symbols of `build/eq.cpp.o` are `op1f_log`, `op1f_paint_mask`, `op1f_card_eq`, `op1f_riding`, `op1f_value_get`, `op1f_value_set`, `op1f_param_heard`, `op1f_param_set`: all `op1f_*`, `op1f_paint_mask` present, `op1f_paint_text` absent.
- `python3.12 -I tools/publish_check.py --forms-only` on the worktree: 0 refused, 61 passed, 1 not judged (the pack); answer 0.
- A preview was written to the scratchpad (`rest.ppm`, `rest@2x.ppm`) and looked at as a PNG: four hairline numerals ("101" top left, "2" top right, "494" bottom left, "7.9" bottom right) at the corners. That is a look at a Mac picture; it says nothing of the unit's screen.

Not run: anything on the unit. The audio path is untouched, and the page's frame cost, colours and look on the unit are not known (PAGE-06 and the v8 unit run are plan 05).

## Measured sizes

- BIG face, 30 px of ink (cap 30), peak cover 217 at NUMERAL_STROKE 0.7. Digits 0, 2, 4, 6, 7, 8, 9: 19 x 30 ink, advance 24. 3 and 5: 18 x 30, advance 24. 1: 7 x 30 (a stem and a short flag), advance 15. '.': 3 x 3, advance 8. '-': 13 x 1, advance 21. '+': 13 x 13, advance 21. Space: no ink, advance 12.
- Cover table `EQ_COVER`: 5471 bytes (one table, further faces append to it). `eq_glyphs.h` is 21.7 KB of source.
- Numerals' ink boxes: top rows 48..77, bottom rows 166..195; left ink starts at x = 22, right ink ends at 458 exclusive (457 last column). Widest numeral over the band ranges: "202" (67 px) and "10.2" (63 px).

## Deviations from Plan

### Auto-fixed issues

None needed fixing under Rules 1 to 3. Two points to know:

**1. [Note] Blue top is 494, not 495.** D-05's example says 495; the `hz_of` the unit has shown since v1 gives 494 at step 111 (as the plan also noted). Tests and the "about" text say 494.

**2. [Note, work location] Built from a worktree copy of the recipe.** The plan says to work in the main checkout because `recipe.json` names its sources by absolute path (`/Users/jonah/open-field-projects/zooq/...`). This ran in an isolated worktree and the instructions forbid touching the main checkout, so `pack_build.py build3` was run against a copy of `recipe.json` in the scratchpad with those two paths pointed at the worktree. The committed `recipe.json` still names `/Users/jonah/open-field-projects/zooq/eq.cpp` and `eq_card.s` (unchanged). The committed `eq_card.s` was made with the worktree's own `recipe.json`, so its first comment line names that worktree path ("Generated by tools/pack_build.py card from /Users/jonah/open-field-projects/zooq/.claude/worktrees/agent-a2b9568e870789817/recipe.json"). Nothing else in the card differs from what the standard command makes (the diff against v7 is that line and `10, 8`). After the merge, re-running the CLAUDE.md card command in the main checkout will make the comment name the main path; the orchestrator may want to do that.

## Known Stubs

None that stop the plan's goal. `EqPageIn.effect_off` and `EqCornerIn.kind/q/gain/off/readout` are filled by `paint()` but not yet painted: plan 02 (labels, units, off states, ground line) and plan 03 (readouts) read them. Nothing wrong is drawn meanwhile; there are no placeholder texts.

## Threat Flags

None. No new endpoint, auth path, file access or trust-boundary surface; the page paints through the base's paint calls only.

## Issues Encountered

- The shell sandbox refused compound git commands and anything naming `git` in one line with others; they were split. Unrelated to the plan.
- `python3.12 -I` run with a `sys.path` helper left a `__pycache__` folder in the worktree once; it was removed before the first commit and never committed.

## Next Phase Readiness

Plan 02 can add the LABEL and UNIT faces to `FACES` in `gen_glyphs.py` (the generator already loops over faces and shares one cover table), the labels, units, ground line and off states to `eq_paint_page`, and `LABEL_STROKE`. No build of version 8 has reached the unit; none should before plan 05.

## Self-Check: PASSED

Files found: gen_glyphs.py, eq_glyphs.h, eq_page.h, tests_page.cpp, eq.cpp, recipe.json, eq_card.s, CLAUDE.md, .planning/codebase/TESTING.md. Commits found in HEAD: d78fce9, f5d3bd1, 7e46866. STATE.md and ROADMAP.md not modified.
