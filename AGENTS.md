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

language law : maintain existing Python router modules in `hydra_cli/` cleanly; author all new standalone tools, TUIs, and desktop components in native Rust (`Documents\AGENTS.md` §9); never build unrequested browser apps.

manifest sync : `install.sh` and `install.ps1` enumerate runtime files under `hydra_cli/` plus `bin/hydra` and `bin/hydra.js`; manifest drift fails verification.

## verification, testing & 5S law

verification command : `python scripts/verify.py` (requires `python -m pip install -e .`; exits `0` only when all runnable checks pass).

testing law : enforce `Documents\.agents\rules\testing_standard.md` (`Documents\AGENTS.md` §12); never add unit-test spam, mock harnesses, or files under `tests/`. Isolated regression checks require full Tombstone provenance (exact bug, introducing commit hash, fixing commit hash); otherwise verify end to end via `scripts/verify.py` and `--smoke` binaries.

memory gate : `scripts/gate.py` over `hydra_cli/memory.py` maintains the append-only hash-chained ledger at `~/.hydra/memory/ledger.jsonl`.

5s hygiene : remove `.pytest_tmp` and transient outputs inside the same run (`Documents\AGENTS.md` §11); retire superseded artifacts with SHA-256 `MANIFEST.md` to `G:\My Drive\muse\pools\`; verify `5s` (`doc5s`) exits `0`.
