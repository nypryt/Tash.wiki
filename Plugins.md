# Plugins

A plugin is a folder containing `plugin.json` and a script. Its output becomes a widget on the Deck.

> Plugins run with **your user's permissions** and are not sandboxed. Only run code you trust.

## Try the sample
```sh
tash plugins sample
tash plugins run sample
tash plugins dir
```

## Write one
`<plugins>/hello/plugin.json`:
```json
{ "id": "hello", "name": "Hello", "entry": "hello.py", "interval": 60 }
```
`<plugins>/hello/hello.py`:
```python
import json
print(json.dumps({"widgets": [{"title": "Hello", "value": "It works", "status": "ok"}]}))
```

## Rules
- Entry types: `.ps1`, `.sh`, `.py`, `.js`, `.cmd`/`.bat` (Windows), or a program. The interpreter must be installed.
- Widget fields: `title`, `value`, `detail`, `status` (`ok`, `warn`, `err`), `sparkline` (numbers).
- At most 8 widgets. Plain text output also works.
- `interval` defaults to 60 seconds; timeout defaults to 15 seconds (maximum 120).
- Settings under `plugin_config.<id>` arrive as JSON on stdin, in `config`.
- Print debug messages to stderr, not stdout.
