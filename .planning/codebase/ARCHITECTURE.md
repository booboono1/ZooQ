# Architecture

Two threads share state only through single 32-bit words.

## Audio thread: `eq_process` (eq.cpp)
1. For the place (`now`), read the four values (band frequencies, in 24th-octave steps) and the place's four setting words (`words[17][4]`: kind index bits 0–2, Q bits 3–4, gain 0..48 bits 5–10, off bit 11).
2. Build 4 `EqSet` and call `eq_block(e, l, r, n, sets, fresh)` in `eq_filter.h`.
3. Count the cost (set-up, filtering, sections) into counters that the frame function reports.

## Filters (eq_filter.h)
- Internal scale is Q1.31 >> 5 (`EQ_HEAD`). `eq_in` runs once and `eq_out` saturates once. The signal is held at 2 FS between bands.
- `Eq` has 4 `EqBand`s in series. Each `EqBand` holds an `EqFilt` (kind, coefficients, sections) with glide positions for the corner (`pos`), resonance/Q (`rpos`) and gain (`gpos`).
- Cut kinds are a cascade of SVF sections plus an optional one-pole (6 dB). Other kinds are one SVF with an output mix `y = m0·x + m1·v1 + m2·v2`.
- A type change crossfades for 16 blocks, one band at a time (`fader`, shared buffer `was[64]`).
- Coefficients use normalized `EqWide` products and an `eq_recip` Newton step from a table, with no division. They are recomputed only when a glide position moves (`eq_filt_cached`).
- A bell or shelf at exactly 0 dB is skipped. Silent input with small states clears them.

## Display thread: `eq_frame` (eq.cpp)
- Reads and writes `eq_bands` (JSON text) when `eq_changed` names a place, or a place starts riding.
- Turns input notes into gestures for the place whose page is up (`take_gestures`, `take_holds`). Writes the setting words, and the frequency through `op1f_param_set`.
- Paints the page (`paint`): today a plain 4-column view of frequency, kind, gain and Q with `op1f_paint_text`. Phase 6 replaces it.
- Writes log lines for cost, page time and gestures.

## Input: `eq_input`
Runs on the input path, which may be the audio thread. It only notes presses, turns and shift into words for the frame function.
