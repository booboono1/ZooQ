# Phase 7: Sound-reactive animals - Context

**Gathered:** 2026-11-27
**Status:** Ready for planning

<domain>
## Phase Boundary

This phase adds the animals to the centre of the layout N page (`eq_page.h`): one line-art animal per band, on the
dashed ground line, that reacts to its own band's level. The audio thread measures that level per band. When a band's
kind changes, its animal changes to the one board M's roster gives for that kind, in the same weight class.

Requirements: ANIM-01 to ANIM-05. Success criteria (ROADMAP.md): the animals stand on the line and swap on a type
change; a boosted band's animal is visibly livelier and silent or disabled bands are still; metering adds a measured
cost, the declared cycles still hold and the log shows 0 overs; the frame time with the animals is measured on the
unit.

Not in this phase: `fx train` hosting (Phase 8), finer frequency turns with acceleration (not yet in a phase), and
anything on the corners beyond what Phase 6 decided.

</domain>

<decisions>
## Implementation Decisions

### Roster and swaps
- **D-01:** Keep board M's roster of 14 animals, one for each kind a band offers, in that band's weight class:
  - blue (huge): low shelf → whale, high-pass → elephant, notch → rhino
  - ochre (big cat or similar): bell → tiger, notch → zebra, band-pass → lion, low shelf → bear
  - grey (small): bell → rabbit, notch → hedgehog, band-pass → cat, high shelf → squirrel
  - red (tiny): high shelf → bird, low-pass → bat, notch → butterfly
  The first kind of each band gives the main animal (whale, tiger, rabbit, bird).
- **D-02:** HP 6/12/24/36 are all the elephant, and LP 6/12/24/36 are all the bat, unchanged by the slope. The corner
  label already names the slope.
- **D-03:** Every animal has its own four-frame action, not only the main four. The main four follow board O: the
  whale sprays, the tiger crouches, the rabbit hops and the bird tweets. The other ten get fitting actions, for
  example elephant trumpets, rhino stamps, zebra kicks, lion roars, bear rears, hedgehog bristles, cat arches,
  squirrel flicks its tail, bat flaps, butterfly beats its wings. Claude draws them as our own drawings, in board O's
  style. Jonah approves them on Mac previews (`tests_page.cpp --preview` into the scratchpad) before any unit build.
- **D-04:** Each animal stands at its band's spot from board O: x 172 (blue), 228 (ochre), 282 (grey), 334 (red).
  Ground animals stand on the line at y 160. The fliers (bird, bat, butterfly) fly at the bird's height from board O
  (y about 108).

### What a band's level is
- **D-05:** An animal reacts to what its band changes: the level of that band's output minus its input. A flat 0 dB
  bell or shelf leaves its animal still (such a band is skipped today, so its change is zero). — **Reversibility:**
  costly — the measurement lives in the audio path (`eq_block`) and its cost is part of the declared cycles; changing
  to a "music in its range" meter would need an analysis filter per band, up to about 28k cycles more, which could
  pass the 80,000 declared.
- **D-06:** Cuts count the same as boosts: a −12 dB bell moves its animal as much as +12 dB would. HP, LP, notch and
  band-pass animals move with what they remove.
- **D-07:** The level is absolute, not relative to the input: a soft sound gives small reactions and a loud one big
  reactions. Both the sound's volume and the EQ setting count.
- **D-08:** The metering must stay within ANIM-03: one word per band handed to the frame function, no float, no
  division by a variable, no 64-bit multiply. Its cost is measured on the unit and the declared 80,000 cycles must still
  hold, with 0 overs.
  (as revised 2026-11-28, Jonah: keep-80000-restate) Under the worst case, the eq's own most call (the id 9 line)
  plus the quiet residual stays within the declared 80,000; overs in the base's lines are recorded, with whether the
  eq's figures account for them. The base times the whole call in wall-clock cycles, so outside spikes land in it and
  no declaration up to 84,000 can promise 0 overs. Figures: 75,168 + 1,004 = 76,172 on the version 10 log, 0 overs.

### How loudness shows
- **D-09:** Louder means a bigger move at a steady tempo: a taller spray, a deeper crouch, a higher hop, more notes,
  as the board says. Each animal's peak is drawn in about three strengths (small, medium, big), plus still.
- **D-10:** The loop (rest, build, peak, settle) runs at about 120 ms a frame, one loop about every half second, timed
  from the frame function's own clock (`now->ms`). It is tuned on the unit.
- **D-11:** When the sound stops, the level falls off over about a quarter second. The animal finishes the loop it is
  in, at a smaller strength, and then stands still in its rest pose. It never freezes mid-pose.
- **D-12:** The level maps to the strengths by thresholds in dB (first guess: still below about −48 dBFS of change,
  big from about −12). Claude picks the first values; they are tuned from a unit run with real sounds.

### Animals and the page's states
- **D-13:** A band switched off by a hold has no animal: only the ground line shows at its spot. (The corner is still
  dark grey with OFF, Phase 6 D-14.)
- **D-14:** With the whole effect switched off, all four animals are hidden: the centre shows only the ground line and
  "SWITCHED OFF" (Phase 6 D-15).
- **D-15:** During a gain readout (shift+turn, 1.5 s), the band's animal is drawn bigger, as board N's gain frame
  draws the whale (scale 0.65 instead of 0.52, about 1.25 times). It returns to its size when the readout ends. This
  applies only to kinds with gain (bell and the shelves). On the kinds without gain, where the gain shows greyed and
  does not change (Phase 6 D-13), the animal keeps its size.
- **D-16:** On a kind change (press+turn), the new animal arrives with a quick pop: a short squash-and-grow over 2 to 3
  frames, while the label lights up (Phase 6 D-11).

### Claude's Discretion
- How the animals are drawn and stored: cover masks generated at build time from our own stroke drawings, like
  `gen_glyphs.py` (Phase 6's choice), in a new generator or an extension of it. Board O's animals have black fills
  inside their outlines, so they cover the dashes behind them. Size budget: the pack is 40,320 bytes today.
- How the change is measured (peak or mean of |out − in|, left and right together, how often in a block), and how it
  is handed over, so long as D-05 to D-08 hold.
- Which place's levels the page shows: the animals follow the place whose page is up, never another place's sound.
- How the pop (D-16) and the gain growth (D-15) are drawn: extra masks, or scaled copies made by the generator.
- The first threshold values (D-12) and the exact tempo (D-10); what to log so they can be tuned on the unit.
- Whether an animal's loop phase is shared by all four or kept per band.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Design
- Board `project/EqO.dc.html` in https://claude.ai/artifact/JQVR9cok6u7uBZsW5eHjRv ("N with sound"): the silent and
  playing frames, the animals' positions, and the four-frame loops (rest, build, peak, settle) of the whale, tiger,
  rabbit and bird. Read it with the Artifact tool (`action: read`, `path`). Keep downloaded copies in the session
  scratchpad only.
- Board `project/EqM.dc.html` in the same artifact: the ROSTER (D-01), with each of the 14 animals drawn at rest.
- Board `project/EqN.dc.html` in the same artifact: the gain frame, where the whale is drawn bigger (D-15).
- Spec: Claude Docs "open-field EQ effect: design spec", https://claude.ai/artifact/SAMC1zn5wCo52qGkeSaRkz. It is
  older than these decisions; where they differ, this file wins.

### Project
- `.planning/REQUIREMENTS.md`: ANIM-01 to ANIM-05.
- `.planning/phases/06-t3-page-layout-n/06-CONTEXT.md`: the page's decisions (D-11 label lights up, D-12 readouts
  1.5 s, D-13 kinds without gain, D-14 off band, D-15 effect off, D-16 ground line).
- `CONTEXT.md` (the engineering log at the root of this repository): commands, unit runs, cost measurements (most
  54,462 cycles a block in v8, 80,000 declared), frame times (v8: 1.15 ms on average, 10.1 ms most).
- `CLAUDE.md`: rules for the unit, the firmware, the audio thread and the frame function.

### open-field (`/Users/jonah/open-field`)
- `module/build_r6e_card.h`: `op1f_paint_mask`, `op1f_paint_box`, `Op1fFrame` (`ms`, `canvas`, `page`),
  `Op1fEffectBlock`. Where a doc disagrees with it, the header is right.
- `docs/level-6.md`: audio-thread rules (the metering, D-08).
- `docs/level-8.md`: effects and the declared cost.
- `docs/level-4.md`: painting a page.
- `AGENTS.md`: never copy a picture from the device. The animals are our own drawings.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `eq_page.h`: `eq_paint_page`, `eq_paint_ground` (the dashed line at y 160 from x 128 to 352), the sink pattern
  (`mask`, `box`), `EqPageIn` / `EqCornerIn` (add the animals' inputs here), `EqReadout` and `eq_readout_live` (the
  gain readout for D-15).
- `gen_glyphs.py` → `eq_glyphs.h`: the pattern for build-time cover masks from our own strokes. Never edit
  `eq_glyphs.h` by hand.
- `tests_page.cpp --preview DIR`: Mac previews (`rest.ppm`, `rest@2x.ppm`). Extend it with animal frames for Jonah's
  approval (D-03).
- `eq.cpp` `cost_count` / `say_cost`: the pattern for handing audio-thread numbers to the frame function in single
  words, and for logging them. The metering's word per band (D-08) follows the same pattern.

### Established Patterns
- The audio thread writes single volatile words and the frame function reads them; no locks.
- `eq_block` in `eq_filter.h` runs the four bands in series and skips idle bands (0 dB bells and shelves). The
  out − in measurement belongs at each band's step there; a skipped band gives zero change (D-05).
- The frame function already has `now->ms`, the readouts and the shown place (`readouts.where`).
- No runtime library, no division by a variable, no float on the audio thread.

### Integration Points
- `eq_process` → `eq_block`: where the per-band level is measured and handed over (per place, so the page can show
  the shown place's levels).
- `eq_frame` → `paint` → `eq_paint_page`: the animals are painted after the ground line, only for bands that are on
  and while the effect is on.
- `recipe.json` `version`: a behaviour change needs a new version. The declared `cycles` changes only if the
  measured cost needs it.

</code_context>

<specifics>
## Specific Ideas

- Board O's caption: "Louder means a taller spray, a deeper crouch, a higher hop and more notes. Each reaction is a short
  loop of the four frames shown, and nothing moves when the band is silent or disabled."
- Board M's caption: "Each band keeps its weight class: blue stays a huge animal, ochre a big cat or similar, grey
  something small, red something tiny."
- Board N's gain frame: the whale drawn bigger while blue's gain changes.

</specifics>

<deferred>
## Deferred Ideas

- Finer frequency turns with acceleration (Jonah's request after the v8 run): not yet in a phase.
- Opening the page from an `fx train` wagon: Phase 8.

</deferred>

---

*Phase: 07-sound-reactive-animals*
*Context gathered: 2026-11-27*
