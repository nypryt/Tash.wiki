# Install on Windows

Builds: `amd64`, `arm64`, `386`.

## Installer
1. Download `tash_1.2.1_windows_<arch>_setup.exe` from [Releases](https://github.com/nypryt/Tash/releases).
2. Run it. If SmartScreen warns you, check the file (see below) before choosing to run it.
3. Read the Terms and type `YES`,  `y` , `sure` or variants of yes to accept.
4. Open a **new** terminal and run `tash`.

It installs to `%LOCALAPPDATA%\Programs\Tash`, stores settings in `%APPDATA%\Tash`, and sets `PATH` and `TASH_HOME` for your user. It also **installs Tailscale and Go if they are missing** (winget first, then official downloads).

### Options
```powershell
.\tash_1.2.1_windows_amd64_setup.exe --no-tools
```
| Option | Effect |
| --- | --- |
| `--accept-terms` | Don't prompt for the Terms |
| `--dir PATH` | Install folder |
| `--home PATH` | Settings and data folder |
| `--skip-tailscale`, `--skip-go` | Skip one tool |
| `--no-tools` | Skip both tools |
| `--no-path` | Leave PATH unchanged |

## Portable
Extract `..._portable.zip` and run `tash.cmd`. Data stays in `tash-home\` beside it. Running `tash.exe` directly uses `%APPDATA%\Tash` instead (unless `TASH_HOME` is set).

## Check the download
```powershell
Get-FileHash .\tash_1.2.1_windows_amd64_setup.exe -Algorithm SHA256
```
Compare the result with the matching line in `SHA256SUMS`.

Next: [Getting started](Getting-Started)
