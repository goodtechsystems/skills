---
name: python-quality
description: >-
  Activate this skill when working on Python code and quality standards apply:
  formatting, type checking, docstrings, or testing. Auto-trigger when writing
  or reviewing Python functions, classes, or modules. Apply these rules
  whenever generating or modifying Python code.
---

# Python Quality Standards

## Formatting — `ruff`

Line length: **100**. Use `ruff` for both linting and formatting.

```bash
ruff check .          # lint
ruff format .         # format
ruff check --fix .    # auto-fix lint violations
```

Config (`pyproject.toml`):

```toml
[tool.ruff]
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "W", "I"]
```

## Type Checking — `ty`

```bash
ty check .
```

All public functions and methods must have fully annotated signatures. Use `from __future__ import annotations` for forward references. Never use `Any` unless unavoidable; annotate it with a comment explaining why.

## Docstrings — `interrogate` + NumPy Style

```bash
interrogate -v --fail-under 100 src/
```

All **public** functions, methods, and classes require a NumPy-style docstring. Private members (prefixed `_`) are exempt.

### Function / Method Template

```python
def function(param: int) -> str:
    """One-line summary.

    Parameters
    ----------
    param : int
        Description of param.

    Returns
    -------
    str
        Description of return value.

    Raises
    ------
    ValueError
        When and why this is raised.

    Examples
    --------
    >>> function(1)
    'result'
    """
```

- `Parameters`, `Returns` — always required.
- `Raises` — required when exceptions are explicitly raised.
- `Examples` — required for non-trivial public APIs.

### Class Template

```python
class MyClass:
    """One-line summary.

    Attributes
    ----------
    attr : type
        Description.

    Parameters
    ----------
    param : type
        Description.
    """
```

- `Attributes` — required for classes with public instance attributes.

### Rules

- First line is a concise imperative sentence ending in `.`
- No blank line between the definition and the opening `"""`.
- Sections appear in order: summary, extended description (optional), Parameters, Returns, Raises, Attributes (classes), Examples.

## Style — PEP 8

Follow PEP 8. Key points enforced by `ruff`:

- 4-space indentation; no tabs.
- Two blank lines between top-level definitions; one between methods.
- Imports: stdlib → third-party → local, each group separated by a blank line.
- `snake_case` for functions/variables, `PascalCase` for classes, `UPPER_SNAKE` for constants.
- Avoid mutable default arguments.

## Testing — `pytest` + `pytest-cov`

```bash
pytest                                      # run tests
pytest --cov=src --cov-report=term-missing  # with coverage
```

- Test files: `tests/test_<module>.py`; test functions: `test_<behavior>`.
- **Minimum coverage: 90%.**
- Use `pytest.mark.parametrize` for data-driven cases.
- Prefer `pytest.raises` for exception assertions.

Config (`pyproject.toml`):

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.coverage.run]
source = ["src"]

[tool.coverage.report]
fail_under = 90
```
