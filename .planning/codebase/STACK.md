# Stack

- **Language:** C++14 without a runtime library (no exceptions, RTTI, `new`, static constructors or libc). Compiled for Blackfin (`bfin-elf`) with the toolchain from open-field's build (`open-xy/local/toolchain`, see open-field `docs/build.md`).
- **Target:** OP-1 Field, OS 1.7.3+0, as an open-field pack at interface 1 and card level 10.
- **Headers:** `build_r6e_card.h` from `/Users/jonah/open-field/module/`. It defines `Op1fCard`, `Op1fEffectBlock`, `Op1fInput`, `Op1fFrame`, `OP1F_NAMED`, `OP1F_COLOUR` and the `op1f_*` base calls.
- **Intrinsics:** `__builtin_bfin_mult_fr1x32x32`, `__builtin_bfin_shl_fr1x32` and `__builtin_bfin_norm_fr1x32`, plus 4 instructions of inline asm in `eq_frmul`. They are emulated under `#ifndef __bfin__` for Mac tests.
- **Build tool:** open-field's `tools/pack_build.py` (`card` and `build3`) with `profiles/op1f-1.7.3.json`, run with `python3.12 -I` from the open-field checkout.
- **Table generator:** `gen_tables.py` (Python 3.12) writes `eq_tables.h`.
- **Tests:** `tests.cpp` built with Mac `clang++ -std=c++14 -O2`, against a double-precision reference.
