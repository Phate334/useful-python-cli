# AGENTS.md

## Project Overview

This repository is a collection of small, practical examples that demonstrate how Python standard library modules can be used as command-line tools.

The main goal is educational: show that many useful CLI workflows are already available through built-in Python modules, often via `python -m ...`, without requiring a large external toolchain.

Examples in this project should stay simple, runnable, and easy to learn from. Favor clarity over cleverness.

## Project Goals

- Showcase real command-line use cases powered by Python's built-in modules.
- Keep examples focused, minimal, and easy to reproduce.
- Help readers discover standard library tools they can use immediately.
- Prefer standard-library-first solutions whenever possible.

## Contribution Guidelines

When adding or updating examples:

- Prefer modules from the Python standard library.
- Include commands that can be run directly from the terminal.
- Keep explanations concise and practical.
- Choose examples that teach a clear CLI use case, such as formatting, inspection, file handling, serving content, archiving, or debugging.
- Avoid turning the repository into a general-purpose Python app unless a change clearly supports the teaching goal.

## Python Environment Policy

This project must use `uv` for Python environment and package management.

Use `uv` for:

- creating or syncing the project environment
- installing or removing dependencies
- running Python scripts
- running third-party tools
- executing one-off commands in the project environment

Preferred commands:

- `uv sync`
- `uv add <package>`
- `uv remove <package>`
- `uv run python main.py`
- `uv run <tool>`

Do not use:

- `pip install ...`
- `python -m pip ...`
- ad-hoc virtual environment workflows outside `uv`, unless there is a strong and documented reason

## Implementation Notes

- Keep the repository approachable for beginners.
- Use clear file names and straightforward examples.
- If third-party packages are introduced, they should support development or documentation needs and should still be managed through `uv`.
- New documentation should be written in clear English unless a file has a reason to use another language.

## Decision Standard

When making changes, ask:

1. Does this help demonstrate a useful Python CLI capability?
2. Is the example easy to run with `uv`?
3. Does it keep the repository lightweight and educational?

If the answer is not clearly yes, simplify the change.
