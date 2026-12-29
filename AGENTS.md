# Agent Instructions

What this repository is and how it is laid out: [README.md](README.md).

- Human-facing replies are in Thai by default; keep code, commands and identifiers as they are.
- Never print, commit or copy secrets; environment files stay out of Git.
- Work on a branch and open a pull request. Merge only when every check on its latest commit passed.
- Fix what a check finds. Do not loosen, skip or delete the check.

## Commands

<!-- commands: platform-ci-workflows scripts/repo_standard.py -->
Python 3.13:

```bash
uv sync --locked --all-extras  # install
uvx ruff@0.17.1 format .  # format the code
uvx ruff@0.17.1 check .  # lint
uv run --no-sync python -m pytest -q --cov  # test, with coverage
uv run --no-sync python scripts/run_marketplace.py --dry-run --json > /dev/null  # offline dry run
```

The file layout, script names and formatters follow the shared
[repository standard](https://github.com/bookchaowalit/platform-ci-workflows/blob/main/standard/README.md).
