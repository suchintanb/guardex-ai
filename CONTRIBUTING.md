# Contributing to GuardEx

We welcome contributions! This guide explains how to get started, the workflow we use, and the standards we expect.

---

## Overview

GuardEx is an open‑source content‑safety SDK. Your contributions help improve its reliability, features, and documentation.

---

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Git

### Development setup

```bash
# Clone the repository
git clone https://github.com/atliq/guardex-ai.git
cd guardex

# Create a virtual environment
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
# .venv\Scripts\activate    # Windows

# Install in editable mode with development extras
pip install -e "[dev,local]"
```

Run the test suite to ensure everything works:

```bash
pytest -q
```

---

## Reporting Issues

1. Search existing issues before opening a new one.
2. Use the appropriate template (bug report or feature request).
3. Provide a clear title, description, and a minimal reproducible example if applicable.
4. Include environment details (Python version, OS, GuardEx version).

---

## Pull Request Workflow

1. **Fork** the repository and create a branch off `main` (e.g., `feat/xyz` or `fix/abc`).
2. **Link** the PR to an existing issue using `Closes #<issue>` in the description.
3. **Write tests** for new functionality or bug fixes.
4. **Run the full test suite** (`pytest -q`).
5. **Format** code with `black` and lint with `ruff`.
6. **Update documentation** if you expose new public APIs.
7. **Submit** the PR; reviewers may request changes before merging.

### Commit Message Guidelines

- Use an imperative tone (e.g., `Add support for X`).
- Keep the subject line ≤ 72 characters.
- Include a body for non‑trivial changes.
- Reference related issues (`Fixes #123`).

---

## Code Style & Quality

- **Formatting**: `black` (default settings).
- **Linting**: `ruff` (default settings).
- **Type checking**: All public functions/classes must have type hints.
- **Docstrings**: Google‑style docstrings for public objects.
- **Tests**: Aim for high coverage; use `pytest` fixtures where appropriate.

---

## Documentation

- Documentation lives in the `docs/` directory and is built with MkDocs.
- When you add or change public APIs, update the corresponding SDK reference page.
- Run `mkdocs serve` locally to preview changes.

---

## Branch Strategy

- `main` is the stable branch.
- Short‑lived feature branches are merged via PR.
- Rebase your branch onto the latest `main` before merging.

---

## Security

If you discover a security issue, **do not** open a public issue. Follow the process described in [SECURITY.md](SECURITY.md).

---

## License

Contributions are licensed under the Apache License 2.0, the same as the project.

---

## Code of Conduct

All participants must adhere to the [Code of Conduct](CODE_OF_CONDUCT.md).

---

*Happy hacking!*
