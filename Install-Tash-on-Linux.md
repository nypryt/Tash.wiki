# Install on Linux

Builds: `amd64`, `arm64`, `armv7`. Run `uname -m`: `x86_64` = amd64, `aarch64` = arm64, `armv7l` = armv7.

## Installer
Download `tash_1.2.1_linux_<arch>_installer` from [Releases](https://github.com/nypryt/Tash/releases), then:

```sh
chmod +x tash_1.2.1_linux_<arch>_installer
./tash_1.2.1_linux_<arch>_installer
```

Type `YES` to accept the Terms, then open a new terminal and run `tash`.

| What | Where |
| --- | --- |
| Program | `~/.local/bin/tash` |
| Documents | `~/.local/share/tash` |
| Settings and data | `~/.config/Tash` (or `$XDG_CONFIG_HOME/Tash`) |
| PATH and `TASH_HOME` | `~/.profile`, plus `~/.bashrc` or `~/.zshrc` |

It also **installs Tailscale and Go if they are missing**. Add `--no-tools` to skip that. Other options: `--accept-terms`, `--prefix PATH`, `--home PATH`, `--skip-tailscale`, `--skip-go`, `--no-path`.

## Tools
Tailscale is installed with its official script and may ask for your `sudo` password. Afterwards run `sudo tailscale up`.

WSL is detected by Tash.

## Portable
```sh
tar -xzf tash_1.2.1_linux_<arch>_portable.tar.gz
cd tash-1.2.1-portable
./tash.sh
```
Data stays in `tash-home/` inside that folder.

## Check the download
Compare the output of `sha256sum <file>` with the matching line in `SHA256SUMS`.

Next: [Getting started](Getting-Started)
