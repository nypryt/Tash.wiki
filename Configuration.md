# Configuration

Use the Settings page, or edit `config.json`. Back it up first.

```sh
tash config path
tash config backup
tash config validate
```

| System | Default folder |
| --- | --- |
| Windows | `%APPDATA%\Tash` |
| macOS | `~/Library/Application Support/Tash` |
| Linux, FreeBSD | `~/.config/Tash` |

Set `TASH_HOME` to use another folder.

| Setting | Default | Meaning |
| --- | --- | --- |
| `theme` | `aurora` | Also `nord`, `gruvbox`, `dracula`, `solarized`, `mono` |
| `refresh_seconds` | `5` | 2–300 |
| `use_unicode` | `true` | `false` for plain ASCII |
| `clock_timezone` | system | e.g. `Asia/Bangkok` |
| `nav.position` | `left` | `left`, `right`, `top`, `bottom` |
| `modules.*` | `true` | Show or hide pages |
| `nas.enabled` | `true` | Share the NAS |
| `nas.quota_bytes` | 10 GiB | Size limit |
| `tashnet.port` | `47821` | Agent port |
| `plugins.auto_run` | `true` | Run plugins automatically |

Manual map location:
```json
"locations": { "my-server": { "lat": 13.75, "lon": 100.50, "city": "Bangkok" } }
```
All settings: [docs/config.md](https://github.com/nypryt/Tash/blob/main/docs/config.md)
