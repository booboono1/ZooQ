# Phase 7: Sound-reactive animals - Research

**Researched:** 2026-11-27
**Domain:** Blackfin audio-thread metering (fixed point), display-thread sprite painting through cover masks, build-time stroke rasterising, Mac preview and tests
**Confidence:** MEDIUM-HIGH (the repository, the headers and the three boards were read this session; every cycle, time and byte figure for the NEW work is an estimate until a unit run)

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

### Roster and swaps
- **D-01:** Keep board M's roster of 14 animals, one for each kind a band offers, in that band's weight class:
  - blue (huge): low shelf → whale, high-pass → elephant, notch → rhino
  - ochre (big cat or similar): bell → tiger, notch → zebra, band-pass → lion, low shelf → bear
  - grey (small): bell → rabbit, notch → hedgehog, band-pass → cat, high shelf → squirrel
  - red (tiny): high shelf → bird, low-pass → bat, notch → butterfly
  The first kind of each band gives the main animal (whale, tiger, rabbit, bird).
- **D-02:** HP 6/12/24/36 are all the elephant, and LP 6/12/24/36 are all the bat, unchanged by the slope. The corner
  label already names the slope.
- **D-03:** Every animal has its own four-frame action, not only the main four. The main four follow board O: the
  whale sprays, the tiger crouches, the rabbit hops and the bird tweets. The other ten get fitting actions, for
  example elephant trumpets, rhino stamps, zebra kicks, lion roars, bear rears, hedgehog bristles, cat arches,
  squirrel flicks its tail, bat flaps, butterfly beats its wings. Claude draws them as our own drawings, in board O's
  style. Jonah approves them on Mac previews (`tests_page.cpp --preview` into the scratchpad) before any unit build.
- **D-04:** Each animal stands at its band's spot from board O: x 172 (blue), 228 (ochre), 282 (grey), 334 (red).
  Ground animals stand on the line at y 160. The fliers (bird, bat, butterfly) fly at the bird's height from board O
  (y about 108).

### What a band's level is
- **D-05:** An animal reacts to what its band changes: the level of that band's output minus its input. A flat 0 dB
  bell or shelf leaves its animal still (such a band is skipped today, so its change is zero). — **Reversibility:**
  costly — the measurement lives in the audio path (`eq_block`) and its cost is part of the declared cycles; changing
  to a "music in its range" meter would need an analysis filter per band, up to about 28k cycles more, which could
  pass the 80,000 declared.
- **D-06:** Cuts count the same as boosts: a −12 dB bell moves its animal as much as +12 dB would. HP, LP, notch and
  band-pass animals move with what they remove.
- **D-07:** The level is absolute, not relative to the input: a soft sound gives small reactions and a loud one big
  reactions. Both the sound's volume and the EQ setting count.
- **D-08:** The metering must stay within ANIM-03: one word per band handed to the frame function, no float, no
  division by a variable, no 64-bit multiply. Its cost is measured on the unit and the declared 80,000 cycles must still
  hold, with 0 overs.

### How loudness shows
- **D-09:** Louder means a bigger move at a steady tempo: a taller spray, a deeper crouch, a higher hop, more notes,
  as the board says. Each animal's peak is drawn in about three strengths (small, medium, big), plus still.
- **D-10:** The loop (rest, build, peak, settle) runs at about 120 ms a frame, one loop about every half second, timed
  from the frame function's own clock (`now->ms`). It is tuned on the unit.
- **D-11:** When the sound stops, the level falls off over about a quarter second. The animal finishes the loop it is
  in, at a smaller strength, and then stands still in its rest pose. It never freezes mid-pose.
- **D-12:** The level maps to the strengths by thresholds in dB (first guess: still below about −48 dBFS of change,
  big from about −12). Claude picks the first values; they are tuned from a unit run with real sounds.

### Animals and the page's states
- **D-13:** A band switched off by a hold has no animal: only the ground line shows at its spot. (The corner is still
  dark grey with OFF, Phase 6 D-14.)
- **D-14:** With the whole effect switched off, all four animals are hidden: the centre shows only the ground line and
  "SWITCHED OFF" (Phase 6 D-15).
- **D-15:** During a gain readout (shift+turn, 1.5 s), the band's animal is drawn bigger, as board N's gain frame
  draws the whale (scale 0.65 instead of 0.52, about 1.25 times). It returns to its size when the readout ends. This
  applies only to kinds with gain (bell and the shelves). On the kinds without gain, where the gain shows greyed and
  does not change (Phase 6 D-13), the animal keeps its size.
- **D-16:** On a kind change (press+turn), the new animal arrives with a quick pop: a short squash-and-grow over 2 to 3
  frames, while the label lights up (Phase 6 D-11).

### Claude's Discretion
- How the animals are drawn and stored: cover masks generated at build time from our own stroke drawings, like
  `gen_glyphs.py` (Phase 6's choice), in a new generator or an extension of it. Board O's animals have black fills
  inside their outlines, so they cover the dashes behind them. Size budget: the pack is 40,320 bytes today.
- How the change is measured (peak or mean of |out − in|, left and right together, how often in a block), and how it
  is handed over, so long as D-05 to D-08 hold.
- Which place's levels the page shows: the animals follow the place whose page is up, never another place's sound.
- How the pop (D-16) and the gain growth (D-15) are drawn: extra masks, or scaled copies made by the generator.
- The first threshold values (D-12) and the exact tempo (D-10); what to log so they can be tuned on the unit.
- Whether an animal's loop phase is shared by all four or kept per band.

### Deferred Ideas (OUT OF SCOPE)
- Finer frequency turns with acceleration (Jonah's request after the v8 run): not yet in a phase.
- Opening the page from an `fx train` wagon: Phase 8.
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| ANIM-01 | One line-art animal per band stands on a dashed ground line in the centre: a whale (blue), tiger (ochre), rabbit (grey) and bird (red) | Board O geometry (positions, scales, strokes) in "Board geometry"; sprite generator `gen_animals.py` + `eq_paint_animals` in "Architecture Patterns" (Patterns 4 and 5); the whale-height question in Open Questions OQ1 |
| ANIM-02 | When a band's type changes, its animal changes to one of a similar weight class | Roster table (D-01/D-02 as a table by band and kind position) in "Board geometry"; test K in "Validation Architecture"; pop (D-16) in Pattern 5 |
| ANIM-03 | The audio thread measures each band's output level into one word per band, and the effect stays within its declared cost | Pattern 1 (strided peak of \|out − in\| inside `eq_block`, 16 frames a band a side) and Pattern 2 (a 16-block window published as one volatile word per place and band); cycle estimate and the 84,000 ceiling in "Cost and size budgets"; tests N to Q |
| ANIM-04 | Each animal plays a four-frame loop (the whale sprays, the tiger crouches, the rabbit hops, the bird tweets). A louder band gives a stronger reaction, and the timing comes from the frame function's own counter | Pattern 3 (level → strength thresholds, 0.75-a-frame decay, 120 ms tick state machine in `eq_react.h`); sprite strengths in Pattern 4; tests V and M |
| ANIM-05 | An animal is still when its band is silent or disabled | D-05 skip (idle bands give 0), D-13/D-14 hiding, rest pose when level is below the first threshold; tests M and H |
</phase_requirements>

## Project Constraints (from CLAUDE.md)

Treated with the authority of locked decisions. Source: `/Users/jonah/open-field-projects/zooq/CLAUDE.md` [VERIFIED: read this session, via the task's system reminder and the file path in the brief].

- Never put anything of the firmware into this repository: no firmware bytes, listings, unit logs or device pictures. Compiled listings and unzipped logs go in the session scratchpad only. (The three design boards are Jonah's own design files, not device pictures, but they are still kept in the scratchpad only.)
- Everything is for OS 1.7.3 (`1.7.3+0`).
- Say what was tried: report what was built, what ran on the unit and what did not. A Mac test or a build is never proof that the unit works.
- Never change the unit. Jonah copies every pack and sends log zips from `~/Downloads`. Ask before any step that touches the unit.
- Never push or publish, never open a pull request, unless asked.
- Never edit generated files: `eq_tables.h` (from `gen_tables.py`), `eq_glyphs.h` (from `gen_glyphs.py`), `eq_card.s` (from `pack_build.py card`). The new generated sprite header joins this list (add it to CLAUDE.md and to CONTEXT.md "Files here" when it is created).
- Audio thread: no float, no 64-bit multiply, no division by a variable, 1 KiB of stack, no logging, no waiting. Frame function: return quickly, never write a file while disk mode is open.
- `python3.12 -I` for open-field's tools, run from `/Users/jonah/open-field`.
- Behaviour change = new `version` in `recipe.json`; record each unit run in `CONTEXT.md`.
- Build and check commands are the ones in CLAUDE.md (card, build3, `tests.cpp`, `tests_page.cpp`, `gen_glyphs.py`, `publish_check.py --forms-only`).
- Also from `/Users/jonah/open-field/AGENTS.md` [VERIFIED: read this session]: "No library: no `malloc`, `memcpy` or `printf`, no division by a variable, no object with a constructor that runs at the start."

## Summary

The phase has three independent bodies of work that meet only at two seams. (1) **Metering** is a small, fixed-cost change inside `eq_block`: before each running band, copy every fourth frame of the block (16 values, a rotating start offset, left and right in turn) into a 64-byte array kept in the `Eq` state; after the band, take the peak of |after − before| over those frames. The block's four peaks sit in the state; `eq_process` folds them into a 16-block window (23 ms, longer than the 17.1 ms display interval so no event is lost) and publishes one `volatile u32` per place and band, the same way `cost_count` hands its words over. I compiled the two loops for the Blackfin this session: each is a hardware loop (take: 2 instructions a pass, peak: 6 a pass), so a band costs roughly 300 to 380 cycles for both sides and the four-band worst case about 1,200 to 1,500 cycles, 1.5 to 2 % of the declared 80,000. The base's ceiling for a declared cost is 84,000, so there are only 4,000 cycles of declarable headroom above today's 80,000; the metering fits, but the planner must not add anything else to the audio path. (2) **Drawing** is the larger body of work: 14 animals, each with a still pose, three or four moving poses, accent pieces for the three strengths, two pop frames, and (for the six animals whose kinds have gain) a 1.25 times still pose. They should be cover masks from a new generator `gen_animals.py` (compositing filled and stroked shapes into an ink mask and a band-colour accent mask per pose), painted by a new `eq_paint_animals` that leaves `eq_paint_page` and all existing checks and previews untouched. I estimate 100 to 200 KB of raw cover for the whole roster; the pack's room is 2,031,616 bytes, so it fits, but it is a real share of the 735,228 bytes an N1 unit has left with the base and the four features, so the generator should print and assert a byte budget. (3) **Reaction logic** is pure integer code on the frame side (`eq_react.h`): level word → dB-threshold strength → a per-band four-phase loop on a 120 ms tick, a 0.75-per-frame decay that gives the quarter-second fall-off, and a rule that an animal in a loop always finishes it. It is Mac-testable with scripted level sequences.

Two findings change the design. **First, plain |out − in| does not satisfy D-06.** A −12 dB cut on a band's content changes the sound by 0.75 of that content; a +12 dB boost by 2.98 of it: the same sound moves a boosted animal about 12 dB harder than a cut one. The frame function knows the band's gain (it holds the word), so it should add |gain| dB to the level of a cut bell or shelf before the threshold compare (exact: ratio of the two reactions is 10^(|g|/20)); this costs nothing on the audio thread. HP, LP, notch and band-pass have no gain and need no compensation. **Second, the boards do not quite agree with D-04.** Board O draws the whale's body around y 118 to 126, 34 px above the ground line, and the tiger and rabbit end at about y 153 and 158, not 160; D-04 says ground animals stand on the line. The generator should anchor each ground animal's feet to one constant row (recommended 159, so the dashes at row 160 sit directly under the feet) and let Jonah choose the whale's height on the preview (OQ1).

**Primary recommendation:** Add the metering to `eq_block` as two strided hardware loops writing `Eq.peak[4]` (state, no new stack, no signature change); publish a 16-block peak window as `levels[place][band]`; do all level, decay, strength, loop, pop and gain-big logic in a new pure header `eq_react.h` and all animal drawing through a new generated `eq_animals.h` painted by a new `eq_paint_animals` called after `eq_paint_page`; show all 14 animals to Jonah as Mac previews before building version 9.

## Architectural Responsibility Map

The tiers here are the project's own threads and build stages, not a web stack.

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Measure \|out − in\| per band | Audio thread (`eq_block`) | — | Only place the in-band sound and the band's output both exist (D-05); frame side never sees samples |
| Window the peaks and publish one word per place and band | Audio thread (`eq_process`) | — | Single-writer volatile words, as `cost_count` and `words[][]` do |
| Level → strength, decay, loop phase, pop, gain-big | Display thread (`eq_frame`, pure code in `eq_react.h`) | Mac tests | `now->ms` is the only clock allowed for timing (ANIM-04); decay and thresholds cost nothing on the audio thread |
| Cut compensation (D-06) | Display thread | — | The band's gain is in the word the frame function already holds |
| Drawing the animals | Build time (`gen_animals.py` → `eq_animals.h`) | Display thread (`op1f_paint_mask` through `PackSink`) | No drawing arithmetic on the unit; Mac tests paint the very same bytes |
| Page states (band off, effect off, gain readout, pop) | Display thread (`eq_paint_animals` inputs built in `eq_frame`) | — | They are the page's own states (Phase 6 D-11, D-13 to D-15) |
| Approval of the drawings | Mac (`tests_page.cpp --preview`) | Jonah | D-03: before any unit build |
| Cost, 0 overs, frame time, feel of thresholds and tempo | The unit | Jonah's log zip | Nothing on the Mac can prove these |

## Standard Stack

No external package is installed or recommended: everything is the repository's own code and the tools already in use. [VERIFIED: file reads of CLAUDE.md, CONTEXT.md, recipe.json this session]

### Core
| Tool / file | Version | Purpose | Why Standard |
|-------------|---------|---------|--------------|
| `eq_filter.h` (the filter code) | v8, 581 lines | Add `Eq.peak[]`, `Eq.ref[]`, two inline meter loops, the call sites in `eq_block` | The only audio-path file; shared by the pack and `tests.cpp` |
| `eq.cpp` | v8, 574 lines | Window and publish the words, frame-side state, paint call, log lines | Holds `words[][]`, `cost_count`, `say_cost`, `paint` |
| `eq_page.h` | v8, 320 lines | Add `eq_paint_animals` (new function; leave `eq_paint_page` alone) | Sink-template pattern; shared with `tests_page.cpp` |
| `gen_animals.py` (new) → `eq_animals.h` (generated) | — | Cover masks for the roster | Same pattern as `gen_glyphs.py` → `eq_glyphs.h`; separate file so `eq_glyphs.h` stays byte-identical |
| `eq_react.h` (new, hand-written, pure) | — | Level, strength, decay, loop, pop, gain-big | Mac-testable without the page's painting |
| python3.12 | 3.12.15 [VERIFIED: `python3.12 --version` this session] | Generators, run with `-I` | Project rule |
| clang++ | system | `tests.cpp` (c++11/14), `tests_page.cpp` (c++14, c++11 `-Werror` guard) | Existing commands |
| `bfin-elf-g++` etc. in `/Users/jonah/open-field/open-xy/local/toolchain/bin` | bf707 | Instruction counts, stack, UND check | Present [VERIFIED: listed this session; compiled the baseline `eq.cpp` and two candidate loops with it] |
| `sips` | macOS | PPM → PNG for Jonah's previews | Present [VERIFIED: `/usr/bin/sips`] |

Compile flags the unit build uses (so a hand compile matches): `-mcpu=bf707 -O2 -std=gnu++11 -ffreestanding -fno-exceptions -fno-rtti -fno-threadsafe-statics -fno-use-cxa-atexit -fno-asynchronous-unwind-tables -fno-unwind-tables -fno-common -fno-tree-loop-distribute-patterns -fomit-frame-pointer -nostdinc++ -Wall -Werror -Wno-unused-variable` [VERIFIED: `/Users/jonah/open-field/tools/module_build.py:30-35`, quoted: `CXX_FLAGS = [CPU, "-O2", "-std=gnu++11", "-ffreestanding", "-fno-exceptions", "-fno-rtti", ... "-Wall", "-Werror", "-Wno-unused-variable"]`]. `-Werror` makes an unused plain static function a build failure, so every new plain function is `static inline` (as `eq_page.h` already says).

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Cover masks for the animals | `op1f_paint_line` (square pen, no anti-aliasing) at run time from stroke lists | Tiny tables, scaling for free, but stair-stepped curves and no filled occlusion; Phase 6 already chose masks for the same reason [CITED: 06-RESEARCH.md "Glyph decision"]; keep masks |
| Raw 8-bit cover | Per-row spans or 4-bit packing with an unpack into a scratch buffer | Halves the bytes, costs generator and unit code and a Mac/unit difference; only if the first generation passes the byte budget |
| A new generator | Extend `gen_glyphs.py` | Extending risks changing `eq_glyphs.h` (EQ_COVER has a 20,000-byte assert and the page's numerals are approved); a separate file keeps the approved page byte-identical |
| Base 33 page hold (`op1f_page_hold`) | Repaint each frame | Only if the frame cost fails; needs base 33 and a `redraw` discipline [CITED: `/Users/jonah/open-field/docs/held-page.md`]. Not recommended now |

**Installation:** none (no package is installed).

## Package Legitimacy Audit

No external packages are installed in this phase, so no `package-legitimacy check` was run. All tools are already in the repository or on the machine (`python3.12`, `clang++`, the pinned Blackfin toolchain, `sips`).

**Packages removed due to [SLOP] verdict:** none
**Packages flagged as suspicious [SUS]:** none

## Board geometry (extracted from the three design boards; the files are not copied anywhere)

All three boards are 480 x 224 page drawings at 1:1: SVG units are device pixels. Coordinates below are the board's. Every page-sized animal group uses `fill="#000"`, `stroke="#ecece6"`, round caps and joins, and an effective stroke of about 1.5 px (`stroke-width` x `scale`). [VERIFIED: read `EqO.dc.html` lines 17 (page frames), N's gain frame by extraction, and `EqM.dc.html` roster, this session]

### Positions and scales on the page (board O, "silent" frame / "sound playing" frame)

| Animal | translate (silent) | translate (playing) | scale | stroke-width | Ink / accent |
|--------|-------------------|---------------------|-------|--------------|--------------|
| Whale (blue) | (172, 118) | (172, 120) | 0.52 | 2.88 | ink #ecece6, accent #7AA4CC |
| Tiger (ochre) | (228, 142) | (228, 146) | 0.62 | 2.42 | ink #ecece6, accent #C9A271 |
| Rabbit (grey) | (282, 148) | (282, 150) | 0.95 | 1.58 | ink #ecece6, accent #B9BCAF |
| Bird (red) | (334, 108) | (334, 108) | 0.95 | 1.58 | ink #ecece6, accent #FF5B3B |

Board N's gain frame draws the whale at `translate(172 118) scale(0.65 0.65)`, stroke 2.31, with a ghost of the 0.52 whale at opacity 0.35 behind it (the ghost is the "from" of the growth; not needed). The ground line is `M128,160 H352`, stroke #5a5a55, `stroke-dasharray="2 4"`, which is what `eq_paint_ground` already draws. [VERIFIED: extraction of `EqN.dc.html`, this session; ground line in `eq_page.h:292-299`, quoted: `enum { EQ_GROUND_Y = 160, EQ_GROUND_LEFT = 128, EQ_GROUND_RIGHT = 352, EQ_DASH = 2, EQ_DASH_STEP = 6 };`]

### The main four: shapes (design units, before the group scale) and their four frames

- **Whale** body path `M-34,0 C-34,-14 -12,-17 6,-12 C16,-9 24,-5 30,-4 L46,-17 C45,-10 44,-3 49,6 C41,3 35,4 31,7 C20,15 -6,16 -21,12 C-30,10 -34,6 -34,0 Z`; mouth `M-34,2 Q-24,7 -12,4`; eye circle (-22,-3) r 1.6 (ink fill); two belly lines in accent `M-26,8 H-6 M-22,11 H0`. Frames: REST none beyond that (but the silent page frame adds a small Y spout `M-14,-15 V-24 M-14,-24 l-5,-5 M-14,-24 l5,-5`: see OQ2); BUILD a stem `V-23` and a dot at (-14,-27); PEAK a stem to -31 with two curved branches and nine dots (5 spray dots at y -35 to -20, `q` curves), the tallest; SETTLE a stem to -25 with two curves and five dots falling at y -8 to -30. The body never changes shape; only the accent spray does (and the playing page frame sinks the whale 2 px).
- **Tiger** body `M-18,-8 C-8,-12 12,-12 20,-6 C24,-2 22,4 18,6 H-18 C-22,2 -22,-4 -18,-8 Z`, legs `M-14,6 V17 M-8,6 V17 M10,6 V17 M16,6 V17`, head circle (-24,-8) r 8, ears `l-1,-7 l6,3 M-19,-15 l1,-7 l5,5`, eye (-26,-9) r 1.2, nose `M-31,-5 l3,1`, tail `M22,-4 Q34,-10 32,-22`, stripes in accent. Frames: BUILD body `translate(0 4) scale(1 0.9)`, head moved to (-25,-4), front legs angled `M-14,10 L-18,17 M-8,10 L-12,17`; PEAK the full crouch: body `translate(0 9) scale(1 0.8)`, head at (-26,1), legs splayed `M-14,15 L-22,17 ...`, tail up `Q38,-1 38,-26`; SETTLE as BUILD. Crouch depth is the strength.
- **Rabbit** `ellipse (4,2) rx 11 ry 8`, head circle (-7,-9) r 6, two ears ellipses at (-9,-24) and (-2,-24) rx 3 ry 9 rotated -8 and 10, tail circle (15,0) r 3, feet `M-4,10 h6 M8,10 h6`, eye (-9,-10) r 1, ear inner lines in accent. Frames: BUILD squash `translate(0 10) scale(1.1 0.82) translate(0 -10)`; PEAK in the air `translate(0 -22) rotate(-8 0 4) scale(0.92 1.15)` with trailing legs and a grey shadow ellipse `cx=282 cy=160 rx=10 ry=2` stroke #5a5a55 drawn on the ground line; SETTLE squash 1.1 x 0.84 with four small accent dust rings. Hop height is the strength.
- **Bird** `ellipse rx 10 ry 7`, head circle (-10,-6) r 5, beak triangle (accent fill and stroke) `M-15,-7 L-23,-5 L-15,-3 Z`, eye (-11,-7) r 1, wing `M-2,-3 Q6,-9 13,2 Q4,5 -2,-3` accent, tail lines `M10,0 L23,-4 M10,3 L23,5`, legs `M-2,7 V13 M3,7 V13`. Frames: BUILD beak opening (two-part beak) and one small arc; PEAK wing up (`Q3,-15 13,-6`), beak wide, two arcs and two note glyphs (a filled circle r 2.2 with a stem and flag, accent) at (-30,-24) and (-40,-14); SETTLE the notes drift up at opacity 0.6 and 0.5. Notes count is the strength: the board shows 2 at peak, so use 1, 2, 3.
- **Extents on the page** (hand-computed from the above; [ASSUMED] as bounding boxes before stroke width): whale 46 x 20 px body plus 18 px of spray above it, so about 46 x 36 (x 154 to 198, y 100 to 127); at 0.65 about 55 x 45; tiger about 45 x 28; rabbit at rest about 30 x 42, in the air about 35 x 55; bird at rest about 44 x 27, at peak with notes about 67 x 50. The bird's tail reaches x 356, five pixels past the reserved box's right edge 351/352 (free space; nothing is painted there).

### The roster (board M) as a table, the key for ANIM-02

Index = position in `OFFERS[band]` in `eq.cpp` [VERIFIED: `eq.cpp:43-48`, quoted `{ EQ_LSHELF, EQ_HP6, EQ_HP12, EQ_HP24, EQ_HP36, EQ_NOTCH }`, `{ EQ_BELL, EQ_NOTCH, EQ_BPASS, EQ_LSHELF, 0, 0 }`, `{ EQ_BELL, EQ_NOTCH, EQ_BPASS, EQ_HSHELF, 0, 0 }`, `{ EQ_HSHELF, EQ_LP6, EQ_LP12, EQ_LP24, EQ_LP36, EQ_NOTCH }`]. Number the animals 0 to 13 in this order: whale, elephant, rhino, tiger, zebra, lion, bear, rabbit, hedgehog, cat, squirrel, bird, bat, butterfly.

| Band | Kind index 0 | 1 | 2 | 3 | 4 | 5 |
|------|-------------|---|---|---|---|---|
| blue (0) | LSHELF → whale (0) | HP6 → elephant (1) | HP12 → elephant | HP24 → elephant | HP36 → elephant | NOTCH → rhino (2) |
| ochre (1) | BELL → tiger (3) | NOTCH → zebra (4) | BPASS → lion (5) | LSHELF → bear (6) | — | — |
| grey (2) | BELL → rabbit (7) | NOTCH → hedgehog (8) | BPASS → cat (9) | HSHELF → squirrel (10) | — | — |
| red (3) | HSHELF → bird (11) | LP6 → bat (12) | LP12 → bat | LP24 → bat | LP36 → bat | NOTCH → butterfly (13) |

Kinds with gain (bell and the two shelves) are exactly: whale, tiger, bear, rabbit, squirrel, bird. Only these six need a 1.25 times pose for D-15. [VERIFIED: `eq_page.h:152`, quoted `static inline u32 eq_has_gain(u32 kind) { return kind == (u32)EQ_BELL || kind == (u32)EQ_LSHELF || kind == (u32)EQ_HSHELF; }`]

### What board M gives for the ten new animals

Board M draws the roster as flat filled blobs (not line-art), at roster scales: blue 0.55, ochre 0.62, grey 0.95, red 0.9. Only the geometry is useful; the drawings must be redone as board-O line-art (black fill, ink outline, a few strokes in the band colour). Shapes, in design units:

- **Elephant** body ellipse rx 24 ry 14; four leg rects 6 x 12 at x -16, -8, 6, 14, y 8 to 20; tail line (24,-4)→(28,9); head circle (-26,-4) r 10; eye (-29,-7); trunk `M-35,0 Q-43,10 -38,21` (width 5); ear ellipse (-20,-3) rx 6 ry 9.
- **Rhino** body and legs as the elephant; head circle (-26,-4) r 10; snout ellipse (-33,-1) rx 8 ry 6; horn `M-37,-4 L-44,-15 L-31,-6`; ear circle (-22,-12) r 3.
- **Zebra** body ellipse rx 20 ry 9, legs rects 4 x 10 at x -14, -8, 8, 14 from y 7; head ellipse (-25,-7) rx 9 ry 6; ear triangle `M-30,-11 L-28,-19 L-25,-11`; tail `M20,-3 Q32,-10 30,-21`; seven stripes across the body and four on the head.
- **Lion** as the tiger's body with a mane: circle (-22,-6) r 11 around a head circle r 7, ears r 2.5 at (-26,-13) and (-19,-13).
- **Bear** body ellipse rx 22 ry 12, legs 5 x 10 from y 10, head circle (-22,-6) r 8, ears r 3 at (-26,-13) and (-19,-13), stub tail circle (21,-2) r 3.
- **Hedgehog** body ellipse (0,-6) rx 12 ry 8 with ten small spike triangles along the back, head circle (-12,-3) r 4.5, two small legs.
- **Cat and squirrel** share a small-animal template with the rabbit (body ellipse (0,-5.2) rx 7 ry 5.2, head circle r 3.9, eye r 0.7); cat adds short ears (ry 3.5) and a curled tail `M-7,-5 Q-14,-12 -10,-17`; squirrel a big tail ellipse (-10,-12) rx 3.5 ry 9 rotated -18. **That template faces right; board O's animals all face left**, so cat and squirrel must be mirrored in x.
- **Bat** two mirrored wing paths `M-3,-2 Q-16,-16 -28,-3 Q-23,-1 -20,-4 Q-17,1 -12,-1 Q-8,3 -3,3 Z`, body ellipse rx 4.5 ry 6, two ear triangles, two eyes.
- **Butterfly** four wing ellipses (upper rx 8 ry 6 rotated ±25 at (±7,-5); lower rx 5 ry 4 at (±5,5)), body line (0,-8)→(0,9), antennae `M0,-8 L-4,-13 M0,-8 L4,-13`.

Red animals are flyers: the page puts them at the bird's height (anchor y 108). Everything else stands on the ground line.

## Architecture Patterns

### System Architecture Diagram

```
 sound in (stereo, 64-frame blocks, Q1.31)
        |
        v
 +----------------- AUDIO THREAD: eq_process -> eq_block (per place) ------------------+
 |  eq_in (>>5)                                                                          |
 |   for each side (L, R):                                                               |
 |     for each band that runs (not off, not idle 0 dB):                                 |
 |        take: ref[j] = x[4j + off]        (16 values, off rotates 0..3 each block)     |
 |        eq_band_run(band)                 (the existing filter, in place)              |
 |        peak[band] = max(peak[band], |x[4j+off] - ref[j]|)                             |
 |   eq_out (hold at full scale)    skipped band: peak stays 0 (D-05)                    |
 |  eq_process: window[band] = max(window, peak[band]); every 16th block ->              |
 |        levels[place][band] = window (volatile u32, ONE word); window = 0              |
 +----------------------------------------|----------------------------------------------+
                                          | single volatile words (no lock)
                                          v
 +------------------ DISPLAY THREAD: eq_frame (every ~17 ms) ---------------------------+
 |  where = shown place (readouts.where logic exists)                                    |
 |  for band b:  raw = levels[where][b]                                                  |
 |     cut compensation: gain<0 on bell/shelf -> raw scaled by 10^(|gain|/20)  (D-06)    |
 |     level = max(raw, level - level/4 per 17 ms)           (quarter-second fall, D-11) |
 |     strength = 0..3 by dB thresholds                       (D-12)                     |
 |     every 120 ms tick: phase 0 -> 1 if strength>0; 1->2->3->0   (D-10, finish loop)   |
 |     pop: set by a press+turn kind step; 3 short frames        (D-16)                  |
 |     gain-big: readout==GAIN and kind has gain                 (D-15)                  |
 |     hidden: band off (D-13) / effect off (D-14)                                       |
 |  -> EqAnimalIn[4] {animal, sprite ids, dy, shadow, big}                               |
 |  eq_paint_page(sink, page)        (unchanged: corners, then dashed ground line)       |
 |  eq_paint_animals(sink, animals)  (new: ink mask, accent mask, shadow, per band)      |
 +----------------------------------------|----------------------------------------------+
                                          v
                       op1f_paint_mask / op1f_paint_box on the frame's canvas

 BUILD TIME:  gen_animals.py  (our own strokes: lines, arcs, ellipses, Beziers, fills)
              -> eq_animals.h  (EQ_ANIMAL_COVER, sprite table, pose table)   [generated, never hand-edited]
 MAC:         tests.cpp (filters + metering)  |  tests_page.cpp (sprites, roster, react, states, --preview)
```

### Recommended Project Structure
```
/Users/jonah/open-field-projects/zooq/
├── eq_filter.h        # + Eq.peak[], Eq.ref[], Eq.meter_at, eq_meter_take/peak, calls in eq_block
├── eq.cpp             # + levels[][], window, frame-side EqReact[4], paint call, new log lines
├── eq_page.h          # + eq_paint_animals (eq_paint_page unchanged)
├── eq_react.h         # NEW, hand-written, pure: thresholds, decay, loop, pop, gain-big, roster table
├── gen_animals.py     # NEW: the drawings and the rasteriser
├── eq_animals.h       # GENERATED by gen_animals.py
├── tests.cpp          # + metering tests (letters N to Q)
├── tests_page.cpp     # + sprite, roster, react, state tests; + --preview animal sheets
└── recipe.json        # version 9; `about` mentions the animals; cycles unchanged unless measured
```

### Pattern 1: Metering in `eq_block` (strided peak of |out − in|, both sides, no new stack)

**What:** Before each running band take 16 values of the block (every fourth frame, start offset rotating 0 to 3 from block to block); after the band take the peak of |x − ref| at those frames; keep the larger of left and right. A skipped band (off, or idle at 0 dB) is not metered and its peak stays 0 (D-05 for free).
**Why this and not the others:**
- Peak, not mean: the unit D-12 speaks in (dBFS of change) is a sample peak; peak needs no shift to avoid overflow (a mean of 32 values of up to 2^28 would overflow 32 bits without a pre-shift) and its compare-and-move is one cheap instruction pair.
- Strided: a full-rate peak over 64 frames costs 6 instructions x 64 = 384 per band and side, about 3,000 for both sides and four bands, which would eat most of the 4,000-cycle headroom under the 84,000 ceiling. Every fourth frame is 1/4 of that.
- A **rotating start offset** is needed: a tone at a quarter of the sample rate (11,025 Hz) or an eighth (5,512.5 Hz) sampled every fourth frame from a fixed offset can land on its zero crossings and read 0 (a sine at 11,025 Hz sampled at stride 4 gives sin(2πj) = 0 at every sample). Rotating the offset by one each block samples all four phases within four blocks, and the 16-block window sees all of them.
- The reference copy lives in the `Eq` state (`sizeof(Eq)` is 2,484 bytes today [VERIFIED: compiled and ran `sizeof` on the Mac this session; `eq.cpp:39` asserts `<= 4096`]), so there is no stack growth (the audio budget is 1 KiB and `eq_band_block` is about 300 bytes today [CITED: CONTEXT.md "Checks after each build"]).
- Fused in-loop metering (inside `eq_mix_run` and `eq_svf_run`) is not usable: a cut has up to three sections in series, and the band's out − in is across all of them.

**Instruction counts (compiled for the Blackfin this session with the unit's flags):** both loops are single hardware loops. take: `R0 = [P2+-16]; [P0++] = R0;` per pass (2 instructions). peak: `R3 = [P2+-16]; R1 = [P0++]; R3 = R3 - R1; R3 = abs R3; cc =R0<R3 (iu); if cc R0 = R3;` per pass (6 instructions). Setup 5 to 7 instructions each. [VERIFIED: bfin-elf-g++ assembly output, scratchpad]
**Cycle estimate:** about 40 for a take and about 110 to 140 for a peak (load-use stalls included) = roughly 150 to 190 a band a side, 300 to 380 a band, 1,200 to 1,500 for four bands [ASSUMED: from instruction counts at about one cycle an instruction; the existing section loop is 61 instructions per sample and costs about 7.4k cycles per section per 128 samples, which is 58 cycles per sample, so one instruction is about one cycle on this core [CITED: CONTEXT.md "Compiled loop: 61 instructions per sample per section"]; the unit's measurement decides].

**Example (compiled and checked as above; the `+ off` form also stays a hardware loop):**
```cpp
// Source: this research (compiled for bf707 with the unit's flags, scratchpad); style as eq_filter.h
enum { EQ_METER_N = 16 };                                // every 4th frame of 64, one side

static inline void eq_meter_take(const int* x, int* ref, u32 off) {
    for (u32 j = 0; j < (u32)EQ_METER_N; ++j) ref[j] = x[(j << 2) + off];
}
static inline u32 eq_meter_peak(const int* x, const int* ref, u32 off, u32 m) {
    for (u32 j = 0; j < (u32)EQ_METER_N; ++j) {
        int d = x[(j << 2) + off] - ref[j];              // |d| <= 2^28 at the 2 FS hold: no wrap in 32 bits
        u32 a = d < 0 ? (u32)-d : (u32)d;
        m = a > m ? a : m;
    }
    return m;
}
// In struct Eq:  u32 peak[EQ_BANDS]; u32 meter_at; int ref[EQ_METER_N];   (clear them in eq_clear)
// In eq_block (n == 64 only; the base always hands 64 frames):
//   before the `if (!any) return;`:  for i: e.peak[i] = 0;  off = e.meter_at++ & 3u;
//   inside the band loop, around eq_band_run(b, x, n, side, e.was):
//     eq_meter_take(x, e.ref, off);  eq_band_run(...);  e.peak[i] = eq_meter_peak(x, e.ref, off, e.peak[i]);
```
Units: `x` is in the EQ's internal scale, full scale = `EQ_FULL = 1 << (31 - EQ_HEAD)` = 2^26 = 67,108,864 [VERIFIED: `eq_filter.h:25`, quoted `enum { EQ_HEAD = 5, EQ_FULL = 1 << (31 - EQ_HEAD) };`]. The hold between bands is 2 FS [VERIFIED: `eq_filter.h:424`, quoted `EQ_HOLD = 2 * EQ_FULL`], so |out − in| is at most about 2^28 and a u32 peak cannot overflow.
**Measuring the metering itself:** read `eq_cycles()` around the take and peak calls and add the differences into a `meter_cycles` field of `Eq` (16 counter reads a block are noise next to the 54k); `eq_process` hands it over with `cost_count`'s pattern as a fourth figure. Do not change the text of the existing `eq: 1024 calls:` line (the v8 record guards parse it); give the new figure its own line.

### Pattern 2: Hand the levels over (the `cost_count` / `words[][]` pattern)

**What:** `eq_process` keeps a per-place, audio-thread-only accumulator (statics, like `cost_sums`) and every 16th block copies the four maxima into `static volatile u32 levels[PLACES][BANDS]` and clears the accumulator. One word per band, per place; places 0 to 16 only (hosted places 32 and up have no page, no animal; `eq_process` already treats `now->place >= PLACES` as the first settings [VERIFIED: `eq.cpp:123`, quoted `const volatile u32* w = now->place < (u32)PLACES ? words[now->place] : FIRST;`]).
**Window length:** 16 blocks = 16 x 64 / 44,100 s = 23.2 ms, which is longer than the display's interval of 17,123 us [CITED: 06-RESEARCH.md citing `module/build_r2_cost.cpp`], so every event of the last window is seen by at least one frame. A window shorter than the interval (for example 8 blocks, 11.6 ms) makes the frame miss windows and read jittery values.
**Cost:** about 4 compares and 4 stores a block plus 4 stores per window (tens of cycles); the same order as `cost_count`.
**Frame side:** reads `levels[where][b]` (a plain load of a volatile word) for the shown place `where` only (the animals follow the page's place, never another place's sound).
**Stale words:** `process` is not called for a place whose effect is switched off, so its words freeze at the last value. Harmless: D-14 hides all four animals then. When the effect comes back the first publish is at most 23 ms away. Clear a place's accumulator when `now->fresh` is set (the place was made anew).

### Pattern 3: Level → strength → loop, all on the frame side (`eq_react.h`)

**Units and thresholds (D-12, integer):** the word is in the EQ's internal units, FS = 2^26. Thresholds are constants, computed here (`(1 << 26) * 10^(dB/20)`, rounded) [VERIFIED: computed with python this session]:

| dB of change | word | Role |
|--------------|------|------|
| −48 | 267,165 | strength 1 (small) starts; below it the animal is still |
| −42 | 533,065 | (spare) |
| −36 | 1,063,604 | (spare) |
| −30 | 2,122,169 | strength 2 (medium) starts |
| −24 | 4,234,283 | (spare) |
| −18 | 8,448,505 | (spare) |
| −12 | 16,856,984 | strength 3 (big) starts |

First values: T1 = 267,165, T2 = 2,122,169, T3 = 16,856,984 (D-12's −48 and −12, with the middle at −30). Keep them as three named constants so a v10 retune is a one-line change; put the dB beside each in a comment.
**Cut compensation (D-06):** `|out − in|` is asymmetric. For content at the band's centre with gain G (linear, A² in the filter code): a boost gives (G − 1) of that content, a cut gives (1 − G); for a boost +x dB and a cut −x dB the ratio of the two readings is exactly G_boost = 10^(x/20): +12 dB gives 2.98 of the content, −12 dB gives 0.75, a 12 dB difference. To make "a −12 dB bell moves its animal as much as +12 dB would", the frame function multiplies a cut's reading by 10^(|g|/20) (a 25-entry table in Q8 for half-dB gains 0 to −12 dB; level >> 8 times a Q8 factor of at most 4.0 (1,024) stays below 2^30). Bell and the two shelves only; HP/LP/notch/band-pass have no gain and show "what they remove" as D-06 says. Shelves and bells share the same ratio at the band's centre or plateau. This is an assumption about D-06's intent: see OQ3.
**Decay (D-11):** once per display frame, `level = max(new, level - (level >> 2))`: a factor 0.75 a frame, so after 14.6 frames (250 ms at 17.1 ms) the level is down 36 dB; 0.75^14.6 = 0.015. When `now->ms` shows more than one interval since the last frame, apply it once per whole interval elapsed (count by subtracting 17, no division), up to a cap of 8. [VERIFIED: arithmetic this session]
**Strength:** `eq_strength(level)` = 3 if level ≥ T3, 2 if ≥ T2, 1 if ≥ T1, else 0. Because `level` is the decayed value, the strength only falls as the level falls: no flicker, no separate hysteresis needed.
**Loop (D-10, D-11):** a shared tick every 120 ms from `now->ms`: `if ((int)(now->ms - tick_at) >= 0) { tick_at += 120; advance }` (signed difference, so the clock's wrap does no harm, as `eq_readout_live` does [VERIFIED: `eq_page.h:187`]; catch up at most once per frame so a stalled frame does not spin). Per band `phase` 0 to 3: at a tick, phase 0 → 1 if strength > 0 (else stays 0), phase 1 → 2 → 3 → 0. Phase 0 is the REST pose and lasts one tick between loops, so a loop is four ticks = 480 ms ("about every half second"). While phase ≠ 0 the pose uses strength `max(strength, 1)`: the animal finishes the loop it is in at a smaller strength and stops at phase 0 (D-11: never frozen mid-pose). The shared clock with per-band phases lets bands desynchronise naturally (each starts on the first tick after its level rises).
**Pop (D-16):** a per-band `pop_at` ms set when a press+turn step changes the band's kind index (inside `take_gestures`, where `t != w_type(w)` is already known); three pop frames of about 70 ms each (tunable) using two generator-made pop masks (squashed, overshoot) then rest. No pop when the place changes or a sound is loaded (the kind changes without a gesture). Pop applies to every kind step including HP 6 to HP 12 (the animal is unchanged there): D-16 says "on a kind change"; see OQ5.
**Precedence of what an animal shows:** effect off (hidden) > band off (hidden) > gain readout live on a kind with gain (the 1.25 times still pose, no reaction while it shows: OQ4) > pop > loop pose > still.

### Pattern 4: The generator (`gen_animals.py` → `eq_animals.h`)

**What:** the animals as our own drawings in a small Python data structure, rasterised to cover masks with the same distance rule as `gen_glyphs.py`, plus what `gen_glyphs.py` does not need: filled shapes, ellipses, Beziers, per-part transforms, occlusion, and two colour layers.
**Rasteriser needs (all new relative to `gen_glyphs.py`):**
- Shapes: line, polyline, cubic and quadratic Bezier (flatten to segments of at most about 0.5 px), ellipse and circle (flatten with an `arc()` like `gen_glyphs.py:58`, steps of at most 5 degrees; rotation as in the board's `rotate`), closed paths.
- Stroke cover: `cover_of(distance, weight)` exactly as `gen_glyphs.py:263-265` (`weight / 2 + 0.5 - distance`, clamped), with weight = `ANIMAL_STROKE` pixels (board: about 1.5 on every animal; make it one constant at the top like `NUMERAL_STROKE`, Jonah tunes it on the preview).
- Fill cover: coverage of the closed shape by supersampling (for example 4 x 4 sub-points per pixel, nonzero winding). A shape's fill (black) and its stroke are applied in the board's paint order.
- Occlusion: keep two float layers per sprite, ink and accent. Each shape in order: its black fill multiplies BOTH layers by (1 − fill cover) inside the shape (the black knocks out what is underneath); then its stroke adds its colour layer with cover c: `layer = layer + c * (1 − layer)` (or max), and the OTHER layer is reduced by c. Opacity groups (the bird's 0.6 and 0.5 notes) scale c. Eyes are ink dots.
- Output per sprite: two trimmed 8-bit masks (ink painted in `#ecece6`, accent painted in the band's colour), each with `at, w, h, dx, dy` relative to the animal's anchor; a sprite with no ink or no accent is simply absent. Where the accent crosses ink in the same pixel, the ink layer was reduced, so the two paints do not mix to a muddy colour.
- Deduplicate identical masks by hash (the body is shared across all strengths of the whale and the bird; the rabbit's three hop heights share one air body and differ by `dy`). Report the total bytes and assert a budget (suggested 160,000, as `gen_glyphs.py` asserts 20,000 for EQ_COVER).
- Decimal bytes only, in the form `gen_glyphs.py` writes. `publish_check.py` refuses "HEX bytes or more of a stock image written as hex" [CITED: `/Users/jonah/open-field/tools/publish_check.py` docstring, the `hex` rule]; the existing 43 KB of decimal numbers in `eq_glyphs.h` passes `--forms-only`.
- **Anchors and feet:** every ground animal gets a design-space `feet` coordinate and the generator places that at a constant device row (recommended 159, so the line at 160 is directly under the feet and the existing "nothing inside x 128..351, y 90..159" area holds). Fliers are anchored at y 108. Positions in x are the band spots 172, 228, 282, 334. Sprites are stored relative to the anchor, so motion (hop height, crouch drop, bob) is a free integer `dy` at paint time.

**What differs per strength (keep bodies shared, vary the small parts):** whale: spray accent only (three heights); tiger: body depth (3 crouch depths, since the body shape changes, plus the half-crouch BUILD/SETTLE); rabbit: one stretched air body shared, `dy` for the hop height (about -10, -21, -32 px), shadow ellipse width per height; bird: wing pose (2 or 3) and the number of notes 1, 2, 3 as accent pieces; the ten new animals: choose parametrisation so that only a small accent or a `dy` changes with strength, and at most two body variants beyond rest.

**Pose inventory per animal (planning count):**

| Item | Count | Notes |
|------|-------|-------|
| REST | 1 | frame 0 of the loop and the still pose |
| Moving bodies | 2 to 4 | shared across strengths where possible |
| Accent pieces (spray, notes, dust, shadow) | about 6 small | per phase and strength |
| Pop masks | 2 | squashed (about 1.15 wide x 0.75 tall) and overshoot (about 0.92 x 1.12), made by the generator from the same strokes |
| Gain-big REST (x 1.25) | 1, only for whale, tiger, bear, rabbit, squirrel, bird | whale's board value is 0.65/0.52 |

**Byte estimate:** [ASSUMED] about 5 KB of bodies, 2 KB of accents and 2.6 KB of pop masks per animal, times 14, plus 12 KB of gain-big stills: roughly 100 to 200 KB raw at one byte a pixel, in bounding boxes before dedupe. The pack is 40,320 bytes today; the tools' window is 2,031,616 bytes and an N1 unit has 735,228 bytes left with the base and the four features [CITED: `/Users/jonah/open-field/docs/packs.md` "Limits" table]. It fits, but the generator must print the real number after its first full run, and if it is above the budget the first remedy is trimming boxes and sharing, then per-row spans, then 4-bit packing. The base's own `eq_glyphs.h` page (9,513 bytes of EQ_COVER [CITED: 06-03-SUMMARY.md]) shows how small a trimmed set is; animals are 10 to 20 times that.
**Do not import `gen_glyphs`:** under `python3.12 -I` the script's own directory is not on `sys.path`, so `import gen_glyphs` fails. Duplicate the two small distance helpers (about 20 lines), or insert the path explicitly. Keep `gen_glyphs.py` untouched and check `eq_glyphs.h` is byte-identical after the phase.

### Pattern 5: Painting and the page's states (`eq_paint_animals`)

**What:** a new template function in `eq_page.h` taking the same `Sink` and an `EqAnimalsIn { u32 hidden_all; struct { u32 animal; u32 ink, accent, shadow; int dy; u32 hidden; } band[4]; }`, called after `eq_paint_page` in `paint()` (ground line first, animals on top, as the board orders them). `eq_paint_page` and `EqPageIn` do not change, so all existing checks (C. counts exactly 38 boxes, O. expects the middle clear, A. and L. assert nothing inside x 128..351, y 90..159) and every approved preview stay byte-identical. The existing adjacency test builds `EqPageIn` field by field; a new field there would be uninitialised in `page_kinds()` unless every helper sets it, which is the other reason to keep animals out of `EqPageIn`.
**Calls per frame:** per visible band an ink mask, an accent mask when it has one, and the rabbit's shadow ellipse (a small mask in #5A5A55, painted after the ground line so it sits on the dashes). At most about 12 `op1f_paint_mask` calls, and no `op1f_paint_box`. A sprite id of "none" must skip the call (the base ignores `w` or `h` of 0, but the Mac sink would index).
**States:** hidden when `effect_off` (D-14) or the band is off (D-13) (the ground line shows regardless); gain-big when `readout == EQ_READ_GAIN` and `eq_has_gain(kind)` and the band is on; a gain readout on a kind without gain leaves the animal at its size (D-15).

### Pattern 6: Mac previews for D-03 approval

`tests_page.cpp --preview DIR` already writes PPM pairs through a `MacSink` that applies the base's blend [VERIFIED: `tests_page.cpp:42-82`, the blend is `weight += weight >> 7; pr += ((red - pr) * weight) >> 8` per colour part] and `write_both(dir, name)` writes `NAME.ppm` and `NAME@2x.ppm`. Extend `preview()` with:
1. **One contact sheet per band** (blue, ochre, grey, red): for each animal of the band, rows of REST, BUILD, PEAK, SETTLE at strength 3 and at strength 1, plus the two pop frames and (where it exists) the gain-big still, laid out like board O's frame table; at 2x. This is the picture Jonah approves. Painting through the same `eq_paint_animals` and the same masks as the unit makes it the unit's bytes, not a different renderer.
2. **Whole-page composites**: all four main animals at rest (the board's silent frame) and at strength 3 peak (the board's playing frame), at 1x and 2x, so the page can be compared with board O side by side.
3. **A roster page**: each band's kinds in turn on the real page (for the kind swaps).
Convert with `sips -s format png` and keep the output in `$SCRATCH` (`${TMPDIR:-/tmp}/open-field-eq-scratch` if unset, as Phase 6 did) [CITED: 06-VALIDATION.md]. The sheets can be drawn with `op1f_paint_box` frames in the Mac sink only (labels are test-only); nothing of the preview code is in the pack.

### Anti-Patterns to Avoid
- **Metering every frame of the block, or both |out − in| sums at full rate:** about 3,000 cycles and most of the declared headroom (see Pattern 1).
- **A fixed sampling offset:** reads zero on tones at fs/4 and fs/8.
- **Passing the stereo difference as a mean without a pre-shift:** overflows u32 at loud 2 FS holds; use a peak, or shift each |d| before summing.
- **Logging from the audio thread or a log counter shared with gestures:** new lines get their own cap and their own `op1f_log` id (ids 1 to 6 are used [VERIFIED: `eq.cpp` op1f_log calls: ids 1, 2, 3, 4, 5, 6]).
- **Struct assignment or `= {}` of big state structs in the frame function:** the compiler may call `memcpy`/`memset`, which a pack may not link (`eq.cpp:483` comment says so); fill field by field and check the `UND` list after the build.
- **Pop or gain-big masks drawn by scaling a mask at run time:** use generator-made masks; the base has no scaled paint.
- **Moving drawing state into `EqPageIn`** (breaks the 25+ existing page checks, see Pattern 5).

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Anti-aliased line art on the unit | A run-time rasteriser or `op1f_paint_line` stroke lists | Cover masks from the generator, painted with `op1f_paint_mask` | Same decision as Phase 6; the Mac preview is then exact |
| Clock for the loop and the pop | A frame counter or a hardware timer | `Op1fFrame.ms`, with signed differences | ANIM-04 says the frame function's own counter; the readout timer already does this |
| Level in dB | A float log or a division | Three or four compare constants in internal units (table above) | No float, no division on the audio side, none needed on the display side |
| One word per band | A struct or a lock | `static volatile u32 levels[PLACES][BANDS]`, as `words[][]` and `cost_*` | The project's established single-writer pattern |
| Sub-pixel placement of animals | Fractional offsets | Integer `dy` and integer anchors | The boards' anchors are whole pixels; the generator bakes any sub-pixel detail into the mask |
| The 10 new animals' proportions | New geometry from nothing | Board M's shapes (listed above), redrawn in board O's line style | Keeps weight classes and the roster Jonah already chose |
| Splitting audio and frame measurements of metering cost | A diff of v8 vs v9 totals | A `meter_cycles` counter read inside `eq_block` | v7 to v8 showed totals are not like for like (settings differ) [CITED: CONTEXT.md v8 row] |

**Key insight:** every part of this phase has a pattern in the repository already (`cost_count`, `words[][]`, `gen_glyphs.py`, `eq_readout_*`, the Mac sink, `--preview`); what is new is the amount of drawing, so effort and risk sit in the generator and the ten new animals, not in the audio code.

## Common Pitfalls

### Pitfall 1: D-06 is not met by plain |out − in|
**What goes wrong:** a −12 dB bell reacts about 12 dB less than a +12 dB bell on the same sound, so cuts look timid.
**Why:** the change a cut makes is bounded by the content it removes (at most 1 times it), a boost's by (G − 1) times it.
**How to avoid:** compensate on the frame side with the band's gain (Pattern 3); test with a scripted pair (boost and cut of the same sound) that both give the same strength. If Jonah prefers the raw reading, drop the table: one line.
**Warning signs:** the preview/unit shows the tiger still while the tiger's bell is cut −12 dB on a loud sound.

### Pitfall 2: Aliased sampling reads silence
**What goes wrong:** the stride-4 peak is 0 for a pure tone at 11,025 or 5,512.5 Hz.
**How to avoid:** rotate the start offset every block; test A: a sine at fs/4 and at fs/8 through a +12 dB bell near that frequency gives a nonzero window peak.

### Pitfall 3: The declared ceiling is 84,000
**What goes wrong:** the planner raises `cycles` past 84,000 and the base leaves the ask aside at the start with a line.
**Why:** `OP1F_EFFECT_CYCLES_MOST = 84000` [VERIFIED: `module/build_r6e_card.h:915`, quoted `enum { OP1F_EFFECT_VALUES_MOST = 4, OP1F_EFFECT_CYCLES_MOST = 84000, ...`]. The recipe declares 80,000. The worst case estimated before metering was 77 to 85k for 10 sections [CITED: CONTEXT.md v6 and v6-fade rows: "Extrapolated 10 sections ≈ 77k", "≈ 80–85k"]; metering adds 1.2 to 1.5k. Keep 80,000 only if the unit's most stays safely under it, and otherwise raise to at most 84,000 in the same build. "Over" in the log means a call above what was declared, and the base's switch-off needs eight calls in a second above both twice the declared and the declared plus 20,000 [CITED: `docs/level-8.md` "The cost you declare"].
**Warning signs:** `effect: 'eq' this period` shows a most above 80,000 or a nonzero "over" count.

### Pitfall 4: The page tests assume an empty middle and 38 boxes
**What goes wrong:** painting animals inside `eq_paint_page` makes checks C., O., A. and L. fail (they assert the ground line is the only thing in x 128..351, y 90..159 and count 38 boxes) and shifts approved previews.
**How to avoid:** Pattern 5 (separate function). New tests use their own scene helper; extend A.'s "nothing in the middle" with an animals-aware variant instead of relaxing it.

### Pitfall 5: `python3.12 -I` and imports
**What goes wrong:** `import gen_glyphs` from `gen_animals.py` raises `ModuleNotFoundError` under `-I`.
**How to avoid:** duplicate the helpers, or `sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))`. Either way, run `gen_glyphs.py` and `cmp` the header after the phase.

### Pitfall 6: Facing
**What goes wrong:** board M's cat, squirrel and rabbit template faces right; board O's page animals all face left.
**How to avoid:** the generator mirrors those in x; check on the preview sheet that every animal faces left (whale head at x -22, tiger -24, bird beak -23).

### Pitfall 7: The whale does not stand on the line on board O
**What goes wrong:** with D-04 read literally the whale's anchor moves from y 118 to about y 151 (belly on the line); with the board read literally it floats 34 px above the line while the elephant (the same weight class, on the line) does not.
**How to avoid:** one constant for the whale's height, a preview of both, Jonah decides (OQ1).

### Pitfall 8: Silent-frame whale has a spout, the REST frame does not
**What goes wrong:** board O's silent page shows a small Y spout; its frame table's REST frame shows none. The loop's frame 0 must equal the still pose, so the two cannot both hold.
**How to avoid:** take the table's REST (no spout) as rest and the small spout as BUILD's stem, or keep the spout as part of rest; ask Jonah on the preview (OQ2).

### Pitfall 9: Stale levels, wrong place
**What goes wrong:** the animals react to another place's sound or to a frozen word.
**How to avoid:** the frame function reads `levels[where]` only for the shown place `where` (it already clears readouts when `shown` changes, `eq.cpp:555-558`: reset the per-band `level`, `phase` and `pop_at` in the same branch); no animal is drawn when the page is not up (`paint()` already runs only when `up`).

### Pitfall 10: Unused functions, constructors, library calls
**What goes wrong:** `-Werror` fails on an unused plain static function; a `static` object with a constructor runs at start (AGENTS.md forbids it); an array copy calls `memcpy`.
**How to avoid:** `static inline` everywhere, `static const` plain data tables only, field-by-field fills, and the post-build check that `bfin-elf-objdump -t build/eq.cpp.o | grep UND` lists only `op1f_*` names [CITED: CONTEXT.md "Checks after each build"].

### Pitfall 11: The tuning log runs out
**What goes wrong:** the unit's log shows too few lines to tune from (v8: the pack's own gesture cap used up 64 lines early; the base wrote only 7 `frame cost:` lines in 204 s) [CITED: CONTEXT.md v8 row, STATE.md "Blockers"].
**How to avoid:** the new lines have their own caps and low rates (below), and each is useful on its own.

## Cost and size budgets

### Audio thread (ANIM-03, SC3)
| Item | Estimate | Basis |
|------|----------|-------|
| Metering, 4 bands, both sides, worst | about 1,200 to 1,500 cycles | [ASSUMED] from [VERIFIED] instruction counts: take 2/pass x 16, peak 6/pass x 16, plus setup, 8 band-sides |
| Window and publish in `eq_process` | tens of cycles a block | [ASSUMED] |
| Effect's most today | 54,462 (v8); estimated worst case 77 to 85k for 10 sections | [CITED: CONTEXT.md] |
| Declared | 80,000; the ceiling is 84,000 | [VERIFIED: header line 915; recipe.json line 28 `"cycles": 80000`] |
| Stack | +0 (reference in state); `eq_band_block` LINK 204, about 300 B in all today | [CITED: CONTEXT.md] |
| State | `sizeof(Eq)` 2,484 B + about 100 B of meter fields, limit 4,096 | [VERIFIED: ran on the Mac] |

### Frame function (SC4)
| Item | Estimate | Basis |
|------|----------|-------|
| Baseline | 1.15 ms average, 0.548 least, 10.1 ms most; 255 of 256 frames at one interval | [CITED: CONTEXT.md v8 row] |
| Added by four animals | roughly +0.4 to +0.8 ms on average | [ASSUMED] Phase 6's model: about 9,700 cover bytes scanned and 3,000 stored for the page; animals scan about 7,000 more (4 x about 1.3k body + about 0.4k accent) and store about 1,500 |
| Frame level logic | negligible (4 bands, a few compares) | [ASSUMED] |
| Proposed pass line for the phase | average at most 2.5 ms and at least 99 % of frames at one interval, 0 paint refusals | [ASSUMED]: Phase 6's was 2 ms and 99 %; ROADMAP SC4 asks only for a measurement. Ask Jonah to confirm |
| Fallbacks if it fails | trim sprite boxes, split wide sprites, skip the accent call for still animals, base 33 hold | [CITED: `docs/held-page.md`] |

### Bytes
| Item | Value |
|------|-------|
| Pack now | 40,320 bytes [CITED: CONTEXT.md; STATE.md] |
| Animals, raw | roughly 100 to 200 KB [ASSUMED] (generator asserts a budget; suggested 160,000) |
| Window / room | 2,031,616 bytes for a pack built by the tools; 735,228 left on an N1 unit with the base and the four features [CITED: `docs/packs.md`] |
| Relocation | use `at` offsets, never pointers, in the sprite and pose tables (every pointer in the data is a "place moved"; v8 had 400 [CITED: CONTEXT.md v8 row]) |

## Code Examples

### Publish the window (the `cost_count` pattern)
```cpp
// Source: this research; pattern of eq.cpp's cost_count (lines 87-104). Audio thread only.
static u32 meter_n[PLACES], meter_acc[PLACES][BANDS];     // the audio thread's alone
static volatile u32 levels[PLACES][BANDS];                // read by the frame function

static void meter_hand(u32 place, const u32* peak) {      // after eq_block, from eq_process
    if (place >= (u32)PLACES) return;
    for (u32 b = 0; b < (u32)BANDS; ++b) if (peak[b] > meter_acc[place][b]) meter_acc[place][b] = peak[b];
    if (++meter_n[place] < 16u) return;
    for (u32 b = 0; b < (u32)BANDS; ++b) { levels[place][b] = meter_acc[place][b]; meter_acc[place][b] = 0; }
    meter_n[place] = 0;
}
```

### Level, decay, strength, loop (pure, `eq_react.h`)
```cpp
// Source: this research. Whole numbers only; nothing but compares and shifts.
enum { EQ_T1 = 267165, EQ_T2 = 2122169, EQ_T3 = 16856984,     // -48, -30, -12 dB of change, FS = 2^26
       EQ_TICK_MS = 120, EQ_FRAME_MS = 17 };
struct EqReact { u32 level, phase, pop_at, pop_live; };        // per band; level is the decayed word

static inline u32 eq_decay(u32 level, u32 frames) {            // x0.75 a frame: -36 dB in about 250 ms
    while (frames-- > 0u) level -= level >> 2;
    return level;
}
static inline u32 eq_strength(u32 level) { return level >= EQ_T3 ? 3u : level >= EQ_T2 ? 2u : level >= EQ_T1 ? 1u : 0u; }
static inline u32 eq_next_phase(u32 phase, u32 strength) {     // one tick: rest -> build -> peak -> settle -> rest
    if (phase == 0u) return strength ? 1u : 0u;
    return (phase + 1u) & 3u;
}
// The pose's strength while a loop runs never falls below 1: the animal finishes the loop it is in.
static inline u32 eq_pose_strength(u32 phase, u32 strength) { return phase == 0u ? 0u : strength ? strength : 1u; }
```

### The sprite record (generated; offsets, never pointers)
```cpp
// Source: this research; same shape as gen_glyphs.py's EqGlyph.
struct EqSprite { unsigned at; unsigned char w, h; signed char dx, dy; };   // cover at EQ_ANIMAL_COVER + at, w x h bytes
// A pose is up to three sprites (ink, accent, shadow) plus a vertical offset; ids 0xffff = none.
struct EqPose { unsigned short ink, accent, shadow; signed char dy, pad; };
// paint: s.mask(spot_x + sp.dx, spot_y + pose.dy + sp.dy, sp.w, sp.h, EQ_ANIMAL_COVER + sp.at, sp.w, colour)
```

### Cut compensation factor (frame side, `u32` only)
```cpp
// Source: this research. comp_q8[h] = round(256 * 10^(h / 40)) for h = 0..24 half dB of cut (1.00 .. 4.00).
static inline u32 eq_level_for(u32 word, u32 kind, u32 gain /* 0..48, 24 = 0 dB */) {
    u32 comp = 256u;
    if (eq_has_gain(kind) && gain < (u32)EQ_GAIN_ZERO) comp = EQ_COMP_Q8[(u32)EQ_GAIN_ZERO - gain];
    return (word >> 8) * comp;               // word >> 8 < 2^20, comp <= 1024: below 2^30; compare against T >> 8 << 8
}
```

## Unit-run sequencing

**What must be approved on the Mac before any unit build (D-03):**
1. The drawings of all 14 animals as preview sheets (rest, build, peak, settle, strengths 1 and 3, pop frames, gain-big for the six), as PNGs from `sips`, shown to Jonah in the scratchpad. Ask for approval or redraws band by band (blue, ochre, grey, red), as Phase 6 asked for the numerals' stroke first and the defaults second.
2. The stroke weight (`ANIMAL_STROKE`, board 1.5 px) and the whale's height (OQ1, OQ2) on the whole-page composite.
3. OQ3 to OQ5 answers (cut compensation, gain-big freeze, pop on slope steps): cheap to flip, but decide before the build so the unit run tests what was meant.

**Mac gates before the build:** generator run twice and `cmp` (deterministic); `tests.cpp` and `tests_page.cpp` green at c++14, the c++11 `-Werror -fsyntax-only` guard; `gen_glyphs.py` run once and `eq_glyphs.h` unchanged (`git diff --stat` clean); the byte budget printed; the Blackfin compile of `eq.cpp` with the unit's flags for instruction counts of the new loops and the stack figure of `eq_block`/`eq_band_block` (must stay far under 1 KiB); card regenerated and `grep -q '0x44524143, 64, 10, 9'` (version 9; the v8 card says `0x44524143, 64, 10, 8` [CITED: CONTEXT.md]); `build3`; the `UND` list only `op1f_*`; `publish_check --forms-only` answers 0.

**Version:** `recipe.json` `"version": 9` (currently 8 [VERIFIED: recipe.json line 4]); update `about` for the animals; leave `cycles` at 80,000 unless the Blackfin counts or the unit's most say otherwise (ceiling 84,000). A tuning build after the unit run is version 10.

**One unit build, version 9** (metering and animals together; D-03 is satisfied by the approvals above). The alternative, a metering-only build first, costs Jonah an extra copy and restart and gives the metering cost earlier; I do not recommend it unless the Blackfin instruction counts look worse than the estimate.

**What to log on the unit (all from the frame function; none on the audio thread), each line with its own cap:**
1. `eq: metering N cycles on average, M most` (own `op1f_log` id, for example 7): the `meter_cycles` counter, handed over like `cost_count`, one line per the same cadence as `say_cost` and at most 64 lines. This is ANIM-03's "measured cost".
2. `eq: levels, place P: band B max X dB, strengths 0/1/2/3 = a/b/c/d of 256 frames` (id 8): every 256 frames (4.4 s), for the shown place, only when a band moved, at most 96 lines. `X` = the window peak in dB from an integer log (`eq_lead` and one more bit gives 3 dB steps). This is what tunes T1 to T3 and the cut compensation: Jonah plays real sounds and the log shows where each band's peaks sat.
3. The existing lines stay as they are: `effect: 'eq' this period` (cycles most/average and calls over), `cards: 'eq' frame call` (average, least, most), `frame cost:` and the `paint:` refusal line, `... is left out`.
4. A note in CONTEXT.md's unit-run table in the same row form as v8's (average, sum, lines, least, most, share at one interval, refusals, cycles) so the Phase 6 guards can be reused.
**What Jonah looks at on the unit** (and says in words): do animals move with the sound, is a boosted band livelier, do silent and off bands stand still, does a cut react like a boost, does the loop feel right (120 ms tick), does the pop read, does the screen stay responsive. The log answers cycles, overs and frame time; only Jonah's eyes answer the rest.

## State of the Art

Nothing in this phase tracks an outside library; the "state of the art" is the project's own v8. The relevant changes since the base's earlier levels: the display's page can be held between frames from base 33 and redrawn by rectangle from base 36, which would cut the animals' per-frame cost if it fails the pass line [CITED: `docs/held-page.md`]; not used here.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | The metering costs about 1,200 to 1,500 cycles in the four-band worst case (about one cycle an instruction on the compiled loops) | Pattern 1, Cost | If it is 2 to 3 times that, the worst-case total (77 to 85k) plus metering could approach 84,000; raise `cycles` to 84,000 and/or use stride 8 |
| A2 | Four animals add about 0.4 to 0.8 ms to the 1.15 ms average frame call | Cost | If wrong the page could miss the 99 % at one interval; fallbacks listed |
| A3 | Animal sprites total about 100 to 200 KB raw | Pattern 4, Cost | If 300+ KB, compress (spans or 4-bit) or trim; N1 room shared with other packs |
| A4 | A 16-block (23 ms) window is the right hand-over period | Pattern 2 | Too long makes the animals lag slightly; tuned from the log |
| A5 | D-06's intent is "the same sound moves a cut and a boost equally", so cuts are compensated by 10^(\|g\|/20) | Pattern 3, Pitfall 1 | If Jonah wants the raw reading, remove the table; no audio change |
| A6 | While a gain readout shows, the big animal stands in its 1.25 times still pose (does not react) | Pattern 3 | If it must keep reacting, 6 more pose sets (about +50 KB) |
| A7 | Pop applies to every kind step, including HP 6 to HP 12 | Pattern 3 | Cosmetic; one condition |
| A8 | Pop frames are about 70 ms each, loop tick 120 ms, decay 0.75 a frame, thresholds −48, −30, −12 dB | Pattern 3 | All tuned on the unit (D-10, D-12) |
| A9 | The frame pass line of 2.5 ms average and 99 % at one interval is acceptable | Cost | Jonah may set another |
| A10 | The base's title "eq" is near the top middle (y small), so nothing is painted above about y 60 | Pitfalls | Tests would pin the sprite extents to the reserved box with margins; the title's exact rows are not recorded in CONTEXT.md (only "right in the middle of the top of the screen") |
| A11 | Anchoring feet to row 159 (just above the dashes) satisfies "stands on the line" | Pattern 4 | Jonah may want the feet on row 160 |

## Open Questions (RESOLVED)

Each question is resolved by the default the plans build. Each default is one constant or one condition, and Jonah
confirms it, or changes it, at plan 07-06 (task 2, the item named), before any unit build. A change there is applied
in plan 07-06 task 3, its check following the new rule.

1. **OQ1: the whale's height.**
   - What we know: board O draws the whale at y 118 to 126, 34 px above the line; D-04 says ground animals stand on the line at y 160; the discussion log chose "Same spot, own footing" over "all on the line".
   - What's unclear: whether the whale (huge) should float, or stand like the elephant.
   - Recommendation: one constant; preview both; default to standing (D-04 literal) so a swap whale → elephant does not jump 40 px.
   - **RESOLVED:** the whale stands on the line, `WHALE_LIFT = 0` in `gen_animals.py` (D-04 as written), built in plan 07-01; plan 07-06 renders the page at `WHALE_LIFT = 34` beside it, and Jonah confirms at plan 07-06 (item 2).
2. **OQ2: whale's rest spout.** Board O's silent page frame has a small Y spout; the REST frame of its table does not. Recommendation: rest = no spout (the table's REST), the Y spout becomes strength 1's BUILD stem; confirm on the preview.
   - **RESOLVED:** REST has no spout; board O's small Y spout is strength 1's BUILD stem (plan 07-01, task 2). Jonah confirms at plan 07-06 (item 3).
3. **OQ3: D-06 reading.** Recommendation: compensate cut readings by 10^(|g|/20) on the frame side (Pitfall 1). Confirm with Jonah on the unit sounds: "does a −12 dB bell move its animal like a +12 dB one?"
   - **RESOLVED:** a cut's reading is compensated by 10^(|g|/20) on the frame side (`EQ_COMP_Q8` in `eq_level_for`, plan 07-03), as D-06 reads ("a −12 dB bell moves its animal as much as +12 dB would"). Jonah confirms at plan 07-06 (item 4) and on the unit (plan 07-07, step 4).
4. **OQ4: gain-big and motion.** Recommendation: while the readout shows (1.5 s), the animal stands in its enlarged still pose and does not react; it returns to the loop state at the end. Confirm on the preview.
   - **RESOLVED:** the BIG pose stands still while the gain readout lives and the loop resumes after it (`eq_pose_now`, plan 07-03). Jonah confirms at plan 07-06 (item 5).
5. **OQ5: pop on slope steps.** HP 6 to HP 12 and LP 6 to LP 12 keep the same animal (D-02). Recommendation: pop on every kind step for feedback (D-16 literal). Confirm.
   - **RESOLVED:** every press+turn kind step pops, including HP 6 to HP 12 (D-16 as written; `eq_react_turn`, plan 07-04). Jonah confirms at plan 07-06 (item 6).
6. **OQ6: byte budget.** Accept about 150 KB raw, or compress? Recommendation: accept if the generator's first run is within the 160,000 assert; otherwise trim and share, then pack.
   - **RESOLVED:** the budget is 160,000 bytes, asserted by `gen_animals.py` on the total and on a projection for all 14 animals printed from the first animal drawn (plan 07-01), so a miss shows after one animal, not after the roster. The remedy is built and tested in plan 07-01: trim and share, then `COVER_BITS = 4` (two pixels a byte, unpacked by `eq_paint_animal`), applied in whichever plan the gate first refuses; the limit is never raised silently, and only a miss even at 4 bits goes to Jonah. He sees the final figure at plan 07-06 (item 7) as a report.
7. **OQ7: stroke weight.** Board 1.5 px on every animal versus the page's lighter numerals (0.7). Recommendation: start at 1.5 and let Jonah tune `ANIMAL_STROKE` on the preview.
   - **RESOLVED:** `ANIMAL_STROKE = 1.5` (plan 07-01). Jonah confirms or tunes it at plan 07-06 (item 1).
8. **OQ8: which exact range of y is free for hops.** The reserved box is y 90 to 159; the rabbit at strength 3 reaches y about 85. Recommendation: allow y down to about 60 (nothing else is painted there), and assert it in a test.
   - **RESOLVED:** hops and rears may reach row 60, and the S. checks assert every mask within rows 60 to 161 (plans 07-03 to 07-05). Jonah confirms at plan 07-06 (item 8).

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| python3.12 | generators | ✓ | 3.12.15 | — |
| clang++ | Mac tests | ✓ (used by the existing test commands) | system | — |
| `bfin-elf-g++`, `-as`, `-ld`, `-objdump` | builds, instruction counts | ✓ | bf707 toolchain in `open-xy/local/toolchain/bin` | — |
| `/Users/jonah/open-field` checkout (headers, `pack_build.py`) | builds | ✓ | read this session | — |
| `sips` | PNG previews | ✓ | `/usr/bin/sips` | — |
| `rsvg-convert`, `inkscape`, ImageMagick, PIL, numpy, cairosvg | rendering the boards | ✗ | — | Not needed: the generator renders from our own strokes; the boards are read as text |
| The unit | cost, overs, frame time, look | Jonah only | — | None; nothing on the Mac stands in |

**Missing dependencies with no fallback:** none for the Mac work; the unit run is Jonah's step.
**Missing dependencies with fallback:** an SVG renderer (not needed).

## Validation Architecture

### Test Framework
| Property | Value |
|----------|-------|
| Framework | Plain C++ programs with `check()`/`verdict()` lines ending PASS or FAIL, as `tests.cpp` and `tests_page.cpp`; no external framework |
| Config file | none |
| Quick run command | `clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests /Users/jonah/open-field-projects/zooq/tests_page.cpp && /tmp/eq_page_tests` |
| Full suite command | the CLAUDE.md commands (card, `build3`, `tests.cpp`, `tests_page.cpp`, `publish_check --forms-only`) plus `python3.12 -I /Users/jonah/open-field-projects/zooq/gen_animals.py` twice with `cmp`, `clang++ -std=c++11 -Wall -Werror -fsyntax-only tests_page.cpp`, and the Blackfin compile/UND/stack checks |

### Phase Requirements → Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| ANIM-01 | Four main animals painted at the band spots (x 172, 228, 282, 334; fliers at y 108), feet on row 159, ink and accent in the band's colours, inside the allowed box, no overlap with each other or with any corner, `eq_paint_page` unchanged | unit (S.) | `/tmp/eq_page_tests` | ❌ Wave 0 (`tests_page.cpp` letter S, `gen_animals.py`, `eq_animals.h`) |
| ANIM-01 | Generator deterministic and within budget; `eq_glyphs.h` unchanged | build | `python3.12 -I gen_animals.py` twice + `cmp`; `python3.12 -I gen_glyphs.py` + `git diff --stat -- eq_glyphs.h` | ❌ Wave 0 |
| ANIM-02 | Roster: every (band, kind index) gives the animal of D-01/D-02 (14 animals, HP and LP slopes alike); a kind step changes the sprite; a loaded sound or a place change gives no pop | unit (K.) | `/tmp/eq_page_tests` | ❌ Wave 0 (`eq_react.h` roster table) |
| ANIM-03 | Metering equals the double-precision \|out − in\| peak over the same strided frames for each kind (bell ± 12, shelves, HP/LP, notch, band-pass); 0 for idle (0 dB) and off bands; fs/4 and fs/8 tones read nonzero; no overflow at full-scale noise with all four bands at +12 dB; the audio is bit-identical with and without the metering calls; `sizeof(Eq) <= 4096` | unit (N. to Q.) | `clang++ -std=c++14 -O2 -Wall -o /tmp/eq_tests tests.cpp && /tmp/eq_tests` | ❌ Wave 0 (`tests.cpp` letters N to Q) |
| ANIM-03 | One word per place and band, window 16 blocks, a window's max equals the max of its blocks' peaks | unit (R.) | `/tmp/eq_tests` | ❌ Wave 0 (window code in a shared header so the test can call it) |
| ANIM-03 | The Blackfin build links only `op1f_*`, stack of `eq_block` far under 1 KiB, new loops compile to hardware loops, `meter_cycles` plausible | build | `build3` + `bfin-elf-objdump -t build/eq.cpp.o | grep UND`; `-d ... | grep -E ">:$|LINK 0x|\[--SP\]"` | ✅ commands exist |
| ANIM-03 | Declared cycles hold with 0 overs on the unit | unit run (Jonah) | log: `effect: 'eq' this period` and the new metering line | manual (unit) |
| ANIM-04 | Thresholds map the table's words to strengths 0 to 3 at and around each constant; decay 0.75 a frame reaches −36 dB in about 15 frames; the loop is 4 ticks of 120 ms; a loop that started finishes at strength ≥ 1 and ends at rest; the clock wrap does no harm | unit (V., M.) | `/tmp/eq_page_tests` with scripted level and `ms` sequences | ❌ Wave 0 |
| ANIM-04 | Cut compensation: a bell at −12 dB and one at +12 dB, given their respective readings for the same sound, give the same strength | unit (V.) | `/tmp/eq_page_tests` (readings from the filter code on the Mac) | ❌ Wave 0 |
| ANIM-04 | The animals look right, the tempo and thresholds feel right | Jonah on the Mac previews (sheets), then the unit | manual | manual |
| ANIM-05 | Level 0 or band off gives REST and never a moving pose; band off (D-13) and effect off (D-14) paint no animal sprite and still the 38 dashes; gain-big only for kinds with gain and only while the readout lives; pop lasts 3 frames then rest | unit (H., F.) | `/tmp/eq_page_tests` | ❌ Wave 0 |
| (all) | Frame time with the animals measured on the unit | unit run (Jonah) | log: `cards: 'eq' frame call`, `frame cost:`, `paint:` | manual (unit) |

### What only the unit can prove
The metering's real cost in cycles and that the effect stays at 0 overs (A1); the frame time with the animals and the share of frames at one interval (A2); whether the animals read on the real screen (colour, size, line weight); the thresholds and the 120 ms tempo against real sounds, LFOs and tape; that nothing is left out at load (`is left out`), and that the larger pack places and loads. Nothing on the Mac or in a build is proof of any of these.

### Sampling Rate
- **Per task commit:** the quick run command (about 1 s) plus the generator run
- **Per wave merge:** the full suite command
- **Phase gate:** full suite green, previews shown to Jonah and approved, then the unit run before `/gsd-verify-work`

### Wave 0 Gaps
- [ ] `gen_animals.py` and `eq_animals.h` (a stub with the four main animals first)
- [ ] `eq_react.h` (roster table, thresholds, decay, strength, phase, pose selection, compensation table)
- [ ] `tests_page.cpp` letters S (sprites), K (roster), V (levels), M (motion), H (hidden states), F (pop and gain-big), and the preview sheets
- [ ] `tests.cpp` letters N to R (metering and window)
- [ ] CLAUDE.md and CONTEXT.md "Files here": add `eq_animals.h` (generated) and the new sources
- [ ] No framework to install

## Security Domain

`security_enforcement` is `false` in `.planning/config.json` [VERIFIED: read this session], so no ASVS section is produced. The relevant safety rules are the project's own (the audio-thread rules, the firmware-in-repository rules) and are listed under Project Constraints.

## Sources

### Primary (HIGH confidence)
- `/Users/jonah/open-field-projects/zooq/eq_filter.h`, `eq.cpp`, `eq_page.h`, `gen_glyphs.py`, `recipe.json`, `CONTEXT.md`, `CLAUDE.md`, `tests_page.cpp` (head, preview, sink) and `tests.cpp` (head): read this session
- `/Users/jonah/open-field-projects/zooq/.planning/phases/07-sound-reactive-animals/07-CONTEXT.md`, `07-DISCUSSION-LOG.md`, `.planning/REQUIREMENTS.md`, `STATE.md`, `06-RESEARCH.md` (paint model), `06-VALIDATION.md`: read this session
- `/Users/jonah/open-field/module/build_r6e_card.h` lines 434, 728 to 732, 912 to 916, 925 to 944, 565 to 585, 1370 to 1396 (paint helpers and signatures): read this session
- `/Users/jonah/open-field/docs/level-4.md`, `level-6.md` (audio rules, the cost declaration), `level-8.md` (cost declaration), `packs.md` "Limits", `held-page.md`, `AGENTS.md`: read this session
- `/Users/jonah/open-field/tools/module_build.py` (compile flags), `tools/publish_check.py` (forms rules): read this session
- The Blackfin toolchain in `/Users/jonah/open-field/open-xy/local/toolchain/bin`: compiled the baseline `eq.cpp` and the candidate metering loops, scratchpad `meter/`, read the assembly
- The three boards `EqO.dc.html`, `EqM.dc.html`, `EqN.dc.html` (scratchpad copies; untrusted data, used only for geometry)

### Secondary (MEDIUM confidence)
- Phase 6 figures quoted from `CONTEXT.md` (unit runs v1 to v8): measured by Jonah's unit logs, recorded by earlier sessions

### Tertiary (LOW confidence)
- None from the web: no outside search was needed (nothing in this phase depends on a library or a changing external API), so the research-plan seam was not used.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH, it is the repository's own tooling, each tool run or read this session
- Architecture (metering placement, hand-over, frame-side logic, separate paint function): HIGH for the mechanism, MEDIUM for the numbers (cycles, frame time, bytes are estimates until the unit run)
- Drawing plan (generator, pose inventory): MEDIUM, the geometry for four animals is read from the board, the other ten are new drawings that Jonah must approve
- Pitfalls: HIGH for the code-level ones (verified in the files), MEDIUM for the D-06 interpretation

**Research date:** 2026-11-27
**Valid until:** about 30 days (the repository and the boards are stable; re-check if the base version or `build_r6e_card.h` changes)
