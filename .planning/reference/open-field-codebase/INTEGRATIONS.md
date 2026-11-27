---
last_mapped_commit: 81e2b03ee4aac0977d1845812e226ca73068c0bc
last_mapped_at: 2026-11-26
---
# External Integrations

**Analysis Date:** 2026-11-26

## APIs & External Services

**GitHub (raw file downloads):**
- Service: `raw.githubusercontent.com`. Used to download a pack's file from its author's repository at a fixed commit.
- Where: `builder/catalog.mjs` (`RAW`, the only site the install page downloads from) and `tools/catalog_check.py` (`RAW`, `fetch`, with the User-Agent `open-field-catalog-check`).
- SDK/Client: browser `fetch` in `builder/catalog.mjs`; `urllib.request` in `tools/catalog_check.py`.
- Auth: none. The files are public.

**Pack author repositories:**
- Packs are listed in `catalog/packs/<id>.json`. Each entry names an author repository and a path. Examples in the catalog include `https://github.com/LaP0573/open-field-packs`, `https://github.com/midnightops94/open-field-midnight94`, `https://github.com/galfaroth/open-field-veff`, `https://github.com/hasis/field-packs-releases` and `https://github.com/slowmagic222/slowp1`.
- The install page reads only `raw.githubusercontent.com` (`builder/catalog.mjs`, comment and `RAW`), so a pack's file must be reachable there.
- The check `tools/catalog_check.py --fetch` downloads each changed entry at its commit, then compares the file with the entry.
- Auth: none.

**Pack sources (not in this repository):**
- The packs `8 tracks`, `fx train`, `lfo` and `sidechain` are built in `https://github.com/LaP0573/open-field-packs`. Their `build.py` uses this repository's tools and headers (`docs/build.md`, `AGENTS.md`).

**open-xy toolchain:**
- Repository: `https://github.com/etcetc000/open-xy`
- Cloned by hand, or by the CI step in `.github/workflows/checks.yml`, which checks out commit `f10f6bdc397b2766bb02ee68041687fcc478bdd1`.
- Then `python open-xy/sdk.py toolchain fetch` gets the Blackfin toolchain. The CI caches the folder `open-xy/` with the key `open-xy-f10f6bdc397b2766bb02ee68041687fcc478bdd1-<runner OS>`.
- Auth: none.

**Homebrew (optional, owners on a Mac):**
- `https://brew.sh` is linked in the helper's messages (`builder/open-field-helper.py`) for the install of libusb-1.0. The helper does not call Homebrew itself.

**Maker's services:**
- None. The project does not call the OP-1 maker's services. `AGENTS.md` forbids using or asking for the maker's keys.

**AI or payment services:**
- Not detected.

## Device Connection (the unit)

**USB MIDI from the install page:**
- Browser Web MIDI: `navigator.requestMIDIAccess` in `builder/index.html`.
- The page uses it to talk to the unit's bootloader and developer mode. `builder/validate-devmode.mjs` checks this against a made-up bootloader, not a real unit.

**USB disk (MTP) from the Mac and Linux helper:**
- `builder/open-field-helper.py` reads and writes the unit's disk over MTP (Media Transfer Protocol) through `libusb-1.0`, loaded with `ctypes`.
- It changes a unit only when the USB product id is in its list `KNOWN_PRODUCTS` (`0x0102`). With another id it only reads.
- Tests use a stand-in for libusb: `tools/tests/test_linux_helper_usb.py`.

**USB disk from the Windows helper:**
- `builder/open-field-helper.ps1` uses the Windows portable-device shell for the unit (shown as "OP-1" in bootloader drive mode).

**Folder bridge (page and helper):**
- The install page and the helper share one folder on the owner's computer. The page writes its files into it, and the helper reads and writes them.
- Browser folder access: `showDirectoryPicker` in `builder/index.html`. Browser storage keeps the folder between visits.
- Folder files: `page.json` (a random mark), `base.pack`, the new firmware file, the plan, and a `replaced` folder for old `base.pack` copies. Named in `builder/README.md`.
- Nothing is uploaded. `builder/README.md` says the page runs in the browser on the owner's own files.

## Data Storage

**Databases:**
- Not detected. No database client, ORM or database file is used.

**File Storage:**
- Local filesystem only.
- Owner's firmware file, loader file, manifests and logs stay on the owner's computer, outside this repository (`AGENTS.md`, "Where the firmware lives").
- The unit's disk is written through the helpers only (see above).

**Caching:**
- Browser storage for the chosen folder (`builder/README.md`).
- GitHub Actions cache for the open-xy checkout (`.github/workflows/checks.yml`, `actions/cache@v4`).

## Authentication & Identity

**Auth Provider:**
- None. No user accounts or login. The GitHub pages and CI need no secret.

**Credentials:**
- No token, password or key is read by any tracked file. The CI workflows set `permissions: contents: read` (and `pages: write`, `id-token: write` for the Pages deploy only in `.github/workflows/pages.yml`).
- The Pages deploy uses GitHub's OIDC token (`id-token: write`) through `actions/deploy-pages@v4`. No secret is stored in the repository.

## Monitoring & Observability

**Error Tracking:**
- None.

**Logs:**
- The install page keeps a log at the bottom of the page (`builder/README.md`).
- The helper writes its lines to the terminal and into the working folder.
- The unit's own log files are copied to the working folder by the helper. They are private: never commit them (`.gitignore`, `listing.json` rule; `AGENTS.md`).

## CI/CD & Deployment

**Hosting:**
- GitHub Pages. The install page, folder `builder/`, is published at `https://lap0573.github.io/open-field/` (`README.md`, `.github/workflows/pages.yml`).

**CI Pipeline (GitHub Actions):**
- `.github/workflows/checks.yml` - runs on pull requests and on pushes to `main`. Runner: `windows-latest`. Steps: build with `tools/build_all.py`, unit tests, `builder/validate-builder.mjs`, `builder/validate-devmode.mjs`, `builder/validate-install.mjs`, and the part of the publication check that needs no firmware.
- `.github/workflows/helper.yml` - runs the helper tests on `ubuntu-latest` and `macos-latest`.
- `.github/workflows/listing.yml` - runs on pull requests that touch `catalog/**`. Runner: `ubuntu-latest`. Runs `tools/catalog_check.py --before ... --fetch`.
- `.github/workflows/pages.yml` - runs after a successful `checks` run on `main`, or by hand. Joins `catalog/` into `builder/packs.json`, uploads `builder/` and deploys it.
- Tooling: `actions/checkout@v4`, `actions/setup-python@v5`, `actions/setup-node@v4`, `actions/cache@v4`, `actions/configure-pages@v5`, `actions/upload-pages-artifact@v3`, `actions/deploy-pages@v4`.

**Local hook:**
- `hooks/pre-commit` runs `tools/commit_check.py` before every commit once enabled with `git config core.hooksPath hooks`. It uses the owner's own records outside the repository (`docs/checking.md`). Do not bypass it with `--no-verify`.

## Environment Configuration

**Required env vars:**
- None are required by tracked code.
- `OPEN_FIELD_STOCK` is named in `AGENTS.md` as the variable that names the owner's firmware file. Do not read its value into any document.

**Settings in the clone:**
- Git config keys `openfield.stock` and `openfield.display` point to the owner's records and pictures outside the repository (`docs/checking.md`). These are not in the repository.

**Secrets location:**
- None in the repository. The owner's firmware file and records are kept outside the checkout.

## Webhooks & Callbacks

**Incoming:**
- None. No server or endpoint is in the repository.

**Outgoing:**
- None from the code. The install page and `tools/catalog_check.py` make only read requests to `raw.githubusercontent.com`.

---

*Integration audit: 2026-11-26*
