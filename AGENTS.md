# AGENTS.md

## Project context

This repository contains sample code and data for the book 「実証ビジネス・エコノミクス」.

The current working branch is `experiment/python-port`.

The goal of this branch is to reproduce textbook analyses in Python using marimo notebooks. This is for personal learning. It is not necessary to strictly port the original R or MATLAB code line by line.

## Working rules

- Use provided CSV / Excel data files whenever possible.
- Use marimo notebooks for executable analysis.
- Prefer clarity, reproducibility, and educational value over exact one-to-one translation.
- Preserve original R / MATLAB files and data files unless explicitly asked to modify them.
- Keep changes small and reviewable.
- Explain planned file changes before editing when the task is non-trivial.

## Environment

- Use `uv` for Python dependency management.
- `pyproject.toml` and `uv.lock` are tracked project files.
- Do not commit `.venv/`, `.env`, `.env.*`, or `.envrc`.

## Preferred libraries

Use these where appropriate:

- pandas
- numpy
- scipy
- statsmodels
- linearmodels
- scikit-learn
- matplotlib
- seaborn
- pyarrow
- openpyxl
- pyreadr

## Notebook conventions

- Prefer chapter-based notebook names such as `notebooks/chXX_<topic>.py`.
- Use marimo-compatible Python notebook files.
- Add markdown cells explaining:
  - what data is used,
  - what the analysis does,
  - which textbook section or sample analysis it corresponds to,
  - what assumptions are being made.

## Verification

After editing:

- Run relevant checks with `uv run`.
- Suggest the command to open the notebook with marimo, for example:

  `uv run marimo edit notebooks/chXX_<topic>.py`

- Summarize changed files.
- Clearly mention incomplete parts, assumptions, and verification gaps.
