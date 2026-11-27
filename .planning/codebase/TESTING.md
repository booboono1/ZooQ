# Testing

## Mac
```bash
clang++ -std=c++14 -O2 -Wall -o /tmp/eq_tests /Users/jonah/open-field-eq/tests.cpp && /tmp/eq_tests
```
25 checks (A–M), about 7 s. They cover coefficient accuracy, gain accuracy, no wraps with full-scale square and noise, exact silence, frequency jumps every block, the HP/LP36 extreme at 30 Hz, type-change crossfades, glides, curves of every kind against the reference, 402 random four-band settings, one band fading at a time, and skipping idle 0 dB bands. Page code is not tested on the Mac.

## Build checks (from /Users/jonah/open-field)
- `bfin-elf-objdump -t build/eq.cpp.o | grep UND`: only `op1f_*` names
- `bfin-elf-objdump -d … | grep -E ">:$|LINK 0x|\[--SP\]"`: under 1 KiB of stack for process and its callees (about 300 bytes now)
- `python3.12 -I tools/publish_check.py --forms-only /Users/jonah/open-field-eq` must answer 0

## On the unit (only Jonah does this)
Jonah copies `out/eq.pack` himself and sends a log zip. Unzip it into the session scratchpad and grep for `effect: 'eq' this period` (most and average cycles, overs), `cards: 'eq' frame call` (frame time) and `eq: …` (gestures, kept reads). A Mac pass is never reported as a unit pass.
