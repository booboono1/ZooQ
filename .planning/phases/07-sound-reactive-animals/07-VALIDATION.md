---
phase: "07"
slug: "sound-reactive-animals"
# status lifecycle: draft (seeded by plan-phase) → validated (set by validate-phase §6)
# audit-milestone §5.5 distinguishes NOT-VALIDATED (draft) from PARTIAL (validated + nyquist_compliant: false) (#2117)
status: draft
nyquist_compliant: false
wave_0_complete: false
created: "2026-11-27"
---

# Phase 07 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | Plain C++ programs with `check()`/`verdict()` lines ending PASS or FAIL, as `tests.cpp` and `tests_page.cpp`; no external framework |
| **Config file** | none |
| **Quick run command** | `clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests /Users/jonah/open-field-projects/zooq/tests_page.cpp && /tmp/eq_page_tests` |
| **Full suite command** | The CLAUDE.md commands (card, `build3`, `tests.cpp`, `tests_page.cpp`, `publish_check --forms-only`), plus `python3.12 -I gen_animals.py` twice with `cmp`, `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp`, and the Blackfin UND/stack checks |
| **Estimated runtime** | ~1 second for the quick run, ~20 seconds for the full suite |

---

## Sampling Rate

- **After every task commit:** Run the quick run command (and the generator, when it changed)
- **After every plan wave:** Run the full suite command
- **Before `/gsd-verify-work`:** Full suite green, previews approved by Jonah, then the unit run
- **Max feedback latency:** 20 seconds

---

## Per-Task Verification Map

Task IDs are filled in by the planner. Requirement → test map (from 07-RESEARCH.md § Validation Architecture):

| Requirement | Behavior | Test Type | Automated Command | File Exists | Status |
|-------------|----------|-----------|-------------------|-------------|--------|
| ANIM-01 | Main four animals at x 172/228/282/334, fliers at y 108, feet on one row, band colours, no overlap with corners; `eq_paint_page` unchanged | unit (S.) | `/tmp/eq_page_tests` | ❌ W0 | ⬜ pending |
| ANIM-01 | Generator deterministic and within budget; `eq_glyphs.h` unchanged | build | `python3.12 -I gen_animals.py` twice + `cmp`; `git diff --stat -- eq_glyphs.h` | ❌ W0 | ⬜ pending |
| ANIM-02 | Roster: every (band, kind) gives the D-01/D-02 animal; kind step changes sprite; no pop on load or place change | unit (K.) | `/tmp/eq_page_tests` | ❌ W0 | ⬜ pending |
| ANIM-03 | Metering equals reference \|out − in\| peak per kind; 0 for idle/off bands; fs/4 and fs/8 nonzero; no overflow; audio bit-identical; `sizeof(Eq) <= 4096` | unit (N.–Q.) | `clang++ -std=c++14 -O2 -Wall -o /tmp/eq_tests tests.cpp && /tmp/eq_tests` | ❌ W0 | ⬜ pending |
| ANIM-03 | One word per place and band, 16-block window max | unit (R.) | `/tmp/eq_tests` | ❌ W0 | ⬜ pending |
| ANIM-03 | Blackfin build links only `op1f_*`; `eq_block` stack far under 1 KiB | build | `build3` + `bfin-elf-objdump -t build/eq.cpp.o \| grep UND` | ✅ | ⬜ pending |
| ANIM-04 | Thresholds → strengths 0–3; decay to −36 dB in ~15 frames; 4 ticks of 120 ms; loop finishes and ends at rest; clock wrap safe; cut compensation | unit (V., M.) | `/tmp/eq_page_tests` | ❌ W0 | ⬜ pending |
| ANIM-05 | Silent/off band at rest; off band and effect off paint no sprite; gain-big only for kinds with gain during readout; pop 3 frames | unit (H., F.) | `/tmp/eq_page_tests` | ❌ W0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] `gen_animals.py` and generated `eq_animals.h` (stub with the main four first)
- [ ] `eq_react.h` (roster, thresholds, decay, strength, phase, pose selection, compensation table)
- [ ] `tests_page.cpp` letters S, K, V, M, H, F and the preview sheets
- [ ] `tests.cpp` letters N to R (metering and window)
- [ ] CLAUDE.md and CONTEXT.md "Files here": `eq_animals.h` (generated) and the new sources

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| The 14 animals look right (drawings, stroke weight, whale height) | ANIM-01, ANIM-04 | Taste; D-03 requires Jonah's approval | `tests_page.cpp --preview` into the scratchpad, sheets shown to Jonah before any unit build |
| Declared cycles hold, 0 overs, metering cost measured | ANIM-03 | Only the unit measures cycles | Jonah runs the v9 pack; read `effect: 'eq' this period` and the metering line from the log zip |
| Frame time with the animals | (success criterion 4) | Only the unit measures frame time | Log lines `cards: 'eq' frame call`, `frame cost:`, `paint:` |
| Tempo and thresholds feel right with real sounds | ANIM-04 | Needs real sound on the unit | Per-band level/strength log line every 256 frames; tune in a later version |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 20s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
