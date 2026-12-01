# Adapter: Python

**Detect first, then follow.** Packaging (pyproject with uv/poetry/pdm/hatch, requirements.txt, setup.py), Python version, type checking (mypy/pyright) and strictness, lint/format (ruff, black, flake8, isort), test runner (pytest/unittest) and fixtures, framework (Django, FastAPI, Flask, scripts, data/ML notebooks).

## Checks
- **Generated code**: `*_pb2.py`, OpenAPI clients, Django migrations you didn't author for this change — regenerate from the source (`.proto`, spec, models + `makemigrations`) instead of hand-editing.
- **Environment**: work inside the project's virtualenv/tooling; don't `pip install` globally; add dependencies through the project's tool and lock file (approval gate).
- **Types**: annotate new public functions to the project's standard; no blanket `# type: ignore`; `Optional` handled explicitly.
- **Mutability**: no mutable default arguments; careful with shared module-level state.
- **Errors**: catch specific exceptions; no bare `except:`; re-raise with context (`raise ... from e`).
- **Resources**: files, connections and sessions closed via context managers.
- **Async**: no blocking calls (requests, time.sleep, heavy CPU) inside `async def`; tasks awaited or tracked.
- **Data**: time zones (aware datetimes), encodings, float vs Decimal for money, pandas copies vs views and chained assignment.
- **Security**: no `eval`/`exec`/`pickle` on untrusted data, `subprocess` without `shell=True` on user input, parameterised SQL.

## Verify with
`pytest` (targeted, then the full suite), the configured type checker and linter, and running the script/entry point with a realistic input.
