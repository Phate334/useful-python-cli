# Archives and Compression

Minimum Python version: **3.8+**

## Modules covered

- `tarfile`
- `zipfile`
- `gzip`
- `zipapp`

## `tarfile`

Official docs: <https://docs.python.org/3/library/tarfile.html#tarfile-commandline>

CLI pattern:

```bash
python -m tarfile [--list | --extract | --create] -f ARCHIVE [paths ...]
```

Common parameters:
- `-l`, `--list`: list archive entries.
- `-e`, `--extract`: extract archive.
- `-c`, `--create`: create archive from paths.
- `-f`: archive file path.

Use cases:
1. Inspect archive content before extraction.
2. Create portable `.tar` backups.

Short example:

```bash
python -m tarfile --list -f backup.tar
```

Use this to peek inside a backup archive before extracting anything.

## `zipfile`

Official docs: <https://docs.python.org/3/library/zipfile.html#zipfile-commandline>

CLI pattern:

```bash
python -m zipfile [-c|-e|-l|-t] archive [source ...]
```

Common parameters:
- `-c`: create zip file.
- `-e`: extract zip file.
- `-l`: list members.
- `-t`: test archive integrity.

Use cases:
1. Package logs or reports into `.zip`.
2. Verify ZIP files in CI helper scripts.

Short example:

```bash
python -m zipfile -c logs.zip app.log error.log
```

Use this to bundle a couple of log files before sending them to a teammate.

## `gzip`

Official docs: <https://docs.python.org/3/library/gzip.html#gzip-cli>

CLI pattern:

```bash
python -m gzip [-d] [file ...]
```

Common parameters:
- `-d`, `--decompress`: decompress `.gz` files.
- `-k`, `--keep`: keep input files.

Use cases:
1. Compress large text outputs.
2. Decompress downloaded `.gz` artifacts quickly.

Short example:

```bash
python -m gzip notes.txt
```

Use this to shrink a large text file before uploading or archiving it.

## `zipapp`

Official docs: <https://docs.python.org/3/library/zipapp.html#zipapp-command-line-interface>

CLI pattern:

```bash
python -m zipapp source_dir [options]
```

Common parameters:
- `-o`: output `.pyz` path.
- `-m`: entry point (`module:callable`).
- `-p`: shebang interpreter line.

Use cases:
1. Ship a simple Python app as one file.
2. Create internal tooling bundles for easy distribution.

Short example:

```bash
python -m zipapp tool -o tool.pyz -m app:main
```

Use this to turn a tiny internal helper into one file you can share around.
