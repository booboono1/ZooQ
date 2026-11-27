# Phase 6: T3 page (layout N) - Research

**Researched:** 2026-11-26
**Domain:** Painting a line-art page on an open-field effect page (Blackfin, display thread), with glyphs of our own
**Confidence:** MEDIUM-HIGH (interface and base source read; look checked on a Mac prototype; frame cost is modelled, not measured)

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

### Numerals and labels
- **D-01:** Numerals, type labels and units are all drawn by our own code: no `op1f_paint_text` (5×7 font) on the
  page. The labels and units use a small set of capital letters in the same style as the numerals, and only the
  letters the page needs.
- **D-02:** Hairline stroke, 1 px.
- **D-03:** Use board N's geometry exactly, on the 480×224 page. Left corners are left-aligned at x = 22 and right
  corners right-aligned at x = 458. The top row has its label, numeral and unit baselines at y = 34, 78 and 94; the
  bottom row at 152, 196 and 212. Numerals are about 42 px tall, labels about 12 px and units about 10 px. Corners:
  blue top left, grey top right, ochre bottom left, red bottom right.
- **D-04:** Colours, from the board. Numerals at rest: #ECECE6. Units: #5A5A55. Labels: the band colours (#7AA4CC,
  #C9A271, #B9BCAF, #FF5B3B). The other three numerals dim to #8A8A84 while one corner shows a readout. The band
  colours are accents only, on a black screen.

### Frequency text
- **D-05:** Below 1 kHz, whole hertz with the unit HZ: 30, 101, 495.
- **D-06:** From 1 kHz up, the numeral holds only digits and a dot, and the unit reads KHZ. There is no "k" in the
  numeral, unlike the board.
- **D-07:** kHz values have one decimal, and a ".0" is dropped: 1.98 → "2", 2.47 → "2.5", 12.2 → "12.2". Jonah
  accepted that the numeral's width jumps as the dot comes and goes.
- **D-08:** The numeral shows the heard value (`op1f_param_heard`, as today), so an LFO moves it.

### Readouts of gain, Q and type
- **D-09:** Gain (shift+turn): the corner's numeral becomes the signed gain, e.g. "+6.0", and the unit becomes DB.
  Both are in the band colour, as the board draws it. The other three numerals dim (D-04).
- **D-10:** Q (click): the numeral becomes the Q value ("0.5", "1", "2", "4", or the shelf values 0.5, 0.7, 1, 1.4)
  with the unit Q, in the band colour. On 12/24/36 dB/oct cuts, the resonance name (FLAT, MILD, STRONG, EXTREME)
  takes the numeral's place. On 6 dB/oct cuts it reads N/A.
- **D-11:** Type (press+turn): the corner's type label lights up, made brighter or marked, while the frequency stays
  as the numeral. The type name is the label itself.
- **D-12:** A readout stays 1.5 s after the last change to it, then the corner returns to the frequency. The frame
  function times it from `now->ms`.
- **D-13:** Types without gain (HP/LP cuts, notch, band-pass): shift+turn shows the remembered gain greyed out, and the
  gain **does not change**. This changes Phase 5's behaviour: today `take_gestures` changes the remembered gain on every
  type. Gain is still remembered for when the band gets a type with gain again. The change needs a new `version` in
  `recipe.json`.

### Off bands, effect off, centre
- **D-14:** A band switched off by a hold: the whole corner (label, numeral, unit) is dark grey (about #373D42, the
  `DARK_GREY` of today), and the unit line reads OFF. The frequency is still shown and still follows an LFO.
- **D-15:** The whole effect switched off (`OP1F_SHOWN_OFF`): every corner is drawn as an off band, and a small
  "SWITCHED OFF" in the same capitals stands in the centre. It replaces today's line at the bottom.
- **D-16:** The centre has only the board's dashed ground line now: from (128, 160) to (352, 160), #5A5A55, 1 px,
  dashes 2 on and 4 off. Phase 7 adds the animals on it.

### Claude's Discretion
- How the glyphs are drawn. Either soft-edged cover masks made at build time from our own stroke definitions (a
  generator like `gen_tables.py`) and painted with `op1f_paint_mask`, or strokes painted live with
  `op1f_paint_line`, width 1. Choose by look (on a Mac preview) and by frame cost. A 1 px square pen is crisp but
  jagged on diagonals and curves.
- Exactly how a label "lights up" for a type change (D-11): brighter colour, an underline, or both.
- Whether turning a band's frequency ends that corner's readout at once.
- The capital letters to draw. They follow from the labels: LOW SHELF, HIGH SHELF, BELL, NOTCH, BAND PASS, HP 6/12/24/36,
  LP 6/12/24/36, the units HZ, KHZ, DB, Q, OFF, N/A, the resonance names, and SWITCHED OFF. Plus the digits, ".", "+"
  and "-".

### Deferred Ideas (OUT OF SCOPE)
- Animals on the ground line, the whale drawn bigger while its gain changes (board N, gain frame), and metering:
  Phase 7.
- Opening the page from an `fx train` wagon: Phase 8.
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| PAGE-01 | Layout N: one corner per band, large thin numeral drawn from lines, small unit label | Geometry measured on the board (30 px digits, not 42); glyph masks made from our own stroke definitions; layout in a shared header so it can be tested and previewed |
| PAGE-02 | OP-1 line-art style, black screen, band colours as accents only | Colour audit test on the Mac sink; palette list below |
| PAGE-03 | Numerals show the heard value | Keep today's `op1f_param_heard` path; text formatter takes the step as input |
| PAGE-04 | Gain, Q, type readouts that dim afterwards; gain greyed on gainless kinds; Q n/a on 6 dB/oct | Readout state machine (1.5 s, wrap-safe), D-13 rule in `take_gestures`, text tables for every kind |
| PAGE-05 | A disabled band is drawn dimmed | Corner model with an off style; Mac test of colours and OFF unit |
| PAGE-06 | Frame time measured on the unit and logged; display stays responsive | `cards: 'eq' frame call` and `frame cost:` lines, baseline and thresholds below |
</phase_requirements>

## Summary

The base gives a pack five painting helpers on a 480×224 RGB565 canvas. The two that can draw our own hairline glyphs
are `op1f_paint_line` (a square pen, width 1 to 16, no anti-aliasing) and `op1f_paint_mask` (a block of cover bytes,
0 to 255, blended per colour part). I read the base's own source for both (`module/build_r6b_paint.cpp`). The result
that decides the glyph question: **`op1f_paint_line` makes one internal `box()` call for every pixel of the line**,
while **`op1f_paint_mask` skips zero-cover bytes without a store and makes no per-pixel call**. For a page of this
size (about 2,300 line pixels in about 600 segments, against about 3,000 non-zero mask pixels in about 50 masks) the
mask route should cost the same as or less than the line route, and it looks smoother on curves.

I prototyped both routes on the Mac (our own strokes for digits 0 to 9 and the capitals, painted with the base's exact
blend and Bresenham rules) and looked at the PNGs. Live 1 px lines show stair-steps on every digit curve at the 30 px
size; masks with strokes snapped to pixel centres show clean 1 px straight strokes and smooth curves. Small capitals
(7 to 9 px) read well either way. **Recommendation: all glyphs as build-time cover masks**, one mechanism, one table of
about 14 KB, one Mac preview path.

Three things in CONTEXT need the planner's attention. (1) D-03 says numerals are "about 42 px tall"; the board's
42 is the SVG `font-size`, and the digits on it are **30 px tall** (measured, below). Drawing 42 px digits would
collide with the labels. (2) The effect page is a stand-in that, until a pack calls `op1f_page_stand_in`, carries the
effect's name at the top; its exact place is not documented, so check it on the unit's first run. (3) The shared
code must compile under `-std=gnu++11 -Wall -Werror -ffreestanding` for the pack and under `-std=c++14` for the Mac
tests.

**Primary recommendation:** Add `gen_glyphs.py` (own stroke definitions, writes `eq_glyphs.h`), a pure shared header
`eq_page.h` (text, corner model, readout timer, layout, a `Sink` template), a Mac test and preview file
`tests_page.cpp`, and rewrite `paint` in `eq.cpp` to call it; give D-13 and the readout timer a place in
`take_gestures`; bump `recipe.json` to version 8.

## Architectural Responsibility Map

| Capability | Primary tier | Secondary tier | Rationale |
|------------|-------------|----------------|-----------|
| Glyph shapes (strokes to cover bytes) | Build time (`gen_glyphs.py`) | — | No float or library on the unit; the table is constant data like `eq_tables.h` |
| Text from values (Hz, kHz, gain, Q, names) | Display thread (frame function) | Mac tests (same header) | Pure integer code, no division; shared so tests can check it |
| Corner model (colours, dimming, off, readout choice) | Display thread (frame function) | Mac tests | Reads `keeps.mine`, `shown_how`, `op1f_param_heard`; no audio-thread data |
| Painting | Base (`op1f_paint_mask`, `op1f_paint_box`) | Display thread calls | Only from the pack's own frame function with this frame's canvas |
| Readout timer (D-12) | Display thread (`eq_frame`) | — | Needs `now->ms`; written and read by the frame function alone |
| Gain rule (D-13), readout triggers | Display thread (`take_gestures`) | Key thread counts only | The input function only counts; the frame function applies |
| Frame-time measurement (PAGE-06) | Base's log lines | Jonah on the unit | The base times every frame call and prints it by the pack's name |

## Standard Stack

No external packages. This phase uses the toolchain and headers already in use.

### Core
| Item | Version | Purpose | Why |
|------|---------|---------|-----|
| open-field `module/build_r6e_card.h` | checkout at `/Users/jonah/open-field` | `op1f_paint_mask`, `op1f_paint_box`, `Op1fFrame`, `OP1F_COLOUR` | The pack's only interface; the header wins over docs |
| `tools/pack_build.py` (`card`, `build3`) | same checkout | Build the pack | Existing path, unchanged |
| bfin-elf-g++ (open-xy toolchain) | present at `/Users/jonah/open-field/open-xy/local/toolchain/bin` [VERIFIED: ls] | Compile for the unit | Flags: `-mcpu=bf707 -O2 -std=gnu++11 -ffreestanding -fno-exceptions -fno-rtti ... -Wall -Werror -Wno-unused-variable` [VERIFIED: tools/module_build.py:30-35] |
| Python 3.12 (`python3.12 -I`) | 3.12.15 [VERIFIED: `python3.12 --version`] | `gen_glyphs.py` | Same as `gen_tables.py`; no third-party module (no PIL, no numpy on this Mac) |
| Apple clang 21 (`clang++`) | 21.0.0 [VERIFIED: `clang++ --version`] | Mac tests and preview | Existing test path |
| `sips` | macOS built-in | PPM to PNG for previews | Converts a P6 PPM to PNG [VERIFIED: ran it on a 2×2 file] |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Masks for every glyph | Live `op1f_paint_line` for small capitals | Crisper at 7 px, but about 600 line calls and about 2,300 per-pixel `box()` calls a frame; two code paths. Keep as the fallback if the unit's frame time is too high |
| 8-bit cover bytes | 4-bit cover, expanded into a static buffer per glyph | Halves the table (about 7 KB) for a few more instructions; only if table size matters. No pack size limit was found in the docs [ASSUMED] |
| `op1f_paint_text` for small letters | — | Forbidden by D-01 |

**Installation:** nothing to install. New files: `gen_glyphs.py`, `eq_glyphs.h` (generated), `eq_page.h`, `tests_page.cpp`.

## Package Legitimacy Audit

No external packages are installed in this phase. Nothing to audit.

**Packages removed due to [SLOP] verdict:** none
**Packages flagged as suspicious [SUS]:** none

## Paint interface (question 1)

All values below were read from the header this session.

- `Op1fFrame` [VERIFIED: module/build_r6e_card.h:434]:
  `struct Op1fFrame { unsigned bytes, frame, ms, mode, screen, shift, popup; const Op1fCard* page; unsigned disk; void* canvas; };   // 40 bytes at level 4`.
  `ms` is "Milliseconds since the base's first frame. It moves once a frame" [CITED: docs/base.md:132]. The EQ already checks `now->bytes >= FRAME_LEVEL_4` (40).
- Page state bits [VERIFIED: build_r6e_card.h:576]: `enum { OP1F_SHOWN_UP = 1, OP1F_SHOWN_OFF = 2, OP1F_SHOWN_COVERED = 4 };`
- Colour [VERIFIED: build_r6e_card.h:1202]:
  `#define OP1F_COLOUR(r, g, b) ((((unsigned)(r) & 0xf8u) << 8) | (((unsigned)(g) & 0xfcu) << 3) | (((unsigned)(b) & 0xffu) >> 3))`. It is RGB565: 5 bits red, 6 green, 5 blue. #5A5A55, #8A8A84 and #ECECE6 all stay distinct after the cut.
- Signatures [VERIFIED: build_r6e_card.h:1376, 1380, 1394]:
  - `extern "C" void op1f_paint_box(void* canvas, int x, int y, int w, int h, unsigned colour)`
  - `extern "C" void op1f_paint_line(void* canvas, int x0, int y0, int x1, int y1, int width, unsigned colour)` (width 1 to 16, square pen, both ends painted)
  - `extern "C" void op1f_paint_mask(void* canvas, int x, int y, int w, int h, const unsigned char* cover, int stride, unsigned colour)`
- Mask blend [VERIFIED: module/build_r6b_paint.cpp:194-202], per colour part:
  `weight += weight >> 7;` then `pr += ((red - pr) * weight) >> 8;` (same for green, blue). 255 gives the colour exactly, 0 leaves the pixel and is not stored. `w` and `h` must be 1 to `BLOCK_MOST = 480` (build_r6b_paint.cpp:51); a block is cut to the 480×224 picture, so x or y may be negative or run off.
- Line [VERIFIED: build_r6b_paint.cpp:120-135]: Bresenham; for each pixel it calls `box(to, x0 - back, y0 - back, width, width, colour)`, `back = (width - 1) >> 1`. So width 1 is one `box()` (cut test plus a fill loop) per pixel.
- Guards [CITED: docs/level-4.md "Painting"]: paint only from the pack's own frame function with this frame's `canvas`; a `canvas` of 0 paints nothing (and from base 38 is 0 while the base's own top page is up). The existing code already does `if (up && now->canvas != 0) paint(...)`.
- Canvas layout (irrelevant to the pack, relevant to cost) [VERIFIED: build_r6b_paint.cpp:18-20]: 480 columns of 256 pixels, column of x = 479 first, so a vertical run is contiguous in memory.
- No anti-aliasing exists in `op1f_paint_line`; the pen is a square [VERIFIED: header line comment "drawn with a square pen `width` pixels wide"].
- Limits [CITED: docs/level-4.md "Limits"]: line pen 1 to 16, block or cover up to 480 wide, picture 480×224 at 16 bits a pixel.

## Glyph decision (question 2)

### What I tried
I wrote a throwaway prototype in the scratchpad (not in the repository):
`/private/tmp/claude-501/-Users-jonah-open-field/920f95e7-79b0-4c24-9bb0-992c7d0f27a0/scratchpad/p6/proto.py`.
It holds our own stroke definitions for digits 0 to 9 (17 px ink, 30 px tall) and for the capitals at 7×9 and 6×7,
a software canvas that applies the base's exact mask blend and Bresenham rule, and a PNG writer. Outputs:
`.../p6/sheet_lines.png`, `.../p6/sheet_mask.png` (3× zoom of the glyphs) and `.../p6/page_lines.png`,
`.../p6/page_mask.png` (a mock of board N's four corners at 2×). I looked at all four.

### Findings
| Question | Lines (`op1f_paint_line`, width 1) | Masks (`op1f_paint_mask`) |
|----------|------------------------------------|---------------------------|
| Look, 30 px numerals | Bright and crisp, but stair-steps on every curve (0, 2, 3, 6, 8, 9) and on 7's diagonal | Smooth curves; straight strokes are still exactly 1 px at full colour if their centres sit on pixel centres; diagonals are a little dimmer |
| Look, 7 to 9 px capitals | Crisp | Equal to lines for straight strokes; slightly softer on diagonals and bowls. Acceptable |
| Segments or masks a frame | About 600 line calls: digits avg 26 segments (max 60 for 8 with my dense arcs), labels about 6, units about 6 per glyph | About 50 mask calls: 3.5 digits, 8 label letters, 3 unit letters, per corner |
| Pixels touched a frame (typical page, 4 corners) | About 2,300, each through its own `box()` call | About 3,000 stored (non-zero cover), about 9,700 cover bytes scanned |
| Table in the pack | Small: strokes only, about 3 KB | About 14 KB: BIG face 13 digits and signs plus 15 letters (F L A T M I D S R O N G E X and `/`) at about 18×30; LABEL face 27 glyphs at about 7×9; UNIT face 18 glyphs at about 6×7 [ASSUMED estimate from my prototype's cell sizes] |
| Mac preview | Bresenham sink | The same blend as the base (10 lines) |

### Cost model (estimate, not a measurement)
- Clock is 400 MHz [CITED: module/build_r4c_door.cpp:317, comment "units of 2^24 cycles at 400 MHz"]; the display's interval is 17,123 microseconds [CITED: module/build_r2_cost.cpp, header comment "the display's interval (17,123 microseconds)"], about 58 frames a second.
- Today's plain page costs about 1 ms of frame function on average [VERIFIED: CONTEXT.md log table, v7 row: "~1 ms avg, 0.7 ms least, 8.3 ms most with the page up"]. By my count it makes about 1,300 `box()` calls (one per lit font pixel) that store about 6,500 pixels. That is about 300 cycles per `box()` call.
- Lines: about 2,300 `box()` calls plus about 600 line setups: about 1.2 to 1.6 ms. Masks: about 3,000 read-modify-write pixels plus a scan of about 9,700 cover bytes plus about 50 call setups: about 0.6 to 1.0 ms. [ASSUMED: the per-pixel cycle counts are guesses calibrated on the one v7 figure. Treat as order of magnitude.]
- Both routes should land within 0.5× to 2× of today's page. Neither is a risk for a 17 ms frame. PAGE-06 exists to measure it.

### Recommendation
**Use cover masks for every glyph, generated at build time from stroke definitions in `gen_glyphs.py`.** Reasons: one
mechanism; lowest estimated frame cost because no per-pixel call; smoother numerals, which are what the eye lands
on; exact Mac preview because the base's blend is a ten-line formula. The generator must:
- define every glyph as polylines in pixel units (arcs sampled to short segments), our own geometric drawings, never traced from any device font (AGENTS.md rule 1; the stroke definitions are the "own drawings" the rules ask for);
- put the centre of every horizontal and vertical stroke on a pixel centre (x.5, y.5), so those strokes come out as one full-strength pixel row or column and not two half-strength ones;
- take coverage from distance to the nearest segment: `cover = clamp(width/2 + 0.5 - distance, 0, 1) * 255`; start with width 1.0 (D-02, "hairline 1 px") and let the preview decide 1.0 to 1.3;
- trim each glyph to its ink box and store `w`, `h`, the advance and the offset into one `const unsigned char` array;
- emit three faces (BIG digits and signs plus the 15 readout letters, LABEL, UNIT) with a 128-entry index per face, and a header line "Made by gen_glyphs.py: do not edit by hand" as `gen_tables.py` does.

**Fallback if the unit shows the page too slow** (PAGE-06 thresholds below): draw the LABEL and UNIT faces with
`op1f_paint_box` for horizontal and vertical strokes (one call for a whole stroke, far cheaper than `op1f_paint_line`)
and `op1f_paint_line` for diagonals, from the same stroke source. Do not build this now.

### Look to compare with the board
I rendered board N's first SVG on the Mac with `qlmanage -t` and measured the ink in the PNG (script
`.../p6/pngmeasure.py`, render `.../p6/board_n_rest.svg.png`). Verified on that render:
- "120" top left: ink rows y = 48.0 to 78.0, columns x = 26 to 89. **The digits are 30 px tall** and three digits plus spacing span about 63 px, so the digit advance is about 23 px and the ink about 18 px.
- "400" bottom left: ink rows y = 166 to 196. Same height.
- "LOW SHELF" label: ink rows y = 25.0 to 33.5, columns x = 23 to 93.5: **cap height about 9 px and the whole nine-character label about 70 px wide** (about 7.8 px a character, proportional).
- Units at 10 px: cap height about 7 px (computed, not measured).
- The render uses Helvetica Neue at the machine's available weight; the board asks for weight 300. The look is the target, the exact stem width is ours (hairline, D-02).

My first prototype used a fixed 10 px label advance; the board's labels are about 8 px a character, so the generator
should store a proportional advance per glyph (I narrow, W and M wide) and aim for "LOW SHELF" at about 70 px.

## How the examples paint (question 3)

- `examples/echo/echo.cpp:85-95` holds a 9×9 `static const u8 DOT_COVER[]` of soft-edged cover and paints it with `op1f_paint_mask(canvas, x - DOT_HALF, y - DOT_HALF, DOT, DOT, cover, DOT, LIGHT_GREY)` (line 465). It scales the cover into a stack buffer for brightness (lines 461-466). We need no scaling, so we pass the table pointer straight in.
- `examples/sketch/sketch.cpp:54-66` holds an 11×11 cross as cover; the page also repaints up to 256 `op1f_paint_line` calls a frame [CITED: docs/level-4.md "Painting"], so a few hundred line calls have run on a unit, though no time was logged for them.
- Dashed or ruled lines: `op1f_paint_box(canvas, x, y, w, 1, colour)` (echo.cpp:479-481, 498). Use it for the ground line: 38 boxes of 2×1 at x = 128 + 6k, k = 0..37, y = 160; the last dash covers x = 350 and 351, so the line ends at 352 as D-16 asks.
- Centring text: `x = middle - (width >> 1)`; no division. Right alignment: `x = 458 - total_width`.
- No example draws a numeral from its own glyphs. This phase is the first.

## Architecture Patterns

### System Architecture Diagram

```
 build time                           display thread, once a frame (eq_frame)
 ----------                           ---------------------------------------
 gen_glyphs.py                         read shown_where/shown_how, keeps.mine[where][band]
  (own strokes) --> eq_glyphs.h        op1f_param_heard(band) --> heard step --> hz_of --> Hz
                      |                take_holds / take_gestures(ms)
                      |                   |  gain/Q/type steps --> readout[b] = {what, until = ms + 1500}
                      |                   |  D-13: gain kept as is when the kind has none
                      v                   v
                 eq_page.h  <------ eq_corner(band, word, heard Hz, readout?, effect off?)
                 (pure, shared)         -> label text + colour, numeral text + colour, unit text + colour
                      |                   |
                      |                   v
                      |           for each corner: layout (left x=22 / right x=458, rows by baseline)
                      |                   |
                      |                   v
                      |           Sink::mask(canvas, x, y, w, h, cover, stride, colour)  per glyph
                      |           Sink::box (ground line dashes, type underline)
                      |                   |
        PackSink -----+--> op1f_paint_mask / op1f_paint_box  (the base, on the unit)
        MacSink  -----+--> software 480x224 RGB565, same blend --> PPM --> sips --> PNG (scratchpad)
```

### Recommended project structure
```
/Users/jonah/open-field-eq/
├── eq.cpp            # input, keeps, gestures (D-13, readout triggers), eq_frame; paint() calls eq_page.h
├── eq_page.h         # NEW, pure shared code: text, corner model, readout timer, layout, Sink template
├── eq_glyphs.h       # NEW, generated by gen_glyphs.py: faces, index, cover bytes
├── gen_glyphs.py     # NEW: our own stroke definitions -> eq_glyphs.h
├── tests_page.cpp    # NEW: Mac tests of text, model, layout, colours + `--preview <dir>` PPM writer
├── tests.cpp         # unchanged (filters, about 7 s)
└── recipe.json       # version 8, `about` updated
```

### Pattern 1: A `Sink` template, not function pointers
**What:** `eq_page.h` paints through `template <class S> void eq_paint(S& s, const EqPage& page)`, where `S` has
`mask(...)` and `box(...)`. `eq.cpp` passes a struct that forwards to `op1f_paint_mask` and `op1f_paint_box` with the
frame's canvas; `tests_page.cpp` passes one that blends into a Mac array.
**Why:** a pointer to an imported `op1f_` function is not how this pack links today; direct calls keep the
undefined-symbol list to `op1f_*` names (the existing check in CLAUDE.md). Templates cost nothing on the unit.
**Constraint:** `eq_page.h` must compile as `-std=gnu++11 -ffreestanding -Wall -Werror` and as `-std=c++14`. No
`constexpr` loops, no `<cstring>`, no `std::`. Every non-template helper in it is `static inline` (an unused plain
`static` function is a `-Werror` failure on the unit's compile; `-Wno-unused-variable` covers variables only).

### Pattern 2: A corner is data, then paint
**What:** one function turns (band, settings word, heard Hz, readout, effect-off) into
`struct EqCorner { const char* label; unsigned label_colour; char numeral[8]; const char* numeral_word; unsigned numeral_colour; const char* unit; unsigned unit_colour; u32 label_lit; }`.
Painting reads the struct. Colour and text rules (D-04, D-09 to D-15) then live in one testable function.

Colour table (all from D-04 and D-14; the three bold ones are new constants):
| Use | Colour |
|-----|--------|
| Numeral at rest | **#ECECE6** |
| Unit at rest, ground line dashes | **#5A5A55** |
| Numeral of a corner that has no readout while another corner has one | **#8A8A84** |
| Label | the band colour from `BAND[]` (already #7AA4CC, #C9A271, #B9BCAF, #FF5B3B in `eq.cpp:472-473` [VERIFIED: read]) |
| Readout numeral and unit (gain, Q) | the band colour |
| Off band (label, numeral, unit) and effect off | `DARK_GREY` = `OP1F_COLOUR(0x37, 0x3d, 0x42)` (`eq.cpp:476`) |
| Greyed gain (D-13) | recommend #5A5A55 [ASSUMED, Claude's choice] |

### Pattern 3: Readout state in the frame function's own struct
Add to `keeps`: `u32 read_what[BANDS], read_until[BANDS], read_where;`. `take_gestures(p, ms)` sets
`read_what[b]` to GAIN, Q or TYPE and `read_until[b] = ms + 1500` (D-12). The page asks
`what && (int)(ms - until) < 0`. The signed difference is wrap-safe. Clear all four when the page is not up or
`where` changes.

### Anti-patterns to avoid
- **Calling `op1f_paint_text`** anywhere on the page (D-01). After the change `op1f_paint_text` must not appear in the undefined-symbol list; that is an easy check (`bfin-elf-objdump -t build/eq.cpp.o | grep UND`).
- **Writing the file when D-13 leaves the word unchanged.** Today any gesture sets `keeps.to_write`. With D-13 a shift+turn on a notch changes nothing; compare the new word with the old and set `to_write` only if they differ.
- **Using the kind before the change for D-13.** Use the kind after this frame's press+turn is applied (`t`), since that is what the band will be.
- **Putting the readout timer in the input function.** It has no clock and may be on the key thread; the frame function owns it (CLAUDE.md, level 4).
- **Painting into the reserved centre.** Phase 7 needs x = 128..352, y about 90..160 (the animals on board N sit at x about 154 to 356, y about 96 to 160 [VERIFIED: computed from the transforms in EqN.dc.html]). Phase 6 paints only the ground line there.

## Layout (questions 1 and 4, geometry)

From D-03 and the measurement above. Cell tops are baseline minus ink height.

| Row | Label baseline / top (cap 9) | Numeral baseline / top (30 tall) | Unit baseline / top (cap 7) |
|-----|------------------------------|----------------------------------|-----------------------------|
| Top (blue left, grey right) | 34 / 25 | 78 / 48 | 94 / 87 |
| Bottom (ochre left, red right) | 152 / 143 | 196 / 166 | 212 / 205 |

- Left corners start at x = 22; right corners end at x = 458 (ink edges, so the generator must trim side space).
- Ground line y = 160 is between the labels (143..151) and the bottom numerals (166..195), and runs x = 128..351. Left bottom text ends by about x = 22 + 149 (the widest, "EXTREME", at numeral size), right starts at about x = 458 - 149 = 309; no corner touches the line's rows.
- "SWITCHED OFF" (D-15): centred on x = 240, UNIT face, baseline at y = 212 (the bottom units line). Width about 12 × 8 = 96 px, which fits between the bottom corners (they end at about x = 105 and start at about x = 375 for a typical numeral). It is below the ground line and the reserved animal area. [ASSUMED placement, Claude's choice.]
- Numeral widths: digit advance 23, ink 18; dot advance about 8; "12.2" is about 69 px.

## Don't Hand-Roll

| Problem | Don't build | Use instead | Why |
|---------|-------------|-------------|-----|
| Anti-aliased glyphs at run time | A rasteriser on the unit | Build-time masks and `op1f_paint_mask` | No float on the display path is wanted; the base blends exactly |
| PNG encoder in C++ for the preview | zlib clone | Write a P6 PPM and run `sips -s format png` | Verified to work here; a pure-Python PNG writer is also in the prototype if needed |
| Division for digits | `/` and `%` | `put_digits` (subtract-by-table) already in `eq.cpp`, and the `tenths`/`whole` loops in `hz_text` | The pack links no runtime library; `__divsi3` would be an undefined symbol |
| A second hz table | A new 232-entry frequency table | `hz_of` and `STEP_RATIO` in `eq.cpp` | Already tested on the unit |
| Page-hold machinery | `op1f_page_hold`, `op1f_paint_copy` | Nothing in this phase | The page repaints in full each frame at an estimated 1 ms; hold only becomes interesting if Phase 7's animals push the cost [CITED: docs/held-page.md] |

## Existing code to change (question 4)

Read `eq.cpp` (620 lines) in full this session.

| Item (eq.cpp) | Lines | Change |
|---------------|-------|--------|
| `paint_centred`, `paint`, `FREQ_Y`, `FREQ_SCALE`, `UNIT_Y`, `KIND_Y`, `GAIN_Y`, `Q_Y`, `OFF_Y`, `SMALL`, `SWITCHED_Y`, `SWITCHED_SCALE`, `MIDDLES` | 477-479, 531-560 | Remove; new `paint` builds four `EqCorner`s and calls `eq_paint` |
| `LIGHT_GREY`, `GREY` | 474-475 | Unused after the change; remove. Keep `DARK_GREY`. Add `#ECECE6`, `#5A5A55`, `#8A8A84` |
| `hz_text` | 493-511 | Move to `eq_page.h` as a pure function; return the numeral and the unit (`HZ`/`KHZ`, capitals). New rule D-07: after `tenths` is found, if the tenth is 0 print the whole number only. Check the 15.8 kHz top (step 231 gives 15,786 Hz) and 995..999 Hz stay "995..999 HZ" (D-05) |
| `gain_text` | 513-523 | Move and change: always one decimal (`+6.0`, `-12.0`), `0.0` at zero without a sign [ASSUMED: zero shown as `0.0`, ask in Open Questions], no "db" suffix (the unit is drawn separately as `DB`) |
| `KIND_NAMES` | 525-526 | Rewrite as capitals for the LABEL face: `HP 6`, `HP 12`, `HP 24`, `HP 36`, `LP 6` ... `LOW SHELF`, `HIGH SHELF`, `BELL`, `NOTCH`, `BAND PASS`. Index 0 `off` is kind EQ_OFF, never shown |
| `BELL_QS`, `SHELF_QS` | 527-528 | Drop the "q " prefix: `0.5`, `1`, `2`, `4` and `0.5`, `0.7`, `1`, `1.4`; unit `Q` |
| `RESONANCES` | 529 | `FLAT`, `MILD`, `STRONG`, `EXTREME`; 6 dB/oct reads `N/A`. Existing test for 6 dB/oct is `(kind - 1u) & 3u` zero for kinds 1 and 5 (HP6, LP6) |
| `put_digits`, `put_text`, `put_int` | 322-341 | Used by `text_kept` too. Move to `eq_page.h` (static inline) so tests reach them, or copy; moving is cleaner |
| `take_holds` | 410-429 | Unchanged |
| `take_gestures(u32 p)` | 432-460 | Add `u32 ms` parameter. For each band with `gain != 0`, `kind != 0` or `clicks != 0` set the readout (GAIN, TYPE, Q; if two happen in one frame the last one in the order gain, Q, type wins, or the most recent by the input order, which the input function cannot tell; choose the order and test it). Apply D-13 (below). On `reset` clear the band's readout |
| `eq_frame` | 592-620 | Pass `now->ms` to `take_gestures`; clear readouts when `!(up && ready)` or `where` changed; `if (up && now->canvas != 0) paint(now->canvas, where, how, now->ms)` |
| `say_page`, `say_cost` | 565-589 | Unchanged |
| `recipe.json` | `version` 7, `about` | Version 8; update `about` for step 6 and D-13 |
| `tests.cpp` | — | Unchanged; page tests go in the new `tests_page.cpp` so the 7 s filter suite is not slowed |
| `gen_tables.py` | — | Unchanged; `gen_glyphs.py` follows its pattern (own file writes `eq_*.h` beside itself, `main()` prints what it wrote) |

### D-13 in `take_gestures`
```cpp
// after t (the kind's place after press+turn) is known:
u32 kind_now = (u32)OFFERS[b][t < OFFERED[b] ? t : 0u];
u32 g = eq_has_gain(kind_now) ? held((int)w_gain(w) + gain, 0, GAIN_MOST) : w_gain(w);
u32 next = word_of(t, q, g, w_off(w));
if (next != w) { keeps.mine[p][b] = next; words[p][b] = next; keeps.to_write |= 1u << p; }
```
with `eq_has_gain(k)` true for `EQ_BELL`, `EQ_LSHELF`, `EQ_HSHELF`. `steps_of` has already consumed the knob steps, so a
gainless kind leaves no pending debt. The existing log line stays; it should say the gain that was kept.
Kind numbers [VERIFIED: eq_filter.h:201-202]: `enum { EQ_OFF = 0, EQ_HP6 = 1, EQ_HP12 = 2, EQ_HP24 = 3, EQ_HP36 = 4, EQ_LP6 = 5, EQ_LP12 = 6, EQ_LP24 = 7, EQ_LP36 = 8, EQ_LSHELF = 9, EQ_HSHELF = 10, EQ_BELL = 11, EQ_NOTCH = 12, EQ_BPASS = 13, EQ_KINDS = 14 };`

### Which gesture sets which readout
- shift+turn (`gain != 0`): GAIN. Greyed when the band's kind has no gain.
- click (`clicks != 0`): Q.
- press+turn (`kind != 0`): TYPE (label lit; numeral stays the frequency).
- shift+click (`reset`): clear the band's readout (recommended; its frequency also went back).
- hold on/off: no readout (the corner's dark style is the feedback).
- Turning the frequency ends that corner's readout at once (Claude's discretion, recommended): compare `op1f_param_get` (the value as set, not heard, so an LFO does not end it) with the last seen value, one call a band a frame. Signature [VERIFIED: build_r6e_card.h:1493]: `extern "C" int op1f_param_get(const Op1fCard* card, unsigned ask, unsigned place, unsigned index, int* out)`. After a `shift+click` reset, update the stored value from the `op1f_param_set` it made so the reset does not look like a turn.

### Label lit (D-11, discretion)
Recommend: while a TYPE readout runs, draw the label in #ECECE6 and add a 1 px underline in the band colour, two rows
below the baseline, as wide as the label (`op1f_paint_box(x, 36, label_width, 1, band)` for the top row, 154 for the
bottom). Colour identity stays on the underline and the label is brighter than at rest. [ASSUMED, Claude's choice.]

### Effect off, off band, readouts together
- Effect off (`how & OP1F_SHOWN_OFF`): every corner in the off style, readouts suppressed, "SWITCHED OFF" drawn (D-15).
- Off band with a readout (owner turns gain of an off band): recommend the readout wins and shows in the band colour; the corner returns to the dark style when it ends [ASSUMED, ask if you want otherwise].
- Two corners with readouts at once: each shows its own; every corner without one dims its numeral (D-04).

## Common Pitfalls

### Pitfall 1: Numerals 42 px tall
**What goes wrong:** D-03's "about 42 px tall" read literally puts the top row numeral at y = 36..77, with the label's baseline at 34, and in the bottom row at y = 154..195, across the label (143..151) and the ground line (y = 160).
**Why:** 42 is the SVG `font-size`; digits are 30 px tall (measured: ink rows 48.0 to 78.0).
**How to avoid:** design digits 30 px tall, about 18 px ink and 23 px advance. Confirm with Jonah (Open Question 1).
**Warning signs:** a preview PNG where the numeral touches the label.

### Pitfall 2: Unused static function under `-Werror`
**What goes wrong:** the unit's compile fails ("defined but not used") on a helper in `eq_page.h` that only the tests use.
**How to avoid:** mark every helper `static inline`, or put test-only code in `tests_page.cpp`.

### Pitfall 3: C++14 in a shared header
**What goes wrong:** the tests compile with `-std=c++14` (CLAUDE.md) and pass, the pack compiles with `-std=gnu++11` and fails.
**How to avoid:** no `constexpr` with loops, no digit separators, no `auto` return types, no generic lambdas in `eq_page.h` or `eq_glyphs.h`. Run the Mac tests once with `-std=c++11 -Wall -Werror` as a cheap guard.

### Pitfall 4: Half-strength strokes
**What goes wrong:** a vertical hairline centred on a pixel edge becomes two grey columns; the numerals look blurry and uneven.
**How to avoid:** snap stroke centres to x.5 and y.5 in the generator; check one glyph's cover bytes in a test (a straight vertical stroke has one column of 255).

### Pitfall 5: Right-aligned text width
**What goes wrong:** with proportional advances a right corner drifts by the glyph side space.
**How to avoid:** compute the total as the sum of advances minus the last glyph's trailing gap, using ink widths; test that the last ink column is exactly x = 457 (right ink edge at 458 exclusive) and the first ink column of a left corner is x = 22.

### Pitfall 6: Readout timer and `ms`
**What goes wrong:** `ms` is a 32-bit count that wraps after 49 days; an unsigned compare `ms < until` then fails once.
**How to avoid:** `(int)(ms - until) < 0`. Test with `until` near 0xFFFFFFFF.

### Pitfall 7: Readouts surviving a page change
**What goes wrong:** leave T3, come back 5 s later, and a stale gain readout shows.
**How to avoid:** clear all four when the page is not up or `where` changed; the timer already expires after 1.5 s, but `ms` keeps running, so a comparison alone is enough, and clearing keeps the state honest.

### Pitfall 8: Spurious kept-file writes
See Anti-patterns: D-13 must not set `to_write` when nothing changed, or each shift+turn on a notch writes the member.

### Pitfall 9: The stand-in's title
Until a pack calls `op1f_page_stand_in`, "the base's blank page stands in with the ask's name on it" [CITED: build_r6e_card.h, the comment above `op1f_page_stand_in`; docs/level-8.md:176 "with your effect's name at the top"]. The EQ never calls it. Its position and size are not documented. A centred short name ("eq") above y = 25 would not touch the top labels, but this is **not verified**. See Open Questions 2.

### Pitfall 10: Counting the log lines
`GESTURES_SAID_MOST` is 64 and ran out on a single shift+turn in an earlier run (CONTEXT.md, v4 row). Do not add a per-frame or per-readout log line without a cap. The existing gesture line already says every change.

## Code Examples

### Mask blend for the Mac sink (exact copy of the base's rule)
```cpp
// Source: /Users/jonah/open-field/module/build_r6b_paint.cpp:194-202 (read this session)
static void sink_mask(unsigned short* pic, int x, int y, int w, int h, const unsigned char* cover, int stride, unsigned colour) {
    int red = (colour >> 11) & 0x1f, green = (colour >> 5) & 0x3f, blue = colour & 0x1f;
    for (int c = 0; c < w; ++c)
        for (int r = 0; r < h; ++r) {
            int px = x + c, py = y + r;
            if (px < 0 || py < 0 || px >= 480 || py >= 224) continue;
            int weight = cover[c + r * stride];
            if (weight == 0) continue;
            weight += weight >> 7;
            unsigned short& p = pic[py * 480 + px];
            int pr = p >> 11, pg = (p >> 5) & 0x3f, pb = p & 0x1f;
            pr += ((red - pr) * weight) >> 8;
            pg += ((green - pg) * weight) >> 8;
            pb += ((blue - pb) * weight) >> 8;
            p = (unsigned short)((pr << 11) | (pg << 5) | pb);
        }
}
```

### Painting a string from a face (pack side)
```cpp
// A face is generated: glyph index per character, then w, h, advance, offset into EQ_COVER.
template <class S> static int eq_text(S& s, const EqFace& f, const char* t, int x, int top, unsigned colour) {
    for (; *t; ++t) {
        const EqGlyph* g = eq_glyph(f, *t);          // 0 for a space: only the advance
        if (g && g->w) s.mask(x + g->dx, top + g->dy, g->w, g->h, EQ_COVER + g->at, g->w, colour);
        x += g ? g->adv : f.space;
    }
    return x;
}
struct PackSink {
    void* canvas;
    void mask(int x, int y, int w, int h, const unsigned char* c, int stride, unsigned col) { op1f_paint_mask(canvas, x, y, w, h, c, stride, col); }
    void box(int x, int y, int w, int h, unsigned col) { op1f_paint_box(canvas, x, y, w, h, col); }
};
```

### Dashed ground line (D-16)
```cpp
for (int x = 128; x < 352; x += 6) s.box(x, 160, 2, 1, GREY_5A);   // 38 dashes; the last covers 350 and 351
```

## State of the Art

| Old approach | Current approach | Impact |
|--------------|------------------|--------|
| v7: `op1f_paint_text` columns, lower case, "q 1", "+3.5db" | Layout N with own glyphs (this phase) | D-01 forbids the base font |
| v7: gain changes on every kind | Gain changes only on bell and shelves (D-13) | Behaviour change: new recipe version |

**Deprecated/outdated:** the spec doc's page description is older than CONTEXT.md; CONTEXT.md wins.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | Jonah's "about 42 px tall" means the board's font size, i.e. 30 px digits | Layout, Pitfall 1 | If he really wants 42 px digits the layout of D-03 cannot hold; ask |
| A2 | Mask route is cheaper than the line route (cycle figures are modelled from one v7 number) | Glyph decision | The unit's log may show otherwise; fallback described; no plan step depends on the figures |
| A3 | A table of about 14 KB is acceptable (no pack size limit found in docs) | Standard Stack | A limit would force 4-bit cover |
| A4 | The base's blank stand-in page shows the effect's name at the top and not over the corners | Pitfall 9 | Collision with the top labels; fix needs a document of our own |
| A5 | `0.0` for zero gain, no sign | Existing code | Taste |
| A6 | Greyed gain in #5A5A55; lit label = #ECECE6 plus underline; "SWITCHED OFF" at baseline 212 in UNIT face; readout wins over the off style | Pattern 2, Layout | Taste; cheap to change |
| A7 | The deployed `base.pack` paints as `module/build_r6b_paint.cpp` says | Paint interface | The header is authoritative; the source is the base's own and was last read at the checkout's commit |
| A8 | Thresholds for PAGE-06 (below) | Validation | Proposals, not requirements from Jonah |
| A9 | Arithmetic right shift of negative ints on the Mac equals the Blackfin's in the blend | Code Examples | A one-pixel colour difference in a preview; no effect on the unit |

## Open Questions

1. **Numeral height: 42 or 30 px?**
   - What we know: the board's SVG uses `font-size="42"`; measured digit ink is 30 px; baselines in D-03 fit only 30 px.
   - What's unclear: whether "about 42 px tall" was meant literally.
   - Recommendation: plan for 30 px; list as an item to confirm in the first preview Jonah sees.

2. **The stand-in's title.**
   - What we know: the base paints the effect's name on the blank page until `op1f_page_stand_in` is called.
   - What's unclear: where and how big; whether it touches layout N's top corners.
   - Recommendation: do nothing in code. In the first unit run of v8 ask Jonah whether a name shows at the top and if it touches anything. If it does, the only fix is a picture document of our own (`pictures: true` in the recipe plus an SVG): a bigger change, make it a follow-up.

3. **Resonance words at numeral size.**
   - D-10 says the word "takes the numeral's place". At 30 px cap and 23 px advance "EXTREME" is about 149 px wide; it fits a corner row. It needs 15 more big letters (about 6 to 7 KB).
   - Recommendation: numeral size, for the look the board's own large type words have (the P board writes a type name at 30 px). If table size or look disappoints, use a medium face (cap 16).

4. **Small taste items** (A5, A6): zero gain text, greyed gain colour, lit label style, "SWITCHED OFF" position, readout over an off band, shift+click clearing the readout, frequency turn ending a readout. Recommended defaults are in the text above; the planner may fix them as defaults and let Jonah judge on the preview.

5. **Requirement wording.** PAGE-01 says numerals "drawn from lines". The masks are made from our own line (stroke) definitions, so the shapes are, but they are painted as cover. Say so in the plan and the verification note.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| bfin toolchain (`bfin-elf-g++`, `-objdump`) | Pack build and symbol/stack checks | yes | open-xy, at `/Users/jonah/open-field/open-xy/local/toolchain/bin` | none needed |
| `python3.12` | `gen_glyphs.py`, `pack_build.py`, `publish_check.py` | yes | 3.12.15 | — |
| `clang++` | Mac tests and preview | yes | Apple clang 21.0.0 | — |
| `sips` | PPM to PNG for the preview | yes | macOS built-in (PPM conversion run here) | pure-Python PNG writer from the prototype |
| `qlmanage` | Rendering the board's SVG for measuring | yes | macOS built-in | not needed for the build |
| PIL, numpy | — | no | — | Not needed; the generator uses plain Python maths |
| The unit | PAGE-06 and the look | Jonah only | OS 1.7.3 | — (never touched by an assistant) |

**Missing dependencies with no fallback:** none.

## Validation Architecture

### Test Framework
| Property | Value |
|----------|-------|
| Framework | Plain C++ programs with `verdict()`-style checks (as `tests.cpp`); no external framework |
| Config file | none |
| Quick run command | `clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests /Users/jonah/open-field-eq/tests_page.cpp && /tmp/eq_page_tests` (under a second, no unit) |
| Preview command | `/tmp/eq_page_tests --preview <scratchpad dir>` writes `*.ppm`; then `sips -s format png X.ppm --out X.png` |
| Full suite command | the four commands in CLAUDE.md (card, pack build, `tests.cpp`, `publish_check --forms-only`) plus the quick run above |
| Compile guard | `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp` once, since the pack uses `gnu++11` |

### Phase Requirements → Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| PAGE-01 | Four corners where D-03 puts them: label, numeral and unit ink rows (25/48/87 top, 143/166/205 bottom), first ink column 22 on the left, last ink column 457 on the right, nothing outside its corner, nothing in x 128..351, y 90..159 | unit (Mac sink, bounding boxes) | `/tmp/eq_page_tests` | ❌ Wave 0 |
| PAGE-01 | Every character that any text can need exists in its face (all `KIND_NAMES`, Q texts, resonance words, units, "SWITCHED OFF", every `hz_of` step 14..231, every gain 0..48) | unit | same | ❌ Wave 0 |
| PAGE-01 | Look matches board N | preview PNG, Jonah's eyes | `--preview` then `sips` | ❌ Wave 0 |
| PAGE-02 | Only palette colours are painted: {ECECE6, 5A5A55, 8A8A84, DARK_GREY, the four band colours}; background stays 0 | unit (record colours in the sink) | same | ❌ Wave 0 |
| PAGE-03 | A different heard step gives a different numeral; text for step s equals `hz_text(hz_of(s))`; the code path still uses `op1f_param_heard` | unit; unit's LFO check is Jonah's | same; unit: Jonah assigns an LFO to a band | ❌ Wave 0 |
| PAGE-04 | Hz text: 30, 101, 495, 999, "1", "1.5", "2" (1.98 kHz), "2.5", "12.2", "15.8"; units HZ/KHZ; no "k" in a numeral | unit | same | ❌ Wave 0 |
| PAGE-04 | Gain text for all 49 gains (`+6.0`, `-12.0`, `0.0`); Q text for every kind and preset; N/A on HP6 and LP6; resonance words on 12/24/36 | unit | same | ❌ Wave 0 |
| PAGE-04 | Readout timer: shown for 1500 ms after the last change, gone at 1500, extended by a new change, wrap-safe near 0xFFFFFFFF, cleared on page change | unit | same | ❌ Wave 0 |
| PAGE-04 | D-13: shift+turn on notch, band-pass, HP and LP leaves the word unchanged and does not request a write; on bell and shelves changes gain, clamped 0..48 | unit on the extracted pure helper `eq_has_gain` and a mirror of the gesture step | same | ❌ Wave 0 |
| PAGE-04 | Dimming: while one corner has a readout the other three numerals are #8A8A84; gain on a gainless kind is greyed | unit (colour of each numeral) | same | ❌ Wave 0 |
| PAGE-05 | An off band: label, numeral, unit all DARK_GREY, unit text OFF; effect off: all four corners so, "SWITCHED OFF" present, readouts suppressed | unit | same | ❌ Wave 0 |
| PAGE-04/05 | Feel on the unit: readout appears and fades, off band dims, effect off | Jonah's eyes on the unit | manual | manual only (device display) |
| PAGE-06 | Frame time and responsiveness | unit log | see below | manual only (needs the unit) |

### PAGE-06: the measurement
Jonah copies `out/eq.pack` himself and sends a log zip from `~/Downloads`. Unzip it into the scratchpad (never a
repository; MEMORY: unit log handling) and quote only the lines below. A short session with the page up on a synth
slot: turn frequencies, shift+turn, click, press+turn, hold, shift+click, plus the effect switched off and on.
- `cards: 'eq' frame call: 256 calls, N us in all, X least, Y most` [CITED: docs/base.md:145]. Average = N / 256. The base times every call and "what is timed includes what a thread of higher priority took meanwhile".
- `frame cost: screen ..., a/b/c frames at 1/2/3 intervals: work L/M/H us (tick ..., draw ..., ours ...), a frame every ...` [VERIFIED: module/build_r2_cost.cpp:155]. The display interval is 17,123 us; frames at 1 interval are good, frames at 2 or 3 intervals are dropped frames. `ours` is every pack's frame work together.
- No `paint: 'eq' painted ... refused` line (it only appears when a call was refused) [CITED: docs/level-4.md "The lines the base writes"].
- Baseline to compare with: v7, page up, about 1 ms average, 0.7 ms least, 8.3 ms most (CONTEXT.md). The 8.3 ms most is likely other work on the unit, since v6 saw the same; look at the average and at how many frames sat at 1 interval.
- **Proposed thresholds** [ASSUMED]: eq frame call average at most 2 ms; at least 99% of frames at 1 interval in the `frame cost:` line for the page's screen; no `paint:` refusals. If the average goes over 2 ms, apply the fallback in the glyph section for the small faces, then measure again.
- Also check `effect: 'eq' this period` (audio side) did not change: this phase touches no audio code, so the cycles should match v7 (most 62,818 / average 25,904 to 26,423 in the v7 row for the same settings).

### Sampling Rate
- **Per task commit:** the quick run (`tests_page.cpp`), under a second.
- **Per wave merge:** quick run, `tests.cpp` (7 s), the card and pack build, and `publish_check --forms-only`.
- **Phase gate:** all of that green, the preview PNGs shown to Jonah, then the unit run for PAGE-06 and the eyes checks, before `/gsd-verify-work`.

### Wave 0 Gaps
- [ ] `gen_glyphs.py` and `eq_glyphs.h` (generated), with a check that regenerating gives the same file
- [ ] `eq_page.h` (pure shared code) and `tests_page.cpp` (tests and `--preview`)
- [ ] CLAUDE.md and `.planning/codebase/TESTING.md`: add the page test command (the `tests.cpp` line stays)
- [ ] Build checks after each pack build: `bfin-elf-objdump -t build/eq.cpp.o | grep UND` lists only `op1f_*` names and now includes `op1f_paint_mask`, `op1f_paint_box` and not `op1f_paint_text`; stack figures unchanged for `process` (the page code runs on the display thread, not the audio thread)

### Process checks that belong in the plan
- `rm -f /Users/jonah/open-field-eq/out/eq.pack` before `build3`; `rm -f eq_card.s` before `card` (the tool refuses to overwrite).
- `recipe.json` version 8 and an updated `about`.
- `python3.12 -I tools/publish_check.py --forms-only /Users/jonah/open-field-eq` must answer 0. I ran it on `eq.cpp`, `eq_tables.h` and `gen_tables.py` today: 0 refused, answer 0. The new files must pass too.
- Record the v8 run in `CONTEXT.md` (what ran on the unit and what did not) as the project asks. Say plainly that the Mac preview and tests are not proof that the unit's page looks right.

## Security Domain

`security_enforcement` is `false` in `.planning/config.json`, so this section is omitted. The relevant rule is
AGENTS.md rule 1: the glyph strokes are our own drawings, and the board is our own design. Nothing of the device's
fonts, pictures or firmware enters the tables, the previews or the commit messages. Previews and the measured board
render live in the scratchpad only. The `--forms-only` check above is the guard the repository offers without the
person's firmware; the full check runs in Jonah's commit hook.

## Sources

### Primary (HIGH confidence)
- `/Users/jonah/open-field/module/build_r6e_card.h` (lines 434, 576, 1202, 1376-1402, 1458, 1493): paint helpers, frame, colour, `SHOWN_*`, `param_get`, `page_stand_in`
- `/Users/jonah/open-field/module/build_r6b_paint.cpp` (lines 1-205, 1066-1087): the base's own implementation of box, line, mask, text; canvas layout; cost shape
- `/Users/jonah/open-field/docs/level-4.md`, `docs/base.md` (frame function, `ms`, log lines), `docs/level-8.md` (stand-in page, heard values), `docs/held-page.md`
- `/Users/jonah/open-field/module/build_r2_cost.cpp` (`frame cost:` line and 17,123 us interval) and `module/build_r4c_door.cpp:317` (400 MHz)
- `/Users/jonah/open-field/tools/module_build.py:30-35` (compile flags)
- `/Users/jonah/open-field/examples/echo/echo.cpp`, `examples/sketch/sketch.cpp`, `examples/ping/ping.cpp`: how masks and boxes are used
- `/Users/jonah/open-field-eq/eq.cpp`, `eq_filter.h`, `gen_tables.py`, `recipe.json`, `tests.cpp`, `CONTEXT.md`, `CLAUDE.md`, `.planning/*`: the code to change and the unit history
- Design board EqN, rendered on the Mac and measured (render and script in the scratchpad `p6` folder)

### Secondary (MEDIUM confidence)
- My Mac prototype of both glyph routes (`.../scratchpad/p6/proto.py` and its PNGs): the look comparison is my own reading of the images; Jonah's eyes decide

### Tertiary (LOW confidence)
- Cycle counts per pixel and call (modelled from one v7 frame figure); the 14 KB table size; the PAGE-06 thresholds

## Metadata

**Confidence breakdown:**
- Standard stack and paint interface: HIGH. Header and the base's source read; flags read.
- Glyph recommendation: MEDIUM. The look was compared on a prototype; the cost advantage rests on reading the source and one baseline figure.
- Layout geometry: HIGH for rows and heights (measured on the board render); MEDIUM for glyph widths and the centre text position (my choice).
- Pitfalls: HIGH for the build and logic ones; LOW-MEDIUM for the stand-in title.

**Research date:** 2026-11-26
**Valid until:** 2026-12-26 (the base and header are stable; re-read the header if open-field is updated)
