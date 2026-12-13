# rk3588

PPE detection on the Orange Pi 5 (RK3588). This meta-repo pins the sub-repos as submodules and holds what they share. Rules: [`STANDARDS.md`](STANDARDS.md).

## Layout

| Path | Repo | Role |
|---|---|---|
| `common/` | `rk3588-common` | Contracts shared by the PC and the board |
| `ai/` | `rk3588-ai` | Train, export, evaluate, measure on the NPU |
| `deploy/` | `rk3588-deploy` | C++ app and board scripts |
| `assets/` | `rk3588-assets` | Report figures and tables |
| `3rdparty/rknn-toolkit2/` | `airockchip/rknn-toolkit2` `v2.3.2` | RKNN header and wheels (proprietary: referenced, not copied) |
| `docs/` | `rk3588-docs` | Sphinx site. Not a submodule, clone it yourself |
| `board.mk`, `pyproject.toml`, `ruff.toml`, `tools/` | root | Board settings, uv workspace, lint, checks |

`tmp/` is local scratch space, not tracked.

## Set up

Needs `uv`, `g++-11-aarch64-linux-gnu` and `shellcheck` (`uv tool install shellcheck-py`).

```bash
git clone https://github.com/nhat092005/rk3588 && cd rk3588
make init     # common, ai, deploy + 40 MB of rknn-toolkit2
make sync     # .venv for common and ai

# optional
git submodule update --init assets
git clone https://github.com/nhat092005/rk3588-docs docs
```

Do not clone with `--recurse-submodules`: it downloads all of rknn-toolkit2 (2 GB).

## Commands

| Command | Where | Action |
|---|---|---|
| `make check` | PC | Lint, format, shellcheck, overlap and path checks, Python tests |
| `make sysroot` | PC | Copy the board's headers and libraries (2 GB). Redo after a board OS or librknnrt change |
| `make build-board` | PC | Cross-compile `deploy/`. Fails if a binary needs glibc above 2.35 (`MAX_GLIBC`) |
| `make sync-board` | PC to board | Build, then copy everything to `~/rk3588-board/` |
| `make sync-board-py` | PC to board | The same without the C++ build |
| `make setup-board` | Board | Create or update the board `.venv` (needs internet) |
| `make check-board` | Board | Check the installed `lock_freq.sh`, run the Python and C++ tests. Run `make sync-board` first |
| `make docs` | PC | Build and serve `docs/` at http://localhost:8000 |
| `make -C ai help` | PC | List the targets of `ai` |

Board address and folders: `board.mk`, override with `make <target> BOARD=user@host`.

## Update a pin

Commit and push inside the sub-repo, then commit the new pointer here.
