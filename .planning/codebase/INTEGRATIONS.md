# Integrations

All of these go through the open-field base (the shared `base.pack`). None touches the firmware directly.

| Base feature (open-field doc) | Used for | Where |
|---|---|---|
| Level 8 effect (`docs/level-8.md`) | `eq_process` per 64-frame block; rides `nitro`; 4 params; 80,000 cycles; 4,096 bytes of state per place | `recipe.json` asks[0], `eq.cpp:113` |
| Level 2 input | `eq_input`: key downs and ups (61–64 knob presses, shift), turns | `eq.cpp:145` |
| Level 4 painting (`docs/level-4.md`) | `eq_frame` paints T3 when `eq_shown` says the page is up; `op1f_paint_text` today, line helper planned | `eq.cpp:531-600` |
| Level 7 kept values (`docs/level-7.md`) | Member `eq_bands` in synth, drum and master files; `eq_changed`; `op1f_value_get` and `op1f_value_set` | `eq.cpp:207-390` |
| Level 10 heard values (`docs/level-10.md`) | `op1f_param_heard` for the live (LFO-moved) frequency; `op1f_param_set` on reset | `eq.cpp` frame |
| Logging | `op1f_log` from the frame function only: cost lines, gesture lines, page frame time | `eq.cpp:578` |
| `fx train` (separate pack, open-field-packs repo) | Hosts the EQ on wagons as places 32+ | not yet handled per place |

Outside services: the spec (Claude Docs) and the design canvas (claude.ai artifacts). Neither is used at build time.
