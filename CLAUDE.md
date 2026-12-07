# CLAUDE.md - Jupyter Notebook Development Guide

This file provides guidance for AI assistants working in this repository.

## Project Overview

Jupyter Notebook v7 is a web-based interactive computing environment. It is a major redesign of classic Notebook v6, built on top of JupyterLab 4 components for the frontend and Jupyter Server for the Python backend.

**Current version:** 7.5.0-alpha.0
**License:** BSD-3-Clause
**Python support:** 3.9, 3.10, 3.11, 3.12, 3.13

---

## Repository Structure

```
notebook/                    # Core Python package (server extension)
  app.py                     # Main JupyterNotebookApp class
  _version.py                # Version (managed by hatchling)
  custom/                    # Directory for user customizations

packages/                    # TypeScript/JavaScript monorepo (14 packages)
  application/               # Core application logic
  application-extension/     # JupyterLab extension: app
  notebook-extension/        # JupyterLab extension: notebook UI
  tree/                      # File browser tree component
  tree-extension/            # JupyterLab extension: file browser
  ui-components/             # Shared UI component library
  lab-extension/             # Main JupyterLab extension bundle
  console-extension/         # Console/REPL extension
  docmanager-extension/      # Document manager extension
  documentsearch-extension/  # Document search extension
  help-extension/            # Help extension
  terminal-extension/        # Terminal extension
  _metapackage/              # Aggregates all packages

app/                         # Webpack build configuration and output
  webpack.config.js          # Development webpack config
  webpack.prod.config.js     # Production webpack config

tests/                       # Python unit tests (pytest)
ui-tests/                    # Playwright end-to-end tests
docs/                        # Sphinx documentation (MyST Markdown)
buildutils/                  # TypeScript build utilities and release scripts
jupyter-config/              # Jupyter server configuration files
.github/workflows/           # GitHub Actions CI/CD pipelines
```

---

## Development Environment Setup

### Prerequisites

Use [Pixi](https://pixi.sh) or conda/mamba for environment management:

```bash
# Recommended: create isolated environment
mamba create -n notebook -c conda-forge python nodejs -y
mamba activate notebook
```

### Full Development Install

```bash
# Install Python package in editable mode with all extras
pip install -e ".[dev,docs,test]"

# Install JavaScript dependencies
jlpm                   # equivalent to yarn install

# Build all TypeScript/JS packages
jlpm build

# Link extensions for development
jlpm develop
jupyter server extension enable notebook

# Verify installation
jupyter notebook --version
jupyter server extension list
```

### Watch Mode (for active frontend development)

```bash
jlpm watch             # Watches and rebuilds TypeScript packages on change
# In a separate terminal:
jupyter notebook       # Run the server
```

---

## Common Development Commands

### Python

```bash
# Run the application
jupyter notebook

# Install with specific extras
pip install -e ".[test]"       # testing dependencies only
pip install -e ".[docs]"       # documentation dependencies
pip install -e ".[dev,test,docs]"  # everything

# Linting and formatting
hatch run lint:build            # ruff lint + ruff format (via pre-commit)
hatch run typing:test           # mypy (via pre-commit)
```

### JavaScript/TypeScript (use `jlpm` not `npm` or `yarn` directly)

```bash
jlpm build             # Build all packages (Lerna + NX)
jlpm build:lib         # Build TypeScript libraries only
jlpm build:prod        # Production build
jlpm build:test        # Build for testing
jlpm build:utils       # Build buildutils
jlpm clean             # Clean all build artifacts
jlpm watch             # Watch mode for development
jlpm eslint            # Run ESLint (auto-fix)
jlpm eslint:check      # Run ESLint (check only, no fix)
jlpm prettier          # Run Prettier (auto-fix)
jlpm prettier:check    # Run Prettier (check only)
```

### Documentation

```bash
hatch run docs:build   # Build Sphinx docs
hatch run docs:serve   # Serve previously built docs at localhost:8000
```

---

## Testing

### Python Tests

```bash
# Run all tests
pytest -vv

# Run with coverage (required: >=78%)
hatch run cov:test

# Run specific test file
pytest tests/test_app.py -vv

# Run with timeout (default: 300s)
pytest --timeout=300
```

Test configuration is in `pyproject.toml` under `[tool.pytest.ini_options]`.

### JavaScript/TypeScript Tests

```bash
jlpm run build:test && jlpm run test
```

### UI / End-to-End Tests (Playwright)

`ui-tests/` is not part of the root Yarn workspace, so its dependencies must be installed separately:

```bash
cd ui-tests
jlpm                           # install ui-tests dependencies
jlpm playwright install        # install browsers (first time only)

# Run all UI tests
jlpm test

# Run with debug mode
jlpm test:debug

# Run specific test file
jlpm test -- test/notebook.spec.ts
```

Configuration: `ui-tests/playwright.config.ts` and `ui-tests/jupyter_server_config.py`.

---

## Code Quality Standards

### Python

- **Formatter:** [Ruff](https://docs.astral.sh/ruff/) (replaces Black + isort)
- **Linter:** Ruff
- **Type checker:** mypy (strict where applied)
- **Docstring coverage:** interrogate
- **Spelling:** codespell

Configuration in `pyproject.toml` under `[tool.ruff]` and `[tool.mypy]`.

### JavaScript/TypeScript

- **Formatter:** [Prettier](https://prettier.io/) — config in `.prettierrc` (single quotes)
- **Linter:** [ESLint](https://eslint.org/) — config in `.eslintrc.js`
- **TypeScript:** strict mode enabled; config in `tsconfigbase.json`
- **Target:** ES2018

### Pre-commit Hooks

Pre-commit runs automatically on `git commit`. Install hooks with:

```bash
pre-commit install
```

Hooks configured in `.pre-commit-config.yaml`:
- Basic file checks (AST validity, merge conflicts, case conflicts)
- Ruff lint + format (Python)
- Prettier (TypeScript/JavaScript/JSON/CSS/Markdown)
- mypy (manual stage, run with `pre-commit run --hook-stage manual mypy`)
- codespell (spelling)
- check-jsonschema (GitHub workflow validation)

To run all hooks manually:
```bash
pre-commit run --all-files
```

---

## Architecture

### Backend (Python)

The Python package is a **Jupyter Server extension**. Key entry points:

- `notebook/app.py` — `JupyterNotebookApp` class (extends `LabServerApp` from `jupyterlab_server`)
- `notebook/__main__.py` — CLI entry point (`jupyter notebook`)
- The server itself is provided by `jupyter_server`; Notebook adds configuration and the frontend

### Frontend (TypeScript/React)

The frontend is a **JupyterLab application** with custom extensions:

- Built with JupyterLab's extension system (Lumino widgets + React)
- 14 packages managed as a monorepo with Lerna + NX
- Each `packages/*` directory is a separate npm package
- `packages/lab-extension/` bundles everything into the final JupyterLab extension
- `app/` contains the Webpack configuration that produces `notebook/static/`

**Data flow:** `packages/* (TypeScript)` → compiled to `*/lib/` → bundled by Webpack in `app/` → output to `notebook/static/` → served by Jupyter Server.

### Extension System

Notebook registers itself as a Jupyter Server extension (`notebook.extension`) and as a JupyterLab federated extension. The Python package includes:
- `notebook/labextension/` — pre-built lab extension assets
- `notebook/static/` — static web assets (generated, not committed)
- `jupyter-config/` — server configuration to enable extensions

---

## Monorepo Package Management

### Adding Dependencies

For TypeScript packages:
```bash
cd packages/<package-name>
jlpm add <dependency>       # runtime dependency
jlpm add -D <dependency>    # dev dependency
```

For the root workspace (shared dev tools):
```bash
# Edit package.json directly, then:
jlpm
```

### Dependency Constraints

- React resolved to `^18.2.0` (workspace resolution in root `package.json`; `18.0.26` is `@types/react`)
- Yjs resolved to `^13.5.40`
- JupyterLab pinned to `>=4.5.0a1,<4.6` (Python) and matching npm versions
- Node.js version: 22.x (managed via Pixi/pixi.lock)
- Yarn v3+ is required (see `.yarnrc.yml`, uses `node-modules` linker)

### NX Build Cache

NX caches: `build`, `build:prod`, `build:lib`, `build:labextension`. Run `jlpm nx reset` to clear cache if builds behave unexpectedly.

---

## CI/CD Pipeline

GitHub Actions workflows in `.github/workflows/`:

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | push, PR, daily | Main CI: test, lint, coverage, docs |
| `ui-tests.yml` | push, PR | Playwright E2E tests |
| `publish-release.yml` | manual (`workflow_dispatch`) | Publish to PyPI |
| `prep-release.yml` | manual | Prepare release branch |
| `check-release.yml` | PR | Validate release PRs |

**Branch protection:** The `Tests Check` job in `build.yml` is a required status check. All test jobs must pass.

**Coverage threshold:** 78% minimum (enforced by `fail_under = 78` in `pyproject.toml`).

---

## Release Process

Releases are managed with custom buildutils scripts:

```bash
# Bump version — valid specifiers: major, minor, release, build, patch, next
jlpm run release:bump <version-spec>

# Shortcut for patch bump
jlpm run release:patch
```

See `RELEASE.md` for the full release checklist.

---

## Key Conventions

### Python

- Follow PEP 8 (enforced by Ruff)
- Use type annotations for new code
- Docstrings required on public APIs (enforced by interrogate)
- Async handlers use Tornado coroutines; follow existing patterns in `app.py`

### TypeScript/JavaScript

- All new code in TypeScript (strict mode)
- React functional components with hooks (not class components)
- Follow Lumino widget patterns when extending JupyterLab
- Use `jlpm` instead of `yarn` or `npm` for consistency
- Do not commit build artifacts (`lib/`, `node_modules/`, `dist/`)

### Git

- Signed commits are configured (SSH signing)
- Use descriptive commit messages
- Run `pre-commit` before pushing
- Do not commit generated files in `notebook/static/` or `notebook/labextension/`

### File Encoding

- Python files: UTF-8
- All text files: LF line endings (enforced by `.gitattributes` where present)

---

## Troubleshooting

**Frontend not updating after code changes:**
```bash
jlpm clean && jlpm build
```

**Extension not loading:**
```bash
jupyter server extension list  # Check it's enabled
jlpm build                     # Rebuild Notebook's frontend (app/webpack.config.js)
```

**Pre-commit mypy failures:**
```bash
pre-commit run --hook-stage manual mypy --all-files
```

**NX build cache stale:**
```bash
jlpm nx reset
jlpm build
```

**Python import errors after editable install:**
```bash
pip install -e ".[dev,test]" --force-reinstall
```

See `docs/troubleshooting.md` for more.

---

## Additional Resources

- `CONTRIBUTING.md` — Contribution guidelines and detailed dev setup
- `RELEASE.md` — Release procedures
- `docs/` — Full Sphinx documentation
- [Jupyter Server docs](https://jupyter-server.readthedocs.io/)
- [JupyterLab extension tutorial](https://jupyterlab.readthedocs.io/en/latest/extension/extension_tutorial.html)
