# Tash Wiki

Tash is a keyboard-driven terminal dashboard and command-line tool for your machines and self-hosted services. It runs on Windows, Linux, macOS and FreeBSD. This manual describes **version 1.2.1**.

## Install
- [Windows](Install-Windows)
- [Linux](Install-Linux)
- [macOS](Install-macOS)
- [FreeBSD](Install-FreeBSD)

## Use
- [Getting started](Getting-Started)
- [Dashboard pages and keys](Dashboard)
- [App catalog](App-Catalog)
- [Tashnet and NAS](Tashnet-and-NAS)
- [Plugins](Plugins)

## Reference
- [How Tash works](How-Tash-Works)
- [Configuration](Configuration)
- [Command line](Command-Line)
- [Troubleshooting, updating and uninstalling](Troubleshooting)

## Which download?
| File | What it does |
| --- | --- |
| `..._setup.exe` / `..._installer` | Installs Tash, sets up PATH, and installs Tailscale and Go if missing |
| `..._portable.zip` / `.tar.gz` | Runs from its own folder and keeps its data there |
| `tash_<os>_<arch>` | The bare program, with no setup |

`amd64` is a normal 64-bit Intel/AMD PC, `arm64` is Apple Silicon or 64-bit ARM, `armv7` is 32-bit ARM, and `386` is 32-bit x86.

Docker and Tailscale are **optional**. Without them, the features that need them are unavailable.

## License
Tash is licensed under the [PolyForm Noncommercial License 1.0.0](https://github.com/nypryt/Tash/blob/main/LICENSE.md), which permits noncommercial use only.
