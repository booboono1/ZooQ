---
phase: 07-sound-reactive-animals
plan: 03
subsystem: page-animals
tags: [roster, tiger, rabbit, bird, big-pose, fall-off, cut-compensation, tuning-line, cover-4bit, mac-tests]

requires:
  - phase: 07-sound-reactive-animals
    provides: plan 07-01's whale, eq_react.h, eq_animals_fill and the generator; plan 07-02's metering tests and version 9
provides:
  - eq_react.h: EQ_ROSTER and eq_animal_of (D-01, D-02), EQ_COMP_Q8 and eq_level_for (a cut counted like a boost), the quarter-second fall-off in eq_react_step, eq_pose_now (BIG pose), eq_db_of, and eq_animals_fill's body for every band (roster, band off hides, BIG)
  - gen_animals.py and eq_animals.h: the tiger (crouch at three depths), the rabbit (hop, shadow on the line, dust rings), the bird (beak, arcs, notes 1 to 3), GAIN_ANIMALS and pose 12 (BIG) for the four, COVER_BITS 4
  - eq.cpp: the tuning record and the id 8 log line (LEVELS_SAID_MOST 128)
  - tests_page.cpp: K., S. NAME: for every drawn animal, S. end to end, tiger:, S. scene:, V., M., H., F., the silent and playing pages for the four
affects: [07-04, 07-05, 07-06, 07-07]

actuals:
  tokens: 16100        # chars/4 over the added lines of the four hand-written files (64,453 characters); eq_animals.h, generated, adds 96,681 more
  tasks: 3
  commits: 5
plan_head_before: 1bb52c12a74bb6c46b0ba257ffdae8fb90a2066c
plan_head_after: 9979a511d3c43b267ada1d3a391146a247845dfa

tech-stack:
  added: []
  patterns:
    - "eq_animals_fill reads the page's own EqPageIn (the corner's kind, off bit and readout) and the index of each band's kind: the Mac checks and paint() share the decision"
    - "the generator works out a ground animal's REST row shift before it draws the other poses, so a shadow can be put on the line whatever the hop"
    - "a sprite is shared only when its bytes and its place are the same (the key holds dx and dy)"

key-files:
  created: []
  modified: [eq_react.h, gen_animals.py, eq_animals.h, eq.cpp, tests_page.cpp]

key-decisions:
  - "COVER_BITS is 4: the four animals and their BIG poses came to 51,675 cover bytes at 8 bits, a projection of 180,863 for 14 (limit 160,000); at 4 bits 25,844 bytes and a projection of 90,454. Plan 01's remedy, built and tested there; the limit is not raised"
  - "The bigger whale and the bigger tiger are moved 2 px apart (BIG_DX): at 1.25 times, the whale's tail fin and the tiger's head touched (6 shared pixels in S. scene:)"
  - "The rabbit's shadow is a stroke of ry 1 centred on the line between rows 159 and 160, so it lies on rows 158 to 161 only; the plan's ry 2 would reach rows 157 to 162"
  - "Requirements ANIM-01, ANIM-04 and ANIM-05 are done for the main four on the Mac; ANIM-02 (a similar animal on a type change) stays open until plans 04 and 05 draw the ten others"

requirements-completed: [ANIM-01, ANIM-04, ANIM-05]

coverage:
  - id: D1
    description: "Each band's animal is the roster's for its kind (D-01, D-02), picked in eq_animals_fill; ochre's sound makes the tiger crouch at x 228 end to end; an animal not drawn yet paints nothing"
    requirement: "ANIM-02"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#K. (8 lines), S. end to end, tiger:"
        status: pass
    human_judgment: false
  - id: D2
    description: "The whale, tiger, rabbit and bird stand at x 172, 228, 282, 334 (the bird at y 108), nothing of them on row 160 but the rabbit's shadow, every mask within x 124 to 367 and y 60 to 161, no band's pixels on another's or on a corner's ink"
    requirement: "ANIM-01"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#S. whale:, S. tiger:, S. rabbit:, S. bird: and S. scene:"
        status: pass
    human_judgment: true
    rationale: "Whether the drawings look right, face left and keep their weight is Jonah's call on the sheets (plan 06)"
  - id: D3
    description: "Louder is a bigger move at one tempo: the crouch a third, two thirds and all of board O's, the hop -10, -21, -32 px with a wider shadow, 1, 2, 3 notes, the spray taller; ticks of 120 ms exactly, a loop every 480 ms"
    requirement: "ANIM-04"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#S. tiger:, S. rabbit:, S. bird:, S. whale:, M."
        status: pass
    human_judgment: false
  - id: D4
    description: "The level falls a quarter each 17 ms (below -36 dB after 15 frames), a cut counts like a boost (within 0.1 dB at three amplitudes, the same strength), a loop that has begun finishes and ends at rest"
    requirement: "ANIM-04"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#V., M."
        status: pass
    human_judgment: false
  - id: D5
    description: "A silent band stands still; a band held off paints no animal; the effect off paints none; a gain readout on a kind with gain shows the BIG pose and none on a kind without"
    requirement: "ANIM-05"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#M. (silent), H., F."
        status: pass
    human_judgment: false
  - id: D6
    description: "eq_frame feeds the animals the shown place's levels only and clears them with the tuning record when the shown place changes; the id 8 tuning line reaches the unit's log"
    requirement: "ANIM-04"
    verification:
      - kind: other
        ref: "build3 and bfin-elf-objdump (UND list); read in the code"
        status: pass
    human_judgment: true
    rationale: "eq.cpp is not compiled on the Mac: this glue and the line itself are seen only on the unit (plan 07, steps 2 to 7)"

duration: about 35 min (not timed at the start)
completed: 2026-11-28
status: complete
---

# Phase 7 Plan 03: the roster, the tiger, rabbit and bird, the reaction rules and the page's states Summary

**Each band's animal now comes from board M's roster by its kind; the whale, tiger, rabbit and bird (our own drawings, with a bigger pose while a gain shows) react on the Mac with the level falling a quarter each 17 ms, a cut counted like a boost and a loop that always finishes; a band held off and the effect off hide them; and eq.cpp writes a tuning line (id 8) for the unit. Nothing ran on the unit.**

## What was built

- **Roster (eq_react.h).** `EQ_ROSTER[4][6]` in `OFFERS` order and `eq_animal_of(band, index)` (an index above 5 gives the band's main animal). `eq_animals_fill` now reads `index[b]`, the page's kinds, off bits and readouts and decides the whole spot: animal from the roster, pose from `eq_pose_now`, hidden from the band's off bit (D-13; the effect's state is already the page's, D-14). `eq.cpp`'s `paint()` did not change: it already called it.
- **Reaction rules (eq_react.h).** `EQ_FRAME_MS` 17, `EQ_DECAY_MOST` 8, `EQ_LEVEL_MOST` 2^28; `EQ_COMP_Q8[25]` (256 x 10^(h/40), 256 to 1019, written from python once); `eq_level_for` (a bell's or shelf's cut multiplied by 10^(|g|/20), others never; `(word >> 8) x factor`, below 2^30, no 64-bit multiply, no division); `eq_react_step` counts the whole 17 ms steps by subtraction (at most 8, then `frame_at = ms`), lets the level fall by a quarter each time and takes the larger of it and the new reading; `eq_pose_now` (BIG while a gain readout lives on a kind with gain, the loop going on underneath); `eq_db_of` (3 dB steps by counting doublings). `EqReactAll` gained `frame_at`.
- **Drawings (gen_animals.py -> eq_animals.h).** The tiger (board O's body, legs, head, ears, tail, stripes; the crouch as a third, two thirds and all of board O's, build and settle half of it, the feet on row 159 in every pose), the rabbit (squash, one stretched air body for the three strengths with pose dy -10, -21, -32, a shadow on the line 14, 18, 22 px wide at peak only, 2, 3, 4 dust rings at settle), the bird (a flier at y 108: beak opening, arcs, one, two, three notes at peak, notes drifting up fainter at settle). `GAIN_ANIMALS` (whale, tiger, bear, rabbit, squirrel, bird) and pose 12 (BIG: REST at 1.25 times, feet still on row 159, asserted present exactly for the drawn animals of the set). The generator now works out a ground animal's row shift from REST first, takes each pose's own shift for BIG, asserts every mask's top at row 60 or lower and a shadow on the line's rows, and keys a shared sprite by its bytes and its place.
- **Tuning line (eq.cpp).** `tuning` (frames, lines, most/moving/strong per band) cleared with the reaction state when the shown place changes; every 256 frames with the page up, when a band moved, `op1f_log(3, LOG_FILE, 8, "eq: 256 frames of place %u: most %d/%d/%d/%d dB, moving %u/%u/%u/%u, strength 3 %u/%u/%u/%u", ...)` in band order blue, ochre, grey, red, 128 lines at most (`LEVELS_SAID_MOST`).
- **Tests (tests_page.cpp).** K. roster (4 bands, never-offered places, HP and LP one animal, step 0 to 1 and 1 to 2, `eq_animals_fill` with the places 1, 2, 3, 5); `end_to_end` generalised to a band (the whale as before, the tiger new); S. NAME: for every animal whose REST has ink (ink in all 10 poses, feet row or flier anchor row, nothing on row 160, every mask in x 124 to 367 and y 60 to 161, weight class 0.6 to 1.5 for the band's other animals once drawn); S. tiger:, S. rabbit:, S. bird:, S. whale: (the parts that are one animal's); S. scene: (no pixel shared between bands over every pose of every drawn animal, none on a corner's ink in the widest-readout scene); V., M., H., F.; the silent and playing pages now put all four main animals through `eq_animals_fill`.

## Task commits

1. **Task 1 (tracer): the roster and the tiger end to end** - `6de7edb` (feat)
2. **Task 2: the rabbit, the bird and the BIG poses** - `7f9c330` (feat)
3. **Task 3 (TDD):** RED `2d8e891` (test: V., M., H., F. failing on their assertions: 12 FAIL lines, with the new names as neutral stubs in eq_react.h so the tests compile), GREEN `6daa843` (feat: the rules, 0 failures at once), `9979a51` (feat: the tuning line in eq.cpp)

**Plan metadata:** the commit that adds this file, then one for STATE.md, ROADMAP.md and REQUIREMENTS.md.

## What ran on the Mac, and what did not

Ran, with results:

- `python3.12 -I gen_animals.py`: twice, `eq_animals.h` byte-identical (cmp); last line `cover: 25844 bytes, 4 of 14 animals drawn, projected for 14: 90454 (limit 160000), COVER_BITS 4`. At 8 bits the same drawings gave 51,675 bytes and a projection of 180,863, which the gate refused; `COVER_BITS = 4` was set as plan 01's remedy says.
- `clang++ -std=c++14 -O2 -Wall` of `tests_page.cpp` and `/tmp/eq_page_tests`: **0 failure(s)**, with K., S. (whale, tiger, rabbit, bird, scene, end to end, end to end tiger), V., M., H., F. lines all PASS. `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp` exits 0.
- `/tmp/eq_tests`: **0 failure(s)** (unchanged; the audio side was not touched).
- `S. end to end, tiger:` ochre's bell, step 111, +12 dB, a sine of 0.25 of full scale at 494 Hz: the animal is the tiger; first hand-over at 1023 ms, word 49,867,402 (strength 3); out of rest at 1136 ms (113 ms later, under two ticks); peak at strength 3 at 1255 ms with ink in x 196 to 260; no mask of the page's middle outside that range; at 0 dB 71 of 71 frames in rest.
- **V.** the cut compensation on ochre's bell at -12 and +12 dB, one 494 Hz sine, through `eq_block` and `eq_meter_hand`: amplitude 0.004 of full scale: cut -38.5 dB, boost -38.5 dB, strength 1 and 1; 0.025: -22.6 and -22.6 dB, strength 2 and 2; 0.25: -2.6 and -2.6 dB, strength 3 and 3 (within 1 dB was the limit, they agree to the 0.1). A doubled amplitude gives 4,001,024 and 8,002,048 (ratio 2.0000). `EQ_COMP_Q8` equals 256 x 10^(h/40) to the unit. `eq_db_of` gives 0, -3, -6, -48, -99 at the plan's five words.
- **M.** the decay: from full scale with words of 0 the level is below -36 dB (1,063,604) after **15 frames** of 17 ms; a 600 ms gap falls 8 times (6,718,464) and steps one tick; a steady word gives 16 phase changes in 2000 ms, each on its tick to the millisecond (5120, 5240, ...) in the order 1, 2, 3, 0; a word of 1.2 x EQ_T1 then 0 leaves phases 2 and 3 as loop poses at strength 0 shown as strength 1, then REST for good; the clock from 0xFFFFFF00 ticks 16 times 120 ms apart; two bands with the same words, and the bands stepped in reverse order, show the same poses over 235 frames; a frame at the same ms changes nothing; a band at 0 stays at rest for 59 frames.
- **H.** blue held off (also with a gain readout on its corner): 0 masks of its animal, 2 each of the other three, 38 dashes; each of the others likewise; the effect off with the animals at their peak: 0 animal masks, 11 masks of SWITCHED OFF, 38 dashes. **F.** a gain readout live on the low shelf, both bells and the high shelf: BIG pose, its ink mask painted; at 1500 ms the loop pose again; none on HP 12, notch, band-pass, LP 24, nor for a Q or type readout; none with the effect off. **F. NAME BIG:** whale 56 px wide at BIG against 46, tiger 52 against 42, rabbit 40 against 32, bird 48 against 38, ground animals' lowest ink row 159.
- `python3.12 -I gen_glyphs.py`: `eq_glyphs.h` unchanged (git status clean for it).
- `build3` (the pack build): builds (71,148 bytes after the last commit; 59,176 after task 1), 'eq' version 9. `bfin-elf-objdump -t build/eq.cpp.o | grep '\*UND\*' | grep -v ' op1f_'`: empty. `eq_process`'s `LINK` still 0x198 (408 bytes): the audio thread was not touched.
- `python3.12 -I tools/publish_check.py --forms-only /Users/jonah/open-field-projects/zooq`: 100 files, 0 refused, answer 0.
- Preview sheets in `/private/tmp/claude-501/-Users-jonah-open-field-eq/504019db-5300-4e15-88dc-20e29211ba3d/scratchpad/p7-preview/` (outside any repository): `animal-tiger`, `animal-rabbit`, `animal-bird` (and `animal-whale`), `silent` and `playing`, each with an `@2x` twin; PNG copies of the 2x sheets made with `sips`. I looked at the sheets and the playing page as pictures: the crouch deepens, the rabbit rises with a wider shadow, the bird's notes grow in number, the four stand on the line without touching.

**Did not run, and nothing here is proof it works on the unit:**

- **Nothing ran on the unit.** The levels the animals show with real sounds, the thresholds (-48, -30, -12 dB), the 120 ms tempo, the quarter-second fall-off and the cut compensation against real music, the frame time with four animals painted (at 4-bit cover the frame side unpacks each sprite before painting it), the look on the real screen and the id 8 line itself are all unmeasured.
- **eq.cpp's glue is not compiled on the Mac.** That `eq_frame` feeds `eq_react_step` the shown place's levels only (`levels[shown]`), clears the reaction state and the tuning record when the shown place changes, that `paint()` fills the page from `w_off` and `eq_readout_live`, and the tuning line are read in the code and built by `build3`, and are seen on the unit (plan 07, steps 2 to 7). The Mac tests cover everything `eq_animals_fill`, `eq_react_step` and the rest decide, the code both call.
- The drawings and the facing left are checked by eye on the sheets only (plan 06): Jonah decides.

## Decisions Made

- COVER_BITS 4 (see Deviations, and the figures above).
- A BIG pose is REST drawn at 1.25 times about the anchor, then moved sideways by `BIG_DX` (whale -2 px, tiger +2 px) so two bigger animals never touch.
- The rabbit's shadow is a stroke of ry 1 on the line between rows 159 and 160.
- The tiger's ears, forehead stripes and nose follow its head through the crouch; its tail rises with the crouch's depth.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 3 - Blocking] The cover projection gate refused 8 bits**
- **Found during:** Task 2 (first generator run with the rabbit, bird and BIG poses)
- **Issue:** 51,675 cover bytes for four animals, projected 180,863 for 14, above the limit 160,000.
- **Fix:** `COVER_BITS = 4`, which plan 01 built, tested and the plan names as the remedy (25,844 bytes, projected 90,454). The limit was not raised. Everything was run again at 4 bits (tests, pack build, UND list).
- **Files modified:** gen_animals.py, eq_animals.h
- **Commit:** 7f9c330

**2. [Rule 1 - Bug in the plan's figures] The rabbit's shadow ry 2 would break the rows the plan asserts**
- **Found during:** Task 2 (design)
- **Issue:** a stroke of 1.5 px on an ellipse of ry 2 centred on row 160 covers rows 157 to 162; the plan also asserts the shadow lies on rows 158 to 161 only.
- **Fix:** ry 1, centred on the line between rows 159 and 160: rows 158 to 161 exactly; its widths are rx 6, 8, 10 as the plan says (14, 18, 22 px wide).
- **Files modified:** gen_animals.py
- **Commit:** 7f9c330

**3. [Rule 1 - Bug] The bigger whale and the bigger tiger touched**
- **Found during:** Task 2 (S. scene: showed 6 shared pixels between bands 0 and 1 at x 202, y 137)
- **Issue:** at 1.25 times the whale's tail fin (right edge 204.6) meets the tiger's head (left edge 202.5); the plan requires no pixel of one band's animals to be another band's.
- **Fix:** `BIG_DX`: the bigger whale 2 px left, the bigger tiger 2 px right.
- **Files modified:** gen_animals.py
- **Commit:** 7f9c330

**4. [Rule 1 - Latent bug] A shared sprite ignored its place**
- **Found during:** Task 2 (the BIG poses use their own row shift)
- **Issue:** the generator stored identical cover bytes once whatever their dx and dy, so two poses with the same bytes at different places would have painted at the first one's place.
- **Fix:** the sharing key holds the sprite's place as well. The earlier poses (whale, tiger) shared nothing that differed, so only the new poses needed it.
- **Files modified:** gen_animals.py
- **Commit:** 7f9c330

**5. [Rule 1 - Bug in my check] The tiger's ink box top rises with the crouch**
- **Found during:** Task 1 (first run of S. tiger:)
- **Issue:** the tail goes up in the crouch, so the ink box's top row does not show the body going down.
- **Fix:** the check uses the cover-weighted mean row of the head and body columns (x 198 to 238), which rises with the crouch (146.11 at rest to 149.80 at peak strength 3).
- **Files modified:** tests_page.cpp
- **Commit:** 6de7edb

### Other notes

- **TDD order.** The RED commit carries neutral stubs of the new names in `eq_react.h` (the tests then compile and fail on their assertions: 12 FAIL lines, among them the comp table, the cut against the boost, `eq_db_of`, the fall-off, the 600 ms gap, the same-ms frame, a band held off and the BIG pose); GREEN made all of them pass on the first run with no change to a figure. The format of the C++ checks is not one `gsd_run check tdd-red-evidence` reads, so no evidence record was written.
- **Requirements.** ANIM-02 (a similar animal on a type change) is listed in the plan's frontmatter, but only four of the 14 animals are drawn and the pop (D-16) is not drawn for any, so it is not marked done; ANIM-01, ANIM-04 and ANIM-05 are, for the main four, on the Mac.
- **S. end to end, tiger:** the other three animals are hidden after `eq_animals_fill` (only in that check) so that every mask in the middle of the page is the tiger's.

---

**Total deviations:** 5 auto-fixed (3 Rule 1 in figures or code, 1 latent Rule 1, 1 Rule 3). **Impact:** no change to what the plan delivers beyond 4-bit cover, a 1 px thinner shadow ellipse and a 2 px sideways move of two BIG poses.

## Known Stubs

| Where | What |
|---|---|
| gen_animals.py `drawing` | the ten other animals (elephant, rhino, zebra, lion, bear, hedgehog, cat, squirrel, bat, butterfly) are not drawn: the roster names them and they paint nothing; the pop poses (10, 11) are drawn for none (plans 07-04 and 07-05) |

Plan 01's stub of `eq_animals_fill` (bands 1 to 3 hidden) is gone and is marked fixed in `.planning/WINDOWS.md`; the generator's stub (entry 2) stays open.

## Threat Flags

None: no new endpoint, auth path or file access; the new log line (id 8) carries only counts and dB figures from the frame function.

## Open items for later plans

- Jonah decides on plan 06's sheets: the drawings of the tiger, rabbit and bird, the stroke weight, whether the BIG pose (a still pose while the gain shows, RESEARCH OQ4) and the cut compensation (OQ3) are what he meant, the whale on the line or floating.
- `EQ_T1` to `EQ_T3`, the 120 ms tick and the quarter fall-off are first values; the id 8 lines of a unit run (plan 07) tune them.
- The cover is 4-bit: the frame time with the unpacking is for plan 07's log to show.
- Plans 04 and 05 draw the ten other animals; `S. NAME:` and `S. scene:` check each as soon as it is drawn (weight class, rows, no shared pixel between bands), so the animals of one band must stay clear of the other bands' stretches.

## Self-Check: PASSED

- Files found: eq_react.h, gen_animals.py, eq_animals.h, eq.cpp, tests_page.cpp.
- Commits found as ancestors of HEAD: 6de7edb, 7f9c330, 2d8e891, 6daa843, 9979a51; `git rev-list --count` from the plan's start (1bb52c1) to HEAD is 5.
- Acceptance checks run after the last code commit: `/tmp/eq_page_tests` 0 failures with K., S. end to end, tiger:, V., M., H., F. lines PASS; `/tmp/eq_tests` 0 failures; c++11 guard 0; generator deterministic, last line as above; `build3` and the UND list; `EQ_COMP_Q8` 2, `eq_pose_now` 2, `eq_animals_fill` 15 in tests_page.cpp, `LEVELS_SAID_MOST` 2 and the id 8 `op1f_log` 1 in eq.cpp; `eq_glyphs.h` unchanged; the sheets exist only in the scratchpad.
