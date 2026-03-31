# Testing, Debugging, and Profiling

Minimum Python version: **3.8+**

## Modules covered

- `unittest`, `doctest`
- `pdb`, `trace`, `tabnanny`
- `timeit`, `cProfile`, `profile`, `pstats`

## `unittest`
Official docs: <https://docs.python.org/3/library/unittest.html#unittest-command-line-interface>

CLI:
```bash
python -m unittest [discover|module|Class.test_method]
```
Common parameters:
- `-v`: verbose output.
- `-k PATTERN`: filter tests by pattern.

Use cases:
1. Run all tests in a project.
2. Execute one test for quick debugging.

## `doctest`
Official docs: <https://docs.python.org/3/library/doctest.html#doctest-cli>

CLI:
```bash
python -m doctest [-v] file.py
```
Use cases:
1. Validate examples in docstrings.
2. Keep documentation and behavior aligned.

## `pdb`
Official docs: <https://docs.python.org/3/library/pdb.html#pdb-cli>

CLI:
```bash
python -m pdb script.py
```
Use cases:
1. Step through failing scripts.
2. Inspect variable state at breakpoints.

## `trace`
Official docs: <https://docs.python.org/3/library/trace.html#trace-cli>

CLI:
```bash
python -m trace --trace script.py
```
Common parameters:
- `--trace`: show executed lines.
- `--count`: collect execution counts.

Use cases:
1. Understand runtime control flow.
2. Generate basic coverage stats.

## `tabnanny`
Official docs: <https://docs.python.org/3/library/tabnanny.html#module-tabnanny>

CLI:
```bash
python -m tabnanny path
```
Use cases:
1. Detect ambiguous indentation.
2. Prevent Tab/space syntax issues.

## `timeit`
Official docs: <https://docs.python.org/3/library/timeit.html#timeit-command-line-interface>

CLI:
```bash
python -m timeit [setup_statement] statement
```
Common parameters:
- `-n`: loops per timing batch.
- `-r`: number of repeats.

Use cases:
1. Compare two short implementations.
2. Measure micro-optimizations.

## `cProfile` and `profile`
Official docs: <https://docs.python.org/3/library/profile.html#module-cProfile>

CLI:
```bash
python -m cProfile [-o output.prof] script.py
python -m profile script.py
```
Use cases:
1. Capture runtime hotspots.
2. Keep profile output for later analysis.

## `pstats`
Official docs: <https://docs.python.org/3/library/profile.html#module-pstats>

CLI:
```bash
python -m pstats output.prof
```
Use cases:
1. Sort profiling stats by cumulative time.
2. Filter functions for focused analysis.
