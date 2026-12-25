# Tashnet and NAS

Tashnet lets your devices exchange stats, messages and files over Tailscale. There is no Tash server or account.

## Link two devices
1. Sign both into the same Tailscale network.
2. On the first: `tash net key --new`.
3. On the second: **Settings → Network key**, paste it.
4. Run `tash` on both, or `tash net agent` on a headless machine.

> **Keep the key secret.** Anyone on your tailnet with it can use your Tashnet, including reading and deleting shared NAS files.

The agent listens on your Tailscale address, port `47821`. All devices need the same port.

## Messages and file drops
```sh
tash net status
tash net message <ip> "Backup finished"
tash net file <ip> ./report.pdf
```
Received files go to `inbox/`. Messages are kept in memory only and vanish when the agent restarts.

## NAS
A shared folder on each device (`nas/` in your Tash folder). Sharing is **on by default**, with a 10 GiB limit.
```sh
tash nas ls --peer <ip>
tash nas upload ./photo.jpg photos/photo.jpg --peer <ip>
tash nas download photos/photo.jpg ./photo.jpg --peer <ip>
tash nas quota 50G
tash nas disable
```
Leave out `--peer` to work with your own NAS. It is not a backup or sync tool.
