---
schema_version: 1
open_count: 0
waived_count: 0
fixed_count: 2
total_count: 2
last_updated: 2026-11-28T02:23:19.174Z
---

# Broken Windows Ledger

> Cross-phase defect register. With `workflow.windows_enforce` enabled, `/gsd-ship` blocks while `open_count > 0`.
> Waive with `gsd-tools windows waive <id> "<reason>"` (reason required).
> Mark fixed with `gsd-tools windows fixed <id>`.

| id | phase | kind | file | line | description | status | reason | recorded_at | resolved_at |
|----|-------|------|------|------|-------------|--------|--------|-------------|-------------|
| 1 | 07 | stub | eq_react.h | 80 | eq_animals_fill shows only the whale at blue's spot; bands 1 to 3 are hidden until plans 07-03 to 07-05 draw the roster | fixed |  | 2026-11-27T22:10:31.688Z | 2026-11-28T01:53:29.725Z |
| 2 | 07 | stub | gen_animals.py | 450 | drawing() draws only the whale (poses 0 to 9); the other 13 animals and the whale's pop and big poses are drawn by plans 07-03 to 07-05 | fixed |  | 2026-11-27T22:10:31.847Z | 2026-11-28T02:23:19.174Z |

````json
[
  {
    "id": 1,
    "kind": "stub",
    "phase": "07",
    "file": "eq_react.h",
    "line": 80,
    "description": "eq_animals_fill shows only the whale at blue's spot; bands 1 to 3 are hidden until plans 07-03 to 07-05 draw the roster",
    "status": "fixed",
    "reason": "",
    "recorded_at": "2026-11-27T22:10:31.688Z",
    "resolved_at": "2026-11-28T01:53:29.725Z",
    "milestone": null
  },
  {
    "id": 2,
    "kind": "stub",
    "phase": "07",
    "file": "gen_animals.py",
    "line": 450,
    "description": "drawing() draws only the whale (poses 0 to 9); the other 13 animals and the whale's pop and big poses are drawn by plans 07-03 to 07-05",
    "status": "fixed",
    "reason": "",
    "recorded_at": "2026-11-27T22:10:31.847Z",
    "resolved_at": "2026-11-28T02:23:19.174Z",
    "milestone": null
  }
]
````
