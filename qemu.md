# QEMU commands
```bash
#  download qcow2 disks from arch-boxes github mirror
qemu-system-x86_64 -m 2048 -accel tcg -usb -device usb-tablet -drive file=disk.qcow2,if=virtio
# snapshot a qcow disk, do NOT use base image after snapshot (hidden file)
qemu-img create -f qcow2 -b .disk.qcow2 -F qcow2 disk-$(date +%Y-%m-%d).qcow2 # add %H-%M to get HH:MM
```