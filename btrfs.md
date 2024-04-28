
## btrfs resize

use `sudo btrfs filesystem show /dev/nvme0n1p5` to get the devid of the fs to be resized
to resize a partition, delete and recreate it.
`btrfs filesystem resize 1:max /mnt` where /mnt contains a btrfs and devid is 1 
for some specific size, try `btrfs filesystem resize 1:+300G`
if expanding, expand partition first, then expand fs. if shrinking, shrink fs then partition

## btrfs subvolumes

```bash
btrfs subvolume set-default /path/to/subvol # will be mounted by kernel
btrfs subvolume snapshot -r /source/subvol /snap/name # read only
btrfs subvolume get-default / # currently @root is default
btrfs subvolume list /
```

to restore a backup create a rw snapshot from a ro snapshot

useful commands
```bash
grep @ /proc/mounts | bat --language fstab
sudo mount -o "remount,exec" LABEL=Archlinux /home/vacation/.local/share/Steam
/usr/bin/btrfs check --check-data-csum /dev/disk/by-label/Archlinux # fsck equivalent
root btrfs send --compressed-data /toplevel/@root | root btrfs receive /media/data/toplevel # send ro snapshot, pass folder to receive
```