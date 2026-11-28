# open-field EQ

## What This Is

A four-band parametric EQ for the OP-1 Field, delivered as an open-field pack (`eq.pack`) for OS 1.7.3. One effect instance holds four bands, one per knob (blue, ochre, grey, red). Each band has its own type, frequency, gain and Q. It appears in the unit's effect list on a synth sound, a drum sound or the master, and in `fx train`'s list. It is built for Jonah's own unit first, and later for other owners.

## Core Value

The EQ sounds right and never overruns the audio thread. Every band is clean, stable and smooth at any setting, and the effect stays within its declared cycle cost.

## Requirements

### Validated

- ✓ Build path: Blackfin toolchain on the Mac, stock `crush` built and run on the unit. Phase 1
- ✓ Effect that passes sound through, with four values (the band frequencies) and a plain page. Phase 2
- ✓ Fixed-point trapezoidal SVF and one-pole filters, with no float, no division and no 64-bit multiply, tested against a double-precision reference. Phase 3
- ✓ Four bands in series, each with the types it offers, gain ±12 dB in 0.5 dB steps, four Q presets and smoothed changes. Phase 4
- ✓ Type, gain, Q and on/off kept with the sound or master as the level 7 member `eq_bands`, and read back after a restart. Phase 4
- ✓ Gestures: turn, shift+turn, click, press+turn (keys 61–64), 500 ms hold for on/off, shift+click to reset. Confirmed on the unit (v7). Phase 5
- ✓ T3 page in layout N ("corners"), in OP-1 line-art style. It shows the heard frequency, readouts of gain, Q and type while they change, the dimmed off states, and keeps the gain on kinds without gain (D-13). Confirmed on the unit (v8): avg frame call 1.15 ms, 99.6% of frames at 1 interval, 0 paint refusals. Phase 6

### Active

- [ ] Sound-reactive animals: whale, tiger, rabbit and bird, each driven by its own band's level (Phase 7)
- [ ] `fx train` hosting: always listed and within budget (Phase 8); page and settings reachable from a wagon, and hosted places keep their own settings (Phase 9)
- [ ] Finer frequency turns with acceleration: small turns step finely and fast turns sweep faster, for every band and type (Jonah's request after the v8 run, 2026-11-27; not yet in a phase)

### Out of Scope

- Response-curve drawing on the page. Layout N draws none, so the display thread needs no filter maths.
- Any change to the open-field loader or base. A pack must not need one (AGENTS.md).
- Firmware patches or a table of changes. The effect needs no place in the firmware, so it cannot conflict with `8 tracks` or `sidechain`.
- Bells on blue or red. This is the spec's band design.
- Catalog listing or publishing. Deferred until Jonah asks, because a listing is an outward-facing pull request.

## Context

- **Spec (source of truth):** Claude Docs "open-field EQ effect: design spec", https://claude.ai/artifact/SAMC1zn5wCo52qGkeSaRkz. It still reads "design only" and has not been updated with the decisions below.
- **Design boards:** https://claude.ai/artifact/JQVR9cok6u7uBZsW5eHjRv, a Design canvas. The board `EqN.dc.html` ("N / O / P. OP-1 line-art style") is the chosen layout. `EqO.dc.html` ("N with sound") is the sound-reactive version.
- **Full engineering log:** `CONTEXT.md` in this folder. It holds every unit run, cost measurements, filter design and commands. Original handoff: `docs/handoff.md`.
- **Host repo:** `/Users/jonah/open-field` (LaP0573/open-field). The pack is built with its `tools/pack_build.py` and headers (`module/build_r6e_card.h`). Its codebase map is in `.planning/reference/open-field-codebase/`. Read `docs/level-4.md` (painting), `level-8.md` (effects), `level-6.md` (audio-thread rules), `level-7.md` (kept values) and `level-10.md` (heard values). The header wins where a doc disagrees.
- **Last on the unit:** v8, 40,320 bytes (SHA-256 `4d957e87…`), the layout N page. Most cost 54,462 cycles per block (3 to 7 sections running); 80,000 declared. Page frame 1.15 ms on average and 10.1 ms at most. In `fx train` the EQ runs, but no pack effect's page can be opened from a wagon (a limit of `fx train` or the base, not of this pack).

## Constraints

- **Firmware:** OS 1.7.3 (`1.7.3+0`) only. Never put firmware bytes, unit logs or device pictures into any repository (AGENTS.md).
- **Audio thread:** No float, no 64-bit multiply, no division except by powers of two, 1 KiB stack, no logging and no waiting. `process` runs per 64-frame block at 44.1 kHz on Q1.31 stereo. The declared cost is at most 84,000 cycles, and the base switches the effect off on overruns.
- **Display thread:** The frame function must return quickly, because the display waits for it. Files and text are handled only there. Never write a file while disk mode is open.
- **No runtime library:** No `malloc`, `memcpy` or `printf`, and no static constructors. `objdump ... | grep UND` must list only `op1f_*` names.
- **Pictures:** Never copied from the device. The numerals, labels and units are cover masks that `gen_glyphs.py` makes from our own stroke drawings (painted with `op1f_paint_mask`), because the built-in font is a blocky 5×7. `eq_glyphs.h` is generated: never edit it by hand.
- **Unit:** Jonah copies every pack to the unit himself. Never write to the unit, press keys or start an install. Log zips are unpacked in a session scratchpad, never in a repository.
- **Tools:** Use `python3.12 -I` for open-field's tools. Run them from `/Users/jonah/open-field`.
- **Reporting:** Always say what was built, what ran on the unit and what did not. A build or Mac test is never proof that the unit works.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Stand on stock `nitro` | Knob rows suit four frequencies; a sound plays dry without the pack | ✓ Good |
| Gain ±12 dB, 0.5 dB steps (49 values) | Spec option; fine enough by ear | ✓ Good |
| Frequency f = 20·2^(s/24) Hz | 24th-octave steps "feel okay" on the unit | ✓ Good |
| Ranges: blue 30–494 Hz, ochre and grey 80 Hz–12.2 kHz, red 2–15.8 kHz | Spec proposal rounded to steps | ✓ Good |
| Q presets: bell 0.5/1/2/4, shelf 0.5/0.7/1.0/1.4, cuts Butterworth ×1/1.5/2.5/4 capped at 8 | Spec and an ear choice | ✓ Good |
| Trapezoidal SVF (Zavalishin/Simper), internal scale Q1.31>>5 | Well behaved at low corners in 32-bit | ✓ Good |
| One band fades at a time on type change (16 blocks) | Caps the worst case at about 10 sections | ✓ Good |
| Idle 0 dB bells and shelves are skipped; coefficients cached | Cost per section fell from ~14k to ~7k | ✓ Good |
| Declare 80,000 cycles | About 77k extrapolated for the worst case | — Pending (fx train budget) |
| Hosted places (32+) use the first settings | Simplest until fx train hosting is understood | ⚠️ Revisit in Phase 9 (fx train editing) |
| Pack lives outside the open-field repo | That repo keeps no packs; the listing points at a file | ✓ Good |
| Page text as our own cover masks (gen_glyphs.py), not the base's font or line helper | Thin numerals at board N's sizes (30/9/7 px), within the frame budget | ✓ Good (v8: 1.15 ms avg) |
| Numeral stroke weight NUMERAL_STROKE 0.7, labels 1.0 | Jonah asked for thinner number lines; approved on the previews | ✓ Good |
| D-13: kinds without gain keep their gain, shown greyed (version 8) | A type change must not lose a band's gain | ✓ Good |
| Readouts show for 1.5 s and dim the other numerals | Board N's look; gain over Q over type in one frame | ✓ Good (Jonah: controls pass) |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check: still the right priority?
3. Audit Out of Scope: reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-11-27 after Phase 6*
