# ci-template-mixed

A starter **GitHub Actions CI** template for repos that may contain **Python** and/or **Node/Bun**.

## What it does

- Runs on PRs + pushes to `main`
- Python (if `pyproject.toml` or `requirements*.txt` exists):
  - `ruff` lint
  - `pytest` test
- Node/Bun (if `package.json` exists):
  - installs deps (`npm ci` by default; Bun supported if you enable it)
  - `npm test` (if present)
  - `npm run build` (if present)

## Setup for Python projects

Add at least one of:
- `pyproject.toml` (recommended)
- `requirements.txt`

Recommended `pyproject.toml` snippets:

```toml
[tool.ruff]
line-length = 100

[tool.pytest.ini_options]
addopts = "-q"
```

## Setup for Node projects

Make sure your `package.json` has scripts:

```json
{
  "scripts": {
    "test": "...",
    "build": "..."
  }
}
```

## Notes

This repo is meant to be copied into other repos, or used as a baseline and edited.
