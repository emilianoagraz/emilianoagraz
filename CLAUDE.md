# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

Personal programming-exercises repository for emilianoagraz (see `README.md`, which is in Spanish). Contents are standalone scripts, not a single application — there is no build system, package manifest, test suite, or linter configuration.

## Running the code

```bash
python3 hello.py       # interactive: prompts for a name
python3 WPM.py         # full-screen curses app; requires a real TTY
swift hello.swift      # same prompt/response as hello.py
```

`WPM.py` will not run inside a non-interactive shell or a pipe — `curses.wrapper` needs a terminal. If you only need to validate that it parses, use `python3 -c "import py_compile; py_compile.compile('WPM.py', doraise=True)"`.

## WPM.py architecture

A Spanish-language typing trainer ("PROGRAMA DE ENTRENAMIENTO PARA ESCRITORES DESASOSEGADOS") built on the stdlib `curses` module. The flow is `wrapper(main)` → `start_screen` → loop of `wpm_test` until ESC.

Key things to know before editing:

- `load_text()` reads `text.txt` with a **relative path**, so `WPM.py` must be run from the repo root. The file is a Fernando Pessoa corpus where **each line is one independent prompt** — `random.choice(lines).strip()` picks one. Adding content means adding whole-line entries; do not introduce mid-paragraph line breaks.
- Correctness coloring in `display_text` indexes `target[i]` for every typed char, so the input-length guard in `wpm_test` (`len(current_text) < len(target_text)`) is what prevents an `IndexError`. Preserve that invariant when changing input handling.
- WPM is computed as `(chars / (seconds/60)) / 5` with `max(elapsed, 1)` to avoid divide-by-zero on the first frame — the standard "5 chars = 1 word" convention. Don't "fix" the floor; it's intentional.
- ESC is detected via `ord(key) == 27`, which only works for single-character keys. `curses.getkey()` can return multi-char strings (e.g. `"KEY_BACKSPACE"`) — those are handled by name before the `ord()` check. Any new key handling should follow that order.

## Swift files

`hello.swift` is a working hello-world. `WPM.swift` currently contains the **same bytes as `hello.swift`** — it is a placeholder, not a Swift port of the typing trainer. Treat any task involving `WPM.swift` as new implementation work, not modification.
