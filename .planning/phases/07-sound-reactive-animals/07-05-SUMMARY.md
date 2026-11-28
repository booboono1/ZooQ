---
phase: 07-sound-reactive-animals
plan: 05
subsystem: page-animals
tags: [hedgehog, cat, squirrel, bat, butterfly, roster-complete, cover-4bit, mac-tests]

requires:
  - phase: 07-sound-reactive-animals
    provides: plan 07-04's pop poses and the press+turn rule, the nine drawn animals, COVER_BITS 4 and the page tests
provides:
  - gen_animals.py and eq_animals.h: the hedgehog, cat, squirrel (with its BIG pose), bat and butterfly (12 poses each, 13 for the squirrel), so all 14 animals are drawn; the completeness asserts of the roster
  - tests_page.cpp: S. end to end, hedgehog:, S. hedgehog:, S. cat:, S. squirrel:, S. bat:, S. butterfly:, S. roster:, the K. lines for grey's four kinds, red's six kinds and the whole roster, and a grey-clear-of-neighbours check in S. scene:
affects: [07-06, 07-07]

actuals:
  tokens: 9347         # chars/4 over the added lines of gen_animals.py and tests_page.cpp (37,387 characters); eq_animals.h, generated, adds 212,336 more characters
  tasks: 3
  commits: 3
plan_head_before: a6b8d64aa521880ffea6c11cf81c024b8c7eb12d
plan_head_after: 892a9907529f68a993b25f42dd70baa2ae8e3cb8

tech-stack:
  added: []
  patterns:
    - "a small animal that faces right in its template is drawn as it is and wrapped in one ('mirror',) push, so the cat and the squirrel face left with no coordinate flipped by hand"
    - "a flier's beat is a transform of its wings about their roots (the bat) or about the body's axis (the butterfly); the strength is the angle, the width and the pose's dy"
    - "the generator's completeness assert runs before anything is written: REST, poses 1 to 9 and both pops with ink for every animal, BIG exactly for GAIN_ANIMALS, all 14 drawn"

key-files:
  created: []
  modified: [gen_animals.py, eq_animals.h, tests_page.cpp]

key-decisions:
  - "COVER_BITS stays 4: all 14 animals take 130,354 cover bytes (limit 160,000, not raised); the projection never went above 134,663 after the first animal of this plan"
  - "The squirrel's BIG pose is moved 3 px left of its anchor (BIG_DX), as the whale's and the tiger's are, so that its bigger tail stays clear of red's bat in the S. scene: check"
  - "The bat is drawn at scale 0.76 (54 x 19 at rest, the bird's 38 x 26) because 0.85 put it above 1.5 times the bird's width"
  - "SETTLE for the bat is the wings level, which is REST's drawing, so its three settle poses share REST's sprites (no cover spent on them)"

requirements-completed: [ANIM-02, ANIM-04, ANIM-01]

coverage:
  - id: D1
    description: "Grey's press+turn from BELL to NOTCH (place 0 to 1) brings the hedgehog in with the pop, and a sine of 0.25 of full scale at 1,974 Hz (step 159, the notch's own frequency) makes it bristle at x 282, all its masks inside x 250 to 314"
    requirement: "ANIM-02"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#S. end to end, hedgehog:, K. a press+turn step of grey from place 0 to 1"
        status: pass
    human_judgment: false
  - id: D2
    description: "Each of the five has its own drawing and four-frame action in three strengths: the hedgehog's spikes 125, 123, 121 against REST's top row 128, the cat's back 3, 5, 7 rows above REST's, the squirrel's tail turned further over its back (right edge x 303 at REST, 299, 296, 294), the bat's pose dy -2, -4, -6 with its wings deeper, the butterfly's pose dy -3, -6, -9 with its wings 22, 18, 14 px wide against 42"
    requirement: "ANIM-04"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#S. hedgehog:, S. cat:, S. squirrel:, S. bat:, S. butterfly:"
        status: pass
    human_judgment: true
    rationale: "Whether the five drawings look right and whether their actions read as a bristle, an arch, a flick, a flap and a beat is Jonah's call on the sheets (plan 06, D-03)"
  - id: D3
    description: "The roster is complete: 14 of 14 animals have ink in REST, the nine loop poses and both pops, BIG for exactly whale, tiger, bear, rabbit, squirrel and bird, every kind of every band (20 places) paints an animal with ink, and together they are all 14; LP 6, 12, 24 and 36 are one bat"
    requirement: "ANIM-02"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#S. roster:, K. every kind of every band, K. red's high shelf, LP 6, LP 12, LP 24, LP 36 and notch"
        status: pass
      - kind: other
        ref: "python3.12 -I gen_animals.py (its assert refuses a roster with a pose missing: tried with the bat's peak2 left out in the scratchpad, it stopped with 'bat: pose 5 (peak2) has no ink sprite')"
        status: pass
    human_judgment: false
  - id: D4
    description: "Weight class and footing: each of the ten animals that are not their band's main one is 0.6 to 1.5 times its main animal's rest box in width and height; the ground animals stand on row 159 in REST and all nine loop poses; the fliers hang at row 108 and x 334; every mask lies within x 124 to 367 and rows 60 to 161; no pixel of one band's animals in any pose is another band's, none is on a corner's ink in the widest-readout scene, and grey's animals touch neither ochre's nor red's"
    requirement: "ANIM-02"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#S. NAME: lines for all 14, S. roster:, S. scene: (three lines)"
        status: pass
    human_judgment: false
  - id: D5
    description: "The cover of all 14 animals is 130,354 bytes at COVER_BITS 4 (limit 160,000) and the pack builds with only op1f_* undefined names"
    requirement: "ANIM-02"
    verification:
      - kind: other
        ref: "python3.12 -I gen_animals.py (last line); build3 and bfin-elf-objdump (UND list)"
        status: pass
    human_judgment: true
    rationale: "The pack is 178,208 bytes and was never run on the unit: how it loads, the frame time with all fourteen animals unpacked from 4-bit cover and the look of the fliers at row 108 are seen on the unit (plan 07)"

duration: about 25 minutes (not timed at the start)
completed: 2026-11-28
status: complete
---

# Phase 7 Plan 05: the hedgehog, cat, squirrel, bat and butterfly, and the whole roster Summary

**Grey's and red's every kind now paints its own animal (the notch a hedgehog that bristles, the band-pass a cat that arches its back, the high shelf a squirrel that flicks its tail and grows for a gain readout; red's LP 6 to 36 one bat that flaps, its notch a butterfly that beats its wings), each in three strengths with the pop from the generator's rule, and the generator now refuses a roster with any animal or pose undrawn: 14 of 14 animals, 130,354 cover bytes at 4 bits. Nothing ran on the unit.**

## What was built

- **The hedgehog (grey, notch).** Ten spikes along a round back, a small head with a pointed nose, an ear, an eye, two legs; each spike's tip is in the band's colour. It bristles (D-03): BUILD the body puffed (1.05 to 1.07 about the belly), PEAK the spikes 1.3, 1.6 and 2.0 times their rest length (6 units, D-09) and standing up from the back, SETTLE the spikes lower again. Scale 1.0, rest box 47 x 32 against the rabbit's 32 x 43.
- **The cat (grey, band-pass).** Drawn facing right and mirrored: body, head, two ears, eye, whiskers in the accent, a curled tail. It arches its back: PEAK the back 3, 5, 7 px above rest (the body's top half raised into an arch, the head a little lower), the tail up, 1, 2, 3 fur ticks in the accent; BUILD the back rising (1 to 2 px), SETTLE coming down (2 to 4 px, the ticks fainter). Scale 1.0, rest box 47 x 33.
- **The squirrel (grey, high shelf; BIG).** Drawn facing right and mirrored: body tilted head up, head, ear, eye, a big tail with its inner line in the accent. The tail is turned about its root: BUILD 8 to 14 degrees back, PEAK 20, 40, 60 degrees up and over the back with 1, 2, 3 motion lines in the accent, SETTLE 8, 14, 20. Scale 1.0, rest box 39 x 38; its BIG pose is 48 wide (REST 39), moved 3 px left.
- **The bat (red, LP 6/12/24/36).** A flier at x 334, row 108, seen from the front: two wings with a scalloped lower edge and three ribs in the accent, a body, two ears, two eyes, small feet. BUILD the wings raised 28 to 36 degrees, PEAK beaten down 22, 32, 42 degrees with the body bobbing up by pose dy -2, -4, -6, SETTLE the wings level (REST's drawing). Scale 0.76, rest box 54 x 19 against the bird's 38 x 26.
- **The butterfly (red, notch).** A flier at x 334, row 108: four wings (two upper and two lower, with spots in the accent), a body, two antennae. The wings are narrowed about the body: BUILD 0.80 to 0.64 of their width, PEAK 0.50, 0.38, 0.26 with a rise of pose dy -3, -6, -9, SETTLE 0.72 to 0.62. Scale 1.0, rest box 42 x 30.
- **Poses 10 and 11 (the pop)** of all five come from the pop rule of plan 07-04 (REST scaled about the feet, or about the anchor for the fliers); no drawing of their own.
- **The roster's completeness (gen_animals.py).** Before anything is written the generator asserts, for each of the 14 animals, ink in REST, poses 1 to 9, 10 and 11, and in BIG exactly for `GAIN_ANIMALS`; and that all 14 have a rest pose with ink (`n_drawn == 14`). The cover limit assert and the projection gate stay; the last line now reads `14 of 14 animals drawn` with the projection equal to the total.
- **Tests (tests_page.cpp).** `S. end to end, hedgehog:` (grey alone at NOTCH, step 159 = 1,974 Hz, a sine of 0.25 FS at that frequency, one press+turn step from place 0); `S. hedgehog:`, `S. cat:`, `S. squirrel:`, `S. bat:`, `S. butterfly:` for each one's own action and facing; `K.` for grey's step from 0 to 1 with the pop, grey's four kinds, a gain readout on grey's high shelf (squirrel BIG) and band-pass (the cat in its loop pose), red's six kinds and the full roster; `S. roster:` (14 drawn, BIG for exactly six, weight class of the ten); and in `S. scene:` a check that grey's animals touch neither ochre's nor red's in any pose.

## Task commits

1. **Task 1 (tracer): grey's notch brings the hedgehog in** - `dde8901` (feat). The tracer gate (`human_verify_mode` end-of-phase, `auto_advance` off, an automated-only `<verify>`) was the tracer's own verify: the generator, the page tests, the c++11 guard, `build3` with its UND list and the sheet all passed before the commit and the plan went on to the other four.
2. **Task 2: the cat and the squirrel** - `4ea63a0` (feat)
3. **Task 3: the bat and the butterfly, and the completeness asserts** - `892a990` (feat)

**Plan metadata:** the commit that adds this file, then the commit for STATE.md, ROADMAP.md and `.planning/WINDOWS.md`.

## What ran on the Mac, and what did not

Ran, with results:

- `python3.12 -I gen_animals.py`, twice after each task, `eq_animals.h` byte-identical (cmp). Last line after each task: task 1 `cover: 93200 bytes, 10 of 14 animals drawn, projected for 14: 130480`; task 2 `115425 bytes, 12 of 14, projected 134663`; task 3 `cover: 130354 bytes, 14 of 14 animals drawn, projected for 14: 130354 (limit 160000), COVER_BITS 4`. The gate never refused; the limit was not raised and `COVER_BITS` was already 4 from plan 07-03. The projections each plan printed: 07-01 63,336 (8 bits); 07-03 180,863 at 8 bits, so 4 bits (90,454); 07-04 122,135 with nine drawn; then 130,480, 134,663 and the final 130,354 here. `EQ_ANIMAL_UNPACK_MOST` 2,850 (unchanged: no sprite is larger than the bear's or the whale's BIG).
- `clang++ -std=c++14 -O2 -Wall` of `tests_page.cpp` and `/tmp/eq_page_tests`: **0 failure(s)**, 348 lines ending PASS. `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp` exits 0. `/tmp/eq_tests`: **0 failure(s)** (the audio side was not touched).
- `S. end to end, hedgehog:` grey alone at NOTCH, step 159 (1,974 Hz), a sine of 0.25 of full scale at that frequency, one press+turn step from place 0 at 1000 ms: the animal is the hedgehog; first hand-over at 1023 ms, word 16,777,144 (strength 2, just under `EQ_T3` 16,856,984); out of rest at 1255 ms, 232 ms after the hand-over (limit 240, the pop holds the loop at rest until 1210 ms); a peak pose (5) at 1374 ms with ink in x 250 to 314 above row 160; 0 masks outside x 250 to 314 in the middle of the page.
- `K.` a press+turn step of grey from place 0 to 1 (was 0, index 1, turns 1): the rabbit at REST before it, then the hedgehog's squash (pose 10) at 0 ms and overshoot (pose 11) at 70 ms, each ink mask at grey's spot; place 1 with no gesture paints the hedgehog at REST and not the rabbit. Grey's four kinds paint rabbit, hedgehog, cat, squirrel (4 of 4 REST masks on the painted page); a gain readout on grey's high shelf paints the squirrel at BIG (pose 12), on the band-pass the cat at its loop pose; red's six kinds paint bird, bat x 4, butterfly (6 of 6); every kind of every band (20 places) paints an animal with ink and together they are all 14.
- Each one's action, as the S. lines read it: hedgehog top row 128 at REST and 125, 123, 121 at PEAK, the tips' cover 14,722 at REST and 17,391, 20,026, 23,647, SETTLE's top rows 128, 127, 127; cat's back 3, 5, 7 rows above REST's (BUILD 1, 2, 2; SETTLE 2, 3, 4); squirrel's right edge x 303 at REST, 299, 296, 294 at PEAK, 305, 306, 307 at BUILD, 301, 300, 299 at SETTLE; bat pose dy -2, -4, -6 and a box 18, 20, 23 rows high at PEAK, BUILD's left wing top row 91, 90, 90 against 97 at REST; butterfly pose dy -3, -6, -9 and a box 22, 18, 14 px wide against 42.
- Rest boxes (ink, w x h) and scales, beside the band's main animal: rabbit (0.95) 32 x 43; **hedgehog (1.0) 47 x 32, cat (1.0) 47 x 33, squirrel (1.0) 39 x 38** (BIG 48 wide); bird (0.95) 38 x 26; **bat (0.76) 54 x 19, butterfly (1.0) 42 x 30**. All 0.6 to 1.5 times in width and height (the widest: hedgehog and cat 1.47 times, the bat 1.42). Squash and overshoot (w x h): hedgehog 54 x 25 and 44 x 36, cat 53 x 26 and 43 x 37, squirrel 45 x 29 and 36 x 42, bat 62 x 16 and 50 x 21, butterfly 48 x 23 and 38 x 34.
- `S. scene:` over all 14 animals: 0 shared pixels between bands in any pose, 0 on a corner's ink (2,518 corner pixels), and 0 touching pixel pairs between grey's animals and ochre's or red's.
- `python3.12 -I gen_glyphs.py`: `eq_glyphs.h` unchanged. `build3`: builds, 'eq' version 9, **178,208 bytes** after the last commit (140,332 after task 1, 162,960 after task 2; 125,456 before this plan); `bfin-elf-objdump -t build/eq.cpp.o | grep '\*UND\*' | grep -v ' op1f_'`: empty after every task. `python3.12 -I tools/publish_check.py --forms-only /Users/jonah/open-field-projects/zooq`: 104 files, 0 refused, 103 passed, 1 not judged, answer 0.
- The completeness assert was tried in the scratchpad with the bat's peak2 pose left out: the generator stopped with `bat: pose 5 (peak2) has no ink sprite: the roster is not complete` and wrote nothing.
- Preview sheets in `/private/tmp/claude-501/-Users-jonah-open-field-eq/504019db-5300-4e15-88dc-20e29211ba3d/scratchpad/p7-preview/` (outside any repository): `animal-hedgehog`, `animal-cat`, `animal-squirrel`, `animal-bat`, `animal-butterfly`, each with an `@2x` twin and a PNG copy of the 2x sheet (`animal-NAME-2x.png`); every pop cell is filled and the squirrel's BIG cell too. I looked at the five sheets as pictures: the hedgehog's spikes lengthen and stand up, the cat's back arches with the tail up and ticks, the squirrel's tail folds over its back with lines above it, the bat's wings go from a V to a beat down and the butterfly folds to a narrow bar.

**Did not run, and nothing here is proof it works on the unit:**

- **Nothing ran on the unit.** Whether the new animals look right on the display, whether red's fliers at row 108 read well above the corner, how the pops look, the frame time with 14 animals' cover unpacked at 4 bits, and the load of a pack of 178,208 bytes (it was 71,148 before plan 07-04) are unmeasured. There is no pack size limit in what I read, but I did not look for one on the unit.
- **The drawings and how they read at their size** are checked by eye on the sheets only: Jonah decides at plan 06 (D-03). The accent is grey on the sheets for grey's animals and the page, so the tips, whiskers and the squirrel's lines are not easy to tell from the ink there.
- eq.cpp was not touched in this plan: the glue it has from plan 07-04 is as before.

## Decisions Made

- COVER_BITS stays 4 and the limit stays 160,000: 130,354 bytes for all 14.
- The squirrel's BIG is shifted 3 px left (BIG_DX) so it never meets the bat's wing; the bat is 0.76 so it stays within 1.5 times the bird's width.
- The bat's SETTLE is the wings level (REST's drawing), as the plan says; the three settle poses share REST's sprites.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug in my drawing] The first hedgehog was wider than 1.5 times the rabbit**
- **Found during:** Task 1 (S. hedgehog: weight class showed 53 x 29)
- **Issue:** the first design (a long head, a flat body) was 53 px wide against a limit of 48, and its width and height could not both be in class by scaling alone.
- **Fix:** a rounder body (rx 13, ry 11), a smaller head and longer rest spikes (6 units): 47 x 32.
- **Files modified:** gen_animals.py
- **Commit:** dde8901

**2. [Rule 1 - Bug in my drawing] The cat's whiskers (and then the bat and the squirrel's BIG) reached a neighbour's pixels**
- **Found during:** Task 2 and Task 3 (S. scene: showed 3 shared pixels at x 250 y 144, bands 1 and 2, and later 10 at x 305 y 114, bands 2 and 3)
- **Issue:** the cat's whiskers, widened by the pop's squash, reached ochre's tiger and lion at x 250; the bat at 0.85 and the squirrel's BIG tail met at x 305.
- **Fix:** shorter whiskers; the bat at scale 0.76; the squirrel's BIG moved 3 px left. A new `S. scene:` check also fails if grey's animals touch ochre's or red's (0 touching pixel pairs now).
- **Files modified:** gen_animals.py, tests_page.cpp
- **Commit:** 4ea63a0, 892a990

**3. [Rule 1 - Bug in my drawing] The bat's wings turned the wrong way**
- **Found during:** Task 3 (the sheet and the BUILD check: the raised wings were lower than REST's)
- **Issue:** the wing's turn was given the wrong sign, so BUILD drooped and PEAK raised the wings.
- **Fix:** the sign; BUILD now raises the left wing's top to row 91, 90, 90 against 97 at REST.
- **Files modified:** gen_animals.py, tests_page.cpp
- **Commit:** 892a990

### Other notes

- **The hedgehog's end to end reaches strength 2, not 3**, as the elephant's did: the notch removes the sine but the word is 16,777,144, 79,840 under `EQ_T3`. The check asks for the animal, the leave-rest time and the masks, which it meets; a 0.3 FS sine would reach 3 (plan 04 says the same of HP 6).
- **The plan's 'S. scene:' wording** says the scene check keeps the squirrel's tail clear of red's fliers; the existing check only refuses shared pixels, so I added the touching check for grey (above). The whale and the lion (bands 0 and 1) do touch at x 200, y 139 (the whale's BIG tail fin and the lion's roar arcs: 38 pixel pairs); that is from plan 07-04, outside this plan, and not changed or tested here. Jonah may want a pixel between them.
- **Requirements.** ANIM-02, ANIM-04 and ANIM-01 are in this plan's frontmatter, but plans 07-06 and 07-07 declare them too and have no SUMMARY yet, so the shared-ID gate (`requirements.ready-ids`) keeps all three from being marked here; ANIM-02 reads Pending until the last of the plans that declare it finishes.
- **WINDOWS.md.** Entry 2 (the stub: only the whale was drawn) is marked fixed: all 14 animals are drawn and the generator now refuses any left out.

---

**Total deviations:** 3 auto-fixed (all Rule 1, in my own drawings and signs). **Impact:** no change to what the plan delivers; the bat is a little smaller, the squirrel's BIG sits 3 px left, and a new scene check covers grey's neighbours.

## Known Stubs

None. All 14 animals are drawn and the generator refuses a roster with a pose missing.

## Threat Flags

None: no new endpoint, auth path or file access; the drawings are constant tables and the checks are Mac-side.

## Open items for later plans

- Jonah decides on plan 06's sheets: the look of the hedgehog, cat, squirrel, bat and butterfly and whether each action reads (D-03), the weight-class rule of ours as the stand-in for "a similar weight class" (ANIM-02), whether red's fliers at row 108 look right, and the final cover figure (130,354 of 160,000 at 4 bits).
- The cat and the hedgehog are each 1.47 times the rabbit's width, at the top of the class; the sheets may send them back smaller.
- The pack is 178,208 bytes with all 14 animals: its load and the frame time with 14 animals' cover are the unit run's (plan 07, steps on the unit).
- Whale BIG against the lion's roar arcs (bands 0 and 1) meet at x 200 (plan 07-04's), if Jonah wants it changed.

## Self-Check: PASSED

- Files found: gen_animals.py, eq_animals.h, tests_page.cpp, and the sheets of the five in the scratchpad's p7-preview.
- Commits found as ancestors of HEAD: dde8901, 4ea63a0, 892a990; `git rev-list --count` from the plan's start (a6b8d64) is 3.
- Acceptance checks run after the last code commit: `/tmp/eq_page_tests` 0 failures with the S. end to end, hedgehog: line, the S. lines for all 14 animals, S. roster:, the K. lines for grey's four kinds, red's six kinds and the whole roster, F. squirrel BIG: PASS; `grep -c '^// [a-z]* rest ink:' eq_animals.h` 14, `big ink:` 6, `hedgehog rest ink:` 1, `cat`/`squirrel` rest and big ink lines 3; generator twice byte-identical and its last line as above; c++11 guard 0; `/tmp/eq_tests` 0 failures; `build3` and the UND list; `eq_glyphs.h` unchanged; the sheets exist only in the scratchpad.
