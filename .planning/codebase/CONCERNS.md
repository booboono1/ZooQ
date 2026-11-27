# Concerns

- **Cost headroom:** the most measured is about 70k (a fade) and the extrapolated worst case is about 77k, against 80,000 declared and 84,000 allowed. Metering in Phase 7 adds cost, so measure it before changing `cycles`.
- **fx train:** no pack effect's page opens from a wagon today. Hosted places (32+) use the first settings. `fx train` counts the declared cost against its own budget.
- **Frame time:** about 1 ms on average and 8.3 ms at most with today's text page. Line-drawn numerals and animals will cost more, and the display waits for the frame function.
- **Local base build mismatch:** in open-field, `base.pack` builds 100 bytes off its kept value on this Mac, so 3 tests in `tools/tests` fail there. EQ builds are not affected.
- **Clipping:** large boosts hard-clip at `eq_out`. The behaviour has not been checked by ear.
- **Absolute paths:** `recipe.json` names sources by absolute path, which ties the build to this Mac.
- **Spec drift:** the spec doc has not been updated since the design stage.
