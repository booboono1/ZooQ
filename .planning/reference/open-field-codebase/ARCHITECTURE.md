---
last_mapped_commit: 81e2b03ee4aac0977d1845812e226ca73068c0bc
last_mapped_at: 2026-11-26
---
<!-- refreshed: 2026-11-26 -->
# Architecture

**Analysis Date:** 2026-11-26

## System Overview

```text
┌──────────────────────────────────────────────────────────────────────┐
│                 Install page (browser, no upload)                    │
│  `builder/index.html`, `builder/install.mjs`, `builder/patch.mjs`    │
│  `builder/door.mjs`, `builder/packs-live.mjs`, `builder/catalog.mjs` │
└───────┬──────────────────────────────┬───────────────────────────────┘
        │ USB MIDI                     │ folder access / helper
        ▼                              ▼
┌──────────────────────────┐  ┌──────────────────────────────────────┐
│ Unit: base's door         │  │ Helpers (run on owner's computer)    │
│ (in `base.pack`)          │  │ `builder/open-field-helper.ps1`      │
│ `module/build_r2_disk.cpp`│  │ `builder/open-field-helper.py`       │
└───────────┬──────────────┘  └──────────────────┬───────────────────┘
            │                                     │ copies files
            ▼                                     ▼
┌──────────────────────────────────────────────────────────────────────┐
│                    Unit disk folder `user/pk` (`*.pack`)             │
│   `base.pack` + feature packs (from the owner, or from the listing)  │
└───────────┬──────────────────────────────────────────────────────────┘
            │ read at every start
            ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Loader (our code inside the firmware file, N1 or N2)                 │
│ `module/build_m4_loader.cpp` (N1), `module/build_n2_loader.cpp` (N2)  │
│ checks packs, joins names, applies table changes, hands cards over   │
└───────────┬──────────────────────────────────────────────────────────┘
            │ cards (op1f_cards, op1f_cards_2)
            ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Base (`base.pack`, built from `packs/base.json` and `module/`)       │
│ Frame, pictures, pages, disk, sequencer, stages, memory, effects,    │
│ engines, layers, values, settings, logs. Interface in `module/*.h`.  │
└───────────┬──────────────────────────────────────────────────────────┘
            │ calls by name (headers pack authors include)
            ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Packs (feature files): `examples/*/`, and out-of-repo feature packs  │
│ Each pack = header + code + card (`*_card.s`) + optional table.      │
└──────────────────────────────────────────────────────────────────────┘
```

Build-side pipeline (no firmware is read by any build step):

```text
module/*.cpp, module/*.s, linker/*.ld  ──► tools/module_build.py ──► build/*.bin
packs/base.json + module/ + pictures/  ──► tools/pack_build.py   ──► base.pack
examples/*/recipe.json + sources       ──► tools/pack_build.py   ──► out/examples/*.pack
profiles/*.json                        ──► tools/table_build.py, change_list.py,
                                           interfaces.py (generated docs and tables)
manifest + loader file in builder/     ──► builder/write-manifest.mjs (maintainer step)
```

## Pattern Overview

**Overall:** Two-tier plug-in architecture. A small loader and a shared base pack form a host runtime on the unit. Feature packs are separate files that declare a "card" of what they need. Everything else (the install page, the catalog, the build tools) is supporting machinery that keeps the firmware out of the repository.

**Key Characteristics:**
- The loader is the only code inside the firmware file. Its job is to load pack files, not to add features. Its source is `module/build_m4_loader.cpp` (generation 1) and `module/build_n2_loader.cpp` with `module/build_n2_loader_disk.cpp` (generation 2). The two share sources and select by the define `OP1F_LOADER_GENERATION` (see the header comment in `module/build_n2_loader.cpp`).
- The base is a pack, not part of the firmware. `base.pack` is a file on the unit's disk that every unit with open-field needs. Its recipe is `packs/base.json`. Its versioned interface is layered into numbered "levels" (1 to 10), described in `docs/base.md` and `docs/level-4.md` to `docs/level-10.md`.
- Packs talk to the base only through named functions and a card. A pack that needs a change to the firmware lists each change in a table (`*_table.s`), made from a profile by `tools/table_build.py`. The loader applies these changes at start, and a pack is skipped if a checksum does not match the firmware.
- Each release is versioned by number. The base has `version` in `packs/base.json` (currently 42). The loader has versioned file names under `builder/` (`loader-1.7.3-v1.bin`, `loader-1.7.3-v2.bin`). Older bases and loaders stay in place for the way back.
- No feature code lives in this repository except the base and the examples. Real feature packs (`8 tracks`, `fx train`, `lfo`, `sidechain`) live in the external repository open-field-packs and are offered through the listing in `catalog/`.
- Everything is for OS 1.7.3 only. Addresses, lengths and checksums are in `profiles/op1f-1.7.3*.json`. These are the only firmware-facing data in the repository.

## Layers

**Install page and browser builder:**
- Purpose: Guide an owner through a firmware install, build the new firmware file in the browser, and manage packs on the unit.
- Location: `builder/`
- Contains: HTML page (`builder/index.html`), ES modules (`builder/install.mjs`, `builder/patch.mjs`, `builder/ldr.mjs`, `builder/placement.mjs`, `builder/door.mjs`, `builder/packs-live.mjs`, `builder/catalog.mjs`, `builder/ferret.mjs`, `builder/after.html`), two local helpers (`builder/open-field-helper.ps1`, `builder/open-field-helper.py`), and the manifests `builder/loader.json` and `builder/loader-1.7.3-v1.json`.
- Depends on: The built files `builder/loader-1.7.3-v2.bin`, `builder/loader-1.7.3-v1.bin` and `builder/base.pack`, plus `builder/base-pack.json`, `builder/catalog.mjs` reads `catalog/`.
- Used by: The owner, through the published page (the workflow `.github/workflows/pages.yml` publishes `builder/`).

**Loader (our code inside the firmware file):**
- Purpose: At each start, find pack files on the unit, check them, join them, apply their table changes, and hand their cards to the base.
- Location: `module/build_m4_loader.cpp`, `module/build_n2_loader.cpp`, `module/build_n2_loader_disk.cpp`, `module/build_m1_loader_disk.cpp`, `module/build_k6_base_disk.s`, `module/build_j_boot.s`, `module/build_j_base.s`, `module/build_j5b_base.s`, `module/build_l1_base_table.s`, `module/build_l1_base_text_table.s`, `module/build_r18_loader_2.s`.
- Contains: Pack scanning in `user/pk`, the format check on each pack header, the room for packs, the card list (`op1f_cards`, and `op1f_cards_2` in N2), the record `op1f_loader_2`, and the boot glue.
- Depends on: The firmware's own functions and memory, reached only through the addresses in `profiles/op1f-1.7.3.json` (N1) and `profiles/op1f-1.7.3-n2.json` (N2).
- Used by: Every pack (through the cards). Built by `tools/module_build.py` with `build.json` (`loader`, `loader_2`).

**Base (`base.pack`):**
- Purpose: The shared host API for packs. Offers a frame call, pictures, pages with keys and knobs, folders and files, text, a sequencer, sound stages, working memory, tapes and sounds values, effects, synth engines, layers, the value as heard, settings and logs.
- Location: `module/build_r*.cpp`, `module/build_r*.s`, `module/build_r*.h`, `module/build_j5e_art.s`, `module/build_p2_map.cpp`, `module/m2_measure.s`. Recipe: `packs/base.json`. Pictures: `pictures/base/*.svg.make`.
- Contains: Numbered units named by step (for example `build_r6d_effects.cpp`, `build_r17_sample.cpp`). Each level's header is a sibling of the previous one (`module/build_r5_card.h` → `build_r6_card.h` → `build_r6d_base.h` → `build_r6e_card.h`), and the later header includes the earlier one.
- Depends on: The loader's cards and the firmware, through the same address profiles.
- Used by: Every pack, through the header a pack includes (`module/build_r6e_card.h` is the current interface header for level 10 with layers).
- Also holds the USB MIDI door (`module/build_r2_disk.cpp`, `module/build_r6d_door_base.s`). The install page talks to it.

**Packs (features):**
- Purpose: One feature per file. Each file carries code, a card, optional pictures, and optional firmware changes.
- Location in this repository: `examples/<name>/` only. Each example has `recipe.json` (the build recipe), `<name>.cpp` (code), `<name>_card.s` (the card, generated), optional `<name>_pictures.s` (generated) and `<name>_table.s` (generated, only for `examples/trampolines/`).
- Contains: The ten models named in `AGENTS.md` (`wink`, `yoyo`, `list`, `sketch`, `echo`, `dub`, `crush`, `ping`, `pluck`, `fold`) and `trampolines`, the one that changes firmware places.
- Depends on: Headers in `module/` (for example `module/build_r6e_card.h`).
- Used by: The owner's unit (copied into `user/pk`), and the listing in `catalog/packs/<id>.json`.

**Listing and catalog:**
- Purpose: Say which packs the install page offers. Each pack is one JSON file that points to a file in its author's repository, with its SHA-256.
- Location: `catalog/listing.json`, `catalog/packs/*.json`.
- Contains: One entry per pack. Nothing of a pack is copied into this repository.
- Depends on: `tools/catalog_check.py` (form and file checks), `builder/catalog.mjs` (download and check in the page).
- Used by: The install page's packs section, through `builder/packs-live.mjs`.

**Tools (build, inspect, and check):**
- Purpose: Build everything, make generated tables and docs, check that no firmware is in a file, and read a firmware file on the maintainer's computer.
- Location: `tools/`
- Contains: Build (`tools/build_all.py`, `tools/module_build.py`, `tools/pack_build.py`), generation (`tools/table_build.py`, `tools/change_list.py`, `tools/interfaces.py`, `tools/picture_make.py`), placement helpers (`tools/place_sum.py`, `tools/stub_calls.py`), publication check (`tools/publish_check.py`, `tools/commit_check.py`), catalog check (`tools/catalog_check.py`), and read-only readers of a firmware file (`tools/ldr_*.py`, `tools/bfin_*.py`, `tools/ldrmem.py`, `tools/stock_search.py`, `tools/os_port.py`).
- Depends on: Python standard library only. The Blackfin toolchain and the helper project open-xy (`open-xy/`, not tracked) for compile and link.
- Used by: The maintainer, the pre-commit hook (`hooks/pre-commit`), and the CI workflows.

## Data Flow

### Primary Request Path (a start of the unit)

1. The unit starts the firmware. Our loader is entered from its own code (`module/build_j_boot.s`, `module/build_j_base.s`).
2. The loader lists the folder `user/pk` and takes every `*.pack` name that is valid (`module/build_m1_loader_disk.cpp`, `module/build_n2_loader_disk.cpp`). N1 looks at 32 files, N2 at 128.
3. Each file's 64-byte header is checked: the magic, the format, and the OS tag (see the header comment in `tools/pack_build.py`).
4. Table changes listed in each pack are checked against the firmware. A pack whose checks fail is left out (`docs/packs.md`).
5. Packs are linked into memory by their names (offered and wanted). The base is one of them.
6. The loader hands the cards to the base (`op1f_cards`, `op1f_cards_2`). The base's frame function runs on each frame from the card.

### Pack frame and input (inside the running base)

1. The display thread calls the frame function of each card. It must return quickly (`AGENTS.md`, "Code that runs on the unit").
2. Keys and knobs reach the input function of a card that holds a page (level 2).
3. Effects and engines run on the audio thread through the `process` functions named in the card (levels 8 and 9). Nothing on the audio thread may log, use a file, or wait.
4. Pictures are drawn from the base's instructions (`pictures/base/*.svg.make` and the generated `*_pictures.s`). A pack carries instructions, not copies of the device's pictures.

### Install flow (owner's side)

1. The owner opens the install page (`builder/index.html`) in Chrome or Edge, connects the unit over USB MIDI, and reads its version (`builder/ferret.mjs`).
2. The helper on the computer copies the owner's firmware file and the disk listing (`builder/open-field-helper.py` or `builder/open-field-helper.ps1`). Nothing is uploaded.
3. `builder/patch.mjs` and `builder/ldr.mjs` build the new firmware file from the owner's file, the loader file (`builder/loader-1.7.3-v2.bin` by default), and the manifest (`builder/loader.json`).
4. `builder/install.mjs` plans the write. `builder/placement.mjs` works out where the bootloader's write lands.
5. The page puts `builder/base.pack` and any chosen packs on the unit through the door (`builder/door.mjs`), then checks every file by its SHA-256.

### Build flow (maintainer's side)

1. `python -I tools/build_all.py` reads `build.json`. It regenerates tables and docs from profiles, builds the base from `packs/base.json`, builds each example from its recipe, builds the loader binaries, and holds the results to `packs/built.json` and to the manifests in `builder/`.
2. A file whose size or SHA-256 changes must come with a new `version` in its recipe. `--update` renews the kept values in a new output folder.
3. A new loader file and its manifest are a separate maintainer step (`builder/write-manifest.mjs`, described in `docs/build.md`, "A change to the loader").

**State Management:**
- Pack state lives in the unit's memory and the unit's files. The base keeps values with tapes and sounds (level 7) and keeps pack settings in the unit's settings list (base 32 on).
- The base's own state is in the base's store. A layer's ride is written into the sound's member `op1f_effect` (see `docs/layers.md`).
- The repository itself keeps no runtime state.

## Key Abstractions

**Card:**
- Purpose: The one structure a pack hands to the base. It says the pack's level, its frame and input functions, its asks, and its pictures.
- Examples: `examples/ping/ping_card.s`, `examples/wink/wink_card.s`, `examples/trampolines/trampolines_table.s` (table, not card)
- Pattern: A generated assembly file made from `recipe.json` by `tools/pack_build.py card`. The card's `asks` list has one entry per thing the pack needs (`kind`: `effect`, `engine`, `lfo`, and so on).

**Level:**
- Purpose: A numbered step of what the base offers a pack. Level 1 is a frame call and pictures. Level 10 is the value as the sound plays it.
- Examples: `docs/level-4.md` (a page), `docs/level-8.md` (an effect), `docs/level-9.md` (a synth engine), `docs/level-10.md` (the value as heard).
- Pattern: Each level adds names to the header chain. The card's `level` field says what a pack needs. The loader leaves out a pack whose card names a level or mark the base lacks.

**Ask:**
- Purpose: A request of a card to the base for a place in the unit: an effect, an engine, an LFO, a layer, a sound's memory.
- Examples: `examples/ping/recipe.json` (kind `effect`, `rides: "delay"`), `examples/pluck/recipe.json` (kind `engine`).
- Pattern: A table entry with `kind`, `name`, `shown`, and kind-specific fields. Names must be unique across packs of the same kind.

**Layer:**
- Purpose: A row of a pack's own in one of the unit's lists of effects or LFOs. The unit's own effect or LFO stays under it.
- Examples: `docs/layers.md`, the header `module/build_r6e_card.h` (section "Base 35: layers"), and the source `module/build_r11_layers.s`.
- Pattern: An ask of kind `effect` with `"layer": true`, or of kind `lfo`. Three helpers (`op1f_layer_start`, `op1f_layer_end`, `op1f_layer_page`) are called from the frame function only.

**Table of changes (profile and table):**
- Purpose: The only way a pack changes the firmware. A table lists each place by name, its checksum, and the new code.
- Examples: `profiles/op1f-1.7.3.json` (base and loader), `profiles/op1f-1.7.3-n2.json` (N2), `profiles/op1f-1.7.3-interfaces.json` (function types), `examples/trampolines/profile.json`, `examples/trampolines/trampolines_table.s`.
- Pattern: The profile holds addresses, lengths and checksums only. No bytes of the firmware are stored. A place is found and checked with the method in `docs/methods.md`, and its checksum is made with `tools/place_sum.py`.

**Pack file (`.pack`):**
- Purpose: The on-disk format a pack takes. A 64-byte header, then the code body, then the lists of addresses, names offered, and names wanted.
- Examples: `packs/built.json` (kept sizes and hashes of what is built), `builder/base.pack` (the shipped base).
- Pattern: Made only by `tools/pack_build.py` (`build3` for the current format). Checked by `tools/pack_build.py check`.

## Entry Points

**Loader entry (on the unit):**
- Location: `module/build_j_boot.s` and `module/build_j_base.s` (the boot glue), then `module/build_m4_loader.cpp` (N1) or `module/build_n2_loader.cpp` (N2).
- Triggers: Every start of the unit with the new firmware file.
- Responsibilities: Find packs, check and join them, apply changes, hand cards to the base.

**Base door (USB MIDI, on the unit):**
- Location: `module/build_r2_disk.cpp`, with `module/build_r6d_door_base.s`.
- Triggers: A message from the install page over USB MIDI.
- Responsibilities: List the packs, check them by SHA-256, take files into the waiting folder, mark files for removal.

**Install page:**
- Location: `builder/index.html`.
- Triggers: The owner opens the published page or a local copy.
- Responsibilities: Guide the install, build the new firmware file in the browser, manage the packs.

**Build entry:**
- Location: `tools/build_all.py`.
- Triggers: `python -I tools/build_all.py` (by hand, or in `.github/workflows/checks.yml`).
- Responsibilities: Build all repository artifacts and check them against kept values.

**Pre-commit check:**
- Location: `hooks/pre-commit`, which runs `tools/commit_check.py`, which runs `tools/publish_check.py --strict`.
- Triggers: Every `git commit` when the hook is switched on (`git config core.hooksPath hooks`).
- Responsibilities: Refuse a commit that holds anything of the firmware.

## Architectural Constraints

- **Threading:** Two contexts matter. The audio thread runs effect and engine `process` functions and must not log, use files, allocate, or wait. The display thread runs the frame function and must return quickly. Files and text belong to the frame function only (`AGENTS.md`).
- **Global state:** The loader and base keep module-level state in `module/build_m1_loader_disk.cpp`, `module/build_n2_loader_disk.cpp`, `module/build_r6d_base.h` and related units. The pack's own state lives in its card's working memory.
- **No library:** The unit has no C library. There is no `malloc`, `memcpy` or `printf`. There is no object with a constructor that runs at start (`AGENTS.md`).
- **Hand-written assembly:** Each call must reserve twelve bytes on the stack and keep the return register. `tools/stub_calls.py` checks this.
- **Versions are fixed:** An older version of a base or loader file is never overwritten. A new one gets a new version name. Only the maintainer makes a new version the one the page offers by default (`builder/write-manifest.mjs --current`).
- **Circular references:** None in the repository's own code. The headers form one chain, each including the one before it (`module/build_r5_card.h` → `module/build_r6_card.h` → `module/build_r6d_base.h` → `module/build_r6e_card.h`).
- **Firmware never in the repository:** A structural rule, not only a policy. The `.gitignore` excludes `*.ldr`, `*.tfw`, `/firmware/`, `/stock/`, `/out/`, `/build/`, `/open-xy/`, `*.pack` (except `builder/base.pack`), and `listing.json` (except under `catalog/`).

## Anti-Patterns

### Editing a generated file by hand

**What happens:** A `*_table.s`, `*_card.s`, `*_pictures.s`, `docs/changes.md`, `docs/firmware-interfaces.md`, or `packs/built.json` is changed in its editor.
**Why it's wrong:** The next build or the next generator run overwrites it, and the kept hashes no longer match.
**Do this instead:** Change the profile, the recipe or the source, then run the tool named in `AGENTS.md` ("Files that are made, not written"), for example `python -I tools/table_build.py --profile <profile> --all`.

### Changing the base or loader to make one pack work

**What happens:** A pack needs a new function, and the base or loader source is edited so the pack can call it.
**Why it's wrong:** The base is shared by every pack. A change there changes every unit's behavior, and the loader file is in the firmware of every unit.
**Do this instead:** Build the pack against the base's current interface. Use a table of changes (`examples/trampolines/`) if the firmware itself must change for the pack. A change to the base is a version bump in `packs/base.json` (`docs/base.md`, "A change to the base").

### Writing a firmware value into a file

**What happens:** A byte, a disassembly line, or a function body from the firmware is pasted into a comment, a profile or a page.
**Why it's wrong:** It breaks the firmware-free rule that the pre-commit check enforces (`tools/commit_check.py`).
**Do this instead:** Write what our code needs at the place: the function's address-free name, its arguments, and the checksum from `tools/place_sum.py`. Describe the method in `docs/methods.md`.

### Shipping a feature in this repository

**What happens:** A new feature pack is added under `examples/` for a real use.
**Why it's wrong:** `examples/` holds small models only. Real features live in their authors' repositories, and the listing points to them by SHA-256 (`catalog/`).
**Do this instead:** Put the pack in its own repository, build it with the tools here, and add its entry under `catalog/packs/<id>.json` by a pull request.

## Error Handling

**Strategy:** Refuse and continue. A bad pack is left out. Other packs still run.

**Patterns:**
- The loader checks each pack's header and table. A failed check is logged once at start and the pack is not loaded (`docs/packs.md`).
- A table change whose place does not match its checksum is not applied. The pack is left out, and the rest of the card is still used.
- The base returns named error codes (`OP1F_BAD_NAME`, `OP1F_NOT_NOW`, `OP1F_NOT_HERE`) from its helpers. Callers check the code and retry on `OP1F_NOT_NOW`.
- The install page holds each step to a SHA-256 before it writes (`builder/install.mjs`, `builder/door.mjs`).

## Cross-Cutting Concerns

**Logging:** The unit's log is written from the loader and the base at start, one line per decision (`docs/packs.md`, "lines the base writes into the log"). Log writes are forbidden on the audio thread.
**Validation:** Build-time: `tools/build_all.py` holds results to `packs/built.json`. Catalog: `tools/catalog_check.py`. Pack format: `tools/pack_build.py check`. Install page: `builder/validate-*.mjs`. Publication: `tools/publish_check.py`.
**Authentication:** None. The install page does not use credentials. The maker's keys are never used (`AGENTS.md`).

---

*Architecture analysis: 2026-11-26*
