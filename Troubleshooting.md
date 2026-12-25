# Troubleshooting

Start with `tash doctor`.

| Problem | Try |
| --- | --- |
| `tash` not found | Open a new terminal; check your PATH |
| Permission denied | `chmod +x <file>` |
| "Built for ... but is running on ..." | Download the build for your processor |
| "Too small" message | Enlarge the terminal to at least 64×16 |
| Strange symbols | `tash --ascii` |
| Docker missing | Start Docker. On Linux, log out and in after joining the `docker` group |
| Port already in use | Stop the other service, or edit the app's Compose file |
| Peer not found | Both online in Tailscale? Agent running? Same port? Access rules allow 47821? |
| "Different network" or `401` | Use the same key on both, then restart the agents |
| Plugin broken | Press `Enter` on it to see the error |

## Update
Download the newer installer and run it. For portable copies, replace the program files and keep `tash-home/`.

## Uninstall
There is no uninstaller. Uninstall catalog apps first if you no longer want them.

**Linux, macOS, FreeBSD:** delete `~/.local/bin/tash` and `~/.local/share/tash`, then remove the block between `# >>> tash installer >>>` and `# <<< tash installer <<<` from your shell profile files.

**Windows:** delete `%LOCALAPPDATA%\Programs\Tash`, then remove that PATH entry and the `TASH_HOME` user variable.

Deleting the settings folder is optional. It **also deletes** app data, NAS files and received files. Tailscale and Go stay installed.

Still stuck? [Open an issue](https://github.com/nypryt/Tash/issues), without your network key.
