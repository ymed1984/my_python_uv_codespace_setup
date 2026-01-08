# CLAUDE.md - AI Assistant Guide for Python UV Codespace Template

**Last Updated**: 2026-01-08
**Version**: 1.0.0
**Status**: Active

## Project Overview

This is a **GitHub Codespaces template** for Python development using **uv** (ultra-fast Python package manager). The project provides a pre-configured development environment that synchronizes dependencies at build time, ensuring developers can start coding immediately with all required modules installed.

### Key Technologies
- **Python**: 3.12 (3.12.x < 3.13)
- **Package Manager**: uv
- **Container Platform**: GitHub Codespaces / DevContainers
- **Code Quality**: Ruff (linter and formatter)
- **Version Control**: Git with structured branch workflows

---

## Repository Structure

```
my_python_uv_codespace_setup/
├── .devcontainer/
│   ├── devcontainer.json       # Codespaces configuration
│   └── Dockerfile              # Container setup with uv installation
├── .venv/                      # Virtual environment (gitignored)
├── docs/
│   ├── study_github.md         # Git workflow documentation
│   ├── operating_instruction_for_uv.md  # UV usage rules
│   └── explanation_devcontainer.md      # DevContainer explanation
├── src/
│   └── main/
│       └── main.py             # Main application code
├── tests/
│   └── test.py                 # Test files
├── .gitignore                  # Git exclusions
├── pyproject.toml              # Project metadata and dependencies
├── uv.lock                     # Locked dependency versions
└── README.md                   # User-facing documentation
```

### Directory Purpose

- **`.devcontainer/`**: Contains all Codespaces/DevContainer configuration
- **`src/`**: All source code files (organized by modules/packages)
- **`tests/`**: Test scripts and test files
- **`docs/`**: Documentation files (Japanese and English)
- **`.venv/`**: Virtual environment (auto-created by uv, excluded from git)

---

## Development Environment

### Codespaces Configuration

The environment is built using:
1. **Base Image**: `mcr.microsoft.com/devcontainers/python:1-3.12-bookworm`
2. **uv Installation**: Installed globally via curl script at `/usr/local/bin`
3. **Lifecycle Hooks**:
   - `onCreateCommand`: Sets up uv cache directory with proper permissions
   - `postCreateCommand`: Runs `uv sync --locked` to install dependencies

### VS Code Extensions (Browser)

Pre-installed extensions in Codespaces:
- `ms-python.python` - Python language support
- `charliermarsh.ruff` - Ruff linter/formatter

### Python Interpreter

- **Path**: `${workspaceFolder}/.venv/bin/python`
- **Activation**: Terminal automatically activates virtual environment
- **Managed by**: uv (creates and manages `.venv/`)

---

## Dependency Management with UV

### Core Principles

1. **Locked Dependencies**: All installations use `uv sync --locked` to ensure reproducibility
2. **Version Control**: Both `pyproject.toml` and `uv.lock` must be committed together
3. **Cache Persistence**: UV cache is mounted as a volume to speed up rebuilds

### Current Dependencies (Initial State)

```toml
[project]
name = "your-project"
version = "0.1.0"
requires-python = ">=3.12,<3.13"
dependencies = [
    "matplotlib>=3.10.8",
    "numpy>=2.4.0",
    "pandas>=2.3.3",
    "seaborn>=0.13.2",
]
```

### Adding Dependencies

When adding a new Python package:

```bash
uv add <module-name>
git add pyproject.toml uv.lock
git commit -m "Add <module-name> dependency"
```

**CRITICAL**: Always commit both `pyproject.toml` and `uv.lock` together when modifying dependencies.

### Removing Dependencies

```bash
uv remove <module-name>
git add pyproject.toml uv.lock
git commit -m "Remove <module-name> dependency"
```

### UV Cache Configuration

- **Cache Directory**: `/home/vscode/.cache/uv` (persisted via volume mount)
- **Link Mode**: `copy` (prevents hardlink warnings on different filesystems)
- **Environment Variables**:
  - `UV_CACHE_DIR=/home/vscode/.cache/uv`
  - `UV_LINK_MODE=copy`

---

## Development Workflows

### Git Branch Strategy

Based on `docs/study_github.md`, the project follows this workflow:

1. **Feature Development**:
   ```bash
   git switch -c <branch-name>    # Create and switch to new branch
   # Make changes...
   git add <files>
   git commit -m "descriptive message"
   ```

2. **Merging to Main**:
   ```bash
   git switch main
   git merge <branch-name>         # Fast-forward by default
   # or
   git merge --no-ff <branch-name> # Create merge commit
   ```

3. **Pushing to Remote**:
   ```bash
   git push
   ```

### Branch Naming Conventions

- Claude AI branches: `claude/<description>-<sessionId>`
- Feature branches: Descriptive names (e.g., `add-data-visualization`)

### Commit Best Practices

- Use clear, descriptive commit messages
- Commit related changes together
- Always include both `pyproject.toml` and `uv.lock` when dependencies change
- Test code before committing

### Handling Accidental Main Branch Edits

If you made changes on `main` but meant to work on a branch:

```bash
git stash                    # Save changes
git switch -c <branch-name>  # Create new branch
git stash pop                # Apply saved changes
```

---

## Code Quality Standards

### Ruff Configuration

```toml
[tool.ruff]
line-length = 100
```

- **Line Length**: Maximum 100 characters
- **Tool**: Ruff handles both linting and formatting
- **Integration**: VS Code extension provides real-time feedback

### Testing

- **Test Directory**: `tests/`
- **Convention**: Test files should mirror source structure
- **Current State**: Minimal test setup (to be expanded as needed)

---

## Key Configuration Files

### `.devcontainer/devcontainer.json`

**Purpose**: Defines the Codespaces development environment

**Key Sections**:
- `build.dockerfile`: References the Dockerfile
- `mounts`: Persists uv cache across rebuilds
- `containerEnv`: Sets UV environment variables
- `onCreateCommand`: Initializes cache directory
- `postCreateCommand`: Syncs dependencies with `uv sync --locked`
- `customizations.vscode`: Configures VS Code settings and extensions

### `.devcontainer/Dockerfile`

**Purpose**: Builds the container image with Python 3.12 and uv

**Note**: The uv installation uses a curl script from `astral.sh`. This may need adjustment for corporate/restricted networks.

### `pyproject.toml`

**Purpose**: Python project metadata and dependency declarations

**Format**: PEP 621 compliant
- `[project]`: Project metadata and dependencies
- `[tool.ruff]`: Ruff configuration

### `uv.lock`

**Purpose**: Locks exact versions of all dependencies and sub-dependencies

**Critical**: Must be committed whenever `pyproject.toml` changes
**Usage**: Ensures reproducible builds via `uv sync --locked`

### `.gitignore`

**Excluded from version control**:
- `.venv/` - Virtual environment
- `__pycache__/`, `*.pyc` - Python bytecode
- `.pytest_cache/`, `.ruff_cache/`, `.mypy_cache/` - Tool caches
- `.coverage`, `dist/`, `build/`, `*.egg-info/` - Build artifacts

---

## AI Assistant Guidelines

### When Working in This Repository

1. **Always Read Before Editing**
   - Use `Read` tool on files before making changes
   - Understand existing code structure and conventions

2. **Respect the Dependency System**
   - When adding Python packages, use `uv add <package>`
   - Always stage both `pyproject.toml` and `uv.lock` together
   - Never manually edit `uv.lock`

3. **Follow Git Conventions**
   - Work on feature branches, not directly on `main`
   - Branch names for Claude should follow: `claude/<description>-<sessionId>`
   - Write clear, descriptive commit messages
   - Commit related changes together

4. **Code Quality**
   - Respect the 100-character line length limit
   - Follow Ruff's recommendations
   - Add tests for new functionality in `tests/`
   - Keep code simple and focused (avoid over-engineering)

5. **File Organization**
   - Source code goes in `src/` (organized by module)
   - Tests go in `tests/` (mirroring source structure)
   - Documentation goes in `docs/`
   - Never create unnecessary files

6. **Environment Awareness**
   - Python interpreter is at `.venv/bin/python`
   - Virtual environment auto-activates in terminal
   - UV commands should be preferred over pip
   - Cache is persisted at `/home/vscode/.cache/uv`

### Common Tasks Reference

**Adding a new dependency**:
```bash
uv add <package-name>
git add pyproject.toml uv.lock
git commit -m "Add <package-name> for <reason>"
```

**Removing a dependency**:
```bash
uv remove <package-name>
git add pyproject.toml uv.lock
git commit -m "Remove unused <package-name>"
```

**Running Python code**:
```bash
.venv/bin/python src/main/main.py
# or if venv is activated:
python src/main/main.py
```

**Checking code quality**:
```bash
ruff check .
ruff format .
```

### What NOT to Do

❌ **Do not** manually edit `uv.lock`
❌ **Do not** use `pip install` (use `uv add` instead)
❌ **Do not** commit `.venv/` or other ignored files
❌ **Do not** push directly to `main` without merging
❌ **Do not** create unnecessary documentation files
❌ **Do not** add dependencies without committing lock file
❌ **Do not** exceed 100-character line length

### Debugging Common Issues

**Issue**: Dependencies not found after rebuild
- **Solution**: Run `uv sync --locked` manually

**Issue**: UV cache warnings about hardlinks
- **Solution**: Already configured with `UV_LINK_MODE=copy`

**Issue**: Wrong Python interpreter
- **Solution**: VS Code should auto-detect `.venv/bin/python`; reload window if needed

**Issue**: Codespace doesn't reflect repository name changes
- **Solution**: Push changes, delete Codespace, recreate new one

---

## Project Documentation References

For more detailed information, see:

- **`README.md`**: User-facing project overview and setup instructions
- **`docs/study_github.md`**: Git workflow and branching strategies (Japanese)
- **`docs/operating_instruction_for_uv.md`**: UV usage rules for developers
- **`docs/explanation_devcontainer.md`**: DevContainer configuration details (Japanese)

---

## Project Status and Maintenance

**Current State**: Template/starter project with minimal example code

**Intended Use**: Starting point for Python data science/analysis projects in Codespaces

**Expansion Areas**:
- Source code in `src/main/`
- Test coverage in `tests/`
- Additional documentation as needed
- Custom dependencies per project requirements

---

## Quick Reference

| Task | Command |
|------|---------|
| Add dependency | `uv add <package>` |
| Remove dependency | `uv remove <package>` |
| Sync dependencies | `uv sync --locked` |
| Create branch | `git switch -c <name>` |
| Merge branch | `git switch main && git merge <name>` |
| Lint code | `ruff check .` |
| Format code | `ruff format .` |
| Run Python file | `python src/main/main.py` |

---

*This document is maintained for AI assistants (like Claude) working in this repository. Keep it updated when significant project changes occur.*
