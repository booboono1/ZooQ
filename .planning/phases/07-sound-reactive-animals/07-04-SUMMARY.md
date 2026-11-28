---
phase: 07-sound-reactive-animals
plan: 04
subsystem: page-animals
tags: [elephant, rhino, zebra, lion, bear, pop, press-turn, eq_react_turn, cover-4bit, mac-tests]

requires:
  - phase: 07-sound-reactive-animals
    provides: plan 07-03's roster, tiger, rabbit, bird, BIG poses, reaction rules, COVER_BITS 4 and the page tests
provides:
  - eq_react.h: EQ_POP_MS, EqReact.index/seen/pop_at/popping, eq_react_kind, eq_react_turn (the press+turn rule), the pop in eq_pose_now (timed by eq_animals_fill's ms); a popping band holds its loop phase at rest
  - gen_animals.py and eq_animals.h: the elephant, rhino, zebra, lion and bear (13 poses each, the bear's BIG), and poses 10 and 11 (squash, overshoot) for every drawn animal, asserted
  - eq.cpp: the one eq_react_turn call in take_gestures and the quiet eq_react_kind sighting each frame; the reaction step now runs after take_gestures
  - tests_page.cpp: S. end to end, elephant:, F. pop: (twelve checks), K. swaps on blue and ochre, S. five:, S. elephant:, S. rhino:, S. zebra:, S. lion:, S. bear:, the pop boxes of every drawn animal
affects: [07-05, 07-06, 07-07]

actuals:
  tokens: 12344        # chars/4 over the added lines of the four hand-written files (49,376 characters); eq_animals.h, generated, adds 218,049 more
  tasks: 3
  commits: 3
plan_head_before: d7c6eefc31fd5227c24e1f0d31c55e6ca6d215fb
plan_head_after: e0492579388f286b0ffb5b6a4b5901c788d9a81b

tech-stack:
  added: []
  patterns:
    - "the pop is drawn by squashing the REST pose's own points about the feet (the outline weight stays a pixel count), so every animal added later gets poses 10 and 11 from the generator with no drawing of its own"
    - "the press+turn rule lives in eq_react.h (eq_react_turn); eq.cpp only passes it take_gestures' steps, in one call site"
    - "a drawing keeps its feet where REST has them: a stamp's body drop is made inside the drawing, not by the pose's dy"

key-files:
  created: []
  modified: [eq_react.h, gen_animals.py, eq_animals.h, eq.cpp, tests_page.cpp]

key-decisions:
  - "A band that is popping keeps its loop phase at rest until the pop is over (eq_react_step), so the loop 'begins again from rest' at T + 210 even with a strong sound playing under it"
  - "The rhino's body drop (1, 1, 2 px) is made in the drawing, with the legs and feet where they are: a pose dy of 1 or 2 would put the feet on row 160 or lower (the same reason the whale does not sink on the line)"
  - "The bear is turned about its hips with the hind legs planted, not about the hind feet: the hind feet stay on row 159 and the legs stay under it"
  - "COVER_BITS stays 4: 78,515 cover bytes for nine animals, projected 122,135 for 14 (limit 160,000), inside the limit without raising it"

requirements-completed: []

coverage:
  - id: D1
    description: "Blue's press+turn from LOW SHELF to HP 6 changes the whale to the elephant, which pops in; a sine of 0.25 of full scale at 101 Hz (under the corner at 494 Hz) makes the elephant trumpet at x 172, all its masks inside x 140 to 204"
    requirement: "ANIM-02"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#S. end to end, elephant:, K. a gesture step of blue"
        status: pass
    human_judgment: false
  - id: D2
    description: "The pop: eq_react_turn from place 0 to 1 gives pose 10 at T, 11 at T + 70, 0 at T + 140 and the loop from rest after T + 210; no pop for a load, a hold, the page coming up, a reset, a turn held at the end of the list, eq_react_kind with by_gesture 0 or the first sighting after a clear; HP 6 to HP 12 pops; BIG wins over a pop"
    requirement: "ANIM-02"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#F. pop: (twelve lines)"
        status: pass
    human_judgment: false
  - id: D3
    description: "Each kind of blue and ochre paints its own animal: blue's low shelf, HP kinds, notch the whale, elephant, rhino; ochre's bell, notch, band-pass, low shelf the tiger, zebra, lion, bear; HP 6, 12, 24, 36 all the same elephant"
    requirement: "ANIM-02"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#K. (roster, notches, ochre's four kinds, gain readout on the band-pass)"
        status: pass
    human_judgment: false
  - id: D4
    description: "Louder is a bigger move at the same tempo for the five: trunk top row 137, 133, 129 and arcs 1, 2, 3; dust puffs 1, 2, 3 and the leg lifted higher; the hind legs off the ground more (20, 35, 50 degrees) with 1, 2, 3 motion lines; the roar's arcs and mane lines; the bear's mean row 147.41 at REST, 144.76, 142.91, 141.77 at PEAK"
    requirement: "ANIM-04"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#S. elephant:, S. rhino:, S. zebra:, S. lion:, S. bear:"
        status: pass
    human_judgment: true
    rationale: "Whether the five drawings look right and whether their actions read as a trumpet, a stamp, a kick, a roar and a rear is Jonah's call on the sheets (plan 06, D-03)"
  - id: D5
    description: "Weight class and footing: the elephant and rhino 0.6 to 1.5 times the whale's rest box, the zebra, lion and bear the tiger's; every drawn animal stands on row 159 in REST and the loop, within x 124 to 367 and rows 60 to 161, sharing no pixel with another band's animals or a corner's ink; the bear alone of the five has a BIG pose (44 px wide against 36)"
    requirement: "ANIM-02"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests#S. NAME: lines, S. five:, S. scene:, F. bear BIG:, F. lion BIG:"
        status: pass
    human_judgment: false
  - id: D6
    description: "eq.cpp calls eq_react_turn in one place (take_gestures, after the shift+click path has gone on) and eq_react_kind with by_gesture 0 each frame for the shown place; the pack builds with only op1f_* undefined names"
    requirement: "ANIM-02"
    verification:
      - kind: other
        ref: "the one-call-site grep; build3 and bfin-elf-objdump (UND list); read in the code"
        status: pass
    human_judgment: true
    rationale: "eq.cpp is not compiled on the Mac: the call site and the order of the frame are seen only on the unit (plan 07, step 5)"

duration: about 1.5 hours (not timed at the start)
completed: 2026-11-28
status: complete
---

# Phase 7 Plan 04: the elephant, rhino, zebra, lion and bear, and the pop Summary

**Blue's and ochre's every kind now paints its own animal (HP 6 to 36 one elephant, a notch the rhino on blue and the zebra on ochre, the band-pass a lion, the low shelf a bear with a BIG pose), each with a four-frame action of its own in three strengths, and a press+turn that changes the kind brings the new animal in with a squash and an overshoot; nothing else pops. Nothing ran on the unit.**

## What was built

- **The pop and the press+turn rule (eq_react.h).** `EQ_POP_MS` 70. `EqReact` gained `index`, `seen`, `pop_at`, `popping`; `eq_react_clear` clears them. `eq_react_kind(r, band, index, ms, by_gesture)`: the first sighting after a clear only records the index; a later different index is recorded and, only with `by_gesture`, starts the pop (`popping`, `pop_at`, loop phase 0). `eq_react_turn(r, band, was, index, turns, ms)` is the press+turn rule in one place: it calls `eq_react_kind` with `turns != 0 && index != was`. `eq_react_step` ends a pop at 3 x `EQ_POP_MS` and keeps a popping band's phase at rest. `eq_pose_now(r, kind, readout, ms)`: BIG first, then the squash (pose 10) for 70 ms, the overshoot (11) for 70 ms, the rest for 70 ms, then the loop pose. `eq_animals_fill` passes its `ms`.
- **eq.cpp (glue only).** One `eq_react_turn(animals, b, w_type(w), t, kind, ms)` in `take_gestures`, right after `t` is computed and so after the shift+click path has gone on. In `eq_frame` the reaction block (the quiet `eq_react_kind(animals, b, w_type(w), now->ms, 0)` for every band of the shown place, then `eq_react_step` and the tuning counts) now follows `take_holds` and `take_gestures`, so a turn's pop is set before the same frame's step.
- **The pop poses (gen_animals.py).** Poses 10 and 11 of every drawn animal: the REST pose's points scaled about the feet (a flier: about its anchor) by 1.15 x 0.75 and 0.92 x 1.12, with the feet then put on row 159; the generator asserts that both exist exactly for the drawn animals.
- **The five animals (gen_animals.py -> eq_animals.h), our own drawings in board O's line style.** Elephant (scale 0.6; trunk lifted by 0.3 to 1.0 of its way up, 1, 2, 3 sound arcs from its tip, fainter at SETTLE; the ear's line and toes in the accent). Rhino (0.58; horn, snout, ear; BUILD a front leg lifted 3, 5, 7 units, PEAK the body dropped 1, 1, 2 px with 1, 2, 3 dust puffs, SETTLE the dust fainter). Zebra (0.62; seven stripes on the body and four on the head in the accent; hind legs kicked 20, 35, 50 degrees with 1, 2, 3 motion lines, head down at BUILD). Lion (0.62; the tiger's body with a mane of 16 points round a smaller head, the mane's lines in the accent and longer with the strength, the mouth a wedge in the accent, head raised, 1, 2, 3 roar arcs). Bear (0.62; body turned 15, 30, 45 degrees at PEAK, 5 to 9 at BUILD, 8 to 22 at SETTLE; ears' dots and claws in the accent; BIG pose from `GAIN_ANIMALS`).
- **Tests (tests_page.cpp).** `end_to_end` takes an `index` and calls `eq_react_kind` then `eq_react_turn` as `take_gestures` would; `S. end to end, elephant:`; `pop_run` and twelve `F. pop:` checks; `K.` for a step of blue from 0 to 1 and 1 to 2, for the notches, for ochre's four kinds and for a gain readout on ochre's band-pass; `F.` blue at HP 12 with a gain readout; the pop boxes of every drawn animal inside `S. NAME:`; `S. five:` (feet on 159 in all ten poses of each of the five) and the `S.` lines for each animal's own action.

## Task commits

1. **Task 1 (tracer): the pop and the elephant end to end** - `243088a` (feat). The tracer gate (`human_verify_mode` end-of-phase, an automated-only `<verify>`) was run again after the commit: the tests, the c++11 guard, `build3` and its UND list and the sheet all passed, and the plan went on to the other four.
2. **Task 2: the rhino and the zebra** - `9d814c9` (feat)
3. **Task 3: the lion and the bear** - `e049257` (feat)

**Plan metadata:** the commit that adds this file, then one for STATE.md and ROADMAP.md.

## What ran on the Mac, and what did not

Ran, with results:

- `python3.12 -I gen_animals.py`: twice, `eq_animals.h` byte-identical (cmp), after each task. Last line after task 3: `cover: 78515 bytes, 9 of 14 animals drawn, projected for 14: 122135 (limit 160000), COVER_BITS 4`. After task 1: 40,970 bytes (5 of 14), projection 114,716; after task 2: 58,032 (7 of 14), 116,064. The gate never refused at 4 bits; the limit was not raised. `EQ_ANIMAL_UNPACK_MOST` 2850.
- `clang++ -std=c++14 -O2 -Wall` of `tests_page.cpp` and `/tmp/eq_page_tests`: **0 failure(s)**. `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp` exits 0. `/tmp/eq_tests`: **0 failure(s)** (the audio side was not touched).
- `S. end to end, elephant:` blue alone at HP 6, step 111 (494 Hz), a sine of 0.25 of full scale at 101 Hz, one press+turn step from place 0 at 1000 ms: the animal is the elephant; first hand-over at 1023 ms, word 16,436,731 (strength 2: just under `EQ_T3`, 16,856,984, because HP 6 passes a little of 101 Hz); out of rest at 1255 ms, 232 ms after the hand-over (limit 240; the pop holds the loop at rest until 1210 ms); a peak pose (5) at 1374 ms with ink in x 140 to 204 above row 160; 0 masks outside x 140 to 204 in the middle of the page.
- `F. pop:` (twelve lines): poses 10, 11, 0 at T, T+70, T+140 and rest at T+210 with no loop pose inside the pop and one after it, under a strong sound; the same on a silent band; no pop for no turn, a turn held at the end (5 to 5), a shift+click's index 0, `eq_react_kind` with by_gesture 0, the first sighting after a clear; HP 6 to HP 12 pops (poses 10, 11, 0 of the same elephant); a step back to the whale pops; a gain readout at T+30 gives BIG (12) and the squash returns at T+50; the pop flag is up at T, up at T+209, down at T+210; the squash painted at blue's spot is 50 x 18 against REST 44 x 23, the overshoot 41 x 26, the lowest ink row 159 in both.
- Rest boxes (ink, w x h) and scales, beside the band's main animal: whale (0.52) 46 x 19; **elephant (0.6) 44 x 24, rhino (0.58) 44 x 23**; tiger (0.62) 42 x 27; **zebra (0.62) 42 x 26, lion (0.62) 47 x 30, bear (0.62) 36 x 25** (its BIG pose 44 wide). All within 0.6 to 1.5 times in width and height.
- Squash and overshoot boxes (w x h): elephant 50 x 18 and 41 x 26; rhino 51 x 18 and 41 x 25; zebra 48 x 20 and 38 x 29; lion 53 x 23 and 43 x 33; bear 41 x 20 and 33 x 28; the whale, tiger, rabbit and bird got theirs from the same rule (52 x 15, 48 x 21, 36 x 33, 43 x 19 squashed).
- `S. scene:` over the 9 drawn animals: 0 shared pixels between bands, 0 on a corner's ink in the widest-readout scene (2,518 corner pixels).
- `python3.12 -I gen_glyphs.py`: `eq_glyphs.h` unchanged. `build3` (the pack build): builds, 'eq' version 9, 125,456 bytes after the last commit (87,208 after task 1, 104,596 after task 2; 71,148 before this plan); `bfin-elf-objdump -t build/eq.cpp.o | grep '\*UND\*' | grep -v ' op1f_'`: empty after every task. `python3.12 -I tools/publish_check.py --forms-only /Users/jonah/open-field-projects/zooq`: 102 files, 0 refused, answer 0.
- The one-call-site grep: `grep -v '^[[:space:]]*//' eq.cpp | grep -c 'eq_react_turn('` is 1 and that one is inside `take_gestures`; `eq_react_kind` is in eq.cpp once (the quiet sighting).
- Preview sheets in `/private/tmp/claude-501/-Users-jonah-open-field-eq/504019db-5300-4e15-88dc-20e29211ba3d/scratchpad/p7-preview/` (outside any repository): `animal-elephant`, `animal-rhino`, `animal-zebra`, `animal-lion`, `animal-bear` (and the four earlier ones), each with an `@2x` twin and PNG copies of the 2x sheets of the five; every sheet's two pop cells are filled, and the bear's BIG cell too. I looked at the five sheets as pictures: the trunk goes up with arcs, the rhino shows its horn and puffs, the zebra's hind legs and motion lines, the lion's mane and open mouth, the bear standing up.

**Did not run, and nothing here is proof it works on the unit:**

- **Nothing ran on the unit.** Whether a press+turn on the unit pops the new animal, the 70 ms frame of the pop (RESEARCH A8), how the pop looks beside a loop already playing, the frame time with nine animals and their pops unpacked from 4-bit cover, and the size of the pack on the unit (125,456 bytes, a further five animals still to come) are unmeasured.
- **eq.cpp's glue is not compiled on the Mac.** That `take_gestures` calls `eq_react_turn` once after the shift+click path, that the quiet `eq_react_kind` runs every frame for the shown place before the step, and that the reaction block now follows `take_gestures` are read in the code and built by `build3`, and are seen on the unit (plan 07, step 5). The Mac tests cover the rule they call.
- The drawings, how they read at their size and the five actions are checked by eye on the sheets only: Jonah decides at plan 06 (D-03).

## Decisions Made

- A popping band's loop phase is held at rest until the pop is over (see Deviations 1).
- The rhino's drop is in the drawing; the bear turns about its hips (Deviations 2 and 3).
- The pop applies to every kind step that moves the index, HP 6 to HP 12 included (RESEARCH OQ5): Jonah confirms at plan 06; the condition is one expression in `eq_react_turn`.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug in the plan's rule] The loop would have advanced under the pop**
- **Found during:** Task 1 (writing the F. pop: run with a strong sound playing)
- **Issue:** the plan sets the band's phase to 0 at the pop and says the loop begins again from rest at T + 210, but `eq_react_step` would step the phase on at a tick inside the 210 ms, so the loop would be running by T + 210 and `eq_pose_now`'s precedence only hides it.
- **Fix:** a popping band's phase is not stepped (it stays 0); the loop then starts from rest at the first tick after the pop. The end-to-end run's "leaves REST" counts the loop's poses only.
- **Files modified:** eq_react.h, tests_page.cpp
- **Commit:** 243088a

**2. [Rule 1 - Bug in the plan's figures] The rhino's "pose dy 1, 1 and 2 px" would put the feet below row 159**
- **Found during:** Task 2 (design)
- **Issue:** a pose dy of 1 or 2 moves the whole sprite down, so its lowest ink would be on row 160 or 161, which S. NAME: refuses and the dashes occupy (the same reason the whale does not sink on the line, 07-01).
- **Fix:** the body (and head, horn, ear) is lowered by 1, 1, 2 px inside the drawing and the legs and feet are not; the pose's dy stays 0. The look is the same: the body drops, the feet stay.
- **Files modified:** gen_animals.py
- **Commit:** 9d814c9

**3. [Rule 1 - Judgment on the plan's wording] The bear is turned about its hips, not its hind feet**
- **Found during:** Task 3 (design)
- **Issue:** turning the whole bear, hind legs included, about its hind feet tilts the planted legs and puts the feet on a diagonal; the plan wants the hind feet on row 159 in every pose.
- **Fix:** the hind legs stay planted and the body, head, front legs and tail are turned by 15, 30, 45 degrees about the hips (just above the hind feet).
- **Files modified:** gen_animals.py
- **Commit:** e049257

**4. [Rule 1 - Bug in my drawing] The elephant's hanging trunk was the lowest ink of REST**
- **Found during:** Task 3 (S. five: failed in nine poses of the elephant)
- **Issue:** the trunk's tip (design y 19 and its cap) was lower than the feet's outline, so REST's feet row was set by the trunk and every other pose stood one row high.
- **Fix:** the hanging trunk ends at design y 16, above the feet's row.
- **Files modified:** gen_animals.py
- **Commit:** e049257

**5. [Rule 1 - Bug] The lion's roar arcs reached the bigger whale's tail fin**
- **Found during:** Task 3 (S. scene: showed 17 shared pixels at x 200, y 139, bands 0 and 1)
- **Issue:** the lion's widest arcs (radius to 11, from 12 units in front of the head) came to x 200, where the whale's BIG pose has the tip of its tail fin (x 199.9, row 138).
- **Fix:** the arcs start at radius 3.5 and step 3 (3.5, 6.5, 9.5) from 10.5 units in front of the head, so the widest ends at x 202.
- **Files modified:** gen_animals.py
- **Commit:** e049257

### Other notes

- **The elephant's end to end reaches strength 2, not 3.** The plan asks for the animal, the leave-rest time and the masks; the older end-to-end checks used the strength-3 peak, which this sound does not reach under HP 6 (word 16,436,731 against `EQ_T3` 16,856,984), so `EndToEnd` records the first peak of any strength (`any_peak_*`) for it. A 0.3 FS sine would reach 3; the plan's 0.25 was kept.
- **Layout of the tests.** `K.` for the notches is in its own `checks_roster_painted()` (it needs the Box helpers below `checks_roster`); `S. five:` holds the feet check of the five.
- **Requirements.** ANIM-02 (a similar animal on a type change) is done for blue and ochre but not grey and red (plan 07-05), so it is not marked complete; ANIM-04 was marked in 07-03.

---

**Total deviations:** 5 auto-fixed (all Rule 1: one in the plan's rule, one in its figures, one in its wording, two in my own drawings). **Impact:** no change to what the plan delivers; the pop's loop is held at rest while it lasts, and the rhino's drop and the bear's turn are made as described above.

## Known Stubs

| Where | What |
|---|---|
| gen_animals.py `drawing` | five of the 14 animals are not drawn yet: hedgehog, cat, squirrel, bat and butterfly (grey's and red's other kinds): the roster names them and they paint nothing (plan 07-05). `.planning/WINDOWS.md` entry 2 stays open for this |

## Threat Flags

None: no new endpoint, auth path or file access; the pop and the drawings are frame-side numbers and constant tables.

## Open items for later plans

- Jonah decides on plan 06's sheets: the look of the elephant, rhino, zebra, lion and bear and whether each action reads (D-03), the pop's frame (70 ms, three frames) and whether HP 6 to HP 12 should pop (RESEARCH OQ5, one condition in `eq_react_turn`).
- Plan 05 draws grey's and red's other animals; their pops come from the generator's rule. The cover projection is 122,135 for 14 at 4 bits (limit 160,000); the pack is 125,456 bytes with nine animals drawn.
- The zebra's kick is the plan's 20, 35, 50 degrees about the hip and reads small at the page's scale; the sheet may send it back for a larger move.

## Self-Check: PASSED

- Files found: eq_react.h, gen_animals.py, eq_animals.h, eq.cpp, tests_page.cpp, and the sheets of the five in the scratchpad's p7-preview.
- Commits found as ancestors of HEAD: 243088a, 9d814c9, e049257; `git rev-list --count` from the plan's start (d7c6eef) to the last code commit is 3.
- Acceptance checks run after the last code commit: `/tmp/eq_page_tests` 0 failures with the S. end to end, elephant: line, twelve F. pop: lines, the S. lines for the five, the K. lines and the F. bear BIG line all PASS; `/tmp/eq_tests` 0 failures; c++11 guard 0; generator deterministic with the last line as above; `build3` and the UND list; `grep -c eq_react_kind eq.cpp` 1, `eq_react_turn` in tests_page.cpp 12 and in eq_react.h 1, `EQ_POP_MS` in eq_react.h 8; the one-call-site grep; `eq_glyphs.h` unchanged; the sheets exist only in the scratchpad.
