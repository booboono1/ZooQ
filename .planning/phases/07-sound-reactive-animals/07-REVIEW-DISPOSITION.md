---
phase: 07
review: 07-REVIEW.md
titles: json
findings:
  - id: WR-01
    severity: warning
    disposition: open
    title: "Declared 80,000 cycles was not re-shown for the worst case after the metering was added"
  - id: WR-02
    severity: warning
    disposition: open
    title: "Every sprite is unpacked from 4-bit on every frame; the frame function has a 0.09 ms margin on its own pass line"
  - id: WR-03
    severity: warning
    disposition: open
    title: "The animal's anchor x is written down twice, and the generator's copy is never used"
  - id: IN-01
    severity: info
    disposition: open
    title: "A level's fall never reaches 0, so the stated \"-99 reads 0\" case cannot follow sound"
  - id: IN-02
    severity: info
    disposition: open
    title: "`EqReactIn::off` is filled by the caller and never read"
  - id: IN-03
    severity: info
    disposition: open
    title: "No freshness check on the hand-over word; the four words can also come from different windows"
  - id: IN-04
    severity: info
    disposition: open
    title: "The metering's difference has no checked headroom; `(u32)-d` is undefined at INT_MIN"
  - id: IN-05
    severity: info
    disposition: open
    title: "A check that always passes"
  - id: IN-06
    severity: info
    disposition: open
    title: "Dead code and one latent parser deviation in the generator"
  - id: IN-07
    severity: info
    disposition: open
    title: "An impossible-state guard on generated data"
open: 10
total: 10
recorded: 2026-11-28T03:41:37Z
---

# Phase 07: Code Review Disposition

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

Dispositions: `open` (recorded, not yet triaged), `fixed`, `skipped`, `deferred`.
Set `deferred` by hand and put the reason in the Source cell; both are preserved.
