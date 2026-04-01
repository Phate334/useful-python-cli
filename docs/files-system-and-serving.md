# Files, System Info, and Quick Serving

Minimum Python version: **3.8+**

## Modules covered

- `filecmp`, `fileinput`
- `http.server`, `webbrowser`
- `platform`, `site`, `sysconfig`, `venv`, `runpy`

## `filecmp`
Official docs: <https://docs.python.org/3/library/filecmp.html#module-filecmp>

CLI:
```bash
python -m filecmp path_a path_b
```
Use cases:
1. Compare generated output files.
2. Check whether two directories differ.

Short example:

```bash
python -m filecmp report-draft.txt report-final.txt
```

Use this to check whether two exported reports actually differ before sending them.

## `fileinput`
Official docs: <https://docs.python.org/3/library/fileinput.html#module-fileinput>

CLI:
```bash
python -m fileinput [files ...]
```
Use cases:
1. Stream multiple files as one input source.
2. Build line-based filter pipelines.

Short example:

```bash
python -m fileinput notes-monday.txt notes-tuesday.txt
```

Use this to read two small note files as one continuous stream in the terminal.

## `http.server`
Official docs: <https://docs.python.org/3/library/http.server.html#http-server-cli>

CLI:
```bash
python -m http.server [port] [--bind ADDRESS] [--directory DIR]
```
Common parameters:
- `port`: listening port (default 8000).
- `--bind`: bind address.
- `--directory`: serve a specific directory.

Use cases:
1. Share static files on local network.
2. Preview generated docs/site output.

Short example:

```bash
python -m http.server 8000 --directory docs
```

Use this to preview your docs folder in a browser during a quick review.

## `webbrowser`
Official docs: <https://docs.python.org/3/library/webbrowser.html#webbrowser-cli>

CLI:
```bash
python -m webbrowser URL
```
Use cases:
1. Open generated reports from scripts.
2. Trigger browser-based auth callbacks.

Short example:

```bash
python -m webbrowser report.html
```

Use this to open a local HTML report without hunting for it in your file manager.

## `platform`
Official docs: <https://docs.python.org/3/library/platform.html#platform-cli>

CLI:
```bash
python -m platform
```
Use cases:
1. Print OS and architecture details.
2. Collect environment diagnostics.

Short example:

```bash
python -m platform
```

Use this to copy your OS and Python platform details into a bug report.

## `site`
Official docs: <https://docs.python.org/3/library/site.html#site-commandline>

CLI:
```bash
python -m site [--user-base] [--user-site]
```
Use cases:
1. Inspect module search paths.
2. Diagnose package location issues.

Short example:

```bash
python -m site --user-site
```

Use this to see where user-level packages are being installed on your machine.

## `sysconfig`
Official docs: <https://docs.python.org/3/library/sysconfig.html#sysconfig-cli>

CLI:
```bash
python -m sysconfig
```
Use cases:
1. Inspect Python build/install paths.
2. Check include/library locations.

Short example:

```bash
python -m sysconfig
```

Use this to inspect where your Python installation keeps headers and libraries.

## `venv`
Official docs: <https://docs.python.org/3/library/venv.html#venv-cli>

CLI:
```bash
python -m venv .venv
```
Common parameters:
- `--clear`: clear existing target directory.
- `--upgrade`: upgrade environment in place.

Use cases:
1. Isolate project dependencies.
2. Rebuild clean environments for reproducibility.

Short example:

```bash
python -m venv .venv
```

Use this to spin up a fresh virtual environment for a small side project.

## `runpy`
Official docs: <https://docs.python.org/3/library/runpy.html#module-runpy>

CLI:
```bash
python -m runpy module_name
```
Use cases:
1. Run modules by name in scripts.
2. Validate package entry points quickly.

Short example:

```bash
python -m runpy calendar 2026 4
```

Use this to check how a module behaves when launched by name from the command line.
