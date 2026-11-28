# Phase 8: fx train hosting - Context

**Gathered:** 2026-11-28
**Status:** Ready for planning

<domain>
## Phase Boundary

The goal was changed at this discussion (Jonah, 2026-11-28). `fx train` is still changing upstream, in Faust's repository, and it works with the current EQ (version 10) only some of the time. So Phase 8 makes the EQ a **good guest** of `fx train` as it stands today:

- It shows in the wagons' list at every start (HOST-04, new).
- It runs on as many wagons as fit within the train's budget, with 0 overs (HOST-01).
- Whatever stays wrong is recorded with its cause. What is on the EQ's side is fixed. What is on `fx train`'s or the base's side is written down with `fx train`'s version.

Not in this phase: editing a hosted EQ (HOST-02) and per-wagon band settings (HOST-03). Both move to a new **Phase 9: fx train editing**, which waits for `fx train` to settle. Meanwhile hosted places (32+) keep the first settings, as today.

</domain>

<decisions>
## Implementation Decisions

### Goal and scope
- **D-01:** Phase 8 is "make the EQ a good guest". Find out why it is intermittent, fix the EQ's side (cost, `fresh` handling, memory, registration), and record `fx train`'s side. Editing and per-wagon settings are left to Phase 9.
- **D-02:** HOST-02 and HOST-03 now map to Phase 9 (ROADMAP.md and REQUIREMENTS.md are updated). HOST-04 is added for the listing problem.
- **D-03:** Hosted places keep playing the first settings (`FIRST` in `eq.cpp`) in this phase. No storage for hosted places is added.

### The intermittent fault (what Jonah sees)
- **D-04:** Jonah's words: "Sometimes it doesn't show up as an option in the train list, if it does show up, it works". So the fault is in registration or listing, not in the sound. When the EQ is listed, it plays correctly on a wagon.
- **D-05:** The cause has to come from a unit log of a start where the EQ is missing. Look at the base's `op1f_effects` lines (`effect: 'eq' of 'eq' stands on nitro, entry <n> ...` against `effect: 'eq' ... is left aside: ...`) and at `fx train`'s own lines. Candidates for research to weigh: the 16-effect limit (the seventeenth is left aside), a name clash (the earlier file keeps the name), the order of the files' names, the base's list being read by `fx train` before it is whole, and `fx train`'s own filtering (from version 18 it is not offered on the wagon under the lamp). Asking Jonah for logs from a failing start and a good start is a unit step: ask first.

### Budget and number of EQ wagons
- **D-06:** Test **as many EQ wagons as fit** `fx train`'s budget. Research finds that budget from `fx train`'s source: its stage's declared cost, which counts the effects it may run (level 8: "your own stage is timed with the effect inside it"), and level 6's sum for stages. Then one unit run tries 1, 2, … up to that number.
- **D-07:** The EQ's declared cost stays at **80,000 cycles a call** (decided at plan 07-11, keep-80000-restate). Phase 8 records it against the train's budget.
- **D-08:** If the train's budget can't fit the EQ, or the EQ is switched off at a wagon for its cost: **decide after research**. Research brings the real figures (the train's budget, the EQ's measured cost at hosted places, and what a hosted place could drop, such as metering, since a hosted place has no page). Jonah then chooses between recording it unchanged and a lighter path when hosted. The planner puts this choice in as a `checkpoint:decision` and does not pick it.

### Claude's Discretion
- How to get `fx train`'s source to read: fetch it from `https://github.com/LaP0573/open-field-packs` and keep it in the session scratchpad. Reading is fine. Never push, open issues, or contact Faust without Jonah's OK.
- Whether the version number moves depends on whether the EQ changes. A behaviour change gets a new `version` in `recipe.json` (11). Recording only does not.
- How the unit run is laid out (steps, what to log), following the earlier phases' pattern of unit steps that Jonah approves first.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Hosting interface (open-field)
- `/Users/jonah/open-field/docs/level-8.md` covers effects of packs: places (`OP1F_PLACE_HOSTED` 32+), the 16-effect limit and name rules, cost and switching off, working memory per hosted place, `fresh` without `reset`, `op1f_rack_list`, `op1f_rack_ready` and `op1f_rack_run`, the paragraph on `fx train` (version 18: a tap on a wagon opens nothing), and the base's log lines.
- `/Users/jonah/open-field/docs/level-6.md` covers the audio-thread rules and the stage cost sum.
- `/Users/jonah/open-field/docs/base.md` covers `fx train` as an effect layer from version 18, its row `train`, and who gets T3 and the knobs on such a sound.
- `/Users/jonah/open-field/module/build_r6e_card.h` holds the words of the interface. The header wins over the docs.
- `/Users/jonah/open-field/catalog/packs/fx train.json` is the catalog entry (listed version 17, Faust's repository).
- `/Users/jonah/open-field/AGENTS.md` holds the rules: no firmware in the repository, never change the unit without asking.

### fx train itself (external, read-only)
- `https://github.com/LaP0573/open-field-packs` holds `fx train`'s source and its `profile.json`: its budget, how it builds its list, how it hands values (`OP1F_RACK_VALUES` or `OP1F_RACK_WORDS`) and `fresh`.

### This project
- `/Users/jonah/open-field-projects/zooq/CONTEXT.md` is the engineering log: unit runs, the 80,000 decision (plan 07-11), and the earlier note that the EQ runs in fx train but its page can't be opened.
- `/Users/jonah/open-field-projects/zooq/.planning/REQUIREMENTS.md` has HOST-01 and HOST-04 for this phase and HOST-02 and HOST-03 for Phase 9.
- `/Users/jonah/open-field-projects/zooq/.planning/ROADMAP.md` has the Phase 8 and Phase 9 entries as changed at this discussion.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `eq_process` (`eq.cpp`) already handles any place. For a place of 17 or more it reads `FIRST` and hands the metering no level row (`eq_meter_hand(e, 0)`).
- `cost_count`, together with the id 9 log line (the most call at each section count), gives the EQ's own cost from the frame function. It can be read for hosted places in the same way.
- The recipe asks for 4,096 `state_bytes` a place (`sizeof(Eq)` 2,596), so each wagon takes a small block of working memory.

### Established Patterns
- Unit runs are approved steps with a log zip from `~/Downloads`, recorded in `CONTEXT.md`. A Mac test or a build is never proof.
- At a hosted place, `fresh` can come without `reset` (the recipe has `reset: null`). `eq_block`'s `fresh` path already starts anew without a fade.

### Integration Points
- Registration: the `card.asks[0]` effect in `recipe.json` (name `eq`, rides `nitro`, cycles 80000) goes to `eq_card.s`, which is generated by `pack_build.py card` and must never be hand-edited.
- Metering at hosted places: whether it still costs cycles when there is no page is a candidate saving if D-08 asks for a lighter path.

</code_context>

<specifics>
## Specific Ideas

- "FX train seems to be going through development phases that improve it, and it works intermittently now with current EQ" (Jonah). Phase 8 should not chase a moving `fx train`. It records the version it was tried with.

</specifics>

<deferred>
## Deferred Ideas

- Editing a hosted EQ from a wagon (HOST-02): Phase 9.
- Per-wagon kind, gain and Q (HOST-03): Phase 9.
- A request to Faust for a hook to open a pack effect's page from a wagon: only with Jonah's OK, and probably in Phase 9.
- Finer frequency turns with acceleration (Jonah's earlier request): still not in a phase.

</deferred>

---

*Phase: 08-fx-train-hosting*
*Context gathered: 2026-11-28*
