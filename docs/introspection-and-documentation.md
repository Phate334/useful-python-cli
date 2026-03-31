# Introspection and Documentation

Minimum Python version: **3.8+**

## Modules covered

- `pydoc`, `inspect`
- `ast`, `dis`
- `code`, `asyncio`
- `ensurepip`

## `pydoc`
Official docs: <https://docs.python.org/3/library/pydoc.html#module-pydoc>

CLI:
```bash
python -m pydoc module_name
python -m pydoc -p 8080
```
Common parameters:
- `-p PORT`: start documentation web server.
- `-w NAME`: write HTML docs for object.

Use cases:
1. Read API docs in terminal quickly.
2. Generate local HTML docs.

## `inspect`
Official docs: <https://docs.python.org/3/library/inspect.html#inspect-module-cli>

CLI:
```bash
python -m inspect module:object
```
Use cases:
1. View source and signatures.
2. Inspect unknown dependencies during debugging.

## `ast`
Official docs: <https://docs.python.org/3/library/ast.html#ast-cli>

CLI:
```bash
python -m ast [--mode {exec,eval,single}] [-a] file.py
```
Use cases:
1. Visualize AST tree shape.
2. Check parser behavior for syntax examples.

## `dis`
Official docs: <https://docs.python.org/3/library/dis.html#dis-cli>

CLI:
```bash
python -m dis file.py
```
Use cases:
1. Study CPython bytecode output.
2. Compare compiled output of code variants.

## `code`
Official docs: <https://docs.python.org/3/library/code.html#module-code>

CLI:
```bash
python -m code
```
Use cases:
1. Start a minimal interactive console.
2. Test tiny snippets without files.

## `asyncio`
Official docs: <https://docs.python.org/3/library/asyncio.html#asyncio-cli>

CLI:
```bash
python -m asyncio
```
Use cases:
1. Experiment with `await` expressions.
2. Debug small async snippets interactively.

## `ensurepip`
Official docs: <https://docs.python.org/3/library/ensurepip.html#ensurepip-cli>

CLI:
```bash
python -m ensurepip [--upgrade] [--user]
```
Use cases:
1. Bootstrap `pip` in managed environments.
2. Repair missing `pip` in local Python installs.
