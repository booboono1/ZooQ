---
status: diagnosed
phase: 07-sound-reactive-animals
source: [07-01-SUMMARY.md, 07-02-SUMMARY.md, 07-03-SUMMARY.md, 07-04-SUMMARY.md, 07-05-SUMMARY.md, 07-06-SUMMARY.md, 07-07-SUMMARY.md]
started: 2026-11-28T03:46:04Z
updated: 2026-11-28T04:10:48Z
---

## Current Test

[testing complete]

## Tests

### 1. The four main animals on the ground line
expected: With version 9 on the unit (out/eq.pack, SHA-256 b4232047…) and the eq page up, the whale (blue), tiger (ochre), rabbit (grey) and bird (red) stand left to right over the dashed ground line, each under its own band. The bird hangs higher, in the air. All four face left. No animal overlaps another or a corner readout. The whale is filled in, with belly lines, and its spray shows when it moves. The drawings look like the Mac sheets you kept at plan 06.
coverage_ids: [07-01 D4, 07-03 D2]
result: pass

### 2. A type change swaps the animal within its weight class, with a pop
expected: Press+turn each band's kind through its whole list. Blue: whale (low shelf), elephant (all HP kinds), rhino (notch). Ochre: tiger, zebra, lion, bear. Grey and red: the rabbit's and bird's sets (hedgehog, cat, squirrel; bat for all LP kinds, butterfly). Each new animal pops in, is about the same size as the band's main animal and stands in the same spot. Going from HP 6 to HP 12 keeps the elephant. A load, a hold or the page coming up gives no pop.
coverage_ids: [ANIM-02, VERIFICATION SC1]
result: pass

### 3. Each of the ten other animals reads as its action
expected: Over music, each animal's four-frame loop reads as its action: elephant trumpets, rhino stamps (dust puffs), zebra kicks, lion roars, bear rears, hedgehog bristles, cat arches, squirrel flicks its tail, bat flaps, butterfly beats its wings. The bat and butterfly hang in the air like the bird.
coverage_ids: [07-04 D4, 07-05 D2]
result: pass

### 4. Louder is livelier; silent, 0 dB and held-off bands are still or absent
expected: Boost a band over music. Its animal moves more strongly (bigger poses, the same tempo, about one loop every half second) as the band gets louder. A band with no sound in its range, or at 0 dB, stands still. A band held off has no animal. With the effect switched off, no animals show. After the sound stops, an animal finishes its loop and comes to rest.
coverage_ids: [ANIM-04, ANIM-05, VERIFICATION SC2]
result: pass

### 5. A cut moves the animal like a boost (D-06)
expected: Cut a bell or shelf (negative gain, for example -12 dB) over music. The band's animal moves about as much as it does for a boost of the same size.
coverage_ids: [D-06]
result: pass

### 6. A gain turn shows the BIG pose (D-15)
expected: Shift+turn the gain on a band showing the whale, tiger, bear, rabbit, squirrel or bird. While the gain readout shows, that animal stands in its larger BIG pose. When the readout goes, the loop comes back. Kinds without gain (HP or LP) have no BIG pose.
coverage_ids: [D-15]
result: pass

### 7. The animals follow the shown place
expected: Put eq on a second synth place or on the master as well. The animals react to the place whose page is up. They do not react to the other place's sound. When you change which place is shown, the animals start from rest with no stale motion.
coverage_ids: [07-03 D6]
result: pass

### 8. Shift+click, hold and loading a sound behave
expected: Shift+click a band: it goes back to its first settings, and its animal changes with no pop. Hold a band (500 ms) to switch it off: its animal goes, and holding again brings it back. Load a sound: the animals update with no pop and nothing breaks.
coverage_ids: [07-04 D6]
result: pass

### 9. The metering's cost is logged and the declared cycles hold
expected: The version 9 log (2026-11-27 run) has the metering line (id 7) beside the old cost line, whose text is unchanged. The effect's most is 66,058 against the 80,000 declared, with 0 overs. These figures are in CONTEXT.md. The pack builds with only op1f_* undefined names, and eq_process's stack is 408 bytes.
coverage_ids: [07-01 D3, 07-02 D4]
result: pass

### 10. The worst-case cycles (WR-01)
expected: This one touches the unit: only run it if you want to. With the page up, red on LP36, both gain bands at +12 dB, fade blue between HP24 and HP36 over music. The log's effect line shows a most of at most 80,000 with 0 overs. If it goes over, cycles get raised toward the 84,000 ceiling or the metering gets cheaper.
coverage_ids: [VERIFICATION WR-01]
result: issue
reported: "pass i think" (with /Users/jonah/Downloads/op1-field-logs-2026-11-28_04.20.08.zip). The log of the 04.20.08 session (eq on the master, place 16) says otherwise: 15 effect lines for eq, a most of 87,599 cycles (at 54.5 s, at most 8 sections) and 11 overs in 6 periods (1, 3, 2, 3, 2 overs; most 87,599, 82,091, 81,213, 80,863, 81,777). The periods with 10 sections (74.4 s, 80.4 s) read 80,863 to 82,091. All are over the declared 80,000, and 87,599 is over the 84,000 ceiling. The gesture lines stop at the cap of 64 at 46.8 s, so the log cannot show which kinds were set during the over periods
severity: major

### 11. All 14 animals load and the page stays fast
expected: The 178,208-byte pack (130,354 bytes of 4-bit cover for the 14) loads with no "is left out" and no paint refusals. The page with the animals feels as smooth as version 8's. The log measured an average frame call of 2.41 ms, under the 2.5 ms pass line, with 99.8% of frames at one interval.
coverage_ids: [07-05 D5]
result: pass

### 12. How the version number moves
expected: You agree with the written-down rule: one version a step that goes to the unit (step 7 is version 9 throughout), and the first behaviour change after a unit run takes the next one (version 10).
coverage_ids: [07-02 D5]
result: pass

### 13. The Mac preview sheets were looked at and kept
expected: Every animal sheet and page state was rendered as PNG in the scratchpad only (none in a repository), and at plan 06 you kept every drawing and setting.
coverage_ids: [07-06 D2]
result: pass

### 14. Blue's metering wakes the whale; a flat band stays still
expected: Blue's change to the sound is measured inside eq_block, handed over as one word, takes the whale out of rest within two ticks and paints it at x 172; a flat band leaves it still
result: pass
source: automated
coverage_id: 07-01 D1

### 15. The metering does not change the sound
expected: eq_block's output is bit-identical to version 8's, and tests.cpp passes
result: pass
source: automated
coverage_id: 07-01 D2

### 16. The cover budget's projection gate and the 4-bit remedy
expected: A projection for 14 animals is printed from the first one and refused above 160,000; 4-bit cover was switched on, built and tested
result: pass
source: automated
coverage_id: 07-01 D5

### 17. A band's level matches the reference
expected: A band's level is the most of |out - in| over its metered frames, equal to the double-precision reference for every kind each band offers; neighbours read only their own change
result: pass
source: automated
coverage_id: 07-02 D1

### 18. Silent, off and idle bands read 0
expected: What is not running, silent, switched off, idle at 0 dB or all four off reads 0; the window keeps the most of 16 blocks; four +12 dB bands on noise do not wrap
result: pass
source: automated
coverage_id: 07-02 D2

### 19. The sound and the state size are unchanged
expected: eq_block's output checksum equals version 8's (6bd3c43c); sizeof(Eq) is 2,592 (at most 4,096)
result: pass
source: automated
coverage_id: 07-02 D3

### 20. The roster picks each band's animal
expected: Each band's animal is the roster's for its kind; ochre's sound makes the tiger crouch at x 228 end to end; an animal not drawn yet paints nothing
result: pass
source: automated
coverage_id: 07-03 D1

### 21. Louder is a bigger move at one tempo
expected: The crouch a third, two thirds and all; the hop -10, -21, -32 px; ticks of 120 ms, a loop every 480 ms
result: pass
source: automated
coverage_id: 07-03 D3

### 22. The fall-off, and a cut counts like a boost
expected: The level falls a quarter each 17 ms; a cut counts like a boost within 0.1 dB; a loop that has begun finishes and ends at rest
result: pass
source: automated
coverage_id: 07-03 D4

### 23. Silent, held-off, effect-off and BIG on the Mac
expected: A silent band stands still; a band held off paints no animal; the effect off paints none; a gain readout on a kind with gain shows the BIG pose
result: pass
source: automated
coverage_id: 07-03 D5

### 24. Blue's swap to the elephant, with the trumpet
expected: Press+turn from LOW SHELF to HP 6 pops in the elephant; a 101 Hz sine makes it trumpet at x 172
result: pass
source: automated
coverage_id: 07-04 D1

### 25. The pop's timing and when it does not fire
expected: Pose 10 at T, 11 at T + 70, 0 at T + 140; no pop for a load, a hold, the page coming up, a reset or by_gesture 0; BIG wins over a pop
result: pass
source: automated
coverage_id: 07-04 D2

### 26. Each kind of blue and ochre paints its own animal
expected: Blue: whale, elephant, rhino; ochre: tiger, zebra, lion, bear; HP 6 to 36 all the elephant
result: pass
source: automated
coverage_id: 07-04 D3

### 27. Weight class and footing for blue and ochre
expected: The elephant and rhino 0.6 to 1.5 times the whale's box, the zebra, lion and bear the tiger's; all on row 159; no shared pixels; only the bear has BIG
result: pass
source: automated
coverage_id: 07-04 D5

### 28. Grey's swap to the hedgehog, with the bristle
expected: BELL to NOTCH pops in the hedgehog; a 1,974 Hz sine makes it bristle at x 282
result: pass
source: automated
coverage_id: 07-05 D1

### 29. The roster is complete
expected: 14 of 14 animals have ink in every pose; BIG for exactly whale, tiger, bear, rabbit, squirrel, bird; every kind of every band paints an animal
result: pass
source: automated
coverage_id: 07-05 D3

### 30. Weight class and footing for all animals
expected: Each other animal 0.6 to 1.5 times its main one; ground animals on row 159, fliers at row 108; no overlaps with another band or a corner
result: pass
source: automated
coverage_id: 07-05 D4

### 31. Every check of the phase passes on the Mac
expected: Generators deterministic, tests.cpp and tests_page.cpp 0 failures, the card at version 9, build3 links with only op1f_* undefined, publish_check answers 0
result: pass
source: automated
coverage_id: 07-06 D1

### 32. CONTEXT.md describes step 7 and the animals decision
expected: CONTEXT.md records step 7 (version 9) and the animals decision with the twelve values in force
result: pass
source: automated
coverage_id: 07-06 D3

### 33. The v9 row and unit results are in CONTEXT.md
expected: The v9 row and the unit results are in CONTEXT.md in the fixed form, from the log's own lines
result: pass
source: automated
coverage_id: 07-07 D1

## Summary

total: 33
passed: 32
issues: 1
pending: 0
skipped: 0
blocked: 0

## Gaps

- gap_id: G-07-10
  truth: "Under the worst case (page up, red LP36, both gain bands at +12 dB, blue faded between HP24 and HP36), the effect's most stays at or below the declared 80,000 cycles with 0 overs"
  status: failed
  reason: "User reported: pass i think. The log (04.20.08 session, eq on the master) shows a most of 87,599 cycles and 11 overs over 6 periods; 10-section periods read 80,863 to 82,091; 87,599 (8 sections) is over the 84,000 ceiling"
  severity: major
  test: 10
  root_cause: "Three causes. (1) eq_block in eq_filter.h, at a fade start (a kind change such as HP24 to HP36), works out both b.c (new kind) and b.o (old kind) with eq_filt_cached: about 5 eq_svf, 5.6k to 6.2k cycles on top of the usual setting up, in the same call that first filters 10 sections (about 70.5k) and meters four bands. The b.o work repeats coefficients b.c already held (and in a back-and-forth the new b.c equals the old b.o). (2) The version 9 metering (eq_meter_take and eq_meter_peak in eq_block) adds about 2.4k a call with four bands running, while recipe.json kept the 80,000 set at version 6 (about 77k estimated) before metering existed: that block is about 78.5k to 79.7k without metering and 81k to 82k with it. (3) The 87,599 at 8 sections is not eq's own work: the base times each call in wall-clock cycles, so interrupts, DMA and memory waits count; eq's own most at 8 sections is about 72k (76k with every filter worked out). It fell during 22 frequency turns and a burst of tape writes."
  artifacts:
    - path: "eq_filter.h"
      issue: "eq_block works out b.c and b.o again at a fade start, in the same call that filters 10 sections and meters four bands; a glide during a fade recomputes both filters every block"
    - path: "recipe.json"
      issue: "80,000 cycles declared from the version 6 estimate, before the version 9 metering added about 2.4k a call"
    - path: "eq.cpp"
      issue: "sections_run under-reports the last block of a fade (filters 10, reads 8); say_cost's quiet rule hides the cost lines in between"
  missing:
    - "At a fade start, hand b.c and c_at over to b.o and o_at (swap them in a back-and-forth) instead of working them out again: about 6k off the fade-start block, to about 75k to 76k"
    - "Hold b.o at its fade-start coefficients during a fade, so a block does at most one recompute"
    - "Optionally make the metering cheaper (for example every 8th frame instead of every 4th, about 1.2k saved)"
    - "Set the declared cycles from a measurement, at most the 84,000 ceiling, and restate the truth as eq's own work: outside spikes like 87,599 cannot be ruled out by any declaration up to the ceiling"
    - "Fix sections_run for the last block of a fade"
    - "Version 10 for the behaviour change, and a unit run to measure it (ask Jonah first)"
  debug_session: ".planning/debug/eq-worst-case-cycles-over-budget.md"
