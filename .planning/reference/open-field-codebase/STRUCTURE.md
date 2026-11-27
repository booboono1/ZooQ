---
last_mapped_commit: 81e2b03ee4aac0977d1845812e226ca73068c0bc
last_mapped_at: 2026-11-26
---
# Codebase Structure

**Analysis Date:** 2026-11-26

## Directory Layout

```
open-field/
├── builder/          # Install page, browser builder, helpers, loader files, base.pack
├── catalog/          # Listing of packs: listing.json and one JSON file per pack
│   └── packs/        # One entry per pack, by its id
├── docs/             # Guide, build, checks, methods, base levels, changes, interfaces
├── examples/         # Small model packs, one folder each, with their own recipe
│   ├── trampolines/  # The one example that changes firmware places (has a table)
│   └── ...           # wink, yoyo, list, sketch, echo, dub, crush, ping, pluck, fold
├── hooks/            # pre-commit hook (runs tools/commit_check.py)
├── linker/           # Linker scripts for the loader and base (base, base-n2, pack)
├── module/           # Sources of the loader and base, and the headers packs include
├── packs/            # base.json (recipe of base.pack) and built.json (kept sizes, hashes)
├── pictures/         # base/ holds the base's picture instructions (*.svg.make)
├── profiles/         # Addresses, lengths, checksums for the firmware (no bytes)
├── tools/            # Build, generation, checks, and tests
│   └── tests/        # unittest suite for the tools and helpers
├── .github/          # Workflows, issue and pull-request templates
├── build/            # Ignored: what a build makes (loader binaries, object files)
├── out/              # Ignored: output of tools/build_all.py (do not read; do not reuse)
├── open-xy/          # Ignored: the toolchain helper project (checked out by the maintainer)
├── .planning/        # Planning and codebase maps (this document lives here)
├── AGENTS.md         # Instructions for coding assistants
├── CONTRIBUTING.md   # How to send a change
├── README.md         # Overview and where to start
├── NOTICE.md         # Risk notice (read before installing)
├── THIRD-PARTY.md    # Reused parts and their licences
├── LICENSE           # MIT
└── build.json        # What tools/build_all.py builds, and in what order
```

## Directory Purposes

**`builder/`:**
- Purpose: Everything the install page and its helpers need, and the built files the page puts on a unit.
- Contains: `index.html`, `after.html`, ES modules `*.mjs`, helpers `open-field-helper.ps1` and `open-field-helper.py`, loader binaries `loader-1.7.3-v1.bin` and `loader-1.7.3-v2.bin`, their manifests (`loader-1.7.3-v1.json`, `loader.json`), `base.pack`, `base-pack.json`, validators `validate-*.mjs`, and two licence files (`ferret.LICENSE`, `open-xy.LICENSE`).
- Key files: `builder/index.html`, `builder/install.mjs`, `builder/door.mjs`, `builder/write-manifest.mjs`, `builder/base.pack`.
- Note: `builder/packs.json` is ignored (built from `catalog/` at publication, see `.gitignore`).

**`catalog/`:**
- Purpose: The listing the install page offers.
- Contains: `listing.json` (shared fields), `packs/<id>.json` (one per pack, 60+ files, several with spaces in their names such as `packs/8 tracks.json` and `packs/fx train.json`).
- Key files: `catalog/listing.json`, `catalog/packs/base.json`, `catalog/packs/wink.json`.
- Rule: Add a pack by adding its own file only. Do not edit another pack's file in the same change.

**`docs/`:**
- Purpose: Human-facing documentation. Also holds two generated pages.
- Contains: Guide (`guide.md`), checks (`checking.md`), build (`build.md`), catalog (`catalog.md`), first pack (`first-pack.md`), base (`base.md`), packs (`packs.md`), methods (`methods.md`), the base levels (`level-4.md` to `level-10.md`), layers (`layers.md`), held page (`held-page.md`), sample (`sample.md`), and two generated pages: `changes.md` and `firmware-interfaces.md`.
- Key files: `docs/base.md`, `docs/build.md`, `docs/methods.md`, `docs/first-pack.md`.
- Generated: `docs/changes.md` (from `profiles/op1f-1.7.3-n2.json`), `docs/firmware-interfaces.md` (from `profiles/op1f-1.7.3-interfaces.json` and sources). Do not edit by hand.

**`examples/`:**
- Purpose: Small packs, each a model for one level of the base.
- Contains: One folder per example: `<name>.cpp` (code), `<name>_card.s` (generated card), `recipe.json` (build recipe), `README.md`, and optional `<name>_pictures.s`, `*.svg.make`, `*.json` (profile or tuning data).
- Key files: `examples/wink/` (level 1), `examples/yoyo/` (level 1), `examples/list/` (level 3), `examples/sketch/` (level 3), `examples/echo/` (level 8), `examples/dub/` (level 8), `examples/crush/` (level 6), `examples/ping/` (level 10), `examples/pluck/` (level 9), `examples/fold/` (level 9), `examples/trampolines/` (firmware places).
- Generated: `examples/*/*_card.s`, `examples/*/*_pictures.s`, `examples/trampolines/trampolines_table.s`. Do not edit by hand.

**`hooks/`:**
- Purpose: Git hook.
- Contains: `hooks/pre-commit`. Switch on with `git config core.hooksPath hooks` (see `docs/checking.md`).

**`linker/`:**
- Purpose: Link scripts for the target.
- Contains: `op1f-1.7.3-base.ld` (loader N1), `op1f-1.7.3-base-n2.ld` (loader N2), `op1f-1.7.3-pack.ld` (packs).
- Used by: `tools/module_build.py` and `tools/build_all.py` via `build.json`.

**`module/`:**
- Purpose: The sources of the loader and of the base, and the headers a pack includes. C++, assembly for the Blackfin processor, and headers.
- Contains: About 70 files. Naming: `build_<step>_<topic>.<ext>`, where `<step>` is the development step (`j`, `k`, `l`, `m`, `n`, `p`, `q`, `r1` to `r20`). `build_m4_loader.cpp` and `build_n2_loader.cpp` are the loader's roots. `build_r6d_base.h` and `build_r6e_card.h` are the current interface headers for levels 8 to 10 and layers.
- Key files: `module/build_m1_card.h`, `module/build_r1_card.h`, `module/build_r5_card.h`, `module/build_r6_card.h`, `module/build_r6e_card.h` (interface chain); `module/build_r6d_effects.cpp`, `module/build_r6d_engines.cpp` (levels 8 and 9); `module/build_r11_layers.s`, `module/build_r11_lfos.cpp` (layers); `module/build_r2_disk.cpp`, `module/build_r10_logs.cpp` (disk and logs); `module/build_r17_sample.*` (sample memory); `module/m2_measure.s`, `module/build_r2_measure.cpp` (measure helpers).
- Naming rule: A new file takes the next step number and keeps the header chain. Older headers are not changed in meaning: a new level adds a header that includes the one before.
- Generated: `module/*_table.s` (from profiles, by `tools/table_build.py`), `module/*_pictures.s` (from pack recipes by `tools/pack_build.py pictures`), `module/build_r6d_base_release.s` (by `tools/pack_build.py release`).

**`packs/`:**
- Purpose: The recipe of the base and what it is held to.
- Contains: `base.json` (recipe: version, sources, release, interface), `built.json` (kept size and SHA-256 of each built file).
- Rule: Do not edit `built.json` by hand. Renew with `python -I tools/build_all.py --out <new folder> --update`.

**`pictures/`:**
- Purpose: Instructions by which the unit draws the base's screens.
- Contains: `pictures/base/away.svg.make`, `pictures/base/blank.svg.make`, `pictures/base/door.svg.make`.
- Note: These are instructions, not pictures of the device.

**`profiles/`:**
- Purpose: Where the firmware is changed: addresses, lengths, and checksums for each named place.
- Contains: `op1f-1.7.3.json` (base and loader N1), `op1f-1.7.3-n2.json` (loader N2; also the source of `docs/changes.md`), `op1f-1.7.3-interfaces.json` (types of the firmware's functions used by our code).
- Rule: Profiles hold no bytes of the firmware. The checksums are made by `tools/place_sum.py`.

**`tools/`:**
- Purpose: Everything run from the command line.
- Contains: 28 Python files. Build: `build_all.py`, `module_build.py`, `pack_build.py`, `table_build.py`, `change_list.py`, `interfaces.py`, `picture_make.py`, `picture_map.py`, `picture_take.py`, `picture_delta.py`, `picture_provenance.py`, `picture_map.py`. Checks: `publish_check.py`, `commit_check.py`, `catalog_check.py`, `stub_calls.py`, `place_sum.py`. Reading a firmware file (maintainer only): `ldr_inspect.py`, `ldr_dump_records.py`, `ldr_xref.py`, `ldrmem.py`, `bfin_callers.py`, `bfin_sweep.py`, `stock_search.py`, `os_port.py`. Generic: `module_build.py`.
- Tests: `tools/tests/` (unittest discovery: `python -I -m unittest discover -s tools/tests`).
- Key files: `tools/build_all.py`, `tools/publish_check.py`, `tools/pack_build.py`.

**`.github/`:**
- Purpose: Continuous checks and page publishing.
- Contains: `workflows/checks.yml` (build and tests on Windows), `workflows/helper.yml` (helper checks on Linux and macOS), `workflows/listing.yml` (checks a pull request that changes `catalog/`), `workflows/pages.yml` (publishes `builder/` on the host's pages), `ISSUE_TEMPLATE/unit-report.yml`, `pull_request_template.md`.

## Key File Locations

**Entry Points:**
- `module/build_m4_loader.cpp`: Loader N1 root.
- `module/build_n2_loader.cpp`: Loader N2 root.
- `tools/build_all.py`: Build root.
- `builder/index.html`: Install page root.
- `hooks/pre-commit`: Check before a commit.

**Configuration:**
- `build.json`: What is built, in what order, with which profile.
- `packs/base.json`: Base recipe and version.
- `builder/loader.json`, `builder/loader-1.7.3-v1.json`: Loader manifests for the builder.
- `profiles/op1f-1.7.3*.json`: Firmware places.
- `.gitattributes`: Line-ending rules.

**Core Logic:**
- `module/build_r6d_effects.cpp`, `module/build_r6d_engines.cpp`, `module/build_r6b_paint.cpp`: Pack-facing features at levels 8, 9, and 4 to 6.
- `builder/install.mjs`, `builder/patch.mjs`, `builder/door.mjs`: Install plan, firmware file build, device door.

**Testing:**
- `tools/tests/test_tree.py`: Repository tree rules.
- `tools/tests/test_publish_check.py`: Firmware check.
- `tools/tests/test_catalog.py`: Listing rules.
- `tools/tests/test_picture_make.py`: Picture instructions.
- `tools/tests/test_linux_helper.py`, `tools/tests/test_linux_helper_usb.py`: Linux helper.
- `builder/validate-*.mjs`: Install page checks, run with `node`.

**Documentation:**
- `README.md`: Overview.
- `AGENTS.md`: Rules for assistants.
- `CONTRIBUTING.md`: Rules for changes.
- `docs/`: See above.

## Naming Conventions

**Files:**
- Module sources: `build_<step>_<topic>.<ext>` (for example `module/build_r6d_effects.cpp`). Step letters and numbers mark the order of development. A higher number is newer.
- Pack folder files: `examples/<name>/<name>.cpp`, `<name>_card.s`, `<name>_pictures.s`, `recipe.json`, `README.md`.
- Generated files: a suffix names their source: `*_card.s`, `*_pictures.s`, `*_table.s`, `*.svg.make`.
- Builder versions: `loader-<os>-v<N>.bin` plus `loader-<os>-v<N>.json`. Version names are never reused.
- Docs: lowercase with hyphens for levels and topics (`level-8.md`, `first-pack.md`). Root docs are uppercase (`README.md`, `AGENTS.md`).
- Catalog: `catalog/packs/<id>.json`, where `<id>` is the pack's own lowercase name. It may contain spaces (`8 tracks`).
- Tools: `snake_case.py` with a verb or noun for the job (`build_all.py`, `catalog_check.py`, `place_sum.py`).

**Directories:**
- Lowercase, short, one word: `builder`, `catalog`, `docs`, `examples`, `module`, `packs`, `pictures`, `profiles`, `tools`.

**Identifiers in code:**
- Base and loader names use the prefix `op1f_` (for example `op1f_param_get`, `op1f_layer_start`, `op1f_loader_2`).
- Constants use uppercase with the same prefix (`OP1F_BAD_NAME`, `OP1F_LAYER_PAGE_OWN`, `OP1F_LFOS_MOST`).

## Where to Add New Code

**A new pack (feature, model):**
- Model example: `examples/<name>/`, with `<name>.cpp`, `recipe.json`, `README.md`, and generated `<name>_card.s`.
- Real feature: a repository of its own. Offer it through a new file `catalog/packs/<id>.json` by pull request (see `docs/catalog.md`).
- Tests: none in this repository for a pack. Check it with `tools/pack_build.py check` and `tools/build_all.py`.

**A new example that changes firmware places:**
- Follow `examples/trampolines/`: its own `profile.json`, its own `*_table.s` made by `tools/table_build.py`.

**A new level or base feature:**
- Source: a new `module/build_r<step>_<topic>.cpp` or `.s` file with the next step number.
- Header: a new `module/build_r<step>_card.h` that includes the header before it. Do not change an older header's meaning.
- Recipe: bump `version` in `packs/base.json`, add the new source to `sources`, rebuild.
- Documentation: a new level page in `docs/` or a section of `docs/base.md`.
- See `docs/base.md`, "A change to the base".

**A change to the loader:**
- Source: `module/build_m4_loader.cpp` (N1) or `module/build_n2_loader.cpp` (N2) and their disk units.
- Build: a new loader file in `builder/`, under a new version name. The manifest is written with `builder/write-manifest.mjs`. Do not make it the default without the maintainer's step (`--current`).
- See `docs/build.md`, "A change to the loader".

**A new firmware place (address, checksum):**
- Profile: a new line in the relevant `profiles/op1f-1.7.3*.json`. Compute the checksum with `tools/place_sum.py`.
- Docs: refresh `docs/changes.md` and `docs/firmware-interfaces.md` with the tools named in `AGENTS.md`.
- Method: record how it was found in `docs/methods.md`.

**A new tool:**
- Location: `tools/<name>.py`, standard library only, run with `python -I tools/<name>.py`.
- Tests: `tools/tests/test_<name>.py`.

**A new page or install-page feature:**
- Location: `builder/`. Add its check as `builder/validate-<name>.mjs` if needed.
- Also list it in `builder/README.md`.

**A new catalog entry:**
- Location: `catalog/packs/<id>.json` only. Do not change `catalog/listing.json` unless the shared fields change.
- Check: `python -I tools/catalog_check.py`.

**Utilities:**
- Shared helpers for the tools: keep in `tools/` and import with `-I` from the repository root.
- Shared helpers for the base: a header in `module/`, not a copy in a pack.

## Special Directories

**`out/`:**
- Purpose: Output of `tools/build_all.py` (a new or empty folder each run).
- Generated: Yes.
- Committed: No (ignored by `.gitignore`).
- Note: Do not read it for this map. Do not reuse it for another build.

**`build/`:**
- Purpose: Intermediate and final loader binaries and object files.
- Generated: Yes.
- Committed: No (ignored).

**`open-xy/`:**
- Purpose: Helper project for the Blackfin toolchain (`tooling/formats.py` and a helper header).
- Generated: No (cloned by the maintainer, see `docs/build.md`).
- Committed: No (ignored).

**`.planning/`:**
- Purpose: Planning and codebase maps made by GSD tools.
- Generated: Yes.
- Committed: Not decided by this map.

**`builder/__pycache__/`:**
- Purpose: Python bytecode from a local run.
- Generated: Yes.
- Committed: No (ignored by `__pycache__/`).

---

*Structure analysis: 2026-11-26*
