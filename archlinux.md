# New Archlinux setup commands
```bash
sudo pacman -Sy
sudo pacman -S gpm man nano vi
sudo systemctl enable gpm && sudo systemctl start gpm
sudo useradd --create-home --groups wheel --shell /bin/bash vacation
sudo passwd vacation

# add file to /etc/sudoers.d/foo with lines
youruser ALL=(ALL:ALL) ALL # can use sudo with own password
Defaults timestamp_timeout=60 # minutes between passw prompts
```

---

# fstab tips & tricks
- user sets nodev, nosuid, noexec, unless you specify dev or suid or exec _after_ user
- defaults already includes auto, rw and nouser
- auto and user in this order makes little sense, auto causes root to mount, blocking users from unmounting.

---

# set a prefix to affect a wine command

```bash
WINEPREFIX=~/.newprefix winecfg
```

---

kexec is used to manipulate linux kernels from a linux system

## swap a kernel without a full reboot
```bash
root kexec --load /boot/vmlinuz-linux-neptune-65 --initrd=/boot/initramfs-linux-neptune-65.img --reuse-cmdline
root kexec --exec
```

---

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
