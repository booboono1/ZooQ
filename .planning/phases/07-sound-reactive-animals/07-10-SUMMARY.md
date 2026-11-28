---
phase: 07-sound-reactive-animals
plan: 10
subsystem: eq-unit-run
tags: [version-10, unit-run, g-07-10, log-id-9, second-try]

requires:
  - phase: 07-sound-reactive-animals
    provides: plan 07-09's version 10 pack (out/eq.pack, 179,108 bytes, SHA-256 first 8 hex bf9d0af7) and the id 9 log line
provides:
  - CONTEXT.md: the eq v10 row in "What ran on the unit" and the version 10 unit results (first try kept as history, second run recorded)
  - the figures plan 07-11's decision on the declared cycles rests on
affects: [07-11]

status: complete

actuals:
  tokens: 9700       # chars/4 over the lines added to CONTEXT.md in the two tries (about 11.9k + 26.9k characters)
  tasks: 2           # Task 1 was done by Jonah twice (two runs); Task 2 done on the second log
  commits: 4         # measured: git rev-list --count 5c1bcba..HEAD at the time this file was written (the summary and state commits follow)
plan_head_before: 5c1bcbaef12b1069c40613f55365f97b84e36205
plan_head_after: aa5dadababf9ebbcc215d09f870ac905da38f616

tech-stack:
  added: []
  patterns: []

key-files:
  created: []
  modified: [CONTEXT.md]

key-decisions:
  - "The first log (12.16.57) was not recorded as an 'eq v10' row: no id 9 line, so not version 10; it stays in CONTEXT.md as history under its own label"
  - "The second log (12.35.36) is version 10 (12 id 9 lines) and has the 'eq v10' row; the install is shown by the door lines of log 12.28.58 (eq.pack 179,108 bytes moved over 178,208)"
  - "G-07-10's truth as written holds on this log (no spoken over; 75,168 the largest own call at 10 sections), but it rests on one 10-section window and about 6 s of steps; whether that closes it is Jonah's decision at plan 07-11, so it is not declared closed here"
  - "recipe.json and every source untouched: the declaration (80,000) and version (10) are Jonah's decision at plan 07-11"

requirements-completed: []

coverage:
  - id: G1
    description: "Version 10's worst case measured on the unit: the base's most under 80,000 with 0 overs, the eq's own most at 10 sections (id 9), the residual, the metering after the straight rewrite"
    requirement: "ANIM-03"
    verification:
      - kind: other
        ref: "log 12.35.36 (scratchpad only): 12 id 9 lines; base most 64,489 in 10 spoken periods, 0 over, none spoken after 257.1 s; own most at 10 sections 75,168 (1 window); metering 1,295 to 1,335 on average"
        status: pass
    human_judgment: false
    rationale: "Measured on the unit. Limits: one 10-section window, about 6 s of steps, no three 30 s stretches, no frequency turn shown, the base's own most in the worst-case periods not read (only that it had no over)."
  - id: G2
    description: "What Jonah heard at the fades (HP24 to HP36, with and without a frequency turn)"
    requirement: "ANIM-03"
    verification:
      - kind: human
        ref: "Jonah's words: \"smooth, same as version 9 both ways\""
        status: pass
    human_judgment: true
    rationale: "Heard on the unit, in his words; no cycle figure goes with it, and the log has no line that shows a frequency turn."
---

# Phase 7 Plan 10: The version 10 unit run Summary

**Version 10 ran on the unit in the worst-case steps and the base spoke no over: its largest period most is 64,489, the eq's own largest call is 75,168 at 10 sections (one window), the metering costs about 1,330 a call, and Jonah heard "smooth, same as version 9 both ways". It rests on a short run, so closing G-07-10 and the declaration are left to plan 07-11.**

## What was done

- **Task 1 (Jonah's runs), twice.** First run: his reply was the zip's path (`op1-field-logs-2026-11-28_12.16.57.zip`) and the log had no id 9 line (not version 10; recorded at commits 9eb3b47, 47e6040, c1462ab, kept as history). The coordinator then asked him to check `out/eq.pack` (179,108 bytes, SHA-256 first 8 hex `bf9d0af7`) was installed and the unit restarted, and to run steps 2 to 6 again. Second run: his reply was the zip's path (`op1-field-logs-2026-11-28_12.35.36.zip`); **what he heard at step 5 came afterwards, in his words: "smooth, same as version 9 both ways"** (heard on the unit, not measured).
- **Task 2 on the second zip.** Unzipped into a new folder in the session scratchpad (`$SCRATCH/v10-log2`, outside any repository; my scripts in `$SCRATCH/v10-scripts2`, run with `python3.12 -I` and the log path as an argument). Four logs. The record is in `CONTEXT.md` (commit aa5dada): the "eq v10" row in "What ran on the unit" (one line, in the plan's form; the grep prints 1), the version 10 paragraph's heading (now on the unit 2026-11-28), the `out/eq.pack` and `recipe.json` rows (tried on the unit), the first try's paragraph labelled as such, and a new paragraph for the second run with the figures. Nothing of any log is in a repository.
- Nothing in `recipe.json` or any source changed (`"cycles": 80000` and `"version": 10` count 1 each; `not yet on the unit` counts 1).

## What the logs are

| Log | Span in the log | What it is |
|---|---|---|
| 12.16.57 | 11.6 to 357.0 s (a longer copy than the first try's, which stopped at 194.2 s) | The first try: 0 id 9 lines, 13 `effect: 'eq'` lines (most 67,612, 0 over), no door move of a pack: the pack was not copied in that boot. The first try's conclusion stands. |
| 12.23.03 and 12.28.58 | 10.8 to 356.9 s and 357.2 to 507.4 s: one boot in two files | No id 9 line; the unit ran the pack in place (178,208 bytes). 12.28.58 holds the install: `eq.pack` 179,108 bytes begun at 500.8 s, kept at 501.5 s, moved into place replacing 178,208 at 505.6 s, shutdown at 507.4 s. Its last two `effect: 'eq'` lines (129,805 with 45 over at 499.3 s, 145,267 with 118 over at 505.4 s) are the install's seconds (the vu stage shows overs in the same periods, and the eq's own mosts at 503.5 s are 7,262 and 57,285): version 9's code, not part of the version 10 run, not shown to be the eq's work. |
| 12.35.36 | 9.6 to 296.5 s | **Version 10**: 12 id 9 lines, 12 id 5, 12 id 7. No shutdown line (it ends while running). |

## What the version 10 log shows (12.35.36)

### By section count (eq's own whole call, id 9; windows that had a call at that count), with version 9's figures beside

| Sections | Windows | id 9 most a call | Setting up / filtering most (id 5, where a window reached the count) | Version 9 (04.20.08, from id 5) |
|---|---|---|---|---|
| 5 | 2 | 41,328 to 45,475 | | |
| 6 | 3 | 47,377 to 54,822 | | |
| 7 | 12 | 58,830 to 63,649 (eight at 58,830 to 59,663, four at 61,843 to 63,649) | 2,952 to 13,917 / 56,133 to 58,221 | filtering 53,794 to 54,035 most |
| 8 | 1 | 63,547 | | filtering 61,648 to 63,103 most |
| 9 | 3 | 72,006, 72,855, 73,323 | 8,329 / 65,573 (260.0 s) | |
| **10** | **1 (263.0 s)** | **75,168** | 8,292 / 69,722 | 7,617 / 73,088 (74.4 s), 7,967 / 72,891 (80.4 s): sums 80,705 and 80,858 |

### The base's periods (`effect: 'eq' this period`)

| | Version 10, log 12.35.36 | Version 9 worst case, log 04.20.08 |
|---|---|---|
| Lines spoken | 10 (17.9, 29.2, 33.6, 38.1, 42.5, 138.0, 243.5, 248.0, 252.6, 257.1 s), all at 7 sections | 15 |
| Most | 59,705 to **64,489** | 87,599 (3,032 to 60,758 on average) |
| Average | 53,333 to 53,755 | |
| Overs | **0** | 11 in 6 of 15 periods (80,863 to 82,091 in the 10-section periods) |
| After 257.1 s | none spoken: about 8 complete periods (to about 293 s) and an unfinished one; an over is "activity" in the base's quiet gate, so none had one. The base's own most there is **not read**. | |

### The three figures plan 07-11 needs

| Figure | Version 10 | Version 9 |
|---|---|---|
| Largest id 9 most at 10 sections | **75,168** (1 window; 9 sections: 72,006 to 73,323 over 3) | not available (no id 9 line) |
| Largest quiet residual | **about 1.0k**: 701 (clean window), 840 and 1,004 (the window begins a few tenths of a second before its period) | 0.4k to 1.4k |
| Largest base period most | **64,489** (10 spoken periods) | 87,599 |

Arithmetic, not measured: 80,000 less 75,168 is 4,832; less the residual (0.7k to 1.0k, or 1.4k) 3.4k to 4.1k remain at 10 sections. The 7-section windows show spikes up to about 4.6k above their steady 59k (what raised them is not read); the same size on a 10-section call would reach about 80.6k.

### Other

- **Metering (id 7):** 1,295 to 1,335 on average (1,327 to 1,335 in 11 of 12 windows; 1,329 to 1,333 at 5 to 10 sections, so it no longer rises with the sections), 1,751 to 7,512 most. Version 9: 1,803 to 1,821 at 7 sections, 2,372 to 2,402 at 7 to 8. About 480 and 1,050 less a call; the levels differ between runs.
- **Frame time with the page up:** 9 windows wholly inside 261.5 to 296.5 s: 5,130,851 us over 2,304 calls, average 2.23 ms, least 1,695 us, most 10,181 us. No paint refusal, no `is left out`, no switch-off.
- **What the run was:** 50 gesture lines in 259.1 to 272.7 s. Blue one pass (HP36 to HP6 and back, 259.1 to 260.7 s); red LP24, LP36, notch, LP36, LP24 (262.3 to 264.4 s, ending at LP24); grey to +12 dB (267.0 to 268.3 s); red's Q (271.9 to 272.7 s); then **24 s with no gesture**. So about 6 s of steps and one 10-section window, not three 30 s stretches, and no line shows a frequency turn.
- **What Jonah heard:** "smooth, same as version 9 both ways": the HP24/HP36 change as smooth as at version 9, with and without a frequency turn. Heard, not measured; the log shows no frequency turn, so it neither backs nor contradicts the "with a turn" half.

## Does G-07-10's truth hold?

As written: **yes on this log**. No period was spoken with an over, so no period's most passed 80,000, and the worst case reached (10 sections) is 75,168 by the eq's own call. It is **not** declared closed here: it rests on one 10-section window and about 6 s of steps in a 37 s stretch, with no frequency turn in the log, the base's own most in the worst-case periods unread, and outside spikes (version 9's 87,599; 80,407 at 67.65 s in log 04.27.53) not excluded by 37 s. Plan 07-11 takes Jonah's decision (is this coverage enough, run the three 30 s stretches, the declaration).

## Deviations from Plan

**1. [Plan outcome, not a code deviation] Two tries.** The first log was not version 10 and was recorded as such; a second run was asked of Jonah and recorded here. The first-try record stays in CONTEXT.md and is not erased.

**2. [Plan outcome] The run is shorter than the plan's.** The plan asks for three stretches of about 30 s; the log has about 6 s of steps and a 24 s quiet tail. Recorded as the log shows it; not hidden in the row.

**3. [Judgement] G-07-10 not declared closed.** The truth holds as written on the log, but the plan's own backstop leaves the decision to plan 07-11, so the summary says what holds and what the log does not cover.

## Open items for plan 07-11 (or Jonah)

- Whether one 10-section window and about 6 s of steps are enough to close G-07-10, or whether to run the three 30 s stretches (and frequency turns during fades) on the unit.
- The declaration (still 80,000, at most 84,000): this run's figures are above.
- What Jonah heard at step 5 is **recorded** ("smooth, same as version 9 both ways"); it is no longer open.

## What was not tried

Nothing on the unit was touched, copied or started by this plan; no Mac test or build was run (nothing was built); no source changed. The residual's clean window is one; the other two are indicative.

## Known Stubs

None (documentation only).

## Self-Check

- `CONTEXT.md` changed only in commits 9eb3b47 and aa5dada (`git status` clean apart from `.planning/state.json`, untracked before).
- The row-form grep prints 1; `not yet on the unit` prints 1; `"cycles": 80000` prints 1; `"version": 10` prints 1.
- Logs in the scratchpad only (`$SCRATCH/v10-log`, `$SCRATCH/v10-log2`), outside any git repository.

## Self-Check: PASSED
