---
status: diagnosed
trigger: "eq-worst-case-cycles-over-budget: under the worst case (page up, red LP36, both gain bands at +12 dB, blue faded between HP24 and HP36), the eq effect's most should stay at or below the declared 80,000 cycles with 0 overs. On the unit it does not."
created: 2026-11-28T03:57:16Z
updated: 2026-11-28T04:40:00Z
goal: find_root_cause_only
---

## Current Focus

bug_class: two classes. The 10-section overs are a Bohrbug: deterministic, at every fade start in that configuration. The 87,599 spike is a Mandelbug: it depends on the environment (what the unit serves during the call).

hypothesis (confirmed): the 10-section overs come from `eq_block` (eq_filter.h). At a fade start, it works out the coefficients of both the new kind (`eq_filt_cached` on `b.c`) and the old kind (`eq_filt_cached` on `b.o`): 5 `eq_svf` for HP24 to HP36. That happens in the same call that then filters 10 sections and meters four bands. The 87,599 at 8 sections is not the eq's own work: it is wall-clock time the base counts during the call.
test: done. (1) The eq[5]/eq[7] breakdown was compared with the effect lines; (2) the quiet rule of `say_cost` bounds the section count; (3) a Mac probe of `eq_block` in the worst-case settings; (4) bounds on the eq's own maximum at 8 sections.
expecting: (met) overs only in the periods with 10-section windows, a handful per period rather than 16 per fade, and an effect most of about setting-up most + filtering most + about 1k.
next_action: none (diagnose only). Return ROOT CAUSE FOUND to the caller.

reasoning_checkpoint:
  hypothesis: "In the worst-case configuration, eq_block's fade-start block costs about 81k to 82k. That is the baseline setting up (1.7k to 2.0k), plus 5 eq_svf worked out for b.c and b.o (about 5.6k to 6.2k), plus 10 sections of filtering with the fade's copy and mix (about 70.5k), plus the v9 metering (about 2.4k), plus eq_process outside its two timers (about 0.4k to 1.4k). So it goes over the 80,000 declared. The 87,599 at 8 sections is base-counted wall-clock time outside the eq's code."
  confirming_evidence:
    - "Overs appear only in the four periods that overlap the 10-section windows (2, 3, 2 and 3 overs), plus the single 87,599. No 8-section period has an over, including one with 15 turns taken."
    - "74.4 s window: setting-up most 7,617 + filtering most 73,088 = 80,705; the period's effect most is 82,091. 80.4 s window: 7,967 + 72,891 = 80,858; effect most 81,213. The worst call had both maxima in one call."
    - "Mac probe: every HP24/HP36 flip works out 5 sections in the very block that first filters 10; the other 15 fade blocks work out none."
    - "Mac probe: at a fade start the new b.o equals the previous b.c field by field, so the recompute is repeated work."
    - "Between 49.1 s and 72.9 s (16 windows) every window's most was exactly 8 sections. The eq's own maximum at 8 sections is about 72k (about 76k even with every filter worked out), and the base's figure read 87,599."
  falsification_test: "An over in a period with no 10-section window and no environmental burst; or a 10-section window whose effect most is far below setting-up most + filtering most; or overs at about 16 per fade (which would mean every fade block is over, not the fade start)."
  fix_rationale: "Remove or spread the fade-start recompute (hand b.c to b.o, swap them in a back-and-forth), cheapen the metering, or declare toward 84,000. The first addresses the stacking directly."
  blind_spots: "The exact over calls are not logged one by one. The gesture lines stopped at 46.8 s, so the kind of each over is inferred, not read. The per-eq_svf cycle cost on the unit (cache fills) comes from the setting-up mosts, which an interrupt can also inflate (7,815 seen at 122 s with no input). The 87,599's outside source (interrupt, DMA or DDR contention) cannot be named from the log."
  candidate_causes:
    - "code: eq_block works out b.c and b.o in the same block that filters both (fade start; also any glide during a fade)"
    - "code/config: v9 metering (eq_meter_take/eq_meter_peak) adds about 2.4k to every call with 4 bands; recipe.json's 80,000 was set before it"
    - "environment: the base's figure is wall-clock CYCLES, so interrupts, DMA and DDR latency during the call are counted"
    - "config (eliminated): the master place being dearer"
  and_gate: "yes. The 10-section overs need 10 sections (LP36 + an HP24/HP36 fade + two boosted bells) AND a coefficient recompute in the same block (fade start) AND the v9 metering's 2.4k. Without the recompute: about 75k to 76k. Without the metering: about 78.5k to 79.7k. At 8 sections: about 70k. The 87,599 is a separate environmental cause."

## Symptoms

expected: The effect's `most` per period stays at or below 80,000 cycles (declared in recipe.json; the ceiling is 84,000), with 0 overs.
actual: Unit run with eq on the MASTER (place 16), version 9 pack (out/eq.pack, SHA-256 b4232047...), log session 04.20.08. There are 15 effect periods for eq, about 3,011 calls each. Six periods have overs, 11 in all. Highest most: 87,599 (54.5 s, 1 over; nearby eq[5] lines show at most 7 to 8 sections), 82,091 (76.3 s, 3 over), 81,777 (89.5 s, 2 over), 81,213 (80.7 s, 2 over), 80,863 (85.1 s, 3 over). The eq[5] lines with 10 sections at most (74.4 s and 80.4 s) show filtering 73,088 and 72,891 most, setting up about 7,600 to 8,000 most, and metering (eq[7]) 9,305 and 4,226 most. The average per call is 50k to 60k. The earlier v9 run (synth 2) had a most of 66,058 and 0 overs, but its heaviest stretch and the 10-section case were not logged. The gesture lines stop at the base's cap of 64 at 46.8 s. Code review WR-01 estimated about 82,000 for the 10-section case.
errors: 11 overs reported by op1f_effects; no crash.
reproduction: Test 10 in UAT (.planning/phases/07-sound-reactive-animals/07-UAT.md)
started: Discovered during UAT on 2026-11-28 (log session 04.20.08). Version 8 (no metering) had the same 80,000 declaration.

## Eliminated

- hypothesis: the master place costs more than a synth place
  evidence: In this log only one place calls eq_process: the eq[5] lines come every 1.485 s, which is 1024 blocks of 64 frames at 44.1 kHz. The instrument state allocated at 14.4 s never ran: the first period had 1,093 calls, counted from the master's start at 17.9 s. Per section, the master costs about 6.6k (red LP36 alone, 19,809 average for 3 sections) to about 7.15k (blue HP36 added, 41,265 for 6). Synth 2 in the earlier v9 run cost 8.5k to 9.7k a section, with bell and shelf sections. The master is not dearer.
  timestamp: 2026-11-28T04:20:00Z

- hypothesis: the base's own overhead (about 3k, as CONTEXT v5 assumed) is counted in the effect's figure
  evidence: The base takes its counter immediately before and after the one call of process (build_r6d_effects.cpp, `run`, lines 639 to 641). Only the indirect call and one counter read are the base's own. The residual beyond the eq's two figures is about 1.3k on average: in the 6-section steady stretch (26 to 44.7 s, no turns 28.2 to 32.6 s) the effect averaged 44,327 against the eq's 1,744 + 41,265 = 43,009. In the worst calls it is 0.36k to 1.4k. That residual is eq_process's own code outside t0 to t2 (building `set`, `cost_count`, `sections_run`, `eq_meter_hand`, cold misses on their globals) plus the interrupt share. It is not about 3k, and it is not the base.
  timestamp: 2026-11-28T04:22:00Z

- hypothesis: the metering alone puts the 10-section case over
  evidence: An ordinary fade block at 10 sections, with no recompute, costs about 70.5k filtering + 2.4k metering + 1.7k to 2.0k baseline setting up + about 1.3k residual, so about 76k, under 80,000. The metering does not cause the overs alone, but it takes the margin. The same fade-start block without it would be about 78.5k to 79.7k.
  timestamp: 2026-11-28T04:25:00Z

- hypothesis: the 10-section filtering cost alone (per-section cost) puts it over
  evidence: In the ordinary fade blocks (15 of every 16) nothing is worked out (Mac probe), and they come to about 75k to 76k. If every fade block were over there would be about 16 overs a fade; the log shows 2 to 3 a period.
  timestamp: 2026-11-28T04:25:00Z

- hypothesis: the 87,599 call is a 9- or 10-section block, or a fade, hidden in a quiet window
  evidence: `say_cost` (eq.cpp) writes an eq[5] line when the most sections change, or every 16th window. From 49.1 s to 72.9 s there are exactly 16 windows, so every one had a most of exactly 8. A fade of the bands in play raises the reported count in 15 of its 16 blocks (Mac probe), so a fade cannot hide. The first fade block's cost at 8 sections is about 63k.
  timestamp: 2026-11-28T04:28:00Z

## Evidence

- timestamp: 2026-11-28T03:57:16Z
  checked: knowledge base (.planning/debug/knowledge-base.md) and MemPalace
  found: no knowledge base exists (the debug directory was new), so there is no prior resolution to match
  implication: open-ended investigation

- timestamp: 2026-11-28T04:05:00Z
  checked: open-field build_r6d_effects.cpp (`run`, `account`) and docs/level-8.md
  found: The base's figure is the CYCLES difference around the one call of the effect's process. A call counts "over" when it exceeds the declared cycles. Switch-off needs 8 calls in one second over twice the declared and over declared + 20,000 (that is, over 160,000 at 80,000 declared), or one call over 290,000. The stage code's own comment says the measured time includes the interrupts served during the call.
  implication: The effect's most includes everything served during the call. At these figures the overs are counted but cannot switch the eq off.

- timestamp: 2026-11-28T04:08:00Z
  checked: the 04.20.08 log, effect period lines and input lines (figures only)
  found: There are 15 eq periods. The overs are at 54.5 s (1, most 87,599), 76.3 s (3, 82,091), 80.7 s (2, 81,213), 85.1 s (3, 80,863) and 89.5 s (2, 81,777): 11 in all. The base's quiet gate prints every period with an over, so none is missing. The unit's own load line gives 580,497 cycles a block at 689 blocks a second (400 MHz), with the audio thread at 34.5% average and 41.6% peak.
  implication: The overs are against the declaration, not an audio overload.

- timestamp: 2026-11-28T04:10:00Z
  checked: the timing of the eq[5] lines, and the `say_cost` quiet rule in eq.cpp (a line when the most sections change, else one in 16)
  found: The lines come every 1.485 s (one place). There are 10-section windows at 72.9 to 77.4 s (the logged 74.4 s line and two quiet ones after it) and at 78.9 to 87.8 s (the logged 80.4 s line and five quiet ones). The windows from 49.1 to 72.9 s (exactly 16) all had a most of exactly 8. The windows from 89.3 to 96.7 s had a most of 8.
  implication: The four 10-section over periods line up with the 10-section windows. The 87,599 period (50.1 to 54.5 s) ran at most 8 sections. The 89.5 to 93.9 s period had 15 turns taken by eq at 8 sections and 0 overs.

- timestamp: 2026-11-28T04:14:00Z
  checked: the eq[5] and eq[7] breakdown against the effect most in the 10-section windows
  found: In the 74.4 s window, setting-up most 7,617 + filtering most 73,088 = 80,705, against an effect most of 82,091 in its period. In the 80.4 s window, 7,967 + 72,891 = 80,858, against 81,213. Metering averaged 2,402 and 2,376 in those windows (its mosts of 9,305 and 4,226 are not its own work; see below). With nothing moving, setting up averages 1.7k to 2.0k (1,734 at 23.9 s with 3 steady sections).
  implication: No call can exceed the sum of the window's two mosts plus its residual. So the worst call had setting up near 7.6k to 8.0k and 10-section filtering near 72.9k to 73.1k in the same call: a recompute stacked on 10 sections. The residual is 0.36k to 1.4k.

- timestamp: 2026-11-28T04:18:00Z
  checked: Blackfin listing of eq.cpp, compiled into the scratchpad with module_build's flags (-mcpu=bf707 -O2)
  found: `eq_filt_at` is about 3,000 instructions with no hardware loop: everything is unrolled. The cut path's per-section body (`eq_k_at`, then `eq_svf` with `eq_recip`'s three Newton steps) is about 500 lines, roughly 300 to 450 instructions executed a section. The metering loops are branch loops of 6 and 10 instructions a metered frame, so about 2.1k instructions for 4 bands and 2 sides (2.4k measured).
  implication: Five sections worked out is about 1.5k to 2.5k cycles warm. The measured +5.6k to 6.2k over the baseline also includes cache fills: the pack's code and the place's state are both in the unit's main memory (DDR), and are cold at each call. The 1.7k to 2.0k baseline setting up, for a few hundred instructions, points the same way.

- timestamp: 2026-11-28T04:30:00Z
  checked: Mac probe of eq_block in the scratchpad (fade_probe.cpp), with red LP36, ochre and grey bells at +12 dB, and blue toggled HP24/HP36 at blocks 200, 260, 270 (during its own fade) and 400
  found: Every flip works out 5 sections of coefficients (3 + 2) in the very block that first filters 10 sections. The other 15 fade blocks work out none. Of 55 blocks reporting 10 sections, 4 carry a recompute. Separately, the last block of a fade (fade 15 to 16) filters 10 sections but `sections_run` reports 8.
  implication: The stacking is structural and happens once per fade start. That fits the 2 to 3 overs a period, at most the 30 turns eq took in those four periods, and not 16 overs a fade. Minor: the sections figure under-reports the last fade block.

- timestamp: 2026-11-28T04:33:00Z
  checked: Mac probe (swap_probe.cpp), comparing the used fields of `b.c` and `b.o` around each fade start, with the corner still
  found: At every flip the new `b.o` equals the `b.c` of the block before. In a back-and-forth (flips 2 to 4) the new `b.c` also equals the previous `b.o`.
  implication: The fade-start recompute is repeated work. Handing `b.c` (and `c_at`) over to `b.o`, or swapping them, would remove it when the corner, Q and gain are still.

- timestamp: 2026-11-28T04:35:00Z
  checked: disturbances counted inside timed audio calls, independent of the eq's work
  found: Metering most 6,862 at 3 sections (659 average); 8,785 at 8 steady sections (2,391 average); 9,305 (2,402 average). Setting-up most 7,815 at 122 s with no input at all and 7 steady sections (1,781 average). The base's 'vu' stage most 2,090 to 5,630 against averages of 313 to 650. At 8 steady sections the filtering most is 6.4k to 6.7k above its average.
  implication: Excursions of about 5k to 9k land inside calls routinely and are counted in every figure (the eq's and the base's). They are not the eq's work, and they can add to a 10-section block too.

- timestamp: 2026-11-28T04:37:00Z
  checked: the 87,599 call (period 50.1 to 54.5 s) against the eq's own maximum at 8 sections
  found: The eq's logged maxima at 8 sections are filtering at most 63,103 and setting up at most 7,394 (49.1 s), plus a residual of about 1.3k, so about 72k. Even with every filter worked out (fresh, 8 sections; the v9 synth run saw setting up of 11,162 at most) it would be at most about 76k. The neighbouring 8-section periods with frequency turns read 65,858 to 70,082 at most. During the period: 22 frequency turns (not taken by packs), and at 52.7 to 53.8 s a burst of tape writes (about 20 save_mod writes, kept values written into the tape, mixer parameters saved). CONTEXT records similar outside peaks at v6 (108,176 during the door's copy) and v4 (102,284).
  implication: At least 12k to 16k of the 87,599 call is outside the eq's code: interrupts, DMA or DDR contention served during the call, which the base counts. No eq change and no declaration of 84,000 or less can promise 0 overs against it.

## Resolution

root_cause: "Three causes. (1) code: in eq_filter.h `eq_block`, a fade start (a kind change) works out the new kind's filter (`eq_filt_cached` on `b.c`) and the old kind's (`eq_filt_cached` on `b.o`): 5 `eq_svf` with `eq_recip` at HP24 to HP36, about 5.6k to 6.2k cycles on top of the 1.7k to 2.0k baseline. That is in the same call that filters both kinds, 10 sections with red LP36 and two +12 dB bells plus the fade's copy and mix (about 70.5k). The `b.o` work repeats what `b.c` held. Any glide during a fade stacks the same way, because both are worked out every block. (2) code/config: v9 added the metering (`eq_meter_take` and `eq_meter_peak` in `eq_block`, about 2.4k with 4 bands). recipe.json kept the 80,000 set from v6's estimate (about 77k) before the metering. The same block in v8 would be about 78.5k to 79.7k; in v9 it is about 81k to 82k (observed 80,863 to 82,091, 2 to 3 overs a period, at the fade starts). (3) environment, for the 87,599 at 8 sections: the base counts wall-clock CYCLES, including interrupts, DMA and DDR latency served during the call. The eq's own work at 8 sections is at most about 72k (76k with everything worked out). That spike fell during a burst of tape writes and frequency turns."
fix:
verification:
files_changed: []
