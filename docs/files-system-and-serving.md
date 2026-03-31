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

## `fileinput`
Official docs: <https://docs.python.org/3/library/fileinput.html#module-fileinput>

CLI:
```bash
python -m fileinput [files ...]
```
Use cases:
1. Stream multiple files as one input source.
2. Build line-based filter pipelines.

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

## `webbrowser`
Official docs: <https://docs.python.org/3/library/webbrowser.html#webbrowser-cli>

CLI:
```bash
python -m webbrowser URL
```
Use cases:
1. Open generated reports from scripts.
2. Trigger browser-based auth callbacks.

## `platform`
Official docs: <https://docs.python.org/3/library/platform.html#platform-cli>

CLI:
```bash
python -m platform
```
Use cases:
1. Print OS and architecture details.
2. Collect environment diagnostics.

## `site`
Official docs: <https://docs.python.org/3/library/site.html#site-commandline>

CLI:
```bash
python -m site [--user-base] [--user-site]
```
Use cases:
1. Inspect module search paths.
2. Diagnose package location issues.

## `sysconfig`
Official docs: <https://docs.python.org/3/library/sysconfig.html#sysconfig-cli>

CLI:
```bash
python -m sysconfig
```
Use cases:
1. Inspect Python build/install paths.
2. Check include/library locations.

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

## `runpy`
Official docs: <https://docs.python.org/3/library/runpy.html#module-runpy>

CLI:
```bash
python -m runpy module_name
```
Use cases:
1. Run modules by name in scripts.
2. Validate package entry points quickly.
