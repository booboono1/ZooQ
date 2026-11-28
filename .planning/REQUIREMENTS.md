# Requirements: open-field EQ

**Defined:** 2026-11-26
**Core Value:** The EQ sounds right and never overruns the audio thread.

## v1 Requirements

### Build (done)

- [x] **BUILD-01**: The pack builds on the Mac with open-field's `tools/pack_build.py` and links only `op1f_*` names
- [x] **BUILD-02**: Mac tests (`tests.cpp`) check the fixed-point filters against a double-precision reference

### Filters (done)

- [x] **FILT-01**: Blue offers low shelf, HP 6/12/24/36 and notch; ochre offers bell, notch, band-pass and low shelf; grey offers bell, notch, band-pass and high shelf; red offers high shelf, LP 6/12/24/36 and notch
- [x] **FILT-02**: Gain is ±12 dB in 0.5 dB steps, and four Q presets wrap around
- [x] **FILT-03**: Changes of type, frequency, gain and Q are smoothed, with no audible pops
- [x] **FILT-04**: The worst case (blue and red at 36 dB/oct while a type fades) stays under the declared 80,000 cycles

### Settings and gestures (done)

- [x] **KEEP-01**: Type, gain, Q and on/off of each band are kept with the sound or master (`eq_bands`) and read back after a restart
- [x] **GEST-01**: Turn sets frequency, shift+turn sets gain, click sets the next Q, press+turn sets the type
- [x] **GEST-02**: A 500 ms hold switches a band off or on, and shift+click resets it

### T3 page

- [x] **PAGE-01**: The page uses layout N: one corner per band (blue top left, ochre bottom left, grey top right, red bottom right), each showing its frequency as a large thin numeral drawn from lines, with a coloured type label and a small grey unit (HZ or KHZ)
- [x] **PAGE-02**: OP-1 line-art style: a black screen, thin outlines and the band colours #7AA4CC, #C9A271, #B9BCAF and #FF5B3B as accents only
- [x] **PAGE-03**: The numerals show the heard value, so an LFO that moves a frequency moves its number
- [x] **PAGE-04**: Gain (signed dB), Q and type appear while they are being changed and dim afterwards. Gain is greyed out on cuts, notch and band-pass, and Q shows n/a on 6 dB/oct cuts
- [x] **PAGE-05**: A disabled band is drawn dimmed
- [x] **PAGE-06**: The frame time with the page up is measured on the unit and logged, and the display stays responsive

### Animals

- [x] **ANIM-01**: One line-art animal per band stands on a dashed ground line in the centre: a whale (blue), tiger (ochre), rabbit (grey) and bird (red)
- [x] **ANIM-02**: When a band's type changes, its animal changes to one of a similar weight class
- [x] **ANIM-03**: The audio thread measures each band's output level into one word per band, and the effect stays within its declared cost
- [x] **ANIM-04**: Each animal plays a four-frame loop (the whale sprays, the tiger crouches, the rabbit hops, the bird tweets). A louder band gives a stronger reaction, and the timing comes from the frame function's own counter
- [x] **ANIM-05**: An animal is still when its band is silent or disabled

### fx train hosting

- [ ] **HOST-01**: The EQ runs on an `fx train` wagon without overruns within the train's budget
- [ ] **HOST-02**: The owner has a way to see and edit a hosted EQ's bands, or the limit is documented with its cause
- [ ] **HOST-03**: Hosted places (32+) keep their own type, gain and Q instead of the first settings, or the reason they can't is documented
- [ ] **HOST-04**: The EQ shows in `fx train`'s wagon list at every start, or the cause of it missing is documented with `fx train`'s version

## v2 Requirements

- **REL-01**: Spec doc updated with the decisions and unit results
- **REL-02**: Catalog entry `catalog/packs/eq.json` for the open-field listing (a pull request, only when Jonah asks)
- **REL-03**: Output clipping behaviour at large boosts documented or softened

## Out of Scope

| Feature | Reason |
|---------|--------|
| Response curve on the page | Layout N has none; it would need filter maths on the display thread |
| Loader or base changes | A pack must work with the base as it is |
| Firmware places or a table of changes | Not needed; avoids conflicts with other packs |
| More than four bands per instance | The unit gives an effect four values |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| BUILD-01 | Phase 1 | Complete |
| BUILD-02 | Phase 3 | Complete |
| FILT-01 | Phase 4 | Complete |
| FILT-02 | Phase 4 | Complete |
| FILT-03 | Phase 3 | Complete |
| FILT-04 | Phase 4 | Complete |
| KEEP-01 | Phase 4 | Complete |
| GEST-01 | Phase 5 | Complete |
| GEST-02 | Phase 5 | Complete |
| PAGE-01 | Phase 6 | Complete |
| PAGE-02 | Phase 6 | Complete |
| PAGE-03 | Phase 6 | Complete |
| PAGE-04 | Phase 6 | Complete |
| PAGE-05 | Phase 6 | Complete |
| PAGE-06 | Phase 6 | Complete |
| ANIM-01 | Phase 7 | Complete |
| ANIM-02 | Phase 7 | Complete |
| ANIM-03 | Phase 7 | Complete |
| ANIM-04 | Phase 7 | Complete |
| ANIM-05 | Phase 7 | Complete |
| HOST-01 | Phase 8 | Pending |
| HOST-02 | Phase 9 | Pending |
| HOST-03 | Phase 9 | Pending |
| HOST-04 | Phase 8 | Pending |

**Coverage:**
- v1 requirements: 24 total
- Mapped to phases: 24
- Unmapped: 0 ✓

---
*Requirements defined: 2026-11-26*
*Last updated: 2026-11-26 after onboarding*
