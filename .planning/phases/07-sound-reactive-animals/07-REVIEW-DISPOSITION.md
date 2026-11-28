---
phase: 07
review: 07-REVIEW.md
titles: json
findings:
  - id: WR-01
    severity: warning
    disposition: open
    title: "`WHOLE_SAID_MOST` and `whole_lines` (and `METER_SAID_MOST`) are caps that can never fire"
  - id: WR-02
    severity: warning
    disposition: open
    title: "One outlier window disables the \"worst window always shows\" rule"
  - id: IN-01
    severity: info
    disposition: open
    title: "The id 5 `sections` figure changed meaning while the comment says the line \"stays as it was\""
  - id: IN-02
    severity: info
    disposition: open
    title: "`say_cost` takes only part of its figures in one snapshot, and writes three lines in one frame"
  - id: IN-03
    severity: info
    disposition: open
    title: "The tests' version 9 figures cannot be reproduced from the repository, and test-only counting sits in a production header"
open: 5
total: 5
recorded: 2026-11-28
---

# Phase 07: Code Review Disposition

Round 2 (2026-11-28): the review of the G-07-10 gap closure (plans 07-08 and 07-09, diff base 3d69ce8). 07-REVIEW.md now holds this round's report.

| Finding | Severity | Disposition | Source |
|---------|----------|-------------|--------|
| WR-01 | warning | open | - |
| WR-02 | warning | open | - |
| IN-01 | info | open | - |
| IN-02 | info | open | - |
| IN-03 | info | open | - |

Dispositions: `open` (recorded, not yet triaged), `fixed`, `skipped`, `deferred`.
Set `deferred` by hand and put the reason in the Source cell; both are preserved.

## Round 1 (2026-11-27), kept as history

These rows refer to the earlier round's report, which 07-REVIEW.md replaced in round 2 (its text is in git at commit 3d69ce8).

| Finding | Severity | Disposition | Source |
|---------|----------|-------------|--------|
| WR-01 | warning | open | - |
| WR-02 | warning | open | - |
| WR-03 | warning | open | - |
| IN-01 | info | open | - |
| IN-02 | info | open | - |
| IN-03 | info | open | - |
| IN-04 | info | open | - |
| IN-05 | info | open | - |
| IN-06 | info | open | - |
| IN-07 | info | open | - |

