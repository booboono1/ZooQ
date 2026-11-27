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
| 06-01-01 | 01 | 1 | PAGE-01, PAGE-03 | — | N/A | tracer: Mac test + pack build | `python3.12 -I gen_glyphs.py && clang++ ... tests_page.cpp && /tmp/eq_page_tests`; `build3`; objdump UND (only `op1f_*`, `op1f_paint_mask` in, `op1f_paint_text` out); `--preview` | ❌ W0 (this task creates `gen_glyphs.py`, `eq_glyphs.h`, `eq_page.h`, `tests_page.cpp`) | ⬜ pending |
| 06-01-02 | 01 | 1 | PAGE-01, PAGE-03 | — | N/A | unit (text for every step, placement, glyph shape) | `/tmp/eq_page_tests` ("T.", "L.", "G."); `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp`; generator run twice + `cmp` | ✅ after 06-01-01 | ⬜ pending |
| 06-02-01 | 02 | 2 | PAGE-01, PAGE-02 | — | N/A | unit (corners at rest, palette, adjacency, coverage) | gen + `/tmp/eq_page_tests` ("C.", "P.", "A.", "G."); c++11 guard | ✅ | ⬜ pending |
| 06-02-02 | 02 | 2 | PAGE-05 | — | N/A | unit + pack build | `/tmp/eq_page_tests` ("O."); `build3` + UND; `publish_check --forms-only` | ✅ | ⬜ pending |
| 06-03-01 | 03 | 3 | PAGE-04, PAGE-02 | — | N/A | unit (tdd) + card + pack build | `/tmp/eq_page_tests` ("R." gain, D-13, timer); card remade, `grep -q '0x44524143, 64, 10, 8'`; `build3` + UND | ✅ | ⬜ pending |
| 06-03-02 | 03 | 3 | PAGE-04, PAGE-01 | — | N/A | unit (tdd) + pack build | gen + `/tmp/eq_page_tests` ("R." Q/type/pick, extended "A.", "P.") + c++11 guard; `build3` + UND | ✅ | ⬜ pending |
| 06-04-01 | 04 | 4 | PAGE-01, PAGE-02, PAGE-04, PAGE-05 | — | N/A | full suite + previews | generator `cmp`, both test programs, c++11 guard; card v8 + `build3` + UND + `publish_check`; `--preview` + `sips` (22 PNG) | ✅ | ⬜ pending |
| 06-04-02 | 04 | 4 | PAGE-01 | — | N/A | checkpoint:decision (Jonah: 30 px and the defaults) | — (manual, previews in the scratchpad) | — | ⬜ pending |
| 06-04-03 | 04 | 4 | PAGE-01 | — | N/A | unit + build | `/tmp/eq_page_tests` + `grep -c 'Page look (step 6' CONTEXT.md`; pack, card v8, `publish_check` | ✅ | ⬜ pending |
| 06-05-01 | 05 | 5 | PAGE-06 | — | N/A | checkpoint:human-action (Jonah runs v8 on the unit) | — (manual, unit) | — | ⬜ pending |
| 06-05-02 | 05 | 5 | PAGE-06, PAGE-03, PAGE-04, PAGE-05 | — | N/A | record + guard + human-check | `grep -c 'eq v8' CONTEXT.md`; `git status --porcelain` guard (no log in the checkout) | ✅ | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] `gen_glyphs.py` and the generated `eq_glyphs.h`, with a check that regenerating gives the same file (06-01 tasks 1 and 2)
- [ ] `eq_page.h` (pure shared page code) and `tests_page.cpp` (tests and `--preview <dir>`) (06-01 task 1)
- [ ] `CLAUDE.md`: add the page test command (06-01 task 2; also `.planning/codebase/TESTING.md`)
- [ ] Build check: `bfin-elf-objdump -t build/eq.cpp.o | grep UND` lists only `op1f_*` names (06-01 task 1, then every pack build)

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
