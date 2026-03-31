# Data Formats and Text Tools

Minimum Python version: **3.8+**

## Modules covered

- `base64`
- `json`
- `mimetypes`
- `uuid`
- `calendar`
- `random`

---

## `base64`

Official docs: <https://docs.python.org/3/library/base64.html#module-base64>

CLI pattern:

```bash
python -m base64 [--encode | --decode] [input_file]
```

Common parameters:
- `-d`, `--decode`: decode input instead of encoding.
- `-e`, `--encode`: encode input (default behavior).

Use cases:
1. Encode a text file for transport in plain-text channels.
2. Decode Base64 payloads in debugging workflows.

## `json`

Official docs: <https://docs.python.org/3/library/json.html#json-commandline>

CLI pattern:

```bash
python -m json.tool [options] [infile] [outfile]
```

Common parameters:
- `--sort-keys`: output object keys in sorted order.
- `--indent N`: pretty-print with N-space indentation.
- `--no-ensure-ascii`: keep Unicode characters readable.

Use cases:
1. Validate JSON syntax quickly.
2. Pretty-print API responses in terminal pipelines.

## `mimetypes`

Official docs: <https://docs.python.org/3/library/mimetypes.html#mimetypes-cli>

CLI pattern:

```bash
python -m mimetypes [--lenient] [path ...]
```

Common parameters:
- `--lenient`: include non-strict MIME mappings.

Use cases:
1. Check expected content type from file extension.
2. Build quick validation scripts for upload pipelines.

## `uuid`

Official docs: <https://docs.python.org/3/library/uuid.html#uuid-cli>

CLI pattern:

```bash
python -m uuid [-u {uuid1,uuid3,uuid4,uuid5}] [-n NAMESPACE] [-N NAME]
```

Common parameters:
- `-u`: choose UUID version.
- `-n`: namespace (required for uuid3/uuid5).
- `-N`: name string (required for uuid3/uuid5).

Use cases:
1. Generate random identifiers (`uuid4`) in shell scripts.
2. Generate deterministic IDs (`uuid5`) from a fixed namespace + name.

## `calendar`

Official docs: <https://docs.python.org/3/library/calendar.html#calendar-cli>

CLI pattern:

```bash
python -m calendar [options] [year] [month]
```

Common parameters:
- `-L LOCALE`: use a specific locale.
- `-t {text,html}`: output style.
- `-w WIDTH`: column width.

Use cases:
1. Print a monthly calendar in terminal.
2. Generate HTML calendar snippets.

## `random`

Official docs: <https://docs.python.org/3/library/random.html#random-cli>

CLI pattern:

```bash
python -m random [options]
```

Common parameters:
- `--choice ITEM [ITEM ...]`: choose one value.
- `--integer A B`: random integer in range.
- `--float A B`: random float in range.

Use cases:
1. Quick random picking for demos.
2. Generate sample values for ad-hoc testing.
