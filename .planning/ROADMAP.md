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
- [ ] **Phase 7: Sound-reactive animals** - Per-band metering and four animated line-art animals
- [ ] **Phase 8: fx train hosting** - Editing on a wagon, per-place settings when hosted, budget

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
  3. Metering adds a measured cost and the declared cycles still hold, with 0 overs in the log
  4. The frame time with the animals is measured on the unit
**Plans**: TBD
**UI hint**: yes

### Phase 8: fx train hosting
**Goal**: The EQ is usable as a hosted effect in `fx train`
**Depends on**: Phase 5 (it can run alongside Phases 6–7)
**Requirements**: HOST-01, HOST-02, HOST-03
**Success Criteria** (what must be TRUE):
  1. The EQ runs on a wagon with 0 overs, and its declared cost fits the train's budget
  2. Either the owner can open and edit a hosted EQ, or the limit is shown to be in `fx train` or the base, with its cause written down
  3. Hosted places keep their own band settings, or the reason they can't is recorded
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 6 → 7 → 8. Phase 8 could be pulled ahead, because it does not depend on the page.

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Build path | — | Complete | 2026-11-26 |
| 2. Dry effect | — | Complete | 2026-11-26 |
| 3. One band | — | Complete | 2026-11-26 |
| 4. Four bands | — | Complete | 2026-11-26 |
| 5. Gestures | — | Complete | 2026-11-26 |
| 6. T3 page (layout N) | 5/5 | Complete    | 2026-11-27 |
| 7. Sound-reactive animals | 0/TBD | Not started | - |
| 8. fx train hosting | 0/TBD | Not started | - |
