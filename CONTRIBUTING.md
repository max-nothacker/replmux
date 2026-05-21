# Contributing to replmux

Thanks for helping out! `replmux` is a tiny, alpha-stage tool, so contributions stay lightweight. This page is both the contributor guide and the blueprint for filing issues.

## Getting help / asking questions

Open a [GitHub issue](https://github.com/eduardomazevedo/replmux/issues) for bugs, questions, or ideas. Search existing issues first — someone may have already raised it. For anything non-trivial, open an issue to discuss before writing code.

## Dev setup

`replmux` has zero runtime dependencies, targets Python 3.9+, and is managed with [`uv`](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/eduardomazevedo/replmux
cd replmux

# Create a venv and install the package + dev tools (build, pytest, ruff, twine)
uv sync                 # uses uv.lock
# or: uv venv && uv pip install -e .

# Run the tests
uv run pytest

# Lint and format
uv run ruff check .
uv run ruff format .
```

Tests live in `tests/`. The `replmux` console command is the entry point (`replmux.cli:main`).

## Reporting a bug

Search existing issues first. If it's new, open an issue and fill in the template below. Keep it minimal — a short, copy-pasteable reproduction beats a long description.

**Title convention:** `[bug] <short summary>` (e.g. `[bug] replmux run hangs when server not started`)

```markdown
### Environment
- OS:                 # e.g. macOS 14.5 / Ubuntu 24.04 / WSL2
- Python:             # output of `python --version`
- replmux version:    # commit SHA you're on (`git rev-parse --short HEAD`)
- Running under tmux? # yes / no

### Steps to reproduce
1.
2.
3.
<!-- Smallest commands or code that triggers the bug. -->

### Expected
What you expected to happen.

### Actual
What actually happened.

### Severity
crash / data loss / wrong output / cosmetic

### Logs / traceback
<!-- Paste the full traceback or relevant output in a code block. -->
```

## Proposing changes (pull requests)

1. Branch from `main` with a descriptive name: `fix/<short-desc>` or `feat/<short-desc>`.
2. Keep PRs small and focused — one logical change per PR.
3. Add or update tests for behavior changes; make sure `uv run pytest` passes.
4. Make sure `uv run ruff check .` is clean and the code is `ruff format`-ed.
5. Link the related issue in the PR description (e.g. `Fixes #12`) and briefly say what changed and why.

## License

`replmux` is [MIT licensed](LICENSE). By contributing, you agree that your contributions are licensed under the MIT License.
