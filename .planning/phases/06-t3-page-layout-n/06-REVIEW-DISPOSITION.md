---
phase: 06
review: 06-REVIEW.md
titles: json
findings:
  - id: WR-01
    severity: warning
    disposition: open
    title: "an expired readout is never cleared, so it comes back after about 24.8 days"
  - id: WR-02
    severity: warning
    disposition: open
    title: "the readout state machine and the pack's `paint()` are not exercised by the Mac tests, and the tests keep copies of the pack's tables"
  - id: IN-01
    severity: info
    disposition: open
    title: "the Mac sink clips silently, so no test would notice a glyph or box painted off the 480 x 224 picture"
  - id: IN-02
    severity: info
    disposition: open
    title: "gen_glyphs.py writes eq_glyphs.h before it asserts the 20,000-byte limit, and its BIG-face shapes hold fixed pixel numbers"
  - id: IN-03
    severity: info
    disposition: open
    title: "eq.cpp's kept-text writer now depends on the page header, and the helpers have bare global names"
  - id: IN-04
    severity: info
    disposition: open
    title: "small slips in eq_page.h"
open: 6
total: 6
recorded: 2026-11-27T19:17:36.272Z
---

# Phase 06: Code Review Disposition

| Finding | Severity | Disposition | Source |
|---------|----------|-------------|--------|
| WR-01 | warning | open | - |
| WR-02 | warning | open | - |
| IN-01 | info | open | - |
| IN-02 | info | open | - |
| IN-03 | info | open | - |
| IN-04 | info | open | - |

Dispositions: `open` (recorded, not yet triaged), `fixed`, `skipped`, `deferred`.
Set `deferred` by hand and put the reason in the Source cell; both are preserved. A `|` in the reason is kept as prose and escaped on the next run.
Re-running the gate keeps every row it can. A row the current review no longer reports is kept and its Source cell flagged, so a finding does not leave this record silently. ONE exception: when a finding id is REUSED by a different finding, the earlier decision cannot keep a row — the id is taken — and it is dropped. A RECORDED decision (anything but `open`) is named on the console when that happens; a row still at `open` is replaced silently, because `open` records no decision to lose.
