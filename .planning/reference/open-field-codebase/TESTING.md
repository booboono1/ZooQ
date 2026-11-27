---
last_mapped_commit: 81e2b03ee4aac0977d1845812e226ca73068c0bc
last_mapped_at: 2026-11-26
---
<!-- refreshed: 2026-11-26 -->
# Testing Patterns

**Analysis Date:** 2026-11-26

This repository tests its tools, its install page, and its listing. It does not run the unit's code. The code on the unit is tested by a build and by a try on a unit (see the rules in `AGENTS.md`). A passing test on a computer is not proof that a unit works.

## Test Framework

**Runner:**
- Python `unittest` (standard library). No `pytest` config is present.
- Node has no test runner. The browser checks are scripts that print `ok` or `FAIL` lines and exit with 0 or 1: `builder/validate-devmode.mjs`, `builder/validate-builder.mjs`, `builder/validate-install.mjs`, `builder/validate-door.mjs`, `builder/validate-packs-live.mjs`.
- Config: none. The test files are found by `unittest` discovery in `tools/tests/`.

**Assertion Library:**
- `unittest.TestCase` assertions. The most used are `assertEqual` (about 800 uses in `tools/tests/`), `assertIn`, `assertTrue`, `assertFalse`, `assertNotIn`, `assertRaisesRegex`, `assertRegex`, and `assertGreater`.
- Node scripts use plain `if` tests with the local helpers `ok` and `bad`, and `process.exit`.

**Run Commands:**
```bash
python -I -m unittest discover -s tools/tests            # Run all Python tests
python -I -m unittest discover -s tools/tests -p "test_catalog.py"   # Run one test file
python -I -m unittest discover -s tools/tests -p "test_tree.py"      # Run the tree's own checks
python -I tools/build_all.py                             # Build and hold the results to packs/built.json
node builder/validate-devmode.mjs                        # The unit's check over USB MIDI, with a made-up bootloader
node builder/validate-builder.mjs                        # The builder's check, without a firmware file
node builder/validate-install.mjs                        # The install's plan
```

Watch mode: not configured.

Coverage: not configured (see the Coverage section).

Note for the assistant: do not run the build or the tests when the task says not to. The build writes into `out/`. Read the tests instead.

## Test File Organization

**Location:**
- All Python tests are in one folder: `tools/tests/`. They are not next to the code they test.
- The Node validators are beside the code they check, in `builder/`.

**Naming:**
- `tools/tests/test_<tool>.py`, where `<tool>` is the name of the tool file in `tools/`. Examples:
  - `tools/tests/test_catalog.py` checks `tools/catalog_check.py` and `tools/pack_build.py`.
  - `tools/tests/test_publish_check.py` checks `tools/publish_check.py`.
  - `tools/tests/test_tree.py` checks the whole tree (profile, tables, recipes, example packs, pages, manifest, build).
  - `tools/tests/test_picture_make.py` checks `tools/picture_make.py`.
  - `tools/tests/test_linux_helper.py` and `tools/tests/test_linux_helper_usb.py` check `builder/open-field-helper.py`.
- Helper scripts of the Node side are named `validate-<area>.mjs`.

**Structure:**
```
tools/tests/
├── test_catalog.py          # the listing of packs, catalog/, and its check
├── test_linux_helper.py    # the helper for Linux and macOS (file work)
├── test_linux_helper_usb.py # the same helper's USB side (made-up devices)
├── test_picture_make.py
├── test_publish_check.py   # the check that refuses firmware in files
└── test_tree.py            # the repository against itself
```

Counts of `def test_` in each file at the time of this analysis: `test_publish_check.py` 59, `test_linux_helper_usb.py` 112, `test_tree.py` 63, `test_catalog.py` 106, `test_linux_helper.py` 117, `test_picture_make.py` 12.

## Test Structure

**Module header:** every test file starts with a docstring that says:
1. the command to run it,
2. what needs nothing but the tree (runs anywhere),
3. what needs more, and which environment variable or tool supplies it.

Example from `tools/tests/test_catalog.py`:
```python
"""The listing of packs, the folder catalog/ (listing.json and one file a pack, packs/<id>.json), and its check,
tools/catalog_check.py (docs/catalog.md).

  python -I -m unittest discover -s tools/tests -p "test_catalog.py"
...
"""
```

**Suite Organization:**
```python
class TheProfile(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        cls.profile = load(*PROFILE.split("/"))
        cls.places = {place["address"]: place for place in cls.profile["patches"]}

    def test_it_holds_no_byte_of_the_firmware(self):
        """No field for the bytes a place holds, and no long run of hex but the firmware file's SHA-256."""
        ...

    def test_each_place_stands_once_with_an_address_a_length_a_sum_and_words(self):
        ...
```
(from `tools/tests/test_tree.py`)

**Patterns:**
- Test classes are named as a noun or a phrase, often starting with `The` (`TheProfile` in `tools/tests/test_tree.py`). A class groups the checks of one thing.
- Test method names are full sentences in snake_case: `test_it_holds_no_byte_of_the_firmware`, `test_each_place_stands_once_...`. Write the behaviour, not the function name.
- Each test method has a docstring when the behaviour is not obvious from its name.
- Setup for a whole class goes in `setUpClass` (loading a profile once). Setup for each test goes in `setUp`, and temporary folders are removed with `addCleanup` or `tearDown`.
- Temporary files: use `tempfile.mkdtemp()` or `tempfile.TemporaryDirectory()`, and remove them. See `write_files(folder, files)` and `files_of(...)` in `tools/tests/test_catalog.py`.

**Helper factories:** each test file builds its inputs with small helpers rather than fixtures on disk:
- `pack(name=..., version=..., target_os=..., works=..., imports=..., exports=...)` in `tools/tests/test_catalog.py` makes a pack file in memory.
- `entry_for(data, **change)` makes a listed entry that describes a file; the test changes one field with keyword arguments.
- `base_entry(level=3)`, `listing(*entries)`, and `reserved(name, folder=None)` build listings.
- `card_pack(...)` builds a pack file with a card of a chosen level.
- `world(units=..., fields=..., challenge=..., silent=...)` in `builder/validate-devmode.mjs` builds a simulated MIDI environment.

Keep the helper's defaults valid, and change one field per test. This is how the tests show which check failed.

## Skipping Tests

Tests that need something outside the repository are skipped, with a reason that names what is needed:

```python
@unittest.skipUnless(STOCK and os.path.isfile(STOCK), "your own firmware file is needed: set OPEN_FIELD_STOCK to its path")
@unittest.skipUnless(os.path.isdir(TOOLCHAIN), "the toolchain is needed: docs/build.md says how to get it")
@unittest.skipUnless(shutil.which("node"), "node is needed")
@unittest.skipUnless(built_folders(), "no built pack files: tools/build_all.py, or OPEN_FIELD_PACKS")
@unittest.skipUnless(HAVE, "the stock image's records, the stock pictures, the profiles and today's packs are needed")
```

Inside a test, `raise unittest.SkipTest("git is needed")` is used when a tool version check fails (`tools/tests/test_catalog.py`).

Environment variables that a test may read:
- `OPEN_FIELD_STOCK`: the path to the owner's own firmware file. Never put that file in the repository. Tests read it only for checks of places.
- `OPEN_FIELD_PACKS`: folders of built pack files, separated by the system's path separator.

The firmware file is never written into a test, a fixture, or a profile. `tools/tests/test_tree.py` checks this itself: the profile must not hold a `before` or an `after` field, and no long run of hex, except the SHA-256 of the firmware file.

## Mocking

**Framework:** `unittest.mock` is imported in `tools/tests/test_publish_check.py` (`from unittest import mock`). Other test files use fakes written by hand.

**Patterns:**
- Replace a function with a `mock.patch` context manager when a tool would otherwise run a command or read a file.
- For the Node side, a fake MIDI access object is built with the local `world(...)` helper and handed to the session. No real MIDI port is opened (`builder/validate-devmode.mjs`).
- For the helper's USB side, the tests use made-up device answers (`tools/tests/test_linux_helper_usb.py`).

**What to Mock:**
- Serial ports, MIDI ports, USB devices, and the browser's folder access.
- Time, where a test needs a fixed clock.
- The toolchain and the firmware file, when the test checks only the tool's logic.

**What NOT to Mock:**
- Pack file formats. The tests build real pack bytes with `pack_build.make3` (in `tools/tests/test_catalog.py`) so that the check reads what the loader would read.
- The listing's form. A test reads the real `catalog/` folder through `tree_listing()` when it checks this repository.
- The repository's own profile and recipes, in `tools/tests/test_tree.py`.

## Fixtures and Factories

**Test Data:**
- Made-up data only. The test files say so: "Held here, on a small made-up stock image, a made-up stock picture and a made-up profile, so that nothing in this file is the stock firmware's" (`tools/tests/test_publish_check.py`).
- Made-up identifiers: `SIMULATED0001` for a serial number, `COMMIT = "0123456789abcdef..."` for a commit, `REPOSITORY = "https://github.com/someone/some-pack"` for a pack's repository (`tools/tests/test_catalog.py`).
- Bytes made in the test: `bytes(64)` is a body of zeros that changes no place of the firmware.

**Location:**
- Helpers and data are defined at the top of each test file, after the imports.
- Pack files and listings are built in memory or in a temporary folder.
- The real catalog is read from `catalog/` in `tools/tests/test_catalog.py` (through `check.read_listing(check.CATALOG)`).

**Rule for test data:** no firmware bytes, no firmware listing, no picture of the device, and no person's name or path. A test that needs a value from the firmware reads it from the owner's file at run time, through `OPEN_FIELD_STOCK`, and never writes it down.

## Coverage

**Requirements:** none enforced. No coverage tool is configured.

**View Coverage:** not available. To see which tests exist for a tool, search for the tool's name in `tools/tests/`.

## Build as a Test

The build is a check too. `tools/build_all.py` builds into a new folder and compares each file with the size and the SHA-256 in `packs/built.json`. For a change that should not change what a pack does, every line must say `the same`. For a change that should, the pack's `version` in its recipe goes up and the kept values are written with `--update`. See `AGENTS.md`, "Run these before you say a change is done".

The build needs the toolchain in `open-xy/` (`docs/build.md`). Without it, say that the change was not built.

## The Check Before a Commit

`hooks/pre-commit` runs `tools/commit_check.py`, which runs `tools/publish_check.py` on the tree as it would be committed. It needs the owner's firmware file, which is kept outside the repository. Without it, the part that needs no firmware still runs:

```bash
python -I tools/publish_check.py --forms-only docs examples module packs profiles tools
```

Do not skip or change the hook. Do not pass `--no-verify`.

## Continuous Integration

`.github/workflows/checks.yml` runs on every pull request and on pushes to `main`. It runs on `windows-latest` with Python 3.13 and Node 22:

1. `python -I tools/build_all.py`
2. `python -I -m unittest discover -s tools/tests`
3. `node builder/validate-builder.mjs`
4. `node builder/validate-devmode.mjs`
5. `node builder/validate-install.mjs`
6. `python -I tools/publish_check.py --forms-only ...` on the folders and files listed in the workflow.

A green run does not show that a unit works. The check for firmware in files needs the maintainer's own copy of the firmware, which CI never has.

Other workflows: `.github/workflows/listing.yml`, `.github/workflows/pages.yml`, `.github/workflows/helper.yml`. They publish the install page and the listing. They are not test runs.

## Test Types

**Unit tests (Python):**
- The tools' functions are tested with made-up input: pack bytes, listings, small profiles, and fake device answers.
- Tests of the checks include cases that must fail. Example: `tools/tests/test_catalog.py` builds listings that the check must refuse, and tests that it refuses them. Add a failing case for each new rule.

**Integration tests (Python):**
- `tools/tests/test_tree.py` checks the repository against itself: the profile, the tables built from it, the recipes, the example packs, the pages, the manifest, and (when present) the build.
- `tools/tests/test_catalog.py` checks the listing folder and, when the built files are present, the entries that point at them.

**Browser and device logic (Node):**
- `builder/validate-devmode.mjs` runs the unit's check over USB MIDI against a simulated bootloader. It does not touch a real MIDI port.
- `builder/validate-builder.mjs`, `builder/validate-install.mjs`, `builder/validate-door.mjs`, and `builder/validate-packs-live.mjs` check the builder, the install plan, the door's messages, and the packs list against models.

**E2E tests:** not used. The page's glue in `builder/index.html` and the real unit's timing are not tested. A try on a unit is the only check for them (`builder/validate-devmode.mjs` says this in its header).

**Unit code (C and C++):** no unit-test harness. Code for the unit can be compiled for the PC with the `OP1F_HOST` flag, as `examples/wink/wink.cpp` says, for tests this tree does not hold. Checks on the unit's code are done by the build, `tools/stub_calls.py` (calls from hand-written assembly), and a try on a unit.

## Common Patterns

**Async testing (Node):**
The validators use `await` on the session calls and `setTimeout` to simulate the unit's answer after a delay:
```js
if (reply) setTimeout(() => listeners.forEach((fn) => fn({ data: reply, target: input })), 2);
```
(from `builder/validate-devmode.mjs`)

Each check is a small `async` block. Errors from a call are caught and printed with `refused(...)`, then compared with the expected text.

**Error testing (Python):**
Use `assertRaisesRegex` to check the message the tool gives, not only the exception type:
```python
with self.assertRaisesRegex(ValueError, "does not lie in its body"):
    ...
```
Check for a failure by the text of the problem list when the tool collects problems. The check in `tools/catalog_check.py` returns lines, and the test checks that the expected line is in them.

**Exit-code testing:** the command-line tools answer 0, 1, or 2. A test that runs a tool's `main()` checks the returned value. `tools/build_all.py` uses 2 for "could not build".

**Redirecting output:** tests that call a tool's `main()` capture its output with `contextlib.redirect_stdout` (`tools/tests/test_catalog.py` imports it).

**Temporary folders and files:**
```python
def write_files(folder, files):
    for path, data in files.items():
        full = os.path.join(folder, *path.split("/"))
        os.makedirs(os.path.dirname(full), exist_ok=True)
        with open(full, "wb") as f:
            f.write(data)
```
(from `tools/tests/test_catalog.py`). Use a folder from `tempfile` for each test and remove it afterwards.

## Adding a Test

1. Find the test file for the tool you changed in `tools/tests/`. If none exists, create `tools/tests/test_<tool>.py` with the module docstring described above.
2. Build the inputs with a helper at the top of the file. Make them valid, then change one field per test.
3. Name the test as a sentence that says the behaviour: `test_it_refuses_a_folder_named_after_a_firmware_name`.
4. If the test needs a file or a tool outside the repository, use `unittest.skipUnless` with a reason that names it (see "Skipping Tests").
5. Run the test file alone with `-p` while you work, then run the full suite before you say a change is done.

---

*Testing analysis: 2026-11-26*
