# Phase 7: Sound-reactive animals - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-11-27
**Phase:** 07-sound-reactive-animals
**Areas discussed:** Roster and swaps, What 'band level' means, How loudness shows, Animals vs page states

---

## Roster and swaps

| Option | Description | Selected |
|--------|-------------|----------|
| Keep M's roster | Its 14 animals and weight classes, drawn at rest on board M | ✓ |
| Change some swaps | Replace some animals | |
| Fewer animals | One animal per kind family | |

| Option | Description | Selected |
|--------|-------------|----------|
| One animal, no change | HP/LP slopes keep the elephant/bat as it is | ✓ |
| Same animal, sized by slope | Steeper cut draws it bigger | |
| Same animal, a mark per slope | Tick marks show the slope | |

| Option | Description | Selected |
|--------|-------------|----------|
| Own action each | Each of the 10 alternates gets its own loop, approved on previews | ✓ |
| Share the class action | Alternates do their band's main action | |
| Simple bob for all | Alternates bounce or squash only | |

| Option | Description | Selected |
|--------|-------------|----------|
| Same spot, own footing | Band's x; fliers at the bird's height | ✓ |
| Same spot, all on the line | Every animal on the ground line | |
| You decide | By the previews | |

---

## What 'band level' means

| Option | Description | Selected |
|--------|-------------|----------|
| What its band changes | Level of output minus input; flat bell still; ~1–2k cycles | ✓ |
| Music in its range | Analysis filter per band; up to ~28k cycles | |
| Band output level | Level after each band; mostly the whole mix | |

| Option | Description | Selected |
|--------|-------------|----------|
| Same as a boost | Cuts react as boosts do | ✓ |
| Only boosts animate | Cuts and kinds without gain still | |
| Cuts animate, more calmly | Cuts at half strength | |

| Option | Description | Selected |
|--------|-------------|----------|
| Absolute: quiet is calm | Raw level of the change | ✓ |
| Relative to the input | Change as a share of the input | |

---

## How loudness shows

| Option | Description | Selected |
|--------|-------------|----------|
| Bigger move, steady tempo | Bigger peak, ~3 strengths | ✓ |
| Faster loop, same move | Faster frames | |
| Both | Bigger and faster | |

| Option | Description | Selected |
|--------|-------------|----------|
| About 120 ms a frame | ~0.5 s a loop | ✓ |
| Slower, ~200 ms a frame | ~0.8 s a loop | |
| Follow the hits | One move per rise in level | |

| Option | Description | Selected |
|--------|-------------|----------|
| Finish the loop, then rest | Level falls over ~0.25 s | ✓ |
| Stop at once | Back to rest next frame | |
| Long fade, ~1 s | Slow shrink | |

| Option | Description | Selected |
|--------|-------------|----------|
| dB steps, tuned on the unit | First values, then tuned from a unit run | ✓ |
| Fixed now, no tuning | Picked once on the Mac | |

---

## Animals vs page states

| Option | Description | Selected |
|--------|-------------|----------|
| Dark grey, at rest | Same dark grey as its corner | |
| Hidden | Only the ground line shows | ✓ |
| Normal colour, still | Drawn as usual, not moving | |

| Option | Description | Selected |
|--------|-------------|----------|
| All hidden | Effect off: only ground line and SWITCHED OFF | ✓ |
| All dark grey, at rest | Visible but dim | |

| Option | Description | Selected |
|--------|-------------|----------|
| Bigger during the readout | As board N: grows for the 1.5 s readout | ✓ |
| Size follows gain always | As board M | |
| No size change | Readout only in the corner | |

| Option | Description | Selected |
|--------|-------------|----------|
| Instant swap | New animal next frame | |
| Quick pop | Squash-and-grow over 2–3 frames | ✓ |

| Option | Description | Selected |
|--------|-------------|----------|
| No, it stays its size | Grows only on bell and shelves | ✓ |
| Yes, grow anyway | Grows on every gain readout | |

---

## Claude's Discretion

- Drawing and storage of the animals (build-time masks like gen_glyphs.py), measurement details, which place's levels the page shows (the shown place), how the pop and growth are drawn, first thresholds and tempo, loop phase per band or shared.

## Deferred Ideas

- Finer frequency turns with acceleration: not yet in a phase.
- Opening the page from an fx train wagon: Phase 8.
