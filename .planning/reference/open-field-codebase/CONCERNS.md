---
last_mapped_commit: 81e2b03ee4aac0977d1845812e226ca73068c0bc
last_mapped_at: 2026-11-26
---
# Codebase Concerns

**Analysis Date:** 2026-11-26

## Tech Debt

**Very large single-file tools:**
- Issue: The pack build tool and the Mac/Linux helper are each one file of several thousand lines. Many concerns (parsing, placement, checks, output) sit in one place.
- Files: `tools/pack_build.py` (about 3400 lines), `builder/open-field-helper.py` (about 2480 lines), `tools/publish_check.py` (about 1085 lines), `builder/door.mjs` (about 1600 lines), `builder/validate-door.mjs` (about 820 lines)
- Impact: Hard to review. A change in one part can break another part without a test that shows it. Reviewers must read a lot to judge a small edit.
- Fix approach: Split by job, for example the build steps, the record and table writers, and the check rules. Keep each split file under a few hundred lines. Add tests for each new file before moving code.

**Two loader files kept side by side:**
- Issue: Both `builder/loader-1.7.3-v1.bin` and `builder/loader-1.7.3-v2.bin` are kept, with a manifest for each (`builder/loader-1.7.3-v1.json`, `builder/loader.json`). `packs/built.json` also lists both, plus copies under other names (`loader.bin`, `loader_2.bin`).
- Files: `builder/loader-1.7.3-v1.bin`, `builder/loader-1.7.3-v2.bin`, `builder/loader.json`, `builder/loader-1.7.3-v1.json`, `packs/built.json`
- Impact: The old version stays as a fallback choice on the install page. Two names for one file make it easy to change the wrong copy. The rule "never write over a version that is there" is written in `AGENTS.md` and `docs/build.md`, but no tool blocks a rewrite of a kept file.
- Fix approach: Have `builder/write-manifest.mjs` refuse to overwrite an existing version name. Drop the duplicate names from `packs/built.json` if the build does not need them.

**Duplicate version kept in the install's base pack:**
- Issue: `builder/base.pack` is a built file kept in git, and a second copy is built into `out/` by `tools/build_all.py`. The build checks the two against `packs/built.json`. Any edit to `packs/base.json` needs a new `version` and a manual `--update` run.
- Files: `builder/base.pack`, `packs/base.json`, `packs/built.json`, `tools/build_all.py`
- Impact: A forgotten `--update` run, or an update made on one computer only, fails the build check.
- Fix approach: Keep the update step in one script that changes the recipe, the kept file and the kept values together. Add a test that fails when `builder/base.pack` and `packs/built.json` disagree.

**Pinned toolchain fetched at build time:**
- Issue: The build needs an external checkout of `open-xy` at a fixed commit, then runs its `toolchain fetch` step. The fetched compiler is not checked against a hash in this repository.
- Files: `.github/workflows/checks.yml`, `docs/build.md`, `tools/build_all.py`
- Impact: The build depends on a second project and on a download. If that project moves or changes, the results change. The compiler is pinned by commit only.
- Fix approach: Record a SHA-256 for the fetched toolchain archive in the repository and check it before use. Keep the commit pin.

**Notes on what is not yet done:**
- Issue: `builder/README.md` says a Mac or Linux page could do the USB work itself, but that is not built. Only the helper scripts do the file work.
- Files: `builder/README.md`
- Impact: Two helpers (`builder/open-field-helper.ps1` and `builder/open-field-helper.py`) must stay in step. Their tests live in separate files (`tools/tests/test_linux_helper.py`, `tools/tests/test_linux_helper_usb.py`).
- Fix approach: Keep a shared list of expected behaviour, and run the same test cases against both helpers where possible.

## Known Bugs

No open bug list is kept in the repository. The `grep` search for `TODO`, `FIXME`, `XXX` and `HACK` found no markers in the tracked files.

**Helper depends on one unit's own report:**
- Symptoms: The Mac and Linux helper needs libusb and a udev rule on Linux (`builder/open-field-helper.py`). Without them it stops with a message.
- Files: `builder/open-field-helper.py`, `builder/open-field-helper.ps1`
- Trigger: A computer without libusb or the rule.
- Workaround: The helper's own messages say what to install. See `builder/README.md`.

## Security Considerations

**Third-party pack code runs on the unit:**
- Risk: Packs from other repositories are downloaded and copied onto a unit by the install page. Their code runs at every start.
- Files: `builder/catalog.mjs`, `builder/packs-live.mjs`, `builder/install.mjs`, `docs/catalog.md`
- Current mitigation: A pinned entry holds the file to a commit and a SHA-256 (`docs/catalog.md`). The maintainer reads the source before the pull request is merged. The page refuses a file that does not match.
- Recommendations: Document the review limit clearly on the install page. A followed entry (one that follows a branch) takes new commits without a pull request. Its later code is not read by the maintainer before it is offered. Consider a step that shows the owner the commit id before a followed pack goes on a unit.

**Followed branches change without review:**
- Risk: An entry that follows a branch (`"follow": "main"` in `docs/catalog.md`) can change its file after the maintainer's review. The install page downloads the file from the branch's head when the page opens.
- Files: `builder/catalog.mjs`, `builder/packs-live.mjs`, `catalog/packs/*.json` (entries with `follow`), `docs/catalog.md` ("Following a branch")
- Current mitigation: The page checks the name, the firmware, a minimum version and the needs of the file against its entry. The page's log names a refused file.
- Recommendations: Have the owner's tick show the commit it took. Keep a record of the taken commit so that a later change is visible.

**Downloads from GitHub at run time:**
- Risk: The install page downloads listing files and pack files from `raw.githubusercontent.com` (`builder/catalog.mjs`, constant `RAW`). The page's own helper line fetches the helper script from the host's address.
- Files: `builder/catalog.mjs`, `builder/index.html`, `builder/README.md`
- Current mitigation: Each pinned file is held to its SHA-256 and size. The page downloads only from that one site.
- Recommendations: Keep the single-site rule. Make sure the helper script line the page shows is checked against the published helper's hash when it is served.

**Helper runs a shell command line from the page:**
- Risk: The page gives the owner a one-line command (`curl ... | python3 -I -` or `irm ... | iex`) that runs the helper straight from a web address. The helper then works on the unit's disk.
- Files: `builder/README.md`, `builder/open-field-helper.py`, `builder/open-field-helper.ps1`, `builder/index.html`
- Current mitigation: The helper checks a mark in the chosen folder before it writes. It only works on the unit's bootloader disk, and it reads every copy back. The helper prints what it will do.
- Recommendations: Publish a checksum next to the one-line command so an owner can compare it. Keep the helper's own check of the bootloader drive (`bootloader_drive` in `builder/open-field-helper.py`) and its tests in `tools/tests/test_linux_helper_usb.py`.

**Writes to the unit:**
- Risk: The helper and the install page write files to the unit's disk. A wrong write can leave a unit unable to start. The bootloader is outside the scope of this project, and a bad step there is not easy to undo.
- Files: `builder/open-field-helper.py`, `builder/install.mjs`, `builder/placement.mjs`, `builder/validate-install.mjs`
- Current mitigation: The plan is checked before any write. The helper reads each file back after writing and compares it. `AGENTS.md` forbids a change to a unit without its owner.
- Recommendations: Keep the read-back check for every new write path. A test that changes a unit must stay out of CI, which has no unit.

**Privacy in issue reports:**
- Risk: A report from an owner could include a serial number or a path of the owner's computer.
- Files: `.github/ISSUE_TEMPLATE/unit-report.yml`, `docs/checking.md`
- Current mitigation: The issue template says not to attach logs, firmware or unit copies. The check before a commit (`tools/publish_check.py`) covers files in the repository, not issue text.
- Recommendations: Add a line in the template that asks the owner to remove serial numbers and computer paths.

**Check before a commit depends on the maintainer's own firmware:**
- Risk: The full check for firmware bytes, texts and pictures (`tools/publish_check.py` with `--strict`) needs the maintainer's own records. A host or a second contributor cannot run it. In CI only the `--forms-only` part runs (`.github/workflows/checks.yml`).
- Files: `hooks/pre-commit`, `tools/commit_check.py`, `tools/publish_check.py`, `.github/workflows/checks.yml`, `docs/checking.md`
- Current mitigation: The hook refuses a commit when the check is not set up. Without the settings, every commit is refused. Each run leaves a line in `.git/open-field-check.log`.
- Recommendations: Keep the hook on for the maintainer. Accept a pull request only after its author says the check was run, or run the check in a private step. Note that `docs/checking.md` says the forms-only check is only a second net.

## Performance Bottlenecks

**Full build is slow and needs a toolchain:**
- Problem: `python -I tools/build_all.py` builds every pack, both loaders and `base.pack`. It needs the compiler, so it only runs on a computer that has it.
- Files: `tools/build_all.py`, `tools/pack_build.py`, `tools/module_build.py`
- Cause: One build runs every recipe in order, and each call to the compiler is a separate process.
- Improvement path: Cache outputs by the hash of each input. Build only the changed recipes on a second run.

**Large catalog check:**
- Problem: `tools/catalog_check.py` and `tools/tests/test_catalog.py` (about 1460 lines) download and hash every listed pack file.
- Files: `tools/catalog_check.py`, `tools/tests/test_catalog.py`, `.github/workflows/listing.yml`
- Cause: The check reads each file over the network at its commit.
- Improvement path: Cache downloads by commit id. Skip the files that did not change in a pull request.

## Fragile Areas

**Loader and the base depend on fixed addresses in the firmware:**
- Files: `profiles/op1f-1.7.3.json`, `profiles/op1f-1.7.3-n2.json`, `profiles/op1f-1.7.3-interfaces.json`, `module/build_r6d_base_table.s`, `module/build_j_boot.s`, `linker/op1f-1.7.3-base.ld`, `linker/op1f-1.7.3-base-n2.ld`, `linker/op1f-1.7.3-pack.ld`
- Why fragile: Every place is an address and a checksum for OS 1.7.3 only. A new firmware version breaks all of them at once. `AGENTS.md` says a wrong address does no harm if its checksum is right, but a wrong type for a called function is a crash.
- Safe modification: Make a new profile. Check each place with `tools/place_sum.py`. Read a caller before binding a function. Test the change on a unit before the owner installs it.
- Test coverage: The places are checked only when the owner's own firmware is at hand (`tools/tests/test_tree.py`, which skips otherwise).

**Generated tables and pictures are edited by hand:**
- Files: `module/*_table.s`, `examples/*/*_table.s`, `examples/*/*_pictures.s`, `module/build_r6d_base_pictures.s`, `docs/changes.md`, `docs/firmware-interfaces.md`
- Why fragile: `AGENTS.md` says these come from a source file and a tool. A hand edit is lost on the next run, and the next check may flag it.
- Safe modification: Change the profile or the recipe, then run the tool named in `AGENTS.md`'s table of made files.
- Test coverage: `tools/tests/test_tree.py` checks that the tables match their profile when the toolchain is present.

**Hand-written assembly and call rules:**
- Files: `module/*.s`, `examples/trampolines/trampolines.s`, `examples/*/*_card.s`, `tools/stub_calls.py`
- Why fragile: Each call must keep twelve free bytes on the stack and keep the return register. A missed rule corrupts the caller without an error.
- Safe modification: Run `tools/stub_calls.py` after every change to assembly.
- Test coverage: `tools/stub_calls.py` is not covered by a unit test in `tools/tests/`.

**Audio thread and frame function limits:**
- Files: `examples/*/*.cpp`, `module/build_r5_effects.s`, `module/build_r6_engines.s`, `module/build_r6d_engines.cpp`, `module/build_r5_input.s`
- Why fragile: Code on the audio thread may not log, allocate, open a file or wait. A frame function must return quickly. These limits are not checked by any tool in the repository.
- Safe modification: Keep each new function short and free of library calls. Review every new call against `AGENTS.md`.
- Test coverage: None for these rules.

**Single-file helpers with duplicated logic:**
- Files: `builder/open-field-helper.ps1`, `builder/open-field-helper.py`, `builder/placement.mjs`, `builder/install.mjs`, `builder/validate-install.mjs`
- Why fragile: The two helpers do the same work in two languages. A fix made in one may not reach the other.
- Safe modification: Change both helpers and run both test files (`tools/tests/test_linux_helper.py` and `tools/tests/test_linux_helper_usb.py`).
- Test coverage: The Windows helper has no test file of its own in `tools/tests/`. It is covered only by `builder/validate-install.mjs --play` (see `builder/README.md`). CI runs `validate-install.mjs` on Windows, but that does not exercise the helper's file work.

## Scaling Limits

**One maintainer:**
- Current capacity: `CONTRIBUTING.md` says the project is looked after by one person in spare time.
- Limit: Reviews, unit tests on real hardware and firmware checks all wait on that one person.
- Scaling path: Write down the steps for a second person to run the firmware check (`docs/checking.md`). Accept more contributors for pages and packs first, which need no firmware.

**Listing size:**
- Current capacity: One file per pack under `catalog/packs/` (about 80 files). `catalog/listing.json` holds the shared part.
- Limit: The install page reads every entry when it opens. A followed entry is downloaded each time the page opens.
- Scaling path: Cache each downloaded file by commit. Add paging to the install page when the count grows.

**Unit storage:**
- Current capacity: The loader's pack room is a fixed size set in the loader's manifest (`builder/loader.json`, field `reserve.pack_room`).
- Limit: Packs that together exceed the room cannot be added. The install page and the placement step (`builder/placement.mjs`) decide this.
- Scaling path: Show the owner the room used and left before a plan is written.

## Dependencies at Risk

**open-xy (external compiler and helper):**
- Risk: The build and the helpers depend on `etcetc000/open-xy` (`.github/workflows/checks.yml`, `docs/build.md`). Parts of `builder/ldr.mjs` and `builder/ferret.mjs` derive from it and from Ferret (`builder/ferret.LICENSE`, `builder/open-xy.LICENSE`).
- Impact: If the project disappears or changes its layout, the build and the loader's file cannot be made again.
- Migration plan: Keep the pinned commit. Copy the needed helper files into `tools/` with their licence notices, and record the copy's hash.

**libusb (Mac and Linux helper):**
- Risk: The helper needs libusb 1.0 from the system (`builder/open-field-helper.py`, `builder/README.md`).
- Impact: A computer without it cannot finish the install on Mac or Linux.
- Migration plan: Keep the helper's message that names the install step. Test on a clean system image.

## Missing Critical Features

**No automated test on a unit:**
- Problem: Nothing in CI can show that a unit still starts. `AGENTS.md` and `CONTRIBUTING.md` say a build that passes does not prove a unit works.
- Blocks: A safe release of a new loader or base without a manual try on a unit.

**No lock on firmware versions in the install page:**
- Problem: The install page's offered loader comes from `builder/loader.json`. The choice of an older loader is a second option in the page, with its own manifest.
- Blocks: A single supported path. Owners on different firmware or loader versions need a separate check each.

## Test Coverage Gaps

**Build steps without tests:**
- What's not tested: `tools/stub_calls.py`, `tools/place_sum.py`, `tools/table_build.py`, `tools/pack_build.py` (its main build paths), `tools/module_build.py`, `tools/change_list.py`, `tools/interfaces.py`. `tools/tests/test_tree.py` only runs some of them, and only when the toolchain or the owner's firmware is present.
- Files: `tools/stub_calls.py`, `tools/place_sum.py`, `tools/table_build.py`, `tools/pack_build.py`, `tools/module_build.py`, `tools/change_list.py`, `tools/interfaces.py`
- Risk: A change to a place's checksum or to a table can pass the forms check and break the build only on a machine with the toolchain.
- Priority: High

**Firmware-reading tools without tests:**
- What's not tested: `tools/ldr_inspect.py`, `tools/ldr_dump_records.py`, `tools/ldr_xref.py`, `tools/ldrmem.py`, `tools/bfin_callers.py`, `tools/bfin_sweep.py`, `tools/picture_take.py`, `tools/picture_map.py`, `tools/picture_provenance.py`, `tools/picture_delta.py`, `tools/stock_search.py`, `tools/os_port.py`
- Files: as listed above
- Risk: A reader bug can give a wrong address or a wrong checksum, which only shows on a unit.
- Priority: Medium

**Windows helper:**
- What's not tested: `builder/open-field-helper.ps1` has no test file under `tools/tests/`. It runs only through `builder/validate-install.mjs --play`, and the checks run on Windows without a unit.
- Files: `builder/open-field-helper.ps1`, `builder/validate-install.mjs`
- Risk: A change to the Windows helper can break the install for Windows owners without a failing check.
- Priority: High

**Install page logic:**
- What's not tested: The page's own code in `builder/index.html` (about 2100 lines) has no test. The `validate-*.mjs` scripts test the logic it calls, not the page itself.
- Files: `builder/index.html`, `builder/validate-install.mjs`, `builder/validate-packs-live.mjs`
- Risk: A change to a page element can break the flow for owners while every check passes.
- Priority: Medium

---

*Concerns audit: 2026-11-26*
