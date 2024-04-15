# hibernation

- https://wiki.archlinux.org/title/Power_management#Sleep_hooks
- https://bbs.archlinux.org/viewtopic.php?id=247036
- https://www.kernel.org/doc/Documentation/power/swsusp-and-swap-files.txt
- https://btrfs.readthedocs.io/en/latest/Swapfile.html#hibernation


```bash
# no btrfs
sudo -i
truncate -s 0 /swapfile
chattr +C /swapfile
fallocate -l 2G /swapfile
chmod 0600 /swapfile
mkswap /swapfile
swapon /swapfile

# btrfs
btrfs filesystem mkswapfile --size 2G /swapfile
```

hibernation needs offset for file as cmdline boot arg or in `/sys/power/resume_offset`

```bash
sudo -i
btrfs inspect-internal map-swapfile -r /swapfile > /sys/power/resume_offset
````
