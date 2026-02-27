# {{PROJECT_NAME}} — Data Pipelines

Data processing and extraction pipelines for {{PROJECT_NAME}}.

## Tech Stack

<!-- Replace with your actual stack -->

- **Language:** Python 3.11+
- **Data:** pandas, Pydantic
- **Testing:** pytest

## Setup

<!-- Replace with your pipeline setup instructions -->

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Commands

<!-- Replace with your actual commands -->

```bash
python -m pytest              # Run tests
python -m pytest --cov        # Run tests with coverage
python -m mypy src/           # Type checking
python -m ruff check .        # Linting
python -m ruff format .       # Formatting
```

## Verification

Before opening a PR, run from this directory:

```bash
python -m pytest              # Tests pass
python -m mypy src/           # Type check passes
python -m ruff check .        # No lint errors
```

## Conventions

<!-- Source: docs/conventions/python.md -->

### Python

#### General

- Target Python 3.11+. Use modern syntax (match/case, `X | Y` union types).
- Type hints on all function signatures. Use `from __future__ import annotations` for forward references.
- Use `dataclasses` or Pydantic for structured data. Avoid raw dicts for domain objects.
- Use `pathlib.Path` over `os.path` for file operations.
- Use `logging` over `print` for all output except CLI user-facing messages.

#### Naming

| Thing         | Convention       | Example                          |
| ------------- | ---------------- | -------------------------------- |
| Files/modules | snake_case       | `data_loader.py`                 |
| Functions     | snake_case       | `load_data`, `parse_response`    |
| Classes       | PascalCase       | `DataLoader`, `PipelineConfig`   |
| Constants     | UPPER_SNAKE_CASE | `MAX_RETRIES`, `DEFAULT_TIMEOUT` |
| Type aliases  | PascalCase       | `DataRow`, `FilterFunc`          |
| Private       | `_` prefix       | `_internal_helper`               |
| Booleans      | `is_`/`has_`     | `is_valid`, `has_header`         |

#### Imports

Order imports in this sequence, separated by blank lines:

```python
# 1. Standard library
import json
import logging
from pathlib import Path

# 2. Third-party
import pandas as pd
from pydantic import BaseModel

# 3. Local/project
from .config import PipelineConfig
from .loaders import load_csv
```

- Use absolute imports for cross-package references.
- Use relative imports within the same package.
- Never use wildcard imports (`from module import *`).

### Error Handling

- Catch specific exceptions, never bare `except:` or `except Exception:` without re-raising.
- Use custom exception classes for domain-specific errors.
- Always include context in error messages.

```python
class PipelineError(Exception):
    """Base exception for pipeline errors."""

class DataValidationError(PipelineError):
    """Raised when input data fails validation."""

def load_data(path: Path) -> pd.DataFrame:
    if not path.exists():
        raise FileNotFoundError(f"Data file not found: {path}")
    try:
        return pd.read_csv(path)
    except pd.errors.ParserError as e:
        raise DataValidationError(f"Failed to parse {path}: {e}") from e
```

### Testing

#### TDD Workflow

Practice TDD for data transformations, pipeline logic, validators, and utilities:

1. Write a failing test that describes the expected behavior
2. Run it — confirm it fails for the right reason
3. Write the minimum code to make it pass
4. Refactor while keeping tests green

TDD does not apply to: config files, one-off scripts, CLI argument parsing.

#### pytest Conventions

- Use `pytest` as the test framework.
- Test files mirror source structure: `src/loader.py` → `tests/test_loader.py`.
- Use fixtures for shared setup. Prefer factory functions over complex fixtures.
- Use `tmp_path` fixture for file operations in tests.
- Use `pytest.raises` for expected exceptions with match patterns.
- Mark slow tests with `@pytest.mark.slow` so they can be skipped during rapid iteration.

```python
def test_load_data_raises_on_missing_file(tmp_path: Path):
    missing = tmp_path / "nonexistent.csv"
    with pytest.raises(FileNotFoundError, match="not found"):
        load_data(missing)

def test_transform_normalizes_scores():
    raw = [{"name": "A", "score": 80}, {"name": "B", "score": 60}]
    result = transform(raw)
    assert result[0]["normalized_score"] == 1.0
```

### File Organization

<!-- Customize for your project structure -->

| What             | Where               |
| ---------------- | ------------------- |
| Pipeline modules | `src/`              |
| Configuration    | `src/config.py`     |
| Shared utilities | `src/utils.py`      |
| Type definitions | `src/types.py`      |
| Tests            | `tests/`            |
| Test fixtures    | `tests/conftest.py` |
