---
title: "hydra — execution genome"
summary: "sovereign multi-headed model summoning engine and router domain contract."
version: "2.1.0"
layer: genome
home: hydra/AGENTS.md
dialect: progen instruct
status: canon
---

# hydra

scope : sovereign multi-headed CLI AI engine, Rust TUI (`hydra-tui-rs`), and Rust desktop app (`hydra-desktop-rs`) at `C:\Users\jpm05\Documents\hydra`, governed by `C:\Users\jpm05\Documents\AGENTS.md`.

canonical source of truth : `origin/main` on GitHub (`erastudil/hydra`); live model seat map in `GUIDE.md` (model versions never pinned in instructions).

## commit discipline (hydra-gate)

branch isolation : stage and commit every intentional mutation on a feature branch before merging via pull request into `main`; `hydra-gate` pre-commit and pre-push hooks refuse direct commits to `main`.

push and merge invariant : push feature branch to `origin`, merge pull request cleanly (`--delete-branch`), sync local `main` to `origin/main`, and end every run with `git status --porcelain` empty (`0` ahead, `0` behind).

## entrypoints and native law

canonical entrypoints : Windows `bin\hydra.bat` and `hydra.bat`, POSIX `bin/hydra`, Node shim `bin/hydra.js`, Rust TUI `hydra-tui-rs`, and Rust desktop `hydra-desktop-rs`.

language law : maintain existing Python router modules in `hydra_cli/` cleanly; author all new standalone tools, TUIs, and desktop components in native Rust (`C:\Users\jpm05\Documents\AGENTS.md` §9); never build unrequested browser apps; write the fewest lines of code that gets the job done right, keep changes reversible (contained when irreversible), and never ship stubs or fake completion.

computer use & playwright boundary : Playwright is **retired** as a laptop computer-use dependency (owner rulings, Nov 18 & Dec 5, 2026); native Win32/WinRT + Brave CDP in Alfred (`Documents\snowgate-agent`, `alfred-cu`) replaced it. Any browser/Playwright playtesting of web games belongs to **Muse** on the VM — never reinstall Playwright or Edge on this laptop.

manifest sync : `install.sh` and `install.ps1` enumerate runtime files under `hydra_cli/` plus `bin/hydra` and `bin/hydra.js`; manifest drift fails verification.

## verification, testing & 5S law

verification command : `python scripts/verify.py` (requires `python -m pip install -e .`; exits `0` only when all runnable checks pass).

testing law : enforce `C:\Users\jpm05\Documents\.agents\rules\testing_standard.md` (`Documents\AGENTS.md` §12); nobody grades their own homework; never add unit-test spam, mock harnesses, or files under `tests/`. Isolated regression checks require full Tombstone provenance (exact bug, introducing commit hash, fixing commit hash); otherwise verify end to end via `scripts/verify.py` and `--smoke` binaries.

memory gate : `scripts/gate.py` over `hydra_cli/memory.py` maintains the append-only hash-chained ledger at `~/.hydra/memory/ledger.jsonl`.

5s identity : 5S is an identity, not a program — clean while we work, remove `.pytest_tmp` and transient outputs inside the same run (`Documents\AGENTS.md` §11), retire superseded artifacts with SHA-256 `MANIFEST.md` to `G:\My Drive\muse\pools\`, and verify `doc5s` (`5s`) exits `0`.
