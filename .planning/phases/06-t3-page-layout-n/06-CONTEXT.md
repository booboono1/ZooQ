# Phase 6: T3 page (layout N) - Context

**Gathered:** 2026-11-26
**Status:** Ready for planning

<domain>
## Phase Boundary

This phase replaces the plain 4-column page in `eq.cpp` (`paint`) with layout N, "corners", from board `EqN.dc.html`.
Each band has one corner: a coloured type label, a large numeral drawn by our own code, and a small unit. Gain, Q and
type show while they change. A disabled band, and the whole effect switched off, are drawn dimmed. A dashed ground line
sits in the centre. The animals, and the metering they need, are Phase 7. Hosting in `fx train` is Phase 8.

Requirements: PAGE-01 to PAGE-06.

</domain>

<decisions>
## Implementation Decisions

### Numerals and labels
- **D-01:** Numerals, type labels and units are all drawn by our own code: no `op1f_paint_text` (5×7 font) on the
  page. The labels and units use a small set of capital letters in the same style as the numerals, and only the
  letters the page needs.
- **D-02:** Hairline stroke, 1 px. Revised 2026-11-27: the numerals' strokes thinner than the first prototype; the weight is tuned on the preview.
- **D-03:** Use board N's geometry exactly, on the 480×224 page. Left corners are left-aligned at x = 22 and right
  corners right-aligned at x = 458. The top row has its label, numeral and unit baselines at y = 34, 78 and 94; the
  bottom row at 152, 196 and 212. Numerals are 30 px of ink, label capitals about 9 px and unit capitals about 7 px (revised 2026-11-27: the board's 42 was its font size, not the ink height; Jonah: "font sizes are good"). Corners:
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
  takes the numeral's place, in a medium face (cap about 16 px, decided 2026-11-27). On 6 dB/oct cuts it reads N/A.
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

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Design
- Design board `project/EqN.dc.html` in https://claude.ai/artifact/JQVR9cok6u7uBZsW5eHjRv. Layout N: the at-rest
  frame and the gain-readout frame, with the geometry and colours above. Read it with the Artifact tool (`action:
  read`, `path`). Keep downloaded copies in the session scratchpad only.
- `project/EqO.dc.html` in the same artifact. N with the animals (Phase 7). Read it only to keep room for them.
- Spec: Claude Docs "open-field EQ effect: design spec", https://claude.ai/artifact/SAMC1zn5wCo52qGkeSaRkz. It is
  older than these decisions; where they differ, this file wins.

### Project
- `.planning/REQUIREMENTS.md`: PAGE-01 to PAGE-06.
- `CONTEXT.md` (the engineering log at the root of this repository): commands, unit runs, the frame times measured so
  far (about 1 ms on average and 8.3 ms at most with today's page).
- `CLAUDE.md`: rules for the unit, the firmware and the frame function.

### open-field (`/Users/jonah/open-field`)
- `module/build_r6e_card.h`: `op1f_paint_line`, `op1f_paint_mask`, `op1f_paint_box`, `OP1F_COLOUR`, `Op1fFrame`
  (`ms`, `canvas`, `page`), `OP1F_SHOWN_UP` / `OP1F_SHOWN_OFF`. Where a doc disagrees with it, the header is right.
- `docs/level-4.md`: painting a page.
- `docs/level-10.md`: heard values (`op1f_param_heard`).
- `AGENTS.md`: never copy a picture or font from the device. Our glyphs are our own drawings.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `eq.cpp` `paint()` / `paint_centred()`: they get replaced. They show the loop over bands, the settings word that
  `keeps.mine[where][b]` holds (decoded by `w_off`, `kind_at`, `w_gain`, `w_q`), and the heard frequency through
  `op1f_param_heard` + `held` + `hz_of`.
- `hz_text`, `gain_text`, `put_digits`: they form the text without division. Extend them for D-05 to D-07 (the ".0" dropped).
- `KIND_NAMES`, `BELL_QS`, `SHELF_QS`, `RESONANCES`: the texts for the labels and readouts, to be written in capitals.
- `BAND[]`, `LIGHT_GREY`, `GREY`, `DARK_GREY` colours are there already. Add #ECECE6, #5A5A55 and #8A8A84.
- `gen_tables.py`: the pattern for a build-time generator (for glyph masks, if chosen).
- `tests.cpp`: Mac tests. Text formatting (D-05 to D-07) can be tested there.

### Established Patterns
- The frame function (`eq_frame`) already takes the gestures (`take_gestures`, `take_holds`) and knows `now->ms`.
  The readout timer (D-12) belongs there, set when a gesture changes gain, Q or type.
- `take_gestures` changes gain on every type today. D-13 adds a check on the kind (gain only on bell and the shelves).
- No runtime library, no division by a variable.

### Integration Points
- `eq_frame` → `paint(now->canvas, where, how)`, only when the page is up.
- Frame time: today it is measured from the base's `cards: 'eq' frame call` log lines. PAGE-06 needs the new page
  measured the same way on the unit.

</code_context>

<specifics>
## Specific Ideas

- Board N, the gain frame: "SHIFT + TURN blue: that corner switches to gain". The other three numerals turn #8A8A84.
- Hairline numerals, like the OP-1's own thin type.

</specifics>

<deferred>
## Deferred Ideas

- Animals on the ground line, the whale drawn bigger while its gain changes (board N, gain frame), and metering:
  Phase 7.
- Opening the page from an `fx train` wagon: Phase 8.

</deferred>

---

*Phase: 06-t3-page-layout-n*
*Context gathered: 2026-11-26*
