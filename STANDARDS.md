# Standards

Rules for every repo of the meta-repo. `make check` enforces the ones a tool can check.

## 1. Roles

| Repo | Responsibility | May import |
|---|---|---|
| `common` | Contracts shared by the PC and the board: `model_io`, `board_env`, `provenance` | numpy, OpenCV, psutil. Nothing of this project |
| `ai` | Datasets, training, export, evaluation, NPU and model measurement, including the harness that runs on the board (`ai/ai/board/`) | `rk3588_common`, torch, ultralytics, rknn-toolkit2 |
| `deploy` | The product app (C++) and the board environment (setup, frequency lock, rknn_server) | `rk3588_common` (Python). The C++ is checked against its outputs |
| `assets` | Report figures and tables | - |
| `docs` | Documentation site. Independent clone, not a submodule | - |
| root | Submodule pins, uv workspace, `board.mk`, board sync, this file | - |

- The responsibility decides the repo, not where the code runs.
- Data lives in the repo whose code produced it.
- OpenCV is `opencv-python` on the PC and `opencv-python-headless`, same version, on the board.

## 2. One home per thing

| Thing | Only home |
|---|---|
| Model I/O constants (`IMGSZ`, `CONF`, `IOU`, `EVAL_CONF`, ...), `PROTOCOL_VERSION`, box normalization rule of RKNN exports | `rk3588_common.model_io` |
| Bench warmup `WARMUP` | `ai.board.bench` |
| Paths of ai data and results | `ai/ai/paths.py` |
| Board address, board directory, sysroot | `board.mk` |
| Python dependencies and versions | member `pyproject.toml` + root `uv.lock` |
| Lint and format settings | root `ruff.toml` |

- A public top-level name (function, class, constant) is defined in one repo only (`tools/check_overlap.py`).
- Logic that two repos need moves to `common`. Do not copy it.

## 3. Naming

| Item | Rule | Example |
|---|---|---|
| Python module, function, variable | snake_case | `model_io.py`, `postprocess_raw` |
| Python constant | UPPER_CASE | `IMGSZ` |
| Python package | `ai`, `rk3588_common` | `from rk3588_common.model_io import preprocess` |
| C++ | `deploy/CODING_STANDARD.md` | - |
| Training run | `<dataset>_<model>_<N>ep_s<seed>` | `ppe_6class_yolov8n_scratch_200ep_s0` |
| Experiment directory | `experiments/<domain>/<topic>/<YYYYMMDD>_<slug>/` | `experiments/npu/latency/20261121_submit-trace-relu/` |
| Experiment record | `notes.md` in that directory: goal, method, results, files. The directory is the only index | - |
| Date in a name | `YYYYMMDD` | `20261113` |

## 4. Configuration

| Kind | Where |
|---|---|
| Training run | yaml in `ai/ai/automation/configs/` |
| App on the board | `deploy/resource/config/app_config.json` |
| Machine and board | `board.mk`, overridable on the command line |
| Contract values (shapes, protocol thresholds) | constants in code, at their single home |

No absolute paths in tracked files or data manifests. Paths are relative to the repo root.

## 5. Data flow

```text
data/<dataset>/raw -> scripts/data/prepare_*.py -> train/ valid/ test/ (relative links)
  -> train                     -> experiments/runs/<run_id>/
  -> evaluate, export, bench   -> JSON with provenance
  -> experiments/leaderboards/<dataset>.csv, experiments/**/notes.md, results/<dataset>/
```

- Board results are copied back into the repo whose code produced them.
- Every result file carries the fields of `rk3588_common.provenance` (schema: `common/README.md`).
- The board has no git checkout: board scripts receive the PC repo state as arguments.

## 6. Environment and commands

Commands: [`README.md`](README.md).

| Topic | Rule |
|---|---|
| Python version | PC 3.12, board 3.10. `common/`, `ai/ai/board/`, `deploy/python/` stay 3.10 compatible |
| Python style | PEP 8 and PEP 257 through ruff: lines 79, comments and docstrings 72, docstrings and annotations on non-test code |
| Shell style | bash, Google Shell Style Guide, no ShellCheck finding: 2 spaces, 80 columns, `"${var}"`, `[[ ]]`, `local`, `readonly`, a `main`, a header comment per file and per non-obvious function |
| ai commands | Run from `ai/`: `../.venv/bin/python -m ai.<module>`. `ai` is not installed, `rk3588_common` is |
| Exact version pins | torch, ultralytics, onnx, onnxslim, rknn-toolkit2 (results depend on them) |

## 7. Language

English for identifiers, comments, READMEs and commit messages. Research notes may be in Vietnamese.
