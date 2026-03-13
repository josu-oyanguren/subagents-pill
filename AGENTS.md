---
applyTo: "**"
---

# Project-Specific Instructions

This document provides project-specific conventions, tooling, and commands for development.

## Project Tooling

### Package Manager

- **Tool**: `uv` (Python package manager)
- **Why**: Fast, reliable Python dependency management

### Test Framework

- **Framework**: `pytest`
- **Command to run tests**: `uv run pytest`
- **Command for verbose output**: `uv run pytest -v`
- **Command for watching tests**: `uv run pytest --watch` (if pytest-watch is installed)

### Code Quality Tools

- **Linter**: TBD (configure as project needs)
- **Formatter**: TBD (configure as project needs)
- **Type Checker**: TBD (configure as project needs)

## Project Structure

```
./
├── src/              # Application source code
├── tests/            # Test files (mirror src/ structure when possible)
├── .ignore/
│   └── ai/
│       └── plan.md   # Development plan memory
├── .github/
│   └── agents/       # Agent definitions
└── pyproject.toml    # Project metadata and dependencies
```

### Key Directories

- **`src/`**: Place implementation code here (organized by module)
- **`tests/`**: Place test files here (mirror `src/` structure)
- **`.ignore/ai/plan.md`**: The single source of truth for development—do not delete

## Testing Conventions

### Test File Naming

- Test files match the module they test: `src/module.py` → `tests/test_module.py`
- Test functions start with `test_`: `test_my_feature()`
- Test class names start with `Test`: `class TestMyFeature:`

### Running Tests

| Purpose                   | Command                              |
| ------------------------- | ------------------------------------ |
| Run all tests             | `uv run pytest`                      |
| Run specific file         | `uv run pytest tests/test_module.py` |
| Run with verbose output   | `uv run pytest -v`                   |
| Run with coverage         | `uv run pytest --cov=src`            |
| Watch mode (if available) | `uv run pytest --watch`              |

### Test Output Expectations

- **Red Phase**: All new tests should `FAILED` (✗)
- **Green Phase**: All tests should `PASSED` (✓)
- **Refactor Phase**: All tests should remain `PASSED` (✓)

## Code Conventions

### Language

- **All code and comments must be in English** (even if the team communicates in other languages)
- Includes: variable names, function names, class names, docstrings, comments

### Python Style

- Follow **PEP 8** for formatting
- Use **type hints** for function signatures
- Use **docstrings** for classes and complex functions (Google style)
- Prefer **pathlib.Path** over `os.path`
- Use **f-strings** for string formatting

### Example Function

```python
def calculate_total(items: list[float]) -> float:
    """Calculate the sum of all items.

    Args:
        items: List of numeric values to sum.

    Returns:
        The sum of all items.
    """
    return sum(items)
```

## Troubleshooting

| Issue                          | Debug Command                               |
| ------------------------------ | ------------------------------------------- |
| Unsure which tests are failing | `uv run pytest -v`                          |
| Need to see test output        | `uv run pytest -v -s`                       |
| Tests hang or timeout          | `uv run pytest --timeout=10`                |
| Need code coverage report      | `uv run pytest --cov=src --cov-report=html` |

## Adding New Dependencies

If additional packages are needed:

- Add to `pyproject.toml` using `uv add <package>`
- Do NOT add to code without updating `pyproject.toml`
- Test after any dependency addition: `uv run pytest`

## Important Practices

- ✅ **Always run tests to verify changes**
- ✅ **Check `.ignore/ai/plan.md` before major decisions**
- ✅ **Follow existing code patterns in the project**
- ❌ **Never delete `.ignore/ai/plan.md`**
- ❌ **Never skip test verification**
