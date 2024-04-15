# [waydroid](https://wiki.archlinux.org/title/Waydroid) android emulator (no arm64 apps)

it needs wayland, use a program to create a wayland session inside x11. like cage.
you'd normally run `cage -- <normal waydroid command>`
it needs binder kernel support, use [binder_linux-dkms](https://aur.archlinux.org/packages/binder_linux-dkms/)
install waydroid and enable the waydroid-container.service.
run `waydroid init` or `waydroid init -s GAPPS`
google apps are useless since it won't be able to use those services anyway
`waydroid session stop` to stop using waydroid
`waydroid show-full-ui` to show window
```
stop waydroid-container.service
root rm -fr /var/lib/waydroid ~/.local/share/applications/*aydroid*
waydroid init -f
start waydroid-container.service
``` 
to hard reset 
if internet doesn't work, try using a firewall (confusing I know) like ufw and use recommended setting for waydroid
clipboard needs some setup, see arch wiki
use `https://apkpure.com` to find apks
resolution, resize window to see effect, restart session
`waydroid prop set persist.waydroid.width 2712`
`waydroid prop set persist.waydroid.height 1930`

# Redroid

`docker pull redroid/redroid:13.0.0_64only-latest`
https://hub.docker.com/r/redroid/redroid
https://aur.archlinux.org/packages/anbox-modules-dkms