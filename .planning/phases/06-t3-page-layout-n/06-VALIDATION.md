---
phase: "06"
slug: "t3-page-layout-n"
# status lifecycle: draft (seeded by plan-phase) → validated (set by validate-phase §6)
# audit-milestone §5.5 distinguishes NOT-VALIDATED (draft) from PARTIAL (validated + nyquist_compliant: false) (#2117)
status: draft
nyquist_compliant: false
wave_0_complete: false
created: "2026-11-26"
---

# Phase 06 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | Plain C++ programs with `verdict()`-style checks, as `tests.cpp`; no external framework |
| **Config file** | none |
| **Quick run command** | `clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests /Users/jonah/open-field-eq/tests_page.cpp && /tmp/eq_page_tests` |
| **Full suite command** | The four commands in `CLAUDE.md` (card, pack build, `tests.cpp`, `publish_check --forms-only`), plus the quick run and `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp` |
| **Estimated runtime** | ~1 second for the quick run, ~15 seconds for the full suite |

---

## Sampling Rate

- **After every task commit:** Run the quick run command
- **After every plan wave:** Run the full suite command
- **Before `/gsd-verify-work`:** Full suite green, preview PNGs shown to Jonah, then the unit run for PAGE-06
- **Max feedback latency:** 15 seconds

---

## Per-Task Verification Map

Filled in by the planner from the plans. The requirement-to-test map is in `06-RESEARCH.md`, "Validation Architecture".

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 06-xx-xx | xx | x | PAGE-01..06 | — | N/A | unit | `/tmp/eq_page_tests` | ❌ W0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] `gen_glyphs.py` and the generated `eq_glyphs.h`, with a check that regenerating gives the same file
- [ ] `eq_page.h` (pure shared page code) and `tests_page.cpp` (tests and `--preview <dir>`)
- [ ] `CLAUDE.md`: add the page test command
- [ ] Build check: `bfin-elf-objdump -t build/eq.cpp.o | grep UND` lists only `op1f_*` names

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Look matches board N (30 px digits confirmed) | PAGE-01 | Taste; needs eyes | Preview PNGs from `--preview` into the scratchpad, `sips` to PNG, shown to Jonah |
| Numeral follows an LFO | PAGE-03 | Needs the unit | Jonah assigns an LFO to a band frequency and watches the corner |
| Readouts, dimmed off band, effect off | PAGE-04, PAGE-05 | Device display | Jonah tries shift+turn, click, press+turn, hold, and switches the effect off |
| Frame time | PAGE-06 | Needs the unit | Log lines `cards: 'eq' frame call`, `frame cost:`, no `paint: ... refused`; compare with v7 (~1 ms avg) |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 15s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
