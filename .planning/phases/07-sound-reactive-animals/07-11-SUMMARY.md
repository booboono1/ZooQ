---
phase: 07-sound-reactive-animals
plan: 11
subsystem: eq-declared-cycles
tags: [decision, g-07-10, declared-cycles, overs, keep-80000-restate, d-08]

requires:
  - phase: 07-sound-reactive-animals
    provides: plan 07-10's version 10 unit figures (log 12.35.36) and Jonah's "smooth, same as version 9 both ways"
provides:
  - CONTEXT.md: the Decisions row "Declared cycles and overs (G-07-10, asked 2026-11-28)" and the closing sentence of the version 10 results in "## Step 7"
  - 07-CONTEXT.md: D-08 keeps its text and gains the "as revised 2026-11-28" note
  - ROADMAP.md: Phase 7 success criterion 3 reads the restated promise
affects: [phase-7-verification, 08-fx-train-budget]

status: complete

actuals:
  tokens: 1900       # chars/4 over the characters added to CONTEXT.md, 07-CONTEXT.md and ROADMAP.md (about 7.5k)
  tasks: 2           # Task 1 (Jonah's decision), Task 2 (record and apply)
  commits: 1         # measured: git rev-list --count 01e07ed..HEAD at the time this file was written (the summary and state commits follow)
plan_head_before: 01e07ed12d1ed1baef2d6d7a80ba577c23d2de9a
plan_head_after: 23fbc0f

tech-stack:
  added: []
  patterns: []

key-files:
  created: []
  modified: [CONTEXT.md, .planning/phases/07-sound-reactive-animals/07-CONTEXT.md, .planning/ROADMAP.md]

key-decisions:
  - "Jonah answered keep-80000-restate (his exact words, no other wording), so the plan's example wording is the new truth: under the worst case, the eq's own most call (the id 9 line) plus the quiet residual stays within the declared 80,000; overs in the base's lines are recorded, with whether the eq's figures account for them"
  - "80,000 cycles stay declared (version 10): declare-measured would have given 77,000 (75,168 + 1,004 = 76,172, rounded up), below 80,000, so no version 11 and no new build"
  - "G-07-10 is closed by the decision on the version 10 log, with its coverage said plainly: one 10-section window, about 6 s of worst-case steps, no frequency turn shown, about 8 periods after 257.1 s not spoken by the base"
  - "REQUIREMENTS.md ANIM-03 ('stays within its declared cost') fits the restated truth and is not changed"

requirements-completed: []

coverage:
  - id: G1
    description: "Jonah decides the declared cycles and how G-07-10's truth reads, and it is recorded in his words and applied"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "grep -c 'Declared cycles and overs (G-07-10' CONTEXT.md prints 1; grep -c 'as revised' 07-CONTEXT.md went 0 to 1; ROADMAP.md criterion 3 reads the new promise"
        status: pass
    human_judgment: false
    rationale: "Documentation of a decision Jonah took on the version 10 figures; it measures nothing on the unit."
  - id: G2
    description: "Nothing of the sound, the sources, recipe.json or eq_card.s changed; the pack rebuilt from the unchanged sources is the pack on the unit"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "build3 from unchanged sources wrote out/eq.pack, 179,108 bytes, SHA-256 bf9d0af7091a16837877bfdc5dc84dfe213ef9bf64273719e2e8b7a8a7b92d5f, equal to the pack on the unit in first 8 hex (bf9d0af7) and in size; only op1f_* undefined; publish_check --forms-only answers 0"
        status: pass
    human_judgment: false
    rationale: "A Mac build of unchanged sources. It shows the build is reproducible; it is not proof about the unit. The full SHA-256 of the pack on the unit was recorded in CONTEXT.md only as its first 8 hex and size, which both match."
---

# Phase 7 Plan 11: Declared cycles and overs (G-07-10) Summary

**Jonah kept 80,000 cycles declared and restated the truth as the eq's own worst case (the id 9 most plus the quiet residual within 80,000); G-07-10 is closed by it on the version 10 log, and nothing of the sound, the sources or the recipe changed.**

## What was decided

The orchestrator put the version 10 figures (log 12.35.36) in front of Jonah: id 9 most at 10 sections 75,168 (1 window), largest quiet residual 1,004, largest base period most 64,489 with 0 overs in 10 spoken periods, metering average 1,295 to 1,335, and his words "smooth, same as version 9 both ways". The truth as written was met on this log, but outside spikes (version 9's 87,599; 80,407 in log 04.27.53 with about 23.7k from outside the eq) mean no declaration up to 84,000 can promise 0 overs.

Jonah answered `keep-80000-restate`, with no extra words. The plan's example wording is therefore the new truth: under the worst case (page up, red LP36, both gain bands at +12 dB, blue faded between HP24 and HP36), the eq's own most call (the id 9 line) plus the quiet residual stays within the declared 80,000; overs in the base's lines are recorded, with whether the eq's figures account for them. On the log: 75,168 + 1,004 = 76,172, at or below 80,000.

## What changed (task 2, commit 23fbc0f)

- `CONTEXT.md`: the Decisions row "Declared cycles and overs (G-07-10, asked 2026-11-28)" (his answer, the option, the three figures, why 0 overs cannot be promised, why declare-measured was not needed: it would give 77,000); a closing paragraph after "Where this leaves G-07-10 after the second run" in "## Step 7" saying what was decided and that G-07-10 is closed by it, with the coverage caveats.
- `07-CONTEXT.md`: D-08 keeps its text and gains "(as revised 2026-11-28, Jonah: keep-80000-restate) ...". `grep -c 'as revised'` went from 0 to 1.
- `ROADMAP.md`: one scoped edit of Phase 7 success criterion 3 to the same promise.
- Unchanged by decision: `recipe.json` (version 10, 80,000 cycles), `eq_card.s`, every source, REQUIREMENTS.md (ANIM-03's "stays within its declared cost" fits).

## Verification (what ran)

- `grep -q 'Declared cycles and overs (G-07-10' CONTEXT.md`: exit 0, count 1.
- Guard and build: recipe version 10, cycles 80,000 (at most 84,000), the card's version line equals 10; `pack_build.py build3` rebuilt `out/eq.pack` from the unchanged sources: 179,108 bytes, SHA-256 `bf9d0af7091a16837877bfdc5dc84dfe213ef9bf64273719e2e8b7a8a7b92d5f`. **It matches the pack on the unit** in size (179,108) and first 8 hex (`bf9d0af7`), as recorded in CONTEXT.md. Only `op1f_*` names undefined; `publish_check.py --forms-only` answers 0 (124 files, 0 refused; the two packs "not judged", as the tool says without a stock image).
- Status check: only CONTEXT.md and `.planning/` files changed; no source, no recipe, no card.
- These are Mac builds and greps. Nothing was copied to the unit and nothing ran on it in this plan; the unit's evidence is plan 07-10's log.

## G-07-10

Closed by Jonah's decision, on the version 10 log, under the truth as restated. What the closing rests on: one 10-section window (75,168), about 6 s of worst-case steps in a 37 s stretch (not three stretches of 30 s), no frequency turn shown in the log (he heard it smooth, which is heard, not measured), and about 8 periods after 257.1 s that the base did not speak (it speaks any period with an over, so none had one, but their own most is not read). Outside spikes are not excluded by this log; under the restated truth one landing in the base's lines is recorded with whether the eq's figures account for it. The declaration stays 80,000, so fx train's budget in Phase 8 stays where it was.

## Deviations from Plan

None - plan executed exactly as written (keep-80000-restate branch).

## Known Stubs

None.

## Threat Flags

None.

## Issues Encountered

None. The phase is not marked complete here; the phase verification follows.

## Self-Check: PASSED

- FOUND: CONTEXT.md row (`grep -c` 1), 07-CONTEXT.md note (`grep -c 'as revised'` 1), ROADMAP.md criterion 3 edit.
- FOUND: commit 23fbc0f in HEAD's history.
