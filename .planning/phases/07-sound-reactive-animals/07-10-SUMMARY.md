---
phase: 07-sound-reactive-animals
plan: 10
subsystem: eq-unit-run
tags: [version-10, unit-run, g-07-10, log-id-9, not-version-10]

requires:
  - phase: 07-sound-reactive-animals
    provides: plan 07-09's version 10 pack (out/eq.pack, 179,108 bytes, SHA-256 first 8 hex bf9d0af7) and the id 9 log line
provides:
  - CONTEXT.md: the log that came back for the version 10 run, recorded as what it is (it does not show version 10), with its figures
affects: [07-11]

status: incomplete   # the plan's purpose (a version 10 measurement) was not achieved; see "What was not achieved"

actuals:
  tokens: 2974       # chars/4 over the lines added to CONTEXT.md (11,894 characters)
  tasks: 1           # Task 1 (Jonah's unit run) was done by him; Task 2 was done as far as the log allowed
  commits: 1         # measured: git rev-list --count 5c1bcba..HEAD at the time this file was written (the docs commit follows)
plan_head_before: 5c1bcbaef12b1069c40613f55365f97b84e36205
plan_head_after: 9eb3b47559576d38e11887e7773cf5d49ee86d6b

tech-stack:
  added: []
  patterns: []

key-files:
  created: []
  modified: [CONTEXT.md]

key-decisions:
  - "The log is not recorded as an 'eq v10' row: it has no id 9 line, which only version 10 writes, so its figures are not version 10's; the row says so and sits under a different label"
  - "G-07-10 stays open and untested; no decision figures for plan 07-11 exist from this run"
  - "The plan's own verify grep for the 'eq v10' row is left at 0 on purpose (a row of that form would present version 9 figures as version 10's)"

requirements-completed: []

coverage:
  - id: G1
    description: "Version 10's worst case measured on the unit: the base's most under 80,000 with 0 overs, the eq's own most at 10 sections (id 9), the residual, the metering after the straight rewrite"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "log 12.16.57 (scratchpad only): 14 id 5 lines, 14 id 7 lines, 0 id 9 lines; the run is not shown to be version 10"
        status: fail
    human_judgment: false
    rationale: "No figure of version 10 exists. Nothing here is evidence for or against the fix."
  - id: G2
    description: "What Jonah heard at the fades (HP24 to HP36, with and without a frequency turn)"
    requirement: "ANIM-03"
    verification:
      - kind: human
        ref: "Jonah's reply: the zip's path only"
        status: not_run
    human_judgment: true
    rationale: "Not stated in his reply; not invented"
---

# Phase 7 Plan 10: The version 10 unit run Summary

**The log Jonah sent for the version 10 run does not show version 10 (no id 9 line anywhere in it), so there is no version 10 measurement and G-07-10 is neither closed nor tested; the log's figures are recorded as what they are.**

## What was done

- Task 1 (Jonah's unit run): done by him. His reply was the zip's path, `/Users/jonah/Downloads/op1-field-logs-2026-11-28_12.16.57.zip`, and nothing else. **What he heard at step 5 is not stated in his reply**; it is recorded as not stated, not invented.
- Task 2: the zip was unzipped into a new empty folder in the session scratchpad (`$SCRATCH/v10-log`, outside any repository; scripts in `$SCRATCH/v10-scripts`). Three logs: 04.20.08 and 04.27.53 (earlier, version 9) and 12.16.57 (the run for this plan). The record was written to `CONTEXT.md` (commit 9eb3b47): a row after the v9 worst-case row, the version 10 paragraph's heading changed (no log shows it on the unit), the `out/eq.pack` row changed (not shown running on the unit), and a new paragraph, "What came back for the version 10 run", with the figures and what they do not show.
- Nothing in `recipe.json` or any source changed (`"cycles": 80000` and `"version": 10` still count 1 each). Nothing of the log is in a repository.

## What the log shows (12.16.57, 11.6 to 194.2 s, begins mid-line, ends with no shutdown line)

**It is not version 10.** `eq.cpp` writes an id 9 line after every id 5 line (cap 256); the log has 14 id 5 lines, 14 id 7 lines, **0 id 9 lines** (and none in the other two logs). `out/eq.pack` carries the line's text (checked with `strings`: 1 match; `out/eq-v9.pack`: 0). The metering matches version 9's (7 steady sections: 1,775 to 1,812 here, 1,803 to 1,821 at version 9 in 04.20.08), so the unit most likely ran version 9; the log cannot say why (pack not copied, copy not finished, restart not done, other): it has no loader line for `eq` and no door move of a pack.

**It is also a short run.** Worst-case set-up at 159 to 169 s (red clicks and press+turn to kind 3; grey and ochre shift+turn to gain 24); red's kinds stepped 3, 2, 1, 0, 0, 1, 2, 3 at 185.6 to 186.8 s; no blue (band 1) gesture line in the first 64 (the cap ends at 186.8 s). The plan's three 30 s stretches are not in it; about 10 s of worst case follows the set-up.

### By section count (id 5, id 7: version 9's text; the id 9 column is empty)

| Sections most | Window (s) | Setting up most | Filtering most | Sum of the two | Metering avg / most | id 9 most | Version 9 (04.20.08) |
|---|---|---|---|---|---|---|---|
| 7 steady | 6 windows, 17.3 to 136.2 s | 2,844 to 10,550 | 55,095 to 57,244 | - | 1,775 to 1,812 avg | not written | 7: filtering 47,282 to 47,585 avg, 53,794 to 54,035 most; metering 1,803 to 1,821 avg |
| 8 | 186.7, 191.2 | 8,320, 7,034 | 59,971, 59,669 | 68,291, 66,703 | 2,211 / 3,420; 2,387 / 8,462 | not written | 8: filtering 61,648 to 63,103 most, setting up 3,013 to 7,394 most |
| 9 | 162.9 | 8,437 | 67,516 | 75,953 | 1,807 / 2,686 | not written | not reached |
| 10 | 188.2 (1 window) | 7,784 | 74,714 | 82,498 | 2,397 / 8,887 | not written | 74.4 s: 7,617 + 73,088 = 80,705; 80.4 s: 7,967 + 72,891 = 80,858 |

### The periods (base, `effect: 'eq' this period`)

| Period | Most | Average | Over | Version 9 (04.20.08) |
|---|---|---|---|---|
| 21.2 s | 63,836 | 53,576 | 0 | 15 lines: most 87,599, 3,032 to 60,758 on average, 11 over in 6 of 15 periods |
| 25.7 s | 60,363 | 53,119 | 0 | |
| 30.1 s | 62,580 | 52,939 | 0 | |
| later | not written | | an over would be written (the base's quiet gate speaks any period with an over); none was | |

The base's period most is known for 3 periods only. Every period with an over is named in `CONTEXT.md`: there is none in this log, so there is no over to account for.

### Other

- Frame time with the page up: 8 windows wholly inside 153.7 s to the end: 4,644,170 us in all over 2,048 calls, average 2.27 ms, least 1,668 us, most 9,918 us. Paint refusals 0, no `is left out`.
- The 04.27.53 log (740 s; not recorded before by name): no id 9 line, the eq's page never up, 7 sections steady, 9 base lines, one over: **80,407 at 67.65 s**, a steady 7 sections where the eq's two mosts add to about 56,700, so about 23,700 of that call came from outside the eq's own work (the same kind as version 9's 87,599).

## Figures plan 07-11 needs

| Figure | From this run |
|---|---|
| Largest id 9 most at 10 sections | **not available** (no id 9 line) |
| Largest quiet residual | **not available** (it is defined against the id 9 figures) |
| Largest base period most | 63,836 (3 periods only), against version 9's 87,599 |
| Metering's average | 1,775 to 2,397: no lower than version 9's (1,803 to 1,821 at 7 sections; 2,372 to 2,402 at 7 to 8) |
| What Jonah heard at the fades | not stated in his reply |

## Does G-07-10's truth hold?

**Not shown.** The run is not a version 10 run, so there is no version 10 figure under or over 80,000. The 3 spoken periods with 0 over, and no spoken over in the rest, are what (apparently) version 9's code did in a short, partly set-up run; they are not evidence the fix works and are not to be set against version 9's 11 overs. G-07-10 is not closed here. Plan 07-11's decision on the declared cycles has no measured figure from version 10 to rest on.

## Deviations from Plan

**1. [Plan outcome, not a code deviation] No "eq v10" row.** The plan's acceptance grep for the row of that form prints 0 and is left so: the log's figures are not version 10's. In its place a row labelled "eq, log 12.16.57 (sent for the version 10 run ...: the log does not show version 10)" is in the same table with the same columns. The plan's `not yet on the unit` count prints 1 (as the criterion asks), but for a different reason than the plan intended: the version 10 paragraph's heading now reads "no log yet shows it running on the unit" rather than "on the unit DATE". The grep alone would misread this; the text does not.

**2. [Rule 4-like, reported not decided] What to do next is Jonah's.** The next step needs the unit (copy `out/eq.pack` again and show it loaded, then the three 30 s stretches), which only Jonah does. Not asked of him here.

## Open items for plan 07-11 (or Jonah)

- Ask Jonah what he heard at step 5 (not stated in his reply).
- Ask whether he copied `out/eq.pack` (179,108 bytes, SHA-256 first 8 hex `bf9d0af7`), whether the install finished and the unit restarted; the next log should carry an id 9 line (the check) and should start before `eq`'s loader line if he can send it from the first seconds.
- If he runs it again: blue's HP24 / HP36 steps and the three 30 s stretches must be in the log (the gesture lines stop at 64, so the section counts and the id 9 line stand in for them).

## What was not tried

Nothing on the unit was touched, copied or started by this plan. No Mac test or build was run (nothing was built); no source changed.

## Self-Check

- `CONTEXT.md` changed in commit 9eb3b47 only (git status clean apart from `.planning/state.json`, which was untracked before).
- `recipe.json`: `"cycles": 80000` 1, `"version": 10` 1.
- Log in the scratchpad only: `$SCRATCH/v10-log` is outside any git repository.

## Self-Check: PASSED (for what was claimed: the record and its limits); the plan's measurement is not achieved
