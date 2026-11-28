---
phase: 07-sound-reactive-animals
reviewed: 2026-11-27T00:00:00Z
depth: standard
files_reviewed: 8
files_reviewed_list:
  - eq_filter.h
  - eq.cpp
  - eq_react.h
  - eq_page.h
  - gen_animals.py
  - tests.cpp
  - tests_page.cpp
  - recipe.json
findings:
  critical: 0
  warning: 3
  info: 7
  total: 10
  necessity: 1
status: issues_found
---

# Phase 7: Code Review Report

**Reviewed:** 2026-11-27
**Depth:** standard
**Files Reviewed:** 8
**Status:** issues_found

## Summary

Reviewed the changes since 458ad29 in the eight listed files. `eq_animals.h` and `eq_card.s` are generated and were left out; the generator `gen_animals.py` was reviewed instead. Both Mac test programs were rebuilt and run here (`tests.cpp` and `tests_page.cpp`, both 0 failures). That shows the Mac logic is consistent. It is not evidence that the unit works.

The audio-thread additions follow the project rules. The metering in `eq_filter.h` uses no float, no 64-bit multiply and no division. Its only loops are fixed 16-iteration loops over `int` arrays, and it adds about 108 bytes to `Eq`. `sizeof(Eq)` is 2592 (limit 4096, asserted at `eq.cpp:40`). Nothing is logged or waited on in `eq_process`. The sound path is not written (the `EQ_V8_SUM` checksum test covers this). Level maths is bounded: `eq_level_for` holds the word to 2^28, then `(word >> 8) * 1019` stays below 2^30. The comp table index is at most 24, and the table has 25 entries. The 4-bit unpack buffer (`EQ_ANIMAL_UNPACK_MOST`) is computed as the largest even-rounded `w*h`, and the packer pads odd counts, so there is no overrun. The frame function writes no file in the new code.

No Critical issues were found. The Warnings are about the declared audio cost, the per-frame paint cost and a duplicated constant. The Info items are weaker.

## Warnings

### WR-01: Declared 80,000 cycles was not re-shown for the worst case after the metering was added

**File:** `recipe.json:38` (`"cycles": 80000`), with the cost added at `eq_filter.h:620-630`
**Issue:** The metering adds 2,356 to 2,399 cycles on average with 4 or 5 sections running, and 7,000 to 8,467 in the spikes (CONTEXT.md lines 253 and 156). The declared figure stayed at 80,000, the value fixed before the metering existed.

- CONTEXT.md lines 152 and 153 extrapolate the 10-section fade case (HP24 to HP36 with red LP36) to about 77k for the filters alone, with the base's own ~3k on top. That is already close to 80,000.
- Adding the metering (about 2.4k average) puts the 10-section case at about 82k. The ceiling is 84,000, and the metering's spikes could push a call past it.
- The unit run never exercised that case. CONTEXT.md line 253 says "the worst case of 10 sections was not seen and the heaviest stretch is shown only by the eq's own lines".
- The largest sum of the two most figures seen was 76,983. The recorded most was 66,058 for 'eq' (the base's own `effect:` lines), and the stretch with 8 sections had no `effect:` line.
- The pass rests on the configurations that happened to be played.

**Fix:** Before this goes anywhere else, run the heavy case on the unit. That is a fade between HP24 and HP36 on blue with red LP36 and both gain bands at +12 dB, with the page up. Ask Jonah first, because it touches the unit. Raise `cycles` toward 84,000 only from that measurement. Alternatively, cut the metering's cost: meter only while the page is up, or only the band-pass filtered bands, so the declared figure holds. Record the outcome in CONTEXT.md.

### WR-02: Every sprite is unpacked from 4-bit on every frame; the frame function has a 0.09 ms margin on its own pass line

**File:** `eq_page.h:343-352` (`eq_paint_sprite`), called from `eq_paint_animal` at `eq_page.h:366-368` for 4 bands x 3 layers
**Issue:** CLAUDE.md says the frame function must return quickly. `eq_paint_sprite` calls `eq_unpack4` into `eq_unpacked` for each of up to 12 sprites on every paint, still or moving, with up to 2,850 bytes each. The unit run measured an average of 2.41 ms a call against the 2.5 ms pass line (CONTEXT.md line 255). A page with all four animals at rest already costs about 1.5 ms. CONTEXT.md itself calls the pass "thin", and 28 of 83 windows were above 2.5 ms. The most was 32.95 ms, although part of that is other threads. Nothing in the code bounds the cost, so a larger sprite set or a busier page could break the pass.
**Fix:** Spend ROM or time less on stills. Options:

- Skip the unpack of a sprite whose cover is all zero outside its bounding rows.
- Keep the REST poses (the ones drawn most) at 8 bits and the loop poses at 4 bits.
- Keep the last unpacked sprite id and skip the unpack when the same sprite is painted twice in a row (rare here, so low payoff).
- Fall back to the trimmed boxes or no accent call for a still animal, as RESEARCH proposed.

Re-measure after any change.

### WR-03: The animal's anchor x is written down twice, and the generator's copy is never used

**File:** `gen_animals.py:47` (`SPOT_X`) and `eq_page.h:327` (`EQ_SPOT_X`)
**Issue:** `SPOT_X = (172, 228, 282, 334)` in the generator is only asserted for length and named in the docstring. It is not used in rasterisation, in any assert on extents, or in the header it writes. The header comment it writes even names `EQ_SPOT_X`. The real positions live in a hand-edited copy in `eq_page.h`. The docstring says SPOT_X is "the x of the anchor of each band's animal", so anyone who changes the generator's value to move an animal changes nothing, and anyone who changes the header copy gets no check against the generator. The tests use the header's copy, so they cannot catch a drift either.
**Fix:** Emit `EQ_SPOT_X` from the generator into `eq_animals.h` (generated, so it is never edited by hand) and delete the constant in `eq_page.h`. Or delete `SPOT_X` from `gen_animals.py` and say in its docstring that the anchor x is `eq_page.h`'s.

## Info

### IN-01: A level's fall never reaches 0, so the stated "-99 reads 0" case cannot follow sound

**File:** `eq_react.h:121`
**Issue:** `level -= level >> 2` stops moving at 3 (3 >> 2 is 0), so after any sound the level settles at 3, not 0. `eq_db_of`'s comment ("-99 for 0") only holds before the first sound. CONTEXT.md notes "very small levels read as low as -147", which is this floor. It is harmless for the strengths because the smallest threshold is 267,165, but the tuning line's "most" figure and its -99 case differ from what the comment implies.
**Fix:** Either clamp to 0 when below some tiny value (`if (level < 4u) level = 0;`), or reword the comment to say the fall stops at 3.

### IN-02: `EqReactIn::off` is filled by the caller and never read

**File:** `eq_react.h:26`, filled at `eq.cpp:621`, and in the tests
**Issue:** `eq_react_step` and `eq_level_for` read `word`, `kind` and `gain` only. A band held off is hidden through `page.band[b].off` in `eq_animals_fill`, so the field has no consumer. The band's loop keeps running while hidden, and the animal resumes mid-loop when the band comes back on. This is harmless and may be intended, but the dead field suggests an unfinished rule.
**Fix:** Remove the field, or use it (reset the band's phase to 0 while `off`) and test that.

### IN-03: No freshness check on the hand-over word; the four words can also come from different windows

**File:** `eq.cpp:80` (`levels`), `eq.cpp:145` (writer), `eq.cpp:618` (reader)
**Issue:** `eq_meter_hand` writes the four band words separately and every 16 blocks. The frame function reads each once with no sequence number. Two consequences:

1. The four bands in one frame can come from different windows. That is harmless for animals.
2. If the host stops calling `eq_process` for the shown place (not shown from the repo either way), the last word stays forever. The frame function would keep the animals moving, and the tuning counters (`eq.cpp:626-628`) would count frozen frames.

The single-word stores themselves are atomic on this core, so there is no torn-word issue. This rests on host behaviour that the repository does not prove. The unit run showed silent and 0 dB bands staying still, so the host does keep calling `eq_process` in the observed cases.
**Fix:** If it ever matters, add one counter word that `eq_meter_hand` bumps and have the frame function decay the level to 0 when the counter has not moved for a few frames. Otherwise note the assumption in the `levels` comment.

### IN-04: The metering's difference has no checked headroom; `(u32)-d` is undefined at INT_MIN

**File:** `eq_filter.h:517-524` (`eq_meter_peak`)
**Issue:** `d = x[...] - ref[j]` is a signed subtraction. The comment says it "stays far inside 32 bits" because the sound is held at 2 FS between bands. The hold bounds the input (2^27), not the band's output, which a high-Q or +12 dB band can lift well above it. Test P runs full-scale noise through four +12 dB bands with no wrap, which is good evidence for those settings only. On a wrap the level would read small (a quiet animal under a loud sound), not crash. `(u32)-d` for `INT_MIN` is signed overflow in C++, though it cannot occur at the levels the filters reach.
**Fix:** Compute the magnitude without negating a signed value: `u32 a = (u32)(x - ref)` after casting both to `u32`, then `if (a > 0x80000000u) a = 0u - a;`. Or keep the code and add a test at the highest-Q settings for HP36 and LP36.

### IN-05: A check that always passes

**File:** `tests_page.cpp:1422`
**Issue:** `check(label, true, "a flier: its anchor row is %d ...", foot)` prints PASS whatever the anchor is. The branch is chosen by `foot == 108`, so the check asserts nothing for fliers.
**Fix:** Assert the actual property, for example that the flier's REST ink box straddles `foot` (`rest.y0 < foot && rest.y1 > foot`), or drop the line.

### IN-06: Dead code and one latent parser deviation in the generator

**File:** `gen_animals.py:1195-1199`, `gen_animals.py:178-181`
**Issue:**

1. The assertion on line 1194 (`n_drawn == len(ANIMALS)`) makes `projected` always equal `total`. The "projected for all animals" clause and its message are dead.
2. In `Pose.path`, after `Z` the current point is not reset to the start of the subpath, as SVG requires. A relative `m` after `Z` would start from the wrong point. No current drawing has `Z` followed by a lowercase move (checked by search), so it is latent.
3. Sprites with equal cover bytes at a different offset are stored again (`key` includes position). That costs cover bytes against the 160,000 budget. It is harmless today (130,354 bytes).

**Fix:** Remove the projection clause or keep it only for a partial roster. In `path`, set `x, y` to the subpath's first point on `Z`. Store `at` once per distinct `(w, h, stored)` and point several `EqSprite` entries at it.

### IN-07: An impossible-state guard on generated data

**File:** `eq_page.h:340`
**Category:** necessity
**Issue:** `if (sp.w == 0 || sp.h == 0) return;` defends against a zero-size sprite. The generator cannot emit one: `mask_of` (`gen_animals.py:342-355`) returns `None` for an empty layer, otherwise `w = c1 - c0 + 1 >= 1` and `h >= 1`, and `None` becomes `EQ_SPRITE_NONE` which the line above already returns on. The table is const and generated, not data across a trust boundary. It costs two compares per sprite on the frame path. This rests on the generator staying as it is, so it is judgment, not proof.
**Fix:** Drop the line, or keep it as a one-line assert in `gen_animals.py` (`assert w > 0 and h > 0`) where the invariant is made.

---

_Reviewed: 2026-11-27_
_Reviewer: Claude (gsd-code-reviewer)_
_Depth: standard_
