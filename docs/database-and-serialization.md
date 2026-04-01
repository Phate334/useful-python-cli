# Database and Serialization

Minimum Python version: **3.8+**

## Modules covered

- `sqlite3`
- `pickle`

## `sqlite3`
Official docs: <https://docs.python.org/3/library/sqlite3.html#sqlite3-cli>

CLI:
```bash
python -m sqlite3 [database_path] [sql]
```

Common parameters/inputs:
- `database_path`: path to database file.
- `sql`: optional SQL statement to run directly.

Use cases:
1. Open an ad-hoc SQL shell on local data.
2. Run quick schema or query checks from terminal.

Short example:

```bash
python -m sqlite3 app.db "SELECT name FROM sqlite_master;"
```

Use this to list what is inside a small local database before digging deeper.

## `pickle`
Official docs: <https://docs.python.org/3/library/pickle.html#pickle-cli>

CLI:
```bash
python -m pickle [--test] [pickle_file]
```

Common parameters:
- `--test`: run internal pickle regression tests.

Use cases:
1. Inspect serialized artifacts during debugging.
2. Validate that a pickle payload can be loaded.

Short example:

```bash
python -m pickle saved-session.pkl
```

Use this to inspect a saved debugging artifact and confirm it still loads.
