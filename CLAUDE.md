# CLAUDE.md

## Project Overview

Course exercise repository for Real Python's **"Introduction to Python"** (Book 1). Contains practice exercises, solutions, and reference materials organized by chapter. All code is Python using only the standard library.

## Repository Structure

```
book1-exercises/
├── chp01/          # Chapter 1  - Basic exercises
├── chp03/          # Chapter 3  - String operations
├── chp04/          # Chapter 4  - String methods
├── chp05/          # Chapter 5  - Functions
├── chp07/          # Chapter 7  - Functions & loops
├── chp08/          # Chapter 8  - Data structures
├── chp09/          # Chapter 9  - File I/O
│   ├── practice_files/   # Test data (CSV, TXT, images)
│   └── solutions/
├── chp11/          # Chapter 11 - Working with PDFs
│   ├── practice_files/   # PDF samples
│   └── solutions/
├── chp12/          # Chapter 12
├── chp13/          # Chapter 13
├── chp14/          # Chapter 14 - CSV processing
│   ├── practice_files/
│   └── solutions/
├── chp15/          # Chapter 15 - File I/O & GUI (tkinter)
├── chp18/          # Chapter 18 - Regular expressions
├── chp19/          # Chapter 19 - Object-oriented programming
├── _old/           # Archived Python 2/3 course materials
└── readme.md
```

## Conventions

### File Naming

- **Numbered exercises:** `<chapter>-<exercise>.py` (e.g., `7-3.py`, `13-2.py`)
- **Named exercises:** `snake_case.py` (e.g., `coin_toss.py`, `dog_class.py`)
- **Chapter directories:** `chpNN/` (e.g., `chp01/`, `chp19/`)
- Some chapters have `practice_files/` and `solutions/` subdirectories

### Code Style

- Python 3 (`.format()` and f-strings for string formatting)
- `snake_case` for variables and functions
- `CamelCase` for class names
- Triple-quoted docstrings (`'''description'''`)
- File-level comments describing purpose and chapter number
- Standard library only — no third-party dependencies

### Standard Library Modules Used

`os`, `re`, `random`, `tkinter`, `csv` (implied by exercises)

## Development Notes

- **No build system** — standalone Python scripts, run individually with `python <file>.py`
- **No test framework** — exercises are meant to be run and verified manually
- **No linter/formatter configured** — no `pyproject.toml`, `setup.py`, or `requirements.txt`
- **No third-party dependencies** — everything uses the Python standard library
- **Virtual environments** are gitignored (`py3venv`, `env`)

## Running Exercises

Each `.py` file is a standalone script:

```sh
python chp05/invest.py
python chp19/dog_class.py
```

Some exercises depend on files in their chapter's `practice_files/` directory — run them from the chapter directory or ensure paths resolve correctly.

## Git

- Default branch: `master`
- `.gitignore` excludes: `py3venv`, `env`, `*.pyc`, `__pycache__/`, `.DS_Store`
