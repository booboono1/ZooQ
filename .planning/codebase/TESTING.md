# Testing

## Mac
```bash
clang++ -std=c++14 -O2 -Wall -o /tmp/eq_tests /Users/jonah/open-field-projects/zooq/tests.cpp && /tmp/eq_tests
```
25 checks (A–M), about 7 s. They cover coefficient accuracy, gain accuracy, no wraps with full-scale square and noise, exact silence, frequency jumps every block, the HP/LP36 extreme at 30 Hz, type-change crossfades, glides, curves of every kind against the reference, 402 random four-band settings, one band fading at a time, and skipping idle 0 dB bands. From step 7 on N. to R. check the metering against the double reference (every kind, neighbouring bands after the hold, what reads 0, tones at fs/4 and fs/8, the output bit-identical to version 8's by `EQ_V8_SUM`, `sizeof(Eq)` at most 4096, the 16-block window). The version 8 checksum program stays in the session scratchpad, never in a repository. Version 10 adds three letters to `tests.cpp`. S. runs the fade routine (four parts, `fade_sum`) against version 9's sound and levels checksums (`EQ_V9_FADE_SUM`, `EQ_V9_FADE_LEVELS`), checks the sections worked out at a fade start (blue's flips 3 0 0 0 0 where version 9 worked out 5 each; no fade start over its bound) and the sound with moving knobs and no fade (`EQ_V9_NOFADE_SUM`). T. runs moving knobs with fades (`glide_run`, `EQ_V9_GLIDE_SUM`): the trade of the two filters leaves the sound version 9's bit for bit (the hold of the old kind's filter was tried and withdrawn). U. checks `Eq.ran`, the sections a block filtered: 10 in every block of blue's two worst-case fades, the last blocks included, then 8 and 7; 0 with every band idle at 0 dB; 0 with all four bands off. The version 9 constants were made by the same shared text of `tests.cpp` (between its "g10 shared" marks) built against commit 1f73737's `eq_filter.h` and `eq_tables.h` in the session scratchpad, never in a repository. A Mac pass says nothing of the unit: `eq_cycles` answers 0 there, so no cycle figure is checked.

The page code (`eq_page.h`, with the glyphs of `eq_glyphs.h`) is tested by `tests_page.cpp`, through a Mac sink that blends with the base's own rule:
```bash
clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests /Users/jonah/open-field-projects/zooq/tests_page.cpp && /tmp/eq_page_tests
```
Add `--preview DIR` (DIR in the session scratchpad directory, never in a repository) to write `rest.ppm` and `rest@2x.ppm`. The shared headers must also pass the pack's older C++ dialect:
```bash
clang++ -std=c++11 -Wall -Werror -fsyntax-only /Users/jonah/open-field-projects/zooq/tests_page.cpp
```
`gen_glyphs.py` writes `eq_glyphs.h` the same way every run (`python3.12 -I gen_glyphs.py`, then `cmp` against a copy). `gen_animals.py` does the same for `eq_animals.h`: `python3.12 -I gen_animals.py`, then `cmp` against a copy kept in the session scratchpad (never in /tmp or a repository); it writes `eq_animals.h` the same way every run. Its last line is the projection: the cover bytes so far and the projection for all 14 animals against the limit of 160,000. `tests_page.cpp` has the letter S for the animals (S. end to end first: blue's sound moves the whale; S. whale; S. unpack, the 4-bit cover form), and `--preview DIR` also writes one sheet a drawn animal (`animal-NAME.ppm`), the roster at rest (`roster`) and the page's animal states (`silent`, `playing`, `animals-gain`, `animals-off-band`, `animals-effect-off`), each with an `@2x` twin. The other letters of the animals: K. (the roster and what each kind paints), V. (the strength at each threshold, the cut compensation), M. (the fall-off and the loop's ticks), H. (the states: a band held off, the effect off, the animals standing) and F. (the pop and the BIG pose); `tests.cpp`'s N. to R. are the metering. A Mac pass or a preview says nothing of how the page looks or runs on the unit.

## Build checks (from /Users/jonah/open-field)
- `bfin-elf-objdump -t build/eq.cpp.o | grep UND`: only `op1f_*` names
- `bfin-elf-objdump -d … | grep -E ">:$|LINK 0x|\[--SP\]"`: under 1 KiB of stack for process and its callees (about 300 bytes now)
- `python3.12 -I tools/publish_check.py --forms-only /Users/jonah/open-field-projects/zooq` must answer 0

## On the unit (only Jonah does this)
Jonah copies `out/eq.pack` himself and sends a log zip. Unzip it into the session scratchpad and grep for `effect: 'eq' this period` (most and average cycles, overs), `cards: 'eq' frame call` (frame time) and `eq: …` (gestures, kept reads). Version 10 adds the id 9 line, `eq: 1024 calls, the most a call by sections 0 to 10: …` (the most whole call at each section count, kept apart from the base's figure); read it across several windows at one section count, since an outside spike can raise one window's figure. A Mac pass is never reported as a unit pass.
