# Testing

## Mac
```bash
clang++ -std=c++14 -O2 -Wall -o /tmp/eq_tests /Users/jonah/open-field-eq/tests.cpp && /tmp/eq_tests
```
25 checks (A–M), about 7 s. They cover coefficient accuracy, gain accuracy, no wraps with full-scale square and noise, exact silence, frequency jumps every block, the HP/LP36 extreme at 30 Hz, type-change crossfades, glides, curves of every kind against the reference, 402 random four-band settings, one band fading at a time, and skipping idle 0 dB bands.

The page code (`eq_page.h`, with the glyphs of `eq_glyphs.h`) is tested by `tests_page.cpp`, through a Mac sink that blends with the base's own rule:
```bash
clang++ -std=c++14 -O2 -Wall -o /tmp/eq_page_tests /Users/jonah/open-field-eq/tests_page.cpp && /tmp/eq_page_tests
```
Add `--preview DIR` (DIR in the session scratchpad directory, never in a repository) to write `rest.ppm` and `rest@2x.ppm`. The shared headers must also pass the pack's older C++ dialect:
```bash
clang++ -std=c++11 -Wall -Werror -fsyntax-only /Users/jonah/open-field-eq/tests_page.cpp
```
`gen_glyphs.py` writes `eq_glyphs.h` the same way every run (`python3.12 -I gen_glyphs.py`, then `cmp` against a copy). A Mac pass or a preview says nothing of how the page looks or runs on the unit.

## Build checks (from /Users/jonah/open-field)
- `bfin-elf-objdump -t build/eq.cpp.o | grep UND`: only `op1f_*` names
- `bfin-elf-objdump -d … | grep -E ">:$|LINK 0x|\[--SP\]"`: under 1 KiB of stack for process and its callees (about 300 bytes now)
- `python3.12 -I tools/publish_check.py --forms-only /Users/jonah/open-field-eq` must answer 0

## On the unit (only Jonah does this)
Jonah copies `out/eq.pack` himself and sends a log zip. Unzip it into the session scratchpad and grep for `effect: 'eq' this period` (most and average cycles, overs), `cards: 'eq' frame call` (frame time) and `eq: …` (gestures, kept reads). A Mac pass is never reported as a unit pass.
