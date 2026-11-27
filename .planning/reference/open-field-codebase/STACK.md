---
last_mapped_commit: 81e2b03ee4aac0977d1845812e226ca73068c0bc
last_mapped_at: 2026-11-26
---
# Technology Stack

**Analysis Date:** 2026-11-26

## Languages

**Primary:**
- Python 3 (standard library only) - all tools in `tools/*.py`, the Mac and Linux helper `builder/open-field-helper.py`, and the tests in `tools/tests/*.py`
- JavaScript (ES modules, `.mjs`) - the install page's logic and the validators: `builder/*.mjs`, for example `builder/install.mjs`, `builder/catalog.mjs`, `builder/packs-live.mjs`, `builder/validate-*.mjs`
- C++ - the loader and the base's sources, compiled for the device: `module/*.cpp`, and the example packs `examples/*/*.cpp`
- Blackfin assembly (`.s`) - hand-written parts of the loader and base: `module/*.s`, `examples/*/*.s`, `examples/*/*_card.s`, `examples/*/*_table.s`
- PowerShell - the Windows helper `builder/open-field-helper.ps1`
- HTML, CSS and inline JavaScript - the install page `builder/index.html` and `builder/after.html`
- Make-style SVG sources - picture sources `pictures/base/*.svg.make` and `examples/*/*.svg.make`
- JSON - recipes, profiles, manifests and the catalog: `packs/base.json`, `profiles/*.json`, `build.json`, `builder/loader.json`, `builder/base-pack.json`, `catalog/packs/*.json`, `catalog/listing.json`
- Shell - the pre-commit hook `hooks/pre-commit`

**Secondary:**
- Markdown - all documentation in `docs/`, `README.md`, `CONTRIBUTING.md`, `AGENTS.md`
- Linker scripts - `linker/op1f-1.7.3-base.ld`, `linker/op1f-1.7.3-base-n2.ld`, `linker/op1f-1.7.3-pack.ld`

## Runtime

**Build and tooling runtime:**
- Python 3. CI uses Python 3.13 (`.github/workflows/checks.yml`, `.github/workflows/listing.yml`, `.github/workflows/pages.yml`). The Mac helper's tests run on Python 3.9, the oldest Python on Apple's command line tools (`.github/workflows/helper.yml`).
- Node 22 (`actions/setup-node` in `.github/workflows/checks.yml` and `.github/workflows/helper.yml`). `docs/build.md` says only "a current Node".
- Every Python tool is run as `python -I <tool>` (isolated mode). Do not add a `requirements.txt`: the project uses no third-party Python packages.

**Browser runtime (install page):**
- Chromium-based browsers are needed for the install page's folder picker (`showDirectoryPicker` in `builder/index.html`).
- Web MIDI (`navigator.requestMIDIAccess`) is used on the install page to talk to the unit.
- `crypto.subtle` is used for SHA-256 checks in the browser.

**Device runtime:**
- Analog Devices Blackfin processor, the OP-1 Field's own. Our code is linked for it with the Blackfin toolchain.
- No library is linked into device code. There is no `malloc`, `memcpy` or `printf` (see `AGENTS.md`, "Code that runs on the unit").

**Package Manager:**
- None for this repository. There is no `package.json`, `requirements.txt`, `pyproject.toml` or lockfile at the top level.
- The external compiler checkout `open-xy/` has its own `package.json` and `package-lock.json`. It is not part of this repository: `.gitignore` leaves out `/open-xy/`.

## Frameworks

**Core:**
- None. The install page is plain HTML and ES modules with no framework: `builder/index.html`.
- The loader is a small piece of C++ and assembly inside the firmware. It has no framework.

**Testing:**
- Python `unittest` - run as `python -I -m unittest discover -s tools/tests`. Test files: `tools/tests/test_catalog.py`, `tools/tests/test_linux_helper.py`, `tools/tests/test_linux_helper_usb.py`, `tools/tests/test_picture_make.py`, `tools/tests/test_publish_check.py`, `tools/tests/test_tree.py`.
- Node scripts as validators, with no test runner: `builder/validate-builder.mjs`, `builder/validate-devmode.mjs`, `builder/validate-install.mjs`, `builder/validate-door.mjs`, `builder/validate-packs-live.mjs`.

**Build/Dev:**
- Blackfin toolchain (`bfin-elf-as`, `bfin-elf-ld`, `bfin-elf-objcopy`, `bfin-elf-objdump`) - fetched through the open-xy checkout. Pinned commit: `f10f6bdc397b2766bb02ee68041687fcc478bdd1` (`.github/workflows/checks.yml`, `docs/build.md`).
- open-xy - an external SDK (MIT licence) that supplies the toolchain fetch command `python open-xy/sdk.py toolchain fetch` and a file `open-xy/tooling/formats.py`. Cloned to `open-xy/` at the top of the repository. Git-ignored.
- `tools/module_build.py` - links the loader from its sources with `linker/*.ld`.
- `tools/pack_build.py` - builds packs and the base from recipes (`packs/base.json`, `examples/*/recipe.json`). Subcommands include `build3`, `pictures`, `card` and `release`.
- `tools/table_build.py` - writes the tables `module/*_table.s` and `examples/*/*_table.s` from profiles.
- `tools/build_all.py` - the one-command build into `out/`. It checks results against `packs/built.json`.
- `tools/picture_make.py` - turns `.svg.make` sources into picture instructions.
- `tools/stub_calls.py` - checks hand-written assembly calls.
- `builder/write-manifest.mjs` - writes the builder's manifests for the loader and the firmware file.
- `builder/build-image.mjs` - writes a firmware image from the owner's own file and the loader's file.

**CI:**
- GitHub Actions: `.github/workflows/checks.yml` (Windows runner, full build and tests), `.github/workflows/helper.yml` (Linux and macOS runners, helper tests), `.github/workflows/listing.yml` (catalog checks on pull requests), `.github/workflows/pages.yml` (publishes the install page).

## Key Dependencies

There are no third-party packages in this repository. The dependencies are the standard library and system components.

**Python standard library modules used:**
- `struct`, `zlib`, `hashlib` (SHA-256 and CRC-32), `subprocess`, `tempfile`, `argparse`, `json`, `re`, `unittest`, `urllib.request` and `urllib.parse` (in `tools/catalog_check.py`), `ctypes` and `ctypes.util` (in `builder/open-field-helper.py`)

**Node built-in modules used:**
- `node:fs`, `node:path`, `node:url`, `node:crypto`, `node:zlib`, `node:child_process`

**System libraries (optional, for the Mac and Linux helper only):**
- `libusb-1.0` - loaded at run time with `ctypes`. The helper looks for `libusb-1.0.so.0` on Linux and for `libusb-1.0.0.dylib` in the Homebrew or MacPorts folders on macOS (`builder/open-field-helper.py`, `LINUX_LIBRARIES` and `MAC_LIBRARIES`). It installs nothing itself. Install hint: `brew install libusb` on a Mac, `sudo apt install libusb-1.0-0` on Debian and Ubuntu.

**Critical external tool:**
- Blackfin toolchain via open-xy at commit `f10f6bd`. Without it, `tools/build_all.py` cannot build. `docs/build.md` says a change is "not built" when the toolchain is missing; do not guess at the result.

**Infrastructure:**
- Git, with `hooks/pre-commit` enabled by `git config core.hooksPath hooks` (see `docs/checking.md`)

## Configuration

**Environment:**
- `OPEN_FIELD_STOCK` names the owner's own firmware file outside the checkout (see `AGENTS.md`). Do not read it or its value. Tools take the same file by a `--stock` argument.
- Git settings in each clone name the owner's own records and pictures (`openfield.stock`, `openfield.display`, see `docs/checking.md`). These are kept outside the repository.
- No `.env` file is tracked. `.gitignore` leaves out `*.ldr`, `*.tfw`, `/firmware/`, `/stock/`, `/build/`, `/out/`, `/out-*/`, `/open-xy/`, `__pycache__/`, `*.pyc`, `*.pack` (except `/builder/base.pack`), `listing.json` (except under `catalog/`), `/downloads/` and `/builder/packs.json`.
- The file `.env` is not referenced by any tracked code. Do not create one in the repository.

**Build:**
- `build.json` - lists the loader sources (`loader`, `loader_2`), the linker scripts, the example recipes, and the output names (`blob`).
- `profiles/op1f-1.7.3.json` - the profile of table entries for OS 1.7.3 (`profile` in `build.json`).
- `profiles/op1f-1.7.3-n2.json` - the profile for loader v2 and the change list (`change_list` in `build.json`).
- `profiles/op1f-1.7.3-interfaces.json` - function signatures for `tools/interfaces.py`.
- `packs/base.json` - the base pack's recipe. `packs/built.json` - the kept sizes and SHA-256 values for the built files.
- `linker/op1f-1.7.3-base.ld`, `linker/op1f-1.7.3-base-n2.ld`, `linker/op1f-1.7.3-pack.ld` - linker scripts.
- `.gitattributes` - git attributes for the repository (file handling rules).
- `builder/loader.json`, `builder/loader-1.7.3-v1.json` - manifests for the loader's files.
- `builder/loader-1.7.3-v1.bin`, `builder/loader-1.7.3-v2.bin` - the loader's binaries, copied into `builder/` by the build. These are built files, not firmware.
- `builder/base.pack` and `builder/base-pack.json` - the base pack copied by the build for the install page.

## Platform Requirements

**Development:**
- Python 3 with the standard library.
- Node 22 or newer for the `builder/*.mjs` validators.
- The Blackfin toolchain from open-xy (commit `f10f6bd`). It is offered for Windows and macOS; the CI build runs on Windows.
- Git, with the `hooks/pre-commit` hook switched on for maintainers. The hook needs the owner's own records outside the repository.
- Optional: libusb-1.0 for the Mac and Linux helper.

**Browser (owners):**
- A Chromium-based browser for the install page (folder picker and Web MIDI). The guide is at `docs/guide.md`.
- The page needs HTTPS or `localhost`, for USB MIDI and folder access (`builder/README.md`).

**Production:**
- GitHub Pages hosts the install page. The workflow `.github/workflows/pages.yml` publishes the folder `builder/` on every successful `checks` run on `main`. The published address is `https://lap0573.github.io/open-field/` (`README.md`).
- The device: the OP-1 Field running OS 1.7.3 (`1.7.3+0`). Every address and checksum in the repository is for that one firmware file. The release for OS 1.7.0 is in git history at commit `b6501e4`.

---

*Stack analysis: 2026-11-26*
