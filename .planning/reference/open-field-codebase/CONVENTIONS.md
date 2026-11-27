---
last_mapped_commit: 81e2b03ee4aac0977d1845812e226ca73068c0bc
last_mapped_at: 2026-11-26
---
# Coding Conventions

**Analysis Date:** 2026-11-26

This repository holds four kinds of code: Python tools (`tools/`), Node ES modules for the install page (`builder/*.mjs`), C++ and assembly for the code that runs on the unit (`module/`, `examples/*/`), and the JSON files that describe packs and places (`packs/`, `profiles/`, `catalog/`, `examples/*/recipe.json`). Each kind has its own style. There is no linter, formatter, or type checker configured in the repository. Style is kept by hand and by the tests.

## Naming Patterns

**Python files (`tools/*.py`):**
- Lowercase with underscores: `tools/build_all.py`, `tools/pack_build.py`, `tools/catalog_check.py`.
- Test files: `tools/tests/test_<tool>.py` (for example `tools/tests/test_catalog.py`, `tools/tests/test_publish_check.py`).
- Functions and variables: `snake_case` (`from_root`, `run`, `compile_sources` in `tools/module_build.py`).
- Module-level constants: `UPPER_SNAKE_CASE` (`ROOT`, `KEPT`, `PLAN`, `TOOLCHAIN`, `CXX_FLAGS` in `tools/build_all.py` and `tools/module_build.py`).
- Private helpers have no special prefix. A name that is used only in one file is written as a plain function.

**JavaScript files (`builder/*.mjs`):**
- Lowercase with hyphens or single words: `builder/install.mjs`, `builder/packs-live.mjs`, `builder/validate-devmode.mjs`.
- Exported constants: `UPPER_SNAKE_CASE`, often frozen (`NAMES`, `PACK_FOLDER`, `BASE_PACK` in `builder/install.mjs`; `STATE`, `ACTION` in `builder/packs-live.mjs` use `Object.freeze`).
- Functions: `camelCase` (`normalRow`, `analyzeListing`, `recommendPad`).
- Use semicolons at the end of statements.
- Modules import with the `node:` prefix for built-ins (`import { createHash } from "node:crypto";` in `builder/validate-devmode.mjs`).
- Relative imports name the file with its extension: `import { analyzeListing } from "./placement.mjs";`.

**C and C++ (`module/`, `examples/*/`):**
- Source files are named after the build step and the feature: `module/build_r5_memory.cpp`, `module/build_r6d_base.h`, `examples/wink/wink.cpp`, `examples/wink/wink_card.s`.
- Public firmware-facing names carry the `op1f_` prefix: `op1f_screen`, `op1f_node`, `op1f_show`, `op1f_log`, `op1f_level_5`, `op1f_card_<pack>`, `op1f_art_<pack>`. Our code uses these names to call the base and to declare the cards.
- Pack entry points are named after the pack, for example `wink_frame` in `examples/wink/wink.cpp`.
- Static file-scope state is grouped in one anonymous struct with a short variable name: `static struct { ... } wink;` in `examples/wink/wink.cpp`.
- Enumerations hold named constants in `UPPER_SNAKE_CASE`: `enum { TEMPO_SCREEN = 42, HALF_A_SECOND = 500 };`.
- Constant strings and ids at file scope use `UPPER_SNAKE_CASE` names: `static const char LOG_FILE[] = "op1f/wink.cpp";` and `static const char DOT[] = "wink_dot";` in `examples/wink/wink.cpp`.
- Build recipes name their build target with the same stem: `"build": "build_m1_wink"` in `examples/wink/recipe.json`.

**JSON files:**
- Keys are `snake_case` or single words: `works_with`, `serves`, `exports`, `pictures`, `card`, `marks`, `named`, `sum`, `path` in `examples/wink/recipe.json`.
- Pack entries in the listing are named by the pack's id, with the id as the file name: `catalog/packs/<id>.json`. The id is the pack's name in lowercase or with spaces, for example `catalog/packs/fx train.json` and `catalog/packs/8 tracks.json`. The check in `tools/catalog_check.py` refuses two names that differ only in capitals.

## Code Style

**Python:**
- Four-space indentation. No tabs in the repository.
- No type hints are used. Functions are documented by a module docstring and short function docstrings.
- Every tool file starts with a module docstring that shows the command line and states what the tool needs and writes. Example: `tools/build_all.py` starts with `python -I tools/build_all.py [--out out] [--update [--loader-version v4]]`.
- Most tools end with `if __name__ == "__main__": sys.exit(main())` (23 of the 24 Python tools in `tools/`).
- Lines are long: many lines in `tools/` are over 120 characters. Wrap by meaning, not by a fixed width.
- Standard library only for the tools. `tools/build_all.py` says "Standard library only." in its docstring. Keep to this.
- Run Python with `-I` (isolated mode) in every documented command. This keeps the current directory and the script directory off the import path.
- Use `os.path.join(ROOT, ...)` with `ROOT` computed from `__file__` for paths. Paths in messages are made relative to the repository with a helper such as `from_root` in `tools/build_all.py`.
- Write files with an explicit encoding: `open(path, encoding="utf-8")`. Binary files use `"rb"` and `"wb"`.

**JavaScript (ES modules, Node 22):**
- Two-space indentation.
- Semicolons at the end of statements.
- Double quotes for strings, as in `builder/install.mjs` and `builder/validate-devmode.mjs`.
- Short one-line functions and arrow functions are common: `const same = (a, b) => ...;` in `builder/validate-devmode.mjs`.
- The shared logic files (`builder/install.mjs`, `builder/packs-live.mjs`, `builder/catalog.mjs`) run in the browser and in Node. Do not use Node APIs in them. Read the header comment of each file for this rule. `builder/install.mjs` says: "Runs in the browser and in Node (no Node APIs in this file)."
- Dependencies are injected as objects of functions, not imported. See the `folder` object described in `builder/install.mjs`.

**C and C++ for the unit:**
- Four-space indentation in `.cpp` and `.h` files. The unit's code is freestanding: no library. Do not use `malloc`, `memcpy`, `printf`, or a division by a variable. The compiler flags in `tools/module_build.py` (`-ffreestanding`, `-fno-exceptions`, `-fno-rtti`, `-fno-threadsafe-statics`, `-Werror`) are the rules.
- Each C/C++ source starts with a header comment that gives the step and the purpose. Almost every file in `module/` and `examples/` starts with: `// Made for OS 1.7.3 from this source's OS 1.7.0 form; every address the code uses is 1.7.3's; ...`. Keep this line in new sources.
- Long comments explain the threads, the limits, and what the code expects from the base. Keep comment lines under about 120 characters.
- Assembly sources in `module/*.s` and `examples/*/*_card.s` are generated or hand-written. Generated files carry a header such as `/* Generated by tools/pack_build.py card from examples/wink/recipe.json; do not edit by hand. */`. Do not edit a generated file. Change its source or its recipe and run the tool.

**Assembly rule:** every call made by hand-written assembly must keep twelve bytes of argument space. `tools/stub_calls.py` checks this. Run it on any `.s` file you change.

**Linting and formatting:**
- Not configured. No `.editorconfig`, `pyproject.toml`, `.prettierrc`, `eslint` config, or `clang-format` file exists in the repository.
- `.gitattributes` disables line-ending conversion (`* -text`), and marks `*.bin` and `*.pack` as binary. Do not let an editor change line endings in files that are compared by their bytes.

## Import Organization

**Python order** (from `tools/build_all.py`, `tools/module_build.py`, `tools/tests/test_catalog.py`):
1. Standard library imports, alphabetically: `argparse`, `hashlib`, `importlib.util`, `json`, `os`, `re`, `struct`, `subprocess`, `sys`.
2. A blank line, then local imports. Local imports sometimes need a `sys.path.insert(0, ...)` first, followed by `# noqa: E402` on the import line (`tools/module_build.py`, `tools/tests/test_publish_check.py`).
3. Tools that call one another load the other module by path with `importlib.util.spec_from_file_location` (see `tool(name)` in `tools/tests/test_catalog.py` and `tools/tests/test_tree.py`).

**JavaScript order:** imports at the top of the file, after the header comment. Built-in modules first (`node:crypto`), then local files (`./placement.mjs`).

**Path aliases:** none. All imports are relative or from the standard library.

## Error Handling

**Python tools:**
- Raise `ValueError` with a sentence in lower case that says what is wrong and where. Examples: `raise ValueError("its list does not lie in its body")` in `tools/catalog_check.py`; `raise ValueError('truncated header at 0x%x' % offset)` in `tools/ldr_dump_records.py`.
- Use `SystemExit` with a short message for a missing tool or a bad argument: `raise SystemExit("toolchain binary not found: %s (run: python open-xy/sdk.py toolchain fetch)" % name)` in `tools/module_build.py`.
- Exit codes are a contract. `tools/build_all.py` answers 0 when every result matches the kept value, 1 when one does not, and 2 when the build could not run. Keep this pattern in any new check.
- Subprocesses are run with `subprocess.run(..., check=True)` when a failure must stop the tool (`tools/module_build.py`), or with a returncode test that logs the result (`tools/build_all.py`).
- Checks collect problems into a list of lines and print them. They do not stop at the first problem.

**JavaScript:**
- Validators count checks and failures. Each check prints `ok` or `FAIL` and the total is printed at the end. See `builder/validate-devmode.mjs`: `const ok = (m) => {...}; const bad = (m) => {...};` and the last line `process.exit(fails === 0 ? 0 : 1);`.
- Errors thrown from the shared logic carry a plain message: `throw new Error("a listing row has no path");` in `builder/install.mjs`.

**C/C++ for the unit:**
- No exceptions (`-fno-exceptions`). A failure returns a code (0 or NULL is "not found") and the caller checks it. Example: `op1f_node` returns a pointer that is checked before use in `examples/wink/wink.cpp`.
- The code writes a short line to the log through `op1f_log` for a notable event. It does not write a line on the audio thread (see the thread notes in `examples/echo/echo.cpp`).
- Frame functions return quickly. Do not wait in them.

## Logging

**Python tools:** print to standard output. Build steps print the command they run: `print("  " + " ".join(...))` in `tools/module_build.py`. The build writes its full output to a log file (`tools/build_all.py` takes a `log` argument in `run(words, log)`).

**JavaScript validators:** `console.log` for `ok` and `console.error` for `FAIL` lines (`builder/validate-devmode.mjs`).

**Unit code:** a `QuietGate` (in `module/build_q_quiet.h`) limits how often a pack writes a line. The wink example prints its line for the first three periods of a start and then once in 75 periods. Use the same gate for any line written every frame. Logs are written only through the base's logger, with a tag taken from the file name.

## Comments

**When to comment:**
- The header comment of each file says what the file does, what it uses, and what it must not do. Read `examples/wink/wink.cpp` and `tools/build_all.py` for the length and tone.
- Comments explain why, and the limits that the code keeps: a queue size, a time budget, a thread rule.
- Comments that say how a value was found are welcome. The rule for writing about the firmware is in `AGENTS.md` and `CONTRIBUTING.md`: say what our code needs where it meets the firmware, and say how a thing is found. Do not explain the inner workings of the firmware when no code here calls them.

**Docstrings:**
- Python tools and tests use a module docstring for the purpose, the command, and what needs a firmware file or a toolchain. Functions get a one-line or short docstring. Example: `def tool(name):` in `tools/tests/test_catalog.py` has no docstring, but the helper `pack(...)` has one.
- JSDoc/TSDoc is not used in the JavaScript files. Use `//` comments before a function.

**Header line for every unit source:** see the Code Style section above.

## Function Design

**Size:** functions in the tools are long in places (the build and the catalog check). Split a step into a named function when it is reused. Keep frame functions for the unit short.

**Parameters:**
- Python: keyword arguments with defaults for options (`check.check(the_listing, FIRMWARES, **options)` in `tools/tests/test_catalog.py`).
- JavaScript: one object argument for options with destructuring defaults: `function world({ units = [CHROME], fields = FIELDS, challenge = 16, silent = false } = {})` in `builder/validate-devmode.mjs`.
- C/C++ for the unit: a function that the base calls takes the frame or the card's table, as in `op1f_card_wink`.

**Return values:**
- Python tools return a value or raise `ValueError`. Checks return a list of problems.
- JavaScript: return plain objects. Frozen objects are used for constant sets of states.
- C/C++: return `0` or `NULL` for "none".

## Module Design

**Exports:**
- Python: no `__all__`. Tools expose functions named in lowercase. Tests import tools by file path, not by package.
- JavaScript: named exports, one file per concern (`export const PLAN_VERSION = 1;` in `builder/install.mjs`).
- C/C++: a file of the module declares its interface in a header (`module/build_r5_card.h`, `module/build_r6e_card.h`). The header is the contract for the base and for the packs.

**Barrel files:** none. Each file is imported by its own path.

**Packs and the base:** a pack reaches the base only through its card (`examples/wink/wink_card.s`, generated from `examples/wink/recipe.json`) and through the interface declared in the headers. Do not change the loader or the base from a pack. See `AGENTS.md`.

## Generated Files and Their Sources

These files are made by tools. Change the source and run the tool. Do not edit them by hand.

| File | Made by |
| --- | --- |
| `module/*_table.s`, `examples/*/*_table.s` | `python -I tools/table_build.py --profile <profile> --all` |
| `docs/changes.md` | `python -I tools/change_list.py --profile profiles/op1f-1.7.3-n2.json` |
| `docs/firmware-interfaces.md` | `python -I tools/interfaces.py` |
| `module/*_pictures.s`, `examples/*/*_pictures.s` | `python -I tools/pack_build.py pictures --recipe <recipe> --out <file>` |
| `examples/*/*_card.s` | `tools/pack_build.py card` |
| `module/build_r6d_base_release.s` | `tools/pack_build.py release` |
| `packs/built.json` | `python -I tools/build_all.py --out <new folder> --update` |

## Commit Messages and Pull Requests

- The commit messages in the history are short and name the area first. Examples from `git log`: `catalog: list roads`, `catalog: list bows (#65)`, `catalog: list pendulum`. Use the form `<area>: <what changed>`.
- A pull request names what changed, how it was tried on a unit (or that it was not), and what was not tried. `.github/pull_request_template.md` holds the form.
- Do not put firmware bytes, unit identifiers, or a person's path into a message or a description. See `AGENTS.md`.

## Writing Style for Documents

- Plain words, short sentences, one idea in each.
- Explain a term the first time it is used.
- Give a command as a block that can be run as it stands.
- Describe the present state. History belongs in git.

---

*Convention analysis: 2026-11-26*
