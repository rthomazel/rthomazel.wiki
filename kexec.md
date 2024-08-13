kexec is used to manipulate linux kernels from a linux system

## swap a kernel without a full reboot
```bash
root kexec --load /boot/vmlinuz-linux-neptune-65 --initrd=/boot/initramfs-linux-neptune-65.img --reuse-cmdline
root kexec --exec
```