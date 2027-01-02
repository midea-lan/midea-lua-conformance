# AGENTS.md

Guidance for AI coding agents (GitHub Copilot, Claude Code, Gemini CLI, Codex, etc.)
working in the `midea-lua-conformance` repository. This is the canonical instructions file;
`CLAUDE.md` and `.github/copilot-instructions.md` point here.

`midea-lua-conformance` checks midea-local's device protocol implementations against the
Midea Lua plugins in the `lua/` submodule
([midea-lua-lib](https://github.com/midea-lan/midea-lua-lib)). Python ≥ 3.12 (CI tests
every version in the `.github/workflows/python-build.yml` matrix).

## Build, test, lint

The dev environment uses [uv](https://docs.astral.sh/uv/). Bootstrap it with
`./scripts/setup.sh` (Linux/macOS/WSL2) or `scripts\setup.ps1` (Windows), which creates a
`.venv`, installs everything (runtime + dev + types) from `pyproject.toml`/`uv.lock`,
installs the [prek](https://github.com/j178/prek) hooks and initializes the `lua` submodule.
Prefix commands with `uv run` to use that environment.

- Run all tests: `uv run python -m pytest ./tests/`
- Run one test file: `uv run python -m pytest tests/compare_test.py`
- Run one test: `uv run python -m pytest tests/compare_test.py::test_identity_match_and_mismatch -v`
- Coverage (as CI does): `uv run python -m pytest --cov=midea_lua_conformance --cov-report xml ./tests/`
- Regenerate the reports in `reports/`: `uv run python -m midea_lua_conformance`
- Lint/format/type-check all at once via `prek run --all-files`. Individually:
  `uv run ruff check .`, `uv run ruff format .`, `uv run mypy midea_lua_conformance`.

`ruff` uses `lint.select = ["ALL"]` with curated ignores in `ruff.toml`; `mypy` runs in
strict mode (`[tool.mypy]` in `pyproject.toml`). Fix all reported issues before committing — CI runs the full
prek suite in a dedicated lint job and blocks merge on failure.

## Conventions specific to this codebase

- **The Lua files are the evidence**: never edit anything under `lua/`; it is the
  midea-lua-lib submodule.
- **Report, don't fix**: a mismatch is reported, never fixed by changing midea-local here.
  Record a decision in `DECISIONS` in `midea_lua_conformance/triage.py`, then regenerate the
  reports.
- **Tests** mirror the source tree under `tests/`, suffixed `_test.py`
  (e.g. `tests/compare_test.py`). `tests/*` has relaxed ruff/mypy rules (asserts, private
  access, etc.).
- **Commits** must follow Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`,
  `refactor:`, `test:`); commitlint/commitizen enforce this and CI validates PR messages.
  Do not commit directly to `main` (prek `no-commit-to-branch`).
- **Small PRs** are recommended. Keep each PR focused and concise; large pull requests are unlikely to be merged.
- Recommended dev environment is **uv + a local `.venv`** (`./scripts/setup.sh` or
  `scripts\setup.ps1`); see section 8 of `README.md`.
