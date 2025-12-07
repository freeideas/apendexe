# apendexe

Create single-file Windows executables from Python scripts.

## Why

Distributing Python scripts to end users is painful:
- "Install Python 3.x"
- "Run `pip install` these dependencies"
- "Now run `python script.py`"

**apendexe** solves this. You get one `.exe` file. Double-click it. It works.

## How

The executable contains:
- A small Rust stub
- Compressed `uv.exe` (Python package manager)
- Your Python script

On first run, it extracts to a temp directory and runs your script via `uv run --script`. Subsequent runs skip extraction.

## Specs

See `specs/` for technical details.
