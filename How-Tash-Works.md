# How Tash works

Tash is a single program written in Go. The same binary is the dashboard and the command-line tool.

A background collector refreshes every 5 seconds by default and combines:

| Source | How |
| --- | --- |
| CPU, memory, disks, network | Read from the operating system |
| Docker | Through the Docker command line and daemon |
| Tailscale | Through the `tailscale` command |
| Tashnet peers | Probes online tailnet devices for a Tash agent |
| Plugins | Runs each script when its interval is due |

- **App catalog:** app definitions are built into the binary. Installing writes a Compose file and runs `docker compose`.
- **Map:** drawn offline. A device's position comes from your manual `locations`, then Tailscale's shared location, then its nearest relay.
- **Tashnet:** HTTP inside Tailscale's encrypted tunnel. Requests carry a token derived from your network key.
- **Settings:** one `config.json` file.

## Source layout
| Folder | Contents |
| --- | --- |
| `cmd/tash` | Commands |
| `internal/ui` | Dashboard pages |
| `internal/snapshot`, `sysinfo` | Data collection |
| `internal/docker`, `tailscale`, `tashnet` | Integrations |
| `internal/catalog`, `plugins`, `config` | Apps, plugins, settings |
| `scripts` | Build scripts, installer, portable packager |

## Build from source
Needs Go 1.21 or newer.
```sh
git clone https://github.com/nypryt/Tash.git
cd Tash
go run ./cmd/tash --demo
go build -o tash ./cmd/tash
go test ./...
```
