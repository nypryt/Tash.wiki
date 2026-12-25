# App catalog

30 apps are built into Tash: 28 Docker Compose apps plus installers for Tailscale and Docker. The list works offline, but installing still downloads images or packages.

| Category | Apps |
| --- | --- |
| Essentials | Tailscale, Docker |
| Dev | Portainer, Gitea, code-server, Dockge |
| Network | Pi-hole, AdGuard Home, Nginx Proxy Manager |
| Files | Syncthing, Nextcloud, File Browser |
| Media | Jellyfin, Navidrome, Immich |
| Monitoring | Uptime Kuma, Grafana, Prometheus, Netdata, Dozzle |
| Home | Home Assistant, Mealie |
| Security | Vaultwarden |
| Productivity | IT Tools, Excalidraw |
| AI | Ollama, Open WebUI |
| Backup | Duplicati, Watchtower |
| Games | Minecraft Server |

## Install and remove
Docker apps need Docker running and Compose v2.
```sh
tash catalog list
tash catalog show jellyfin --compose
tash catalog install jellyfin --dry-run
tash catalog install jellyfin
tash catalog uninstall jellyfin            # keeps data
tash catalog uninstall jellyfin --purge    # DELETES data too
```
Files go in `stacks/<id>/compose.yaml` and `data/<id>/` under your Tash folder.

## Change default passwords
Published ports may be reachable from your network.

| App | Default | Web address |
| --- | --- | --- |
| Pi-hole | password `changeme` | `localhost:8089/admin` |
| File Browser | `admin` / `admin` | `localhost:8086` |
| Grafana | `admin` / `admin` | `localhost:3002` |
| Nginx Proxy Manager | `admin@example.com` / `changeme` | `localhost:81` |
| code-server | `changeme` | `localhost:8443` |

Also: change the database password for Immich and Nextcloud, and turn off Vaultwarden signups after creating your account. Pi-hole DNS uses port 8053 and AdGuard uses 8054, not 53. Installing Minecraft accepts its EULA.

Each app's other ports and notes are in its details view (`Enter`).
