---
phase: 06-t3-page-layout-n
reviewed: 2026-11-27T00:00:00Z
depth: standard
files_reviewed: 5
files_reviewed_list:
  - eq.cpp
  - eq_page.h
  - gen_glyphs.py
  - tests_page.cpp
  - recipe.json
findings:
  critical: 0
  warning: 2
  info: 4
  total: 6
  necessity: 0
status: issues_found
---

# Phase 06: Code Review Report

**Reviewed:** 2026-11-27
**Depth:** standard (changes since 67f3ce7)
**Files Reviewed:** 5
**Status:** issues_found

## Summary

I read the diff of eq.cpp and recipe.json, and all of eq_page.h, gen_glyphs.py and tests_page.cpp (the last by structure and by running it: 0 failures on this Mac). eq_glyphs.h and eq_card.s were not reviewed as source. No fallow block was provided. I read necessity-review.md and found nothing that cleared its evidence bar.

Nothing found is a blocker. Checked and found sound:

- **Audio thread.** `eq_process` is unchanged apart from reading `words`. eq_page.h has no float, no 64-bit multiply and no division (the `>> 1` centring runs on non-negative sums). It is only called from the frame function.
- **Frame function and disk mode.** `take_gestures` does not write a file. It sets `keeps.to_write`, and `eq_frame` then calls `write_place`, which calls `op1f_value_set`. By docs/level-7.md that is the base's in-memory value store, callable from the frame function only, and the base does the file write with the sound. The pack's only handling is a retry on `OP1F_NOT_NOW`. The disk-mode refusal in docs/base.md applies to `op1f_write`, which the pack never calls, so there is no pack-side disk-mode guard and none is needed. The `next != w` guard only skips no-op gestures. It leaves `to_write` clear, and a `to_write` already pending from an earlier frame is still retried.
- **Numeral and text buffers.** `numeral[8]` holds the longest text ("EXTREME", "-12.0", "15.8"). Widths and `eq_hz_of` overflow are fine: the largest shift is 20 x 127341 << 10, about 2.6e9, which fits a u32.
- **Glyph tables and screen edges.** Glyph indexing is bounds-checked in `eq_glyph`. Every character the page can print has a glyph (the tests check this, and I checked by hand against gen_glyphs.py's character sets). The worst-case ink stays well inside 22..458 by 48..212, and the base cuts anything that runs off an edge (docs/level-4.md).
- **Blend math.** `(colour part - destination part) x weight` is at most 31 x 256 in the Mac sink, with no overflow.
- **Readout timer.** The compare itself, `(int)(ms - until) < 0`, is correct across a wrap of the clock.

## Warnings

### WR-01: an expired readout is never cleared, so it comes back after about 24.8 days

**File:** `eq_page.h:185-187` (used at `eq.cpp:495`)
**Issue:** `eq_readout_live` tests `r.what != 0 && (int)(ms - r.until) < 0` and nothing ever clears `what` on expiry. The only clears are a frequency turn, a reset, and a change of the shown place or a page leaving. The signed compare is only valid within 2^31 ms (about 24.85 days) of `until`. After that window, `ms - until` has its top bit set again and the old readout goes live again, for another 24.85 days. This needs the EQ page to stay up, with no frequency turn and no gesture on that band, for about 25 days: unlikely, but the unit is a device that can sit with a page up. I confirmed the arithmetic with a small program (live at +1000 ms, dead at +1500, live again at +1500 + 2^31). The comment "a clock that wraps does no harm" holds only when the readout is cleared once it has expired, and tests_page.cpp only probes wrap-around near 0xFFFFFFFF, never the long-idle case.
**Fix:** Have the frame function clear an expired readout on the way. For example, in `eq_frame` before `paint`, add `for each band: if (readouts.band[b].what && !eq_readout_live(readouts.band[b], now->ms)) eq_readout_clear(readouts.band[b]);`. Alternatively, make `eq_readout_live` take a non-const reference and clear when it finds `(int)(ms - until) >= 0`. Add a test that checks `eq_readout_live(r, until + 0x80000000u) == 0`.

### WR-02: the readout state machine and the pack's `paint()` are not exercised by the Mac tests, and the tests keep copies of the pack's tables

**File:** `tests_page.cpp:86-122` (copies), `eq.cpp:416-466, 485-502, 555-565`
**Issue:** The tests compile eq_page.h only, so the page functions are exercised by the real shipped code. They are tested: `eq_hz_text`, `eq_gain_text`, `eq_gain_after`, `eq_readout_pick`, `eq_readout_set`/`live`, `eq_corner`, and the painting. These are not tested:
- the wiring in eq.cpp (readouts cleared when the place changes, cleared by `freq_turned`, set from `take_gestures` after the `next != w` guard);
- the `EqPageIn` fill in `paint()` (the pack's `paint()` is mirrored by `page_kinds`, not run);
- the dependence of the tables on one another.

`STEP_LEAST`, `STEP_MOST`, `STEP_FIRST`, `OFFERS`, `OFFERED` and `KIND_FIRST` are re-typed in tests_page.cpp (lines 88-96) and nothing ties them to eq.cpp or recipe.json. If one drifts, the tests keep passing against the wrong table. That makes "all checks pass" weaker evidence than the header comment's own caveat admits. The v8 unit run is the only coverage of the wiring.
**Fix:** Move the pure parts of the wiring into eq_page.h (for example `eq_readouts_frame(readouts, shown, freq_turned, ms)` and a `paint`-side `eq_page_in_fill`) and test them there. Also move the band tables into a header that both eq.cpp and tests_page.cpp include, or add a check that reads `recipe.json`'s `low`/`high`/`start` and compares them to `STEP_*`.

## Info

### IN-01: the Mac sink clips silently, so no test would notice a glyph or box painted off the 480 x 224 picture

**File:** `tests_page.cpp:55-81`
**Issue:** `MacSink::mask` and `box` skip pixels outside the picture, and `record` stops at `CALLS_MOST` (4096) without any complaint. The placement checks assert ink columns and rows for particular scenes, but no check asserts that every recorded call lies inside 0..480 x 0..224. The base does cut at the edge, but a mistake in a left or right alignment would show up as silently lost ink, not as a failure. The 4096 cap is not reached today.
**Fix:** Add a check in `paint()` (the test helper) that every `Call` satisfies `x >= 0 && y >= 0 && x + w <= PIC_W && y + h <= PIC_H` and that `count < CALLS_MOST`.

### IN-02: gen_glyphs.py writes eq_glyphs.h before it asserts the 20,000-byte limit, and its BIG-face shapes hold fixed pixel numbers

**File:** `gen_glyphs.py:383`, `gen_glyphs.py:93, 104, 106, 119`
**Issue:**
- `assert len(cover) <= 20000` runs after the file is written, so a failing run leaves an oversize eq_glyphs.h on disk that a later build could use.
- The BIG-face shapes use bare numbers (`T + 24`, `M - 6`, `ym - 6`, `L + 3`, `R - 3`) that only make sense for `BIG_CAP = 30` and `BIG_WIDTH = 0.62`. Changing those two silently skews the glyphs.

The `assert` calls are also stripped under `python -O`, though the project's invocation, `python3.12 -I`, does not use it.
**Fix:** Move the size assert before the `open(...)`. Express the fixed offsets in terms of `m.s` or `d`, or comment that they are tied to `BIG_CAP`.

### IN-03: eq.cpp's kept-text writer now depends on the page header, and the helpers have bare global names

**File:** `eq_page.h:38-57`, `eq.cpp:331-350`
**Issue:** `put_text`, `put_digits` and `put_int` moved into eq_page.h, but `text_kept` in eq.cpp (the JSON writer, nothing to do with painting) uses them, so the persistence code depends on the page header and the glyph tables. They are plain unprefixed names in a header that is included next to the base's header, where a name clash is possible (none today; the build passes).
**Fix:** Keep them in a small shared header (or eq_filter.h) and prefix them (`eq_put_text` and so on).

### IN-04: small slips in eq_page.h

**File:** `eq_page.h:146-148`, `eq_page.h:64-68`
**Issue:**
- An orphan section heading ("the page") sits directly above another heading ("gain, and what a readout is") with nothing under it.
- `eq_hz_of` documents no precondition: for `s > 263` it stops at `octave == 10` with `s >= 24` and then indexes `EQ_STEP_RATIO[s]` out of bounds. The only caller clamps to at most 231 through `held(...)`, so this cannot happen now.
**Fix:** Delete the empty heading. Either note "s <= 263" in the comment or clamp inside `eq_hz_of`.

---

_Reviewed: 2026-11-27_
_Reviewer: Claude (gsd-code-reviewer)_
_Depth: standard_
