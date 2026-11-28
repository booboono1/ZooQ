# Roadmap: open-field EQ

## Overview

Phases 1–5 were done before GSD, as the handoff's steps 1–5. Each was built, run on Jonah's unit and confirmed; `CONTEXT.md` has the detail. The remaining work is the page (layout N), the sound-reactive animals, and hosting in `fx train`.

## Phases

- [x] **Phase 1: Build path** - Toolchain installed; stock `crush` built and run on the unit
- [x] **Phase 2: Dry effect** - An effect that passes sound through, with four frequency values and a page of numbers
- [x] **Phase 3: One band** - Fixed-point SVF, cuts to 36 dB/oct, smoothing, Mac tests
- [x] **Phase 4: Four bands** - Types, gain, Q presets, cost work, kept settings (`eq_bands`)
- [x] **Phase 5: Gestures** - Press+turn, hold on/off, shift+click reset (v7 on the unit)
- [x] **Phase 6: T3 page (layout N)** - Corners, numerals drawn from lines, live values, transient gain/Q/type (completed 2026-11-27)
- [x] **Phase 7: Sound-reactive animals** - Per-band metering and four animated line-art animals (completed 2026-11-28)
- [ ] **Phase 8: fx train hosting** - The EQ as a good guest of `fx train`: always listed, within budget, causes recorded
- [ ] **Phase 9: fx train editing** - Editing a hosted EQ and per-wagon band settings, once `fx train` settles

## Phase Details

### Phase 1: Build path
**Goal**: Prove the build path to the unit
**Depends on**: Nothing (first phase)
**Requirements**: BUILD-01
**Success Criteria** (what must be TRUE):
  1. The stock `crush` example builds on the Mac and runs on the unit
**Plans**: Done before GSD (see CONTEXT.md)

### Phase 2: Dry effect
**Goal**: An `eq` effect on `nitro` that passes sound through, with four values and a page
**Depends on**: Phase 1
**Requirements**: (foundation for FILT-*)
**Success Criteria** (what must be TRUE):
  1. `eq` appears in the effect list and passes sound through unchanged; T3 shows the four values
**Plans**: Done before GSD (v1 on the unit)

### Phase 3: One band
**Goal**: One fixed-point band, stable at low corners and extreme Q, with smoothing
**Depends on**: Phase 2
**Requirements**: BUILD-02, FILT-03
**Success Criteria** (what must be TRUE):
  1. HP/LP 36 dB/oct with the extreme preset at 30 Hz neither wraps nor rings out
  2. Changes are smooth on the unit ("all smooth now", v3)
**Plans**: Done before GSD (v2–v3)

### Phase 4: Four bands
**Goal**: Four bands with their types, gain, Q and kept settings, within budget
**Depends on**: Phase 3
**Requirements**: FILT-01, FILT-02, FILT-04, KEEP-01
**Success Criteria** (what must be TRUE):
  1. Four bands are audible; settings return after a restart and preset load
  2. The worst measured fade stays under 80,000 cycles with 0 overs
**Plans**: Done before GSD (v4–v6)

### Phase 5: Gestures
**Goal**: All six gestures work on the unit
**Depends on**: Phase 4
**Requirements**: GEST-01, GEST-02
**Success Criteria** (what must be TRUE):
  1. Press+turn steps the type, a hold toggles a band, and shift+click resets it (v7 log, and Jonah's check)
**Plans**: Done before GSD (v7)

### Phase 6: T3 page (layout N)
**Goal**: Replace the plain 4-column page with layout N in OP-1 line-art style, without the animals yet
**Depends on**: Phase 5
**Requirements**: PAGE-01, PAGE-02, PAGE-03, PAGE-04, PAGE-05, PAGE-06
**Success Criteria** (what must be TRUE):
  1. T3 shows four corners in the right order and colours, with numerals drawn from lines and unit labels, matching board `EqN.dc.html`
  2. An LFO on a band frequency moves its numeral live
  3. Gain, Q and type appear while changing and then dim; greyed gain and n/a Q show where they should; a disabled band is dimmed
  4. The page's frame time is logged on the unit and stays within the display's budget (target close to today's ~1 ms average)
**Plans**: 5/5 plans complete
Plans:
**Wave 1**
- [x] 06-01-PLAN.md — Tracer: the four frequency numerals from our own glyph masks, end to end; text for every step; version 8

**Wave 2** *(blocked on Wave 1 completion)*
- [x] 06-02-PLAN.md — Corners at rest (labels, units, ground line) and the two off states

**Wave 3** *(blocked on Wave 2 completion)*
- [x] 06-03-PLAN.md — Gain, Q and type readouts (resonance words in a medium face); D-13; about text and card remade

**Wave 4** *(blocked on Wave 3 completion)*
- [x] 06-04-PLAN.md — Whole suite, previews, Jonah tunes the numerals' stroke weight and the defaults (checkpoint)

**Wave 5** *(blocked on Wave 4 completion)*
- [x] 06-05-PLAN.md — The v8 unit run by Jonah, frame time and what he saw, recorded (checkpoint)
**UI hint**: yes (read the design boards first: EqN and EqO)

### Phase 7: Sound-reactive animals
**Goal**: Each band's animal reacts to that band's level
**Depends on**: Phase 6
**Requirements**: ANIM-01, ANIM-02, ANIM-03, ANIM-04, ANIM-05
**Success Criteria** (what must be TRUE):
  1. A whale, tiger, rabbit and bird stand on a dashed ground line and swap within their weight class on a type change
  2. A boosted band's animal is visibly livelier; silent or disabled bands are still
  3. Metering adds a measured cost and the declared cycles still hold: under the worst case the eq's own most call plus the quiet residual stays within the declared 80,000, and overs in the base's lines are recorded with whether the eq's figures account for them (as revised 2026-11-28, Jonah)
  4. The frame time with the animals is measured on the unit
**Plans**: 11/11 plans complete (7 executed; 07-08 to 07-11 address UAT gap G-07-10)
Plans:
**Wave 1**
- [x] 07-01-PLAN.md — Tracer: blue's sound moves our own whale end to end (metering in eq_block, one word a band, the reaction on now->ms, eq_animals_fill, generated masks, eq_paint_animals); the two-layer rasteriser, the whale's spray, the cover projection and its 4-bit remedy

**Wave 2** *(blocked on Wave 1 completion)*
- [x] 07-02-PLAN.md — Metering tests N. to R. against the reference, bit-identical sound, the metering's cost line; version 9, the card, how the version moves, the new files and commands written down

**Wave 3** *(blocked on Wave 2 completion)*
- [x] 07-03-PLAN.md — The main four on every band through the roster (tracer: ochre's tiger), the rabbit and the bird, the BIG pose; fall-off, cut compensation, finishing the loop, band off, effect off, gain growth, tuning line

**Wave 4** *(blocked on Wave 3 completion)*
- [x] 07-04-PLAN.md — Blue's and ochre's swaps (tracer: HP 6 pops the elephant in): elephant, rhino, zebra, lion, bear, and the pop for every animal

**Wave 5** *(blocked on Wave 4 completion)*
- [x] 07-05-PLAN.md — Grey's and red's swaps (tracer: the hedgehog): hedgehog, cat, squirrel, bat, butterfly; the generator enforces the whole roster

**Wave 6** *(blocked on Wave 5 completion)*
- [x] 07-06-PLAN.md — Whole suite, PNG sheets of all 14 and the page states, Jonah approves the drawings and the settings of ours before any unit build (checkpoint)

**Wave 7** *(blocked on Wave 6 completion)*
- [x] 07-07-PLAN.md — The v9 unit run by Jonah: the metering's cost, 0 overs, frame time, levels, what he saw, recorded (checkpoint)

**Wave 8** *(gap G-07-10; blocked on Wave 7 completion)*
- [x] 07-08-PLAN.md — Tracer: a fade start trades the band's two filters instead of working both out again (bit-identical to version 9); version 10; Jonah decides whether the old kind's filter is held through its fade, then that is built (checkpoint)

**Wave 9** *(blocked on Wave 8 completion)*
- [x] 07-09-PLAN.md — Tracer: the eq's own most call by section count on log line id 9, a fade's last block counted right, the worst window always logged; the metering written out straight with the same levels; version 10 recorded

**Wave 10** *(blocked on Wave 9 completion)*
- [x] 07-10-PLAN.md — The v10 worst-case unit run by Jonah: the base's figures, the eq's own by section count, the residual and outside spikes, how the fades sound, recorded (checkpoint)

**Wave 11** *(blocked on Wave 10 completion)*
- [x] 07-11-PLAN.md — Jonah decides the declared cycles (at most 84,000, from the measured figure) and how the truth reads; recorded and applied (checkpoint)

**Cross-cutting constraints:** <!-- gsd:generated -->
- Every earlier check still passes and the pack builds with only op1f_* names

**UI hint**: yes

### Phase 8: fx train hosting
**Goal**: The EQ is a good guest of `fx train` as it stands today: it shows in the wagons' list at every start, runs there within the train's budget, and whatever stays wrong is recorded with its cause (the EQ's side fixed, `fx train`'s or the base's side written down)
**Depends on**: Phase 5 (it can run alongside Phases 6–7)
**Requirements**: HOST-01, HOST-04
**Success Criteria** (what must be TRUE):
  1. The cause of the EQ sometimes missing from the train's list is found from a unit log; if it is on the EQ's side it is fixed and the EQ shows at every start tried, else the cause is recorded with `fx train`'s version
  2. As many EQ wagons as fit the train's budget run with 0 overs, and the EQ's declared cost against that budget is recorded
  3. Editing a hosted EQ and per-wagon settings are left to Phase 9; hosted places keep the first settings meanwhile
**Plans**: TBD

### Phase 9: fx train editing
**Goal**: The owner can edit a hosted EQ, and hosted places keep their own band settings, once `fx train` has settled upstream
**Depends on**: Phase 8, and a settled `fx train`
**Requirements**: HOST-02, HOST-03
**Success Criteria** (what must be TRUE):
  1. Either the owner can open and edit a hosted EQ, or the limit is shown to be in `fx train` or the base, with its cause written down
  2. Hosted places keep their own band settings, or the reason they can't is recorded
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 6 → 7 → 8 → 9. Phase 9 waits for `fx train` to settle upstream.

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Build path | — | Complete | 2026-11-26 |
| 2. Dry effect | — | Complete | 2026-11-26 |
| 3. One band | — | Complete | 2026-11-26 |
| 4. Four bands | — | Complete | 2026-11-26 |
| 5. Gestures | — | Complete | 2026-11-26 |
| 6. T3 page (layout N) | 5/5 | Complete    | 2026-11-27 |
| 7. Sound-reactive animals | 11/11 | Complete    | 2026-11-28 |
| 8. fx train hosting | 0/TBD | Not started | - |
| 9. fx train editing | 0/TBD | Not started | - |
