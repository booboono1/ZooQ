---
phase: 07-sound-reactive-animals
plan: 06
subsystem: page-animals
tags: [preview-sheets, d-03-look, decisions, context-md, mac-tests, pack-v9]

requires:
  - phase: 07-sound-reactive-animals
    provides: plan 07-05's complete roster (14 animals, 130,354 cover bytes at COVER_BITS 4), the page tests and the generators
provides:
  - tests_page.cpp preview(): the page states with animals (animals-gain, animals-off-band, animals-effect-off) and the roster scene
  - CONTEXT.md: "## Step 7 (version 9, built 2026-11-27, not yet on the unit)", the "Animals (step 7, asked 2026-11-27)" Decisions row with Jonah's answer and the twelve values in force, the out/eq.pack row
  - .planning/codebase/TESTING.md: the new letters and preview names
  - out/eq.pack version 9, 178,208 bytes (the pack plan 07-07 has Jonah copy)
affects: [07-07]

actuals:
  tokens: 3629         # chars/4 over the added lines of tests_page.cpp, CONTEXT.md and TESTING.md (14,514 characters); no generated file changed
  tasks: 3
  commits: 2
plan_head_before: 4c2de1d73f92faac7dc95597157764e284513639
plan_head_after: 75fd2f346a7fd03aaec243418d678d731c1b46b9

tech-stack:
  added: []
  patterns:
    - "a look at Mac sheets before any unit build (D-03): every drawing and every setting of ours is listed with its current value, and the answer is written in the Decisions table in Jonah's words"

key-files:
  created: []
  modified: [tests_page.cpp, CONTEXT.md, .planning/codebase/TESTING.md]

key-decisions:
  - "Jonah answered 'as-previewed': every drawing and all twelve settings stay as previewed, nothing redrawn, no source changed after the look"
  - "The whale/lion touch (whale BIG against the lion's strength-3 roar arcs near x 200, y 146, about 18 adjacent pixel pairs; whale pop against lion settle, 2 pairs) was offered as an optional fix and not asked for: recorded in CONTEXT.md as known and accepted, not fixed"
  - "Version 9 stays the pack plan 07 copies; the first behaviour change after its unit run is version 10"
  - "Frame-time pass line for plan 07: eq frame call at most 2.5 ms on average, at least 99 percent of frames at one interval, no paint refusal"

requirements-completed: [ANIM-01, ANIM-02, ANIM-04, ANIM-05]

coverage:
  - id: D1
    description: "Every check of the phase passes together on the Mac and again after Jonah's answer: gen_animals.py twice with cmp (identical), gen_glyphs.py leaves eq_glyphs.h unchanged, tests.cpp and tests_page.cpp end 0 failures at c++14, the c++11 guard passes, the card says version 9, build3 builds with no undefined name that is not op1f_*, publish_check --forms-only answers 0"
    requirement: "ANIM-01"
    verification:
      - kind: unit
        ref: "/tmp/eq_page_tests (348 PASS lines, 0 failure(s)); /tmp/eq_tests (39 PASS lines, 0 failure(s))"
        status: pass
      - kind: other
        ref: "python3.12 -I gen_animals.py twice with cmp; clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp; grep '0x44524143, 64, 10, 9' eq_card.s; pack_build.py build3; bfin-elf-objdump UND list; publish_check.py --forms-only"
        status: pass
    human_judgment: false
  - id: D2
    description: "Every animal sheet, the roster, the silent and playing pages, the three animal page states and the lift-34 pages are rendered as PNG in the scratchpad and in no repository; Jonah looked at them and kept every drawing and setting"
    requirement: "ANIM-04"
    verification:
      - kind: other
        ref: "/private/tmp/claude-501/-Users-jonah-open-field-eq/504019db-5300-4e15-88dc-20e29211ba3d/scratchpad/p7-preview and p7-preview-lift34 (files present); git ls-files -- '*.png' '*.ppm' prints nothing; Jonah's answer 'as-previewed'"
        status: pass
    human_judgment: true
    rationale: "Jonah's look at Mac pictures only; whether the animals look right on the unit's screen, react right to real sound and are fast enough is for plan 07's unit run"
  - id: D3
    description: "CONTEXT.md describes step 7 (version 9) as built and not yet on the unit and records the animals decision with the twelve values in force"
    requirement: "ANIM-05"
    verification:
      - kind: other
        ref: "grep -c '## Step 7', 'not yet on the unit', 'This is not proof', 'Animals (step 7' in CONTEXT.md"
        status: pass
    human_judgment: false

duration: not timed (two sessions, with Jonah's look between them)
completed: 2026-11-27
status: complete
---

# Phase 7 Plan 06: the whole suite, the sheets for Jonah's look, and his answer Summary

**Everything of step 7 was checked together on the Mac, every animal and page state rendered as PNG in the scratchpad, Jonah looked and kept every drawing and all twelve settings as previewed ("as-previewed"), and CONTEXT.md now holds his answer, the values in force and step 7 as built, version 9, not yet on the unit. Nothing ran on the unit.**

## What was done

- **Task 1** (`e9b6ff1`): `tests_page.cpp` preview() gained the page states with animals (`animals-gain`: blue's low shelf reading +6.0 DB with the whale BIG; `animals-off-band`: blue held off; `animals-effect-off`: SWITCHED OFF, no animal) and `roster` (the 14 at rest, one row a band). The whole suite was run, the sheets rendered as PNG, the whale lifted 34 px rendered once for the comparison and the generator put back (byte-identical, `gen_animals.py` and `eq_animals.h` unchanged). CONTEXT.md got "## Step 7" and the out/eq.pack row; TESTING.md the new letters.
- **Task 2** (checkpoint, no commit): the decision on the sheets and the twelve settings. Jonah's answer, verbatim: "as-previewed".
- **Task 3** (`75fd2f3`): no source changed, as the as-previewed branch says. The suite was run again (below). CONTEXT.md: the Decisions row "Animals (step 7, asked 2026-11-27)" with his answer and the twelve values (ANIMAL_STROKE 1.5; WHALE_LIFT 0; no spout at rest; cut compensation on, `EQ_COMP_Q8`; BIG stands still during a gain readout; a press+turn that keeps the animal pops it; COVER_BITS 4, 130,354 of 160,000 bytes, pack 178,208; reach to row 60; feet on 159, dashes on 160, fliers at y 108; tick 120 ms, pop 3 x 70 ms, fall-off 0.75 a frame, thresholds -48, -30, -12 dB; the frame-time pass line; version 9 until its unit run, then 10), the same values in "## Step 7", the whale/lion touch as known and accepted, and the "How the version moves" sentence marked as kept.

## What ran on the Mac, and what did not

Ran after Jonah's answer, from `/Users/jonah/open-field-projects/zooq` and `/Users/jonah/open-field`, all with the results shown:

| Command | Result |
| --- | --- |
| `python3.12 -I gen_animals.py` twice, `cmp` against the copy in the scratchpad | identical both times; last line `cover: 130354 bytes, 14 of 14 animals drawn, projected for 14: 130354 (limit 160000), COVER_BITS 4` |
| `python3.12 -I gen_glyphs.py`, `git diff --quiet -- eq_glyphs.h eq_animals.h gen_animals.py` | unchanged |
| `clang++ -std=c++14 -O2 -Wall` on `tests_page.cpp`, run | 348 PASS lines, last line `0 failure(s)` |
| `clang++ -std=c++14 -O2 -Wall` on `tests.cpp`, run | 39 PASS lines, last line `0 failure(s)` |
| `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp` | no error |
| `pack_build.py card`, `grep '0x44524143, 64, 10, 9' eq_card.s` | version 9, 1 match |
| `pack_build.py build3` | `out/eq.pack` 178,208 bytes, `'eq' version 9`, 0 stock changes |
| `bfin-elf-objdump -t build/eq.cpp.o`, undefined names that are not `op1f_*` | none |
| `publish_check.py --forms-only /Users/jonah/open-field-projects/zooq` | 106 files: 0 refused, 105 passed, 1 not judged; answer 0 |
| `git ls-files -- '*.png' '*.ppm'` | prints nothing |

The pack: `/Users/jonah/open-field-projects/zooq/out/eq.pack`, 178,208 bytes, SHA-256 `b4232047881fe7ae6330735e0e2125cb51a03de70dda368b082a3a4145782fe1` (first 8 hex `b4232047`, as CONTEXT.md says).

Sheets in the scratchpad (not in a repository): `/private/tmp/claude-501/-Users-jonah-open-field-eq/504019db-5300-4e15-88dc-20e29211ba3d/scratchpad/p7-preview/` (`animal-NAME@2x.png` for the 14, `roster@2x.png`, `silent@2x.png`, `playing@2x.png`, `animals-gain@2x.png`, `animals-off-band@2x.png`, `animals-effect-off@2x.png`, with 1x twins) and `.../p7-preview-lift34/` (silent and playing with the whale lifted). They were not rendered again after the answer: nothing was redrawn or changed, and the generated header is byte-identical, so they are the sheets Jonah judged.

**What did not run.** Nothing ran on the unit: nothing of step 7 has been copied to it. A Mac test, a build and a sheet are not proof that the unit's animals look right, react right to real sound or are fast enough; the metering's real cost, the thresholds, the tick, the fall-off and the pop are first values until plan 07's log is read. The eq_process LINK (0x198, 408 bytes, limit 512) and `sizeof(Eq)` 2,592 are as recorded in CONTEXT.md from Task 1; they were not measured again after the answer because no source changed.

## Deviations from Plan

None - the plan ran as written on the as-previewed branch (no source changed in Task 3). The only addition beyond the plan's list: the "How the version moves" sentence in CONTEXT.md now says Jonah kept it at plan 07-06.

## Known Stubs

None.

## Threat Flags

None: documentation and Mac-side test code only.

## Open items for plan 07

- Redrawn sheets: none, so plan 07 has no sheet to show Jonah again before he copies the pack.
- The whale/lion touch stays, a known and accepted item; if the unit shows it badly it is one more thing for version 10.
- Plan 07 checks the frame time against Jonah's line: the eq frame call at most 2.5 ms on average, at least 99 percent of frames at one interval, no paint refusal.
- Version 9 is the pack to copy (`out/eq.pack`, SHA-256 first 8 hex `b4232047`); the first behaviour change after its unit run is version 10.
- Jonah copies the pack himself; nothing here touches the unit.

## Self-Check: PASSED

- Files found: `CONTEXT.md` (Decisions row, "## Step 7"), `tests_page.cpp`, `.planning/codebase/TESTING.md`, `out/eq.pack`, the sheets in the scratchpad (31 @2x PNGs in p7-preview).
- Commits found as ancestors of HEAD: `e9b6ff1`, `75fd2f3`; `git rev-list --count` from the plan's start (`4c2de1d`) is 2 before this file.
