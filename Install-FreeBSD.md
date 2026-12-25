# Install on FreeBSD

Builds: `amd64` only.

## Installer
Download `tash_1.2.1_freebsd_<arch>_installer` from [Releases](https://github.com/nypryt/Tash/releases), then:

```sh
chmod +x tash_1.2.1_freebsd_<arch>_installer
./tash_1.2.1_freebsd_<arch>_installer
```

Type `YES` to accept the Terms, then open a new terminal and run `tash`.

| What | Where |
| --- | --- |
| Program | `~/.local/bin/tash` |
| Documents | `~/.local/share/tash` |
| Settings and data | `~/.config/Tash` |
| PATH and `TASH_HOME` | `~/.profile`, plus `~/.bashrc` or `~/.zshrc` |

It also **installs Tailscale and Go if they are missing**. Add `--no-tools` to skip that. Other options: `--accept-terms`, `--prefix PATH`, `--home PATH`, `--skip-tailscale`, `--skip-go`, `--no-path`.

## FreeBSD notes
- Tailscale is installed through `pkg`, which needs administrator rights.
- The catalog has no FreeBSD install plans for Tailscale or Docker.

## Portable
```sh
tar -xzf tash_1.2.1_freebsd_<arch>_portable.tar.gz
cd tash-1.2.1-portable
./tash.sh
```
Data stays in `tash-home/` inside that folder.

## Check the download
Compare the output of `sha256 <file>` with the matching line in `SHA256SUMS`.

Next: [Getting started](Getting-Started)
