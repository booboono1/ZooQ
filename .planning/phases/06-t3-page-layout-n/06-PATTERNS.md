# Phase 6: T3 page (layout N) - Pattern Map

**Mapped:** 2026-11-26
**Files analyzed:** 7 (4 new, 3 changed)
**Analogs found:** 7 / 7 (two are partial)

All analog paths are git-tracked (checked with `git ls-files` in both repositories). No firmware content is quoted.

## File Classification

| New/Modified File | Role | Data Flow | Closest Analog | Match Quality |
|-------------------|------|-----------|----------------|---------------|
| `gen_glyphs.py` (new) | build-time generator | transform (strokes to cover bytes) | `/Users/jonah/open-field-projects/zooq/gen_tables.py` | exact (role) |
| `eq_glyphs.h` (new, generated) | config/constant table | batch (generated) | `/Users/jonah/open-field-projects/zooq/eq_tables.h` | exact |
| `eq_page.h` (new) | shared pure code (text, model, layout, Sink template) | transform + request-response (paint calls) | `/Users/jonah/open-field-projects/zooq/eq_filter.h` (shared header pattern); text code from `eq.cpp:322-341, 492-529` | role-match |
| `tests_page.cpp` (new) | test + preview | batch | `/Users/jonah/open-field-projects/zooq/tests.cpp` | role-match |
| `eq.cpp` (changed: `paint`, `take_gestures`, `eq_frame`, keeps) | display-thread frame code | event-driven (gestures) + paint | itself, lines 392-620; mask painting from `/Users/jonah/open-field/examples/echo/echo.cpp` | exact |
| `recipe.json` (changed) | config | n/a | itself (`version` 7, `about`) | exact |
| `CLAUDE.md` (changed) | docs | n/a | its own command block, lines 21-33 | exact |

## Pattern Assignments

### `gen_glyphs.py` (generator, transform)

**Analog:** `/Users/jonah/open-field-projects/zooq/gen_tables.py`

**Header and docstring pattern** (lines 1-16): shebang, a docstring that says how to run it
(`python3.12 -I gen_tables.py`) and what each table means, then plain `import math`, `import os`, module constants in capitals
with trailing comments.

**main() and output pattern** (lines 33-35, 85-91): write beside the script, one `"\n".join(lines) + "\n"`, then print what was written.
```python
def main():
    here = os.path.dirname(os.path.abspath(__file__))
    lines = ["// Made by gen_tables.py: do not edit by hand.", "#pragma once", ""]
    ...
    with open(os.path.join(here, "eq_tables.h"), "w", encoding="utf-8") as f:
        f.write("\n".join(lines) + "\n")
    print("wrote eq_tables.h: %d steps, g from %.6f to %.4f" % (STEPS, g_of(0), g_of(STEPS - 1)))

if __name__ == "__main__":
    main()
```

**Array emission pattern** (lines 39-43): rows of 8 values per line, `u` suffix for unsigned, indent 4:
```python
lines.append("static const unsigned EQ_G[EQ_STEPS] = {")
for i in range(0, STEPS, 8):
    lines.append("    " + ", ".join("%du" % v for v in g[i:i + 8]) + ",")
lines.append("};")
```
For glyph cover use `static const unsigned char EQ_COVER[...]` with plain numbers (no `u`), 16 a line, and a comment per glyph so the table is reviewable. Emit `enum { ... }` for sizes the way line 36 and 69 do. Add `assert` for range checks (line 38, 79).

Differences to apply: the generator needs a pure-Python rasteriser (distance to segment, `cover = clamp(w/2 + 0.5 - d, 0, 1) * 255`), stroke centres on x.5/y.5, a per-glyph `w, h, dx, dy, adv, at`. No third-party modules (no PIL/numpy). Stroke definitions are our own drawings only (AGENTS.md rule 1).

---

### `eq_glyphs.h` (generated table)

**Analog:** `/Users/jonah/open-field-projects/zooq/eq_tables.h` (first lines)
```cpp
// Made by gen_tables.py: do not edit by hand.
#pragma once

enum { EQ_STEPS = 232 };
static const unsigned EQ_G[EQ_STEPS] = {
```
First line must read `// Made by gen_glyphs.py: do not edit by hand.` then `#pragma once`. Constants only, `static const`, no constructors. Must compile as `gnu++11 -ffreestanding -Wall -Werror` and `c++14`. Unused `static const` arrays do not break `-Werror`, but any non-template helper function must be `static inline`.

---

### `eq_page.h` (shared pure header)

**Analog (shared-header pattern):** `/Users/jonah/open-field-projects/zooq/eq_filter.h` lines 1-2 and `tests.cpp` lines 6-12: one source compiled for the unit and, by the tests, on the Mac ("The same source is compiled for the unit and, by tests.cpp, on a computer"). Whole-number code only, no division.

**Text helpers to move/extend** (`eq.cpp:322-341`, no division):
```cpp
static u32 put_text(char* out, u32 at, const char* text) {
    while (*text) out[at++] = *text++;
    return at;
}
static u32 put_digits(char* out, u32 at, u32 n) {        // n from 0 to 99,999, no division
    static const u32 TENS[5] = { 10000, 1000, 100, 10, 1 };
    u32 started = 0;
    for (u32 i = 0; i < 5u; ++i) {
        u32 d = 0;
        while (n >= TENS[i]) { n -= TENS[i]; ++d; }
        if (d || started || i == 4u) { out[at++] = (char)('0' + d); started = 1; }
    }
    return at;
}
static u32 put_int(char* out, u32 at, int n) {
    if (n < 0) { out[at++] = '-'; n = -n; }
    return put_digits(out, at, (u32)n);
}
```
`text_kept` (eq.cpp:343) also uses these, so if they move to `eq_page.h` they stay visible to `eq.cpp`. Make them `static inline` (unused plain `static` fails `-Werror` on the unit). `u32` is defined by the base header; the Mac tests need their own `typedef unsigned u32;` before including (check how `eq_filter.h` gets its types, lines 12-30, before writing the header).

**hz_text to change for D-05..D-07** (`eq.cpp:492-511`, subtract-by-table; keep this shape, add "drop .0" and capitals):
```cpp
static const char* hz_text(char* out, u32 hz, const char** unit) {
    u32 at = 0;
    if (hz < 1000u) { at = put_digits(out, 0, hz); *unit = "hz"; }
    else {
        u32 tenths = 0;
        hz += 50u;
        while (hz >= 100u) { hz -= 100u; ++tenths; }
        u32 whole = 0;
        while (tenths >= 10u) { tenths -= 10u; ++whole; }
        at = put_digits(out, 0, whole);
        out[at++] = '.';
        out[at++] = (char)('0' + tenths);
        *unit = "khz";
    }
    out[at] = 0;
    return out;
}
```
Change: units `"HZ"`/`"KHZ"`; `if (tenths)` before the dot and digit.

**gain_text** (`eq.cpp:513-523`): keeps `half = g - GAIN_ZERO`, `a >> 1`, `.5`. Change to always print `.0`/`.5`, drop the `db` suffix.

**Name tables** (`eq.cpp:525-529`), same shape, capitals, and the `q ` prefix dropped:
```cpp
static const char KIND_NAMES[EQ_KINDS][10] = { "off", "hp 6", ... "lo shelf", "hi shelf", "bell", "notch", "band" };
static const char BELL_QS[4][6] = { "q 0.5", "q 1", "q 2", "q 4" };
static const char SHELF_QS[4][6] = { "q 0.5", "q 0.7", "q 1", "q 1.4" };
static const char RESONANCES[4][8] = { "flat", "mild", "strong", "extreme" };
```
Widen `KIND_NAMES` rows (`LOW SHELF`, `HIGH SHELF`, `BAND PASS` need 10+ chars).

**Q selection to reuse** (`eq.cpp:552-555`): the has-gain test and the Q choice:
```cpp
u32 has_gain = kind == (u32)EQ_BELL || kind == (u32)EQ_LSHELF || kind == (u32)EQ_HSHELF;
const char* q = eq_is_cut(kind) ? ((kind - 1u) & 3u ? RESONANCES[w_q(w)] : "n/a")
              : kind == (u32)EQ_LSHELF || kind == (u32)EQ_HSHELF ? SHELF_QS[w_q(w)] : BELL_QS[w_q(w)];
```
Note `eq_is_cut` and `w_*` decoders live in `eq_filter.h` / `eq.cpp`; if the corner function moves into `eq_page.h`, take the word fields as plain arguments (kind, q, gain, off) so the header needs no `keeps`.

**Painting through a Sink template** (RESEARCH "Painting a string from a face" and "PackSink"): `template <class S> void eq_paint(S& s, ...)` calling `s.mask(x, y, w, h, cover, stride, colour)` and `s.box(x, y, w, h, colour)`. In the pack, `PackSink` forwards to `op1f_paint_mask` / `op1f_paint_box`; in tests, a Mac sink with the base's blend.

**Mask and box call shapes to copy** (`/Users/jonah/open-field/module/build_r6e_card.h:1376, 1394`):
```cpp
extern "C" void op1f_paint_box(void* canvas, int x, int y, int w, int h, unsigned colour);
extern "C" void op1f_paint_mask(void* canvas, int x, int y, int w, int h, const unsigned char* cover, int stride, unsigned colour);
```
Example of use (`/Users/jonah/open-field/examples/echo/echo.cpp:85-95, 461-466`): `static const u8 DOT_COVER[]` soft-edged table, passed to `op1f_paint_mask(canvas, x - DOT_HALF, y - DOT_HALF, DOT, DOT, cover, DOT, LIGHT_GREY)`; echo scales into a stack buffer, we pass the table pointer straight (stride = glyph width, or the face's stride). Rules via `op1f_paint_box(canvas, x, y, w, 1, colour)` (echo.cpp:479-481).

**Dashed ground line** (D-16): `for (int x = 128; x < 352; x += 6) s.box(x, 160, 2, 1, GREY_5A);`

**Readout timer, wrap-safe** (model on `take_holds`'s `ms - keeps.press_ms[b] < HOLD_MS`, `eq.cpp:420`, but use a signed difference as the research says): `(int)(ms - until) < 0`.

---

### `tests_page.cpp` (Mac tests and preview)

**Analog:** `/Users/jonah/open-field-projects/zooq/tests.cpp`

**Header and includes** (lines 1-12):
```cpp
// Tests of eq_filter.h on a computer, against the same filters in double precision. Not part of the pack.
//
//   clang++ -std=c++11 -O2 -Wall -o /tmp/eq_tests tests.cpp && /tmp/eq_tests
//
// Each test prints its worst figure and PASS or FAIL; the program answers the number of failures.
#include <cmath>
#include <cstdio>
#include <cstdint>
...
#include "eq_filter.h"
```
**Verdict helper** (lines 17, 22-26) to copy verbatim in style:
```cpp
static int failures = 0;
static void verdict(const char* what, double worst, double limit, const char* unit) {
    bool ok = worst <= limit;
    if (!ok) ++failures;
    std::printf("%-58s worst %10.4g %-6s (limit %g)  %s\n", what, worst, unit, limit, ok ? "PASS" : "FAIL");
}
```
**End of main** (tail of file): `std::printf("%d failure(s)\n", failures); return failures;`. Test blocks are `{ ... }` scopes with a lettered label in the message ("M. ..."). For exact-text tests (hz_text, gain_text) add a small `expect_text(what, got, want)` that bumps `failures`.

Mac sink: copy the 15-line blend from RESEARCH "Mask blend for the Mac sink" (itself from `build_r6b_paint.cpp:194-202`). `--preview <dir>` writes P6 PPM, then `sips -s format png`. Keep the quick run in CLAUDE.md as `clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests tests_page.cpp` plus a `-std=c++11 -Wall -Werror -fsyntax-only` guard. Keep `tests.cpp` unchanged (about 7 s).

---

### `eq.cpp` (changed)

**Analog:** itself. Sections and what changes:

**Remove** (lines 474-479, 531-560): `LIGHT_GREY`, `GREY`, `FREQ_Y` ... `SWITCHED_SCALE`, `MIDDLES`, `paint_centred`, old `paint`. Keep `BAND[]` (472-473) and `DARK_GREY` (476). Add `#ECECE6`, `#5A5A55`, `#8A8A84` in the same `OP1F_COLOUR(0x.., 0x.., 0x..)` form:
```cpp
static const unsigned DARK_GREY = OP1F_COLOUR(0x37, 0x3d, 0x42);
```

**Loop over bands, heard frequency, settings word** (lines 537-548), keep in the new `paint`:
```cpp
u32 w = where < (u32)PLACES ? keeps.mine[where][b] : FIRST[b];
u32 off = w_off(w), kind = kind_at(b, w);
int value = 0;
if (op1f_param_heard(&op1f_card_eq, ASK, where, b, &value) == 0)
    shown = hz_text(text, hz_of(held(value, STEP_LEAST[b], STEP_MOST[b])), &unit);
```
The page-up and canvas guard stays (`eq.cpp:619`): `if (up && now->canvas != 0) paint(now->canvas, where, how);` add `now->ms`.

**take_gestures** (lines 432-460): add a `u32 ms` parameter; D-13 pattern is in RESEARCH "D-13 in take_gestures". Existing lines to edit:
```cpp
if (p >= (u32)PLACES || (gain == 0 && kind == 0 && clicks == 0)) continue;
u32 w = keeps.mine[p][b];
u32 t = held((int)w_type(w) + kind, 0, OFFERED[b] - 1u);
u32 g = held((int)w_gain(w) + gain, 0, GAIN_MOST);
u32 q = (w_q(w) + clicks) & 3u;
keeps.mine[p][b] = word_of(t, q, g, w_off(w));
words[p][b] = keeps.mine[p][b];
keeps.to_write |= 1u << p;
```
Set `keeps.to_write` only when the new word differs. Readout state goes beside the other `keeps` fields (`press_seen`, `press_ms`, `gain_seen` ... used at 415-417, 434-439).

**Timing from the frame, no clock in the input function** (take_holds, 410-429): `ms` comes from `now->ms` (line 612), handed into the take function. Copy this for the readout timer.

**Gesture log line cap** (403-406): do not add per-readout logging; use `say_gesture`'s `GESTURES_SAID_MOST` rule if a line is wanted.

**eq_frame call sites to edit** (609-619): `take_gestures(up && ready ? where : (u32)PLACES);` becomes `take_gestures(..., now->ms)`; clear readouts when not `up && ready` or `where` changed.

---

### `recipe.json` (changed)

**Analog:** itself. Set `"version": 8` (currently 7) and update `"about"`: it currently starts "eq, step 5: ..." and describes "shift and a turn its gain (-12 to +12 dB)"; edit for step 6, layout N, and D-13 (gain kept as is on kinds without gain). `sources` stay `eq.cpp` and `eq_card.s`; headers are found by include, so check whether the build needs `-I` (the existing `eq_filter.h` and `eq_tables.h` already work the same way, so `eq_page.h` and `eq_glyphs.h` sit beside them with no recipe change). The card does not change (no new asks, same `frame`), so `eq_card.s` need not be remade; still `rm -f` before the card command if the tool is run.

---

### `CLAUDE.md` (changed)

**Analog:** its own command block (lines 21-33). Add the page-test line after line 29:
```bash
clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests /Users/jonah/open-field-projects/zooq/tests_page.cpp && /tmp/eq_page_tests
```
and mention `python3.12 -I gen_glyphs.py` where `gen_tables.py` is described. Keep `publish_check --forms-only` unchanged (must pass on the new files).

## Shared Patterns

### No library, no division by a variable
**Source:** `eq.cpp:327-336` (`put_digits`), `eq.cpp:485-490` (`hz_of`, octaves by subtraction)
**Apply to:** `eq_page.h`, `eq.cpp` page code. Use subtract-by-table and shifts (`x = 458 - width`, `middle - (width >> 1)`).

### Page code on the display thread only
**Source:** `eq.cpp:591-620` (`eq_frame`)
**Apply to:** all painting and readout state. Guard: `if (now->bytes < FRAME_LEVEL_4) return;` and `up && now->canvas != 0`. No `op1f_paint_text` anywhere after the change; check `bfin-elf-objdump -t build/eq.cpp.o | grep UND` lists only `op1f_*` names.

### Constant tables generated, never hand-edited
**Source:** `gen_tables.py` -> `eq_tables.h` ("Made by ...: do not edit by hand.")
**Apply to:** `gen_glyphs.py` -> `eq_glyphs.h`; add a regenerate-and-compare check.

### Shared header builds under two standards
**Source:** `tests.cpp` includes `eq_filter.h` under `-std=c++14`; the pack uses `-std=gnu++11 -ffreestanding -Wall -Werror`.
**Apply to:** `eq_page.h`, `eq_glyphs.h`. `static inline` helpers, no loops in `constexpr`, no `std::`.

### Mask and box painting
**Source:** `/Users/jonah/open-field/examples/echo/echo.cpp:85-95, 461-466, 479-481` and `module/build_r6e_card.h:1376, 1394`
**Apply to:** `PackSink` in `eq.cpp`.

## No Analog Found

| File | Role | Data Flow | Reason |
|------|------|-----------|--------|
| (part of `gen_glyphs.py`) glyph rasteriser | transform | stroke to cover | `gen_tables.py` only computes numeric tables; use RESEARCH's cover formula |
| (part of `eq_page.h`) numeral drawn from own glyph faces | component | paint | No open-field example draws text from its own glyphs; echo/sketch only paint fixed small masks. Use RESEARCH "Painting a string from a face" |
| (part of `tests_page.cpp`) Mac sink and PPM preview | test util | file-I/O | `tests.cpp` has no pixel code; use RESEARCH blend excerpt |

## Metadata

**Analog search scope:** `/Users/jonah/open-field-projects/zooq` (all tracked sources), `/Users/jonah/open-field/examples/echo`, `module/build_r6e_card.h`
**Files read:** `gen_tables.py`, `eq.cpp` (1-40, 300-620), `tests.cpp` (1-70, tail), `eq_tables.h` (head), `recipe.json`, `echo.cpp` excerpts
**Pattern extraction date:** 2026-11-26
