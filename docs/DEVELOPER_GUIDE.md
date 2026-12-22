# Developer Guide: `scurve-profiler`

This guide covers the full **uv-based workflow** for developing, testing, building and
distributing the `scurve-profiler` package. The commands are written for **Windows
PowerShell**. They work the same in bash/zsh on Linux and macOS, except for the install
step.

> uv is a single tool that replaces `pip`, `venv`, `pip-tools`, `pipx`, `pyenv`, `build`
> and `twine`. You don't need to activate the virtual environment: `uv run ...` always
> uses the project's `.venv` and keeps it in sync with `uv.lock`.

---

## Contents

1. [Prerequisites](#1-prerequisites)
2. [One-time project creation (already done)](#2-one-time-project-creation-already-done)
3. [Setting up on a new machine](#3-setting-up-on-a-new-machine)
4. [Daily development workflow](#4-daily-development-workflow)
5. [Managing dependencies](#5-managing-dependencies)
6. [Project layout and `pyproject.toml`](#6-project-layout-and-pyprojecttoml)
7. [Testing, linting and type checking](#7-testing-linting-and-type-checking)
8. [Versioning and releasing](#8-versioning-and-releasing)
9. [Distributing inside PBA](#9-distributing-inside-pba)
10. [Recommended `.gitignore`](#10-recommended-gitignore)
11. [Troubleshooting](#11-troubleshooting)
12. [Command cheat sheet](#12-command-cheat-sheet)

---

## 1. Prerequisites

### Install uv

```powershell
# Option A: official installer
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Option B: winget
winget install --id=astral-sh.uv -e
```

Check the install, and update when needed:

```powershell
uv --version          # this project was created with uv 0.11.7
uv self update        # only works if uv was installed with the official installer
```

### Python

You don't need to install Python separately. uv downloads the version pinned in
`.python-version` automatically. To manage versions manually:

```powershell
uv python list                 # show available and installed versions
uv python install 3.12         # install a specific version
uv python pin 3.12             # writes .python-version
```

---

## 2. One-time project creation (already done)

These are the commands that created this repository. They are recorded here for
reference and for starting similar projects.

```powershell
cd C:\Users\mj.j\Documents\scurve-profiler

# Create a library project with a src/ layout and the uv_build backend
uv init --lib --name scurve-profiler .

# Runtime dependencies
uv add numpy scipy

# Optional extra: users install it with  scurve-profiler[plot]
uv add --optional plot matplotlib

# Development-only tools (dependency group "dev", never shipped to users)
uv add --dev pytest pytest-cov ruff mypy hypothesis
```

`uv init --lib` created:

| File / folder                         | Purpose                                               |
|---------------------------------------|-------------------------------------------------------|
| `pyproject.toml`                      | Package metadata, dependencies, build backend, tool config |
| `.python-version`                     | Python version used for development                   |
| `src/scurve_profiler/__init__.py`     | Package entry point                                   |
| `src/scurve_profiler/py.typed`        | Marks the package as type-hinted (PEP 561)            |
| `uv.lock`                             | Exact, cross-platform resolved dependency versions (**commit it**) |
| `.venv/`                              | Local virtual environment (**do not commit**)          |

---

## 3. Setting up on a new machine

```powershell
git clone https://<pba-git-server>/scurve-profiler.git
cd scurve-profiler

uv sync --all-extras      # creates .venv and installs runtime + dev + plot dependencies
uv run pytest             # check that everything works
```

- `uv sync` installs the **`dev` group by default**. Add `--no-dev` to skip it.
- `--all-extras` also installs optional extras such as `plot`. Use `--extra plot` to
  install just one.
- `uv sync --locked` fails instead of updating `uv.lock`. Use it in CI to make sure the
  lockfile is up to date.

The package is installed in **editable mode**, so changes in `src/` take effect
immediately without reinstalling.

---

## 4. Daily development workflow

```powershell
git pull
uv sync --all-extras                  # pick up any dependency changes from teammates

uv run python                         # REPL with the package importable
uv run python scripts/my_analysis.py  # run a script inside the project environment
uv run pytest                         # run the tests
uv run ruff check . --fix             # lint and auto-fix
uv run ruff format .                  # format the code
uv run mypy src                       # type check
```

### Jupyter notebooks (examples/)

Jupyter doesn't need to be a project dependency. Run it on demand:

```powershell
uv run --with jupyterlab jupyter lab
```

To keep it permanently, add it to a separate dependency group:

```powershell
uv add --group notebooks jupyterlab ipykernel
uv sync --group notebooks
uv run jupyter lab
```

### Quick experiments without touching the project

```powershell
uv run --with ruckig python compare.py   # temporary extra package for this run only
uvx ruff check .                          # run a tool in an isolated, cached environment
```

---

## 5. Managing dependencies

| Task                                     | Command                                         |
|------------------------------------------|-------------------------------------------------|
| Add a runtime dependency                 | `uv add pandas`                                 |
| Add with a version constraint            | `uv add "numpy>=2.0,<3"`                         |
| Add to an optional extra                 | `uv add --optional plot plotly`                  |
| Add a dev-only tool                      | `uv add --dev pytest-benchmark`                  |
| Add to a custom group                    | `uv add --group docs mkdocs-material`            |
| Remove a dependency                      | `uv remove pandas` (use `--dev` / `--optional plot` as appropriate) |
| Show the dependency tree                 | `uv tree`                                       |
| Show outdated packages                   | `uv tree --outdated`                            |
| Upgrade one package in the lockfile      | `uv lock --upgrade-package scipy`               |
| Upgrade everything                       | `uv lock --upgrade` then `uv sync`              |
| Check that the lockfile is up to date    | `uv lock --check`                               |
| Export to requirements.txt (for non-uv users) | `uv export --no-dev --format requirements-txt -o requirements.txt` |

### Rules

- **Runtime dependencies** (`[project].dependencies`) are what users get. Keep them
  minimal: currently `numpy` and `scipy` only.
- **Optional extras** (`[project.optional-dependencies]`) are opt-in features for users,
  for example `pip install scurve-profiler[plot]`.
- **Dependency groups** (`[dependency-groups]`) are for developers only. They are never
  included in the built package.
- Always commit `pyproject.toml` **and** `uv.lock` together.

---

## 6. Project layout and `pyproject.toml`

### Target folder structure

```
scurve-profiler/
├── pyproject.toml            # uv project, deps, optional extras [plot], tool config
├── uv.lock
├── .python-version
├── README.md
├── CHANGELOG.md
├── .gitignore
├── .pre-commit-config.yaml   # ruff + mypy
├── docs/
│   ├── PROJECT_CHARTER.md
│   ├── theory/               # math derivations (7-segment, inverse solve, RMS)
│   ├── user_guide/
│   └── decisions/            # short design-decision records
├── src/
│   └── scurve_profiler/
│       ├── __init__.py       # public API re-exports
│       ├── py.typed
│       ├── units.py          # mm↔m helpers, constants (g)
│       ├── core/
│       │   ├── profile.py    # SCurveProfile dataclass: segment times, evaluate(t)
│       │   ├── kinematics.py # s_acc(v), case detection, segment math
│       │   ├── forward.py    # Mode 1: limits → time
│       │   └── inverse.py    # Mode 2: time → v, a, j (dispatches strategies)
│       ├── strategies/
│       │   ├── base.py
│       │   ├── ratio.py
│       │   ├── limits.py
│       │   └── min_current.py
│       ├── dynamics/
│       │   ├── load.py       # mass, friction, incline, external force
│       │   ├── motor.py      # Kf, Ic, Ip (catalog comes in Phase 2)
│       │   ├── current.py    # F(t), I(t), I_peak, I_rms
│       │   └── duty_cycle.py # move + settle + dwell, thermal check
│       ├── plotting.py       # optional, needs the [plot] extra
│       └── exceptions.py     # InfeasibleProfileError, etc.
├── tests/
│   ├── unit/                 # one test file per module
│   ├── validation/           # Ruckig cross-check, measured-data comparison
│   └── data/                 # reference CSVs from the test rig
├── examples/
│   ├── 01_forward_time.ipynb
│   ├── 02_inverse_motor_sizing.ipynb
│   └── 03_pdm_profile_generation.ipynb
└── scripts/                  # one-off analysis scripts (not part of the package)
```

**Why a `src/` layout?** Tests run against the *installed* package rather than the raw
folder. This catches packaging mistakes, such as missing files, before users hit them.

### Recommended tool configuration

Add these sections to `pyproject.toml` so every tool has one source of configuration:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra --strict-markers"

[tool.coverage.run]
source = ["scurve_profiler"]
branch = true

[tool.coverage.report]
show_missing = true
fail_under = 90

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "W", "I", "N", "UP", "B", "NPY", "RUF"]

[tool.mypy]
strict = true
files = ["src"]
```

Also replace the placeholder `description = "Add your description here"` with a real
one-line description.

---

## 7. Testing, linting and type checking

```powershell
uv run pytest                                   # all tests
uv run pytest tests/unit/test_forward.py -v     # one file, verbose
uv run pytest -k asymmetric                     # tests whose names match "asymmetric"
uv run pytest --cov --cov-report=term-missing   # with coverage
uv run pytest --cov --cov-report=html           # HTML report in htmlcov/
```

### Pre-commit checklist

Run all four checks before every commit:

```powershell
uv run ruff format . ; uv run ruff check . ; uv run mypy src ; uv run pytest
```

### Optional: automatic checks on commit

```powershell
uv tool install pre-commit
pre-commit install        # uses .pre-commit-config.yaml
```

---

## 8. Versioning and releasing

Use **semantic versioning**: `MAJOR.MINOR.PATCH`.

- **PATCH** for bug fixes.
- **MINOR** for new backward-compatible features.
- **MAJOR** for breaking API changes. Before 1.0.0, breaking changes bump MINOR.

### Release steps

```powershell
# 1. Make sure everything passes
uv lock --check
uv run ruff check . ; uv run mypy src ; uv run pytest

# 2. Bump the version in pyproject.toml
uv version                    # show the current version
uv version --bump minor       # 0.1.0 -> 0.2.0   (or: patch / major)
# or set it explicitly:  uv version 0.2.0

# 3. Update CHANGELOG.md, then commit and tag
git add pyproject.toml uv.lock CHANGELOG.md
git commit -m "Release v0.2.0"
git tag v0.2.0
git push ; git push --tags

# 4. Build the wheel (.whl) and source distribution (.tar.gz) into dist/
uv build --no-sources
```

`--no-sources` checks that the package builds without any local-only `[tool.uv.sources]`
overrides, the same way it will build for users.

### Test the built wheel in a clean environment

This step catches files missing from the wheel:

```powershell
uv run --isolated --no-project --with dist\scurve_profiler-0.2.0-py3-none-any.whl `
    python -c "import scurve_profiler; print('OK')"
```

---

## 9. Distributing inside PBA

The package is **internal only** (see the charter). Choose one of the options below.

### Option A: install directly from the private Git repo (simplest, recommended to start)

Nothing to publish: the git tag *is* the release. Users run:

```powershell
# In a uv project
uv add "scurve-profiler @ git+https://<pba-git-server>/scurve-profiler.git" --tag v0.2.0

# With the plot extra
uv add "scurve-profiler[plot] @ git+https://<pba-git-server>/scurve-profiler.git" --tag v0.2.0

# Plain pip users
pip install "scurve-profiler[plot] @ git+https://<pba-git-server>/scurve-profiler.git@v0.2.0"
```

Users need read access to the repository (HTTPS credentials or SSH:
`git+ssh://git@<pba-git-server>/scurve-profiler.git`).

### Option B: share the wheel file

Copy `dist\scurve_profiler-0.2.0-py3-none-any.whl` to a shared drive. Users run:

```powershell
uv add "\\pba-share\python-packages\scurve_profiler-0.2.0-py3-none-any.whl"
# or
pip install "\\pba-share\python-packages\scurve_profiler-0.2.0-py3-none-any.whl[plot]"
```

### Option C: internal package index (when there are several users)

This works with GitLab Package Registry, Azure Artifacts, Artifactory, Nexus or devpi.
Configure the index once in `pyproject.toml`:

```toml
[[tool.uv.index]]
name = "pba"
url = "https://<pba-index>/simple/"
publish-url = "https://<pba-index>/upload/"
explicit = true          # only used for packages that explicitly ask for it
```

Publish:

```powershell
uv build --no-sources
uv publish --index pba --token <TOKEN>
# or: uv publish --index pba --username <user> --password <password>
```

> [!CAUTION]
> Never commit tokens or passwords. Put them in environment variables instead:
> `$env:UV_PUBLISH_TOKEN = "<TOKEN>"`.

Users install from the index:

```powershell
uv add scurve-profiler --index pba=https://<pba-index>/simple/
pip install scurve-profiler --index-url https://<pba-index>/simple/
```

---

## 10. Recommended `.gitignore`

```gitignore
# Virtual environment
.venv/

# Build outputs
dist/
build/
*.egg-info/

# Python caches
__pycache__/
*.py[cod]

# Tool caches
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/

# Notebooks
.ipynb_checkpoints/

# Editors / OS
.vscode/
.idea/
Thumbs.db
```

**Do commit:** `pyproject.toml`, `uv.lock` and `.python-version`.

---

## 11. Troubleshooting

| Problem                                               | Fix                                                                  |
|-------------------------------------------------------|----------------------------------------------------------------------|
| SSL/certificate errors behind the corporate proxy     | `uv sync --native-tls`, or set `$env:UV_NATIVE_TLS = "1"` permanently    |
| Proxy blocks downloads                                | Set `$env:HTTPS_PROXY = "http://<proxy>:<port>"`                     |
| `uv.lock` is out of date / `--locked` fails           | Run `uv lock`, then commit `uv.lock`                                 |
| Environment broken or strange import errors           | `Remove-Item -Recurse -Force .venv` then `uv sync --all-extras`      |
| Wrong Python version                                  | Check `.python-version` and `requires-python`, then run `uv python install` |
| VS Code doesn't find packages                         | Select the interpreter `.venv\Scripts\python.exe`                     |
| Disk space used by the uv cache                       | `uv cache prune` (or `uv cache clean` to remove everything)          |
| Changes in `src/` not visible                         | Make sure you ran with `uv run` (editable install), not the system Python |

---

## 12. Command cheat sheet

| Purpose                     | Command                                         |
|-----------------------------|-------------------------------------------------|
| Set up / refresh the environment | `uv sync --all-extras`                     |
| Run tests                   | `uv run pytest`                                 |
| Lint + format               | `uv run ruff check . --fix ; uv run ruff format .` |
| Type check                  | `uv run mypy src`                               |
| Add a dependency            | `uv add <pkg>` / `uv add --dev <pkg>` / `uv add --optional plot <pkg>` |
| Remove a dependency         | `uv remove <pkg>`                               |
| Upgrade dependencies        | `uv lock --upgrade ; uv sync`                   |
| Dependency tree             | `uv tree`                                       |
| Bump version                | `uv version --bump patch\|minor\|major`          |
| Build the package           | `uv build --no-sources`                         |
| Publish to the internal index | `uv publish --index pba`                      |
| Run Jupyter                 | `uv run --with jupyterlab jupyter lab`          |
| Run a one-off tool          | `uvx <tool>`                                    |

Official documentation: https://docs.astral.sh/uv/
