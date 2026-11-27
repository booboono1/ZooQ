---
phase: 06-t3-page-layout-n
plan: 05
subsystem: page
tags: [unit-run, frame-time, page-06, context-log, version-8]

requires:
  - phase: 06-04
    provides: version 8 built from the sources Jonah approved
provides:
  - the v8 row in CONTEXT.md "What ran on the unit", and the unit results in "## Step 6"
  - PAGE-06 figures measured from the unit's log, each against its proposed threshold
affects: []

actuals:
  tokens: 6000
  tasks: 2
  commits: 1
plan_head_before: 3a3a2883930129a679a9a32cf54b0c34aa0191bf
plan_head_after: 97a93745b14fd92a368f1067da66856060c9bdac

tech-stack:
  added: []
  patterns: []

key-files:
  created: []
  modified: [CONTEXT.md]

key-decisions:
  - "The first frame-call line and the first frame-cost line after the page came up each began before the page, so they are left out of the row; the figures with them are given beside it. No threshold changes either way."

requirements-completed: []
status: complete
---

# Phase 6 Plan 05: the unit run of version 8 Summary

**Jonah ran version 8 on his unit; the log gives an eq frame call of 1.15 ms on average with the page up, 255 of 256 frames at one interval and no paint refusal, and Jonah reports the control, LFO and on/off tests as passed.**

Task 1 (Jonah's unit run) was done by Jonah before this agent started. Task 2 (read the log in the scratchpad, record the run in CONTEXT.md) is this plan's work. The log was unzipped into a new folder in the session scratchpad and read with a script kept in another folder; nothing of it is in the repository.

## PAGE-06: the figures (from the log, page up, synth 5)

The log is one session of 204 s; eq's page was on the screen from 46 s to the end. Version 8 is confirmed in the load lines (`'eq' version 8 ... 400 places of its own moved`). No `is left out` line for eq.

| Figure | Value | Threshold (RESEARCH, assumed) | Met? |
|---|---|---|---|
| F, frame call average | 1.15 ms (S = 9,090,181 us over K = 31 lines of 256 calls) | at most 2 ms | yes |
| L, least | 548 us | | |
| H, most | 10,105 us (higher threads count in it; v6 and v7 saw about 8 ms) | | |
| P, frames at 1 interval | 99.6% (G = 255 of T = 256) | at least 99% | yes |
| R, paint refusals | 0 | none | yes |
| M, audio most | 54,462 cycles | | |
| A, audio average | 40,966 to 42,620 | | |
| O, overs | 0 | | |

All three thresholds are met, so PAGE-06 is closed by these figures. The caveats, all in CONTEXT.md "## Step 6":

- The first frame-call line after the page came up (130,605 us, 14 least, 2,822 most) covers a window that began before the page, so it is out of the row. With it: 1.13 ms over 32 lines, least 14 us. The first frame-cost line (screen 77, 46.96 s, 127/1/0) also began before the page and is out; with it, 382 of 384, 99.5%. Both readings pass.
- The share at 1 interval rests on 256 frames (about 4 s): the base wrote only 7 `frame cost:` lines in the whole session, none after 51 s. The frame-call lines cover the whole 158 s. The one dropped frame (3 intervals) shows 35,261 us of `ours`, every pack's frame work together.
- Audio: 54,462 most (before the page came up, 44 s), averages 40,966 to 42,620, 0 over. v7 had 62,818 most and 25,904 to 26,423 on average, but for different settings: 3 to 7 sections ran here, 3 in v7. At 3 sections the filtering cost (about 23,400) is like v7's. This phase changed no audio code. Declared 80,000.

## What Jonah said (verbatim) and what he did not

- "The frequency sweeping needs to be more fine, for all bands and band types, if we can implement acelleration so the more you turn the faster it sweeps, and the less you turn the more fine that would be good, screen looked fast and responsiveness was good"
- "all the tests passed by the way, controls, and lfo behaviour, on off states etc"
- On the base's "eq" title: "its right in the middle of the top of the screen, slightly justified above the filter tiles". He did not say it touches the top labels.

He did not go through steps 2 to 5 item by item: no word on the 1.5 s readout time, the greyed gain, N/A, or how OFF and SWITCHED OFF look. PAGE-03, PAGE-04 and PAGE-05 are recorded as his one-line report that the controls, LFO behaviour and on/off states passed.

## What the log shows

- D-13: on band 1 at HP 36, about 70 shift+turn lines leave the gain at 0 on every line. That fits the gain being kept, but the gain was 0 already, and the log does not show the greyed readout.
- No `held:` or `shift+click:` line is in the log: the base's cap of 64 gesture lines was used up by the press+turn and shift+turn lines first. So the log neither shows nor contradicts the held band, shift+click or the effect switched off. No log line shows the effect switched off.

## Deviations from Plan

None in how the plan ran. One judgment, recorded above: the two window-straddling lines were left out of the row and given beside it.

## Follow-ups for planning

- **Frequency sweep (Jonah's request from the v8 run, new scope, not built, not part of step 6):** finer frequency steps for all bands and band types, and turn acceleration: the more he turns the faster it sweeps, the less he turns the finer it goes. Recorded in CONTEXT.md "## Step 6". It touches the input and audio-side frequency stepping, so it needs its own plan and a new version.
- Phase 6's open items for the verifier: PAGE-03/04/05 rest on Jonah's one-line report; no log line shows held, shift+click or SWITCHED OFF (the gesture-line cap of 64 ran out). If the log is wanted for these, the cap could be raised or the held and shift+click lines counted separately: a small follow-up, not requested.
- The frame-cost lines are few (7 in a session); a longer sample of the page's share at 1 interval would need the base's cap, not this pack.

## Known Stubs

None.

## Threat Flags

None. Only CONTEXT.md changed; no unit identifier, log content or firmware byte went in (figures and no quoted log line).

## Self-Check: PASSED

- CONTEXT.md carries the v8 row (the plan's row-form grep prints 1) and `not yet on the unit` appears once, in the old Step 4 heading.
- Commit 97a9374 exists on this branch; only CONTEXT.md changed; STATE.md and ROADMAP.md untouched.
