## systemd

`/etc/systemd/system` has symlinks to enabled services, unlink to disable service

journal

When checking journalctl, use `journalctl -r -u <unit>` as root to see all output for `<unit>`
-r means reverse (new on top)
running as regular user hides output