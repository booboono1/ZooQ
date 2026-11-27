# Conventions

- Follow open-field's AGENTS.md "Code that runs on the unit" and "How to write here" (plain words, short sentences, own words about the firmware).
- Comments describe what the code does in plain English ("the kinds each band offers"). Names are short: `eq_*` for filter code, and verbs or nouns in eq.cpp (`take_gestures`, `paint`, `say`).
- Fixed point everywhere on the audio thread. Shifts replace division. Constants are `enum`s. `u32` is used for indices and positions. Coefficients are `EqCoef {m, n, r}`.
- Arrays are sized by `enum` (`PLACES = 17`, `BANDS = 4`). Tables are `static const`.
- The audio thread and the frame function share data only through single aligned words.
- Generated files (`eq_tables.h`, `eq_card.s`) are never edited by hand.
- Every build bumps `version` in `recipe.json` when behaviour changes, and the version is noted in CONTEXT.md with what ran on the unit.
- Logs: the `eq: <place>, band B: …` form and capped counts (`GESTURES_SAID_MOST`, `COST_SAID_MOST`).
