---
phase: 06-t3-page-layout-n
plan: 04
subsystem: page
tags: [suite, previews, context-log, decision, version-8]

requires:
  - phase: 06-03
    provides: the readouts, the medium face, the full previews list
provides:
  - the whole suite of the phase run together on the Mac, all passing
  - 22 PNG previews (11 scenes at 1x and 2x) in the session scratchpad, in no repository
  - CONTEXT.md's Step 6 section, new files and commands, the stale 495 Hz figures corrected to 494 Hz
  - Jonah's decision on the look: as previewed, recorded in CONTEXT.md
affects: [06-05]

actuals:
  tokens: 9000
  tasks: 3
  commits: 2
plan_head_before: 27bb47d3a1d2b38c277feaf4705ee3264ac8b1b4
plan_head_after: ebf211919513251dc8d934b99a0706ca380e0b7c

tech-stack:
  added: []
  patterns: []

key-files:
  created: []
  modified: [CONTEXT.md]

key-decisions:
  - "Jonah kept everything as previewed (2026-11-27): NUMERAL_STROKE 0.7, LABEL_STROKE 1.0, the sizes as settled, and all ten defaults of ours"

requirements-completed: [PAGE-01, PAGE-02, PAGE-04, PAGE-05]

status: complete
---

# Phase 6 Plan 04: The suite, the previews and Jonah's look Summary

**Every check of the phase passes together on the Mac, the page states are rendered for Jonah, and he kept the weight (NUMERAL_STROKE 0.7) and all ten defaults as previewed; CONTEXT.md describes step 6 as built and not yet on the unit.**

## Jonah's choice

"as-previewed" (2026-11-27): `NUMERAL_STROKE` 0.7, `LABEL_STROKE` 1.0, numerals 30 px, label capitals 9 px, unit capitals 7 px, resonance words in the medium face (cap 16), and the ten defaults of ours unchanged. No code changed in this plan. The "Page look (step 6, asked 2026-11-27)" row is in CONTEXT.md's Decisions table, and Step 6 says the weight is "confirmed on the previews". This is a look at Mac pictures; the unit's screen decides at plan 05.

## What was done

- Ran the whole suite in the plan's order: `gen_glyphs.py` again (identical `eq_glyphs.h`, 67 glyphs, EQ_COVER 9,513 bytes); `tests_page.cpp` at c++14 ("0 failure(s)", 245 painted scenes, 0 palette faults, 0 strays) and the c++11 `-Werror -fsyntax-only` guard; `tests.cpp` ("0 failure(s)"); the card remade (version 8, `0x44524143, 64, 10, 8`); the pack built; the undefined symbols of `build/eq.cpp.o` are all `op1f_*`, with `op1f_paint_mask` and `op1f_paint_box` in and `op1f_paint_text` out; `publish_check.py --forms-only` answers 0 (64 passed).
- Rendered 11 scenes at 1x and 2x (22 PNG) into the p6-preview folder of the session scratchpad. No PNG or PPM is in a repository.
- CONTEXT.md: opening line, "Files here" rows, commands, the 495 Hz figures corrected to 494 Hz (what `hz_of` shows), the `## Step 6` section, the Decisions row.

## Pack figures to re-check

The scratch pack built from this worktree is 40,320 bytes, SHA-256 `4d957e87f4765b7137715a98b84a5672eb3c39d2124f1d13b933e32907437703`. CONTEXT.md records 40,320 bytes and `4d957e87`. The orchestrator will re-check these against the `out/eq.pack` rebuilt in the main checkout after the merge and fix CONTEXT.md if they differ.

## What ran, and where

On the Mac only. Nothing ran on the unit. A Mac test, a build and a preview are not proof that the unit's page looks right or is fast enough.

## Deviations from Plan

**1. [Note, work location]** Card and pack were built from a scratchpad copy of `recipe.json` (sources pointed at this worktree), output in the scratchpad. `out/eq.pack` was not written here and `eq_card.s` was not committed again (the committed one is version 8 and differs from the scratch card only in its first comment line).

**2. [Note]** The per-plan commit ledger file could not be written (the sandbox refuses writes under the shared `.git` path); `plan_head_before` is the verified spawn base. `commits: 2` counts the two task commits (d6e4098, ebf2119), not this summary's commit.

**3. [Note]** The removal of the previous plans' preview files was refused by a safety check; the preview writer overwrites each file in place, so all 22 PNG are fresh.

## Known Stubs

None.

## Threat Flags

None.

## Next Phase Readiness

Plan 05 puts version 8 (`out/eq.pack`, rebuilt in the main checkout) on the unit, which Jonah copies himself. Open for it: the look on the unit's screen, the readout's timing, D-13 on a real notch, the hold and shift+click of version 7, and the page's frame cost.

## Self-Check: PASSED

CONTEXT.md found with `## Step 6` (1) and `Page look (step 6` (1). Commits found in HEAD: d6e4098, ebf2119. STATE.md and ROADMAP.md not modified.
