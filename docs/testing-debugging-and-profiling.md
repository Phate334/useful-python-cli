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

Short example:

```bash
python -m unittest tests.test_math -v
```

Use this to rerun one test module while fixing a small bug.

## `doctest`
Official docs: <https://docs.python.org/3/library/doctest.html#doctest-cli>

CLI:
```bash
python -m doctest [-v] file.py
```
Use cases:
1. Validate examples in docstrings.
2. Keep documentation and behavior aligned.

Short example:

```bash
python -m doctest -v utils.py
```

Use this to confirm the examples in a helper module still match real behavior.

## `pdb`
Official docs: <https://docs.python.org/3/library/pdb.html#pdb-cli>

CLI:
```bash
python -m pdb script.py
```
Use cases:
1. Step through failing scripts.
2. Inspect variable state at breakpoints.

Short example:

```bash
python -m pdb app.py
```

Use this to walk through a script that keeps failing at runtime.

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

Short example:

```bash
python -m trace --trace app.py
```

Use this to watch a small script execute line by line while you debug it.

## `tabnanny`
Official docs: <https://docs.python.org/3/library/tabnanny.html#module-tabnanny>

CLI:
```bash
python -m tabnanny path
```
Use cases:
1. Detect ambiguous indentation.
2. Prevent Tab/space syntax issues.

Short example:

```bash
python -m tabnanny src
```

Use this to check a project folder for mixed indentation before committing.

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

Short example:

```bash
python -m timeit "sum(range(100))"
```

Use this to get a quick timing baseline for a tiny expression in the terminal.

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

Short example:

```bash
python -m cProfile -o profile.prof app.py
```

Use this to save a profile run now and inspect the hotspots later.

## `pstats`
Official docs: <https://docs.python.org/3/library/profile.html#module-pstats>

CLI:
```bash
python -m pstats output.prof
```
Use cases:
1. Sort profiling stats by cumulative time.
2. Filter functions for focused analysis.

Short example:

```bash
python -m pstats profile.prof
```

Use this to open the saved stats browser, then sort by cumulative time to spot the slowest calls.
