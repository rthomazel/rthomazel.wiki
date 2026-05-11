<!-- misc: short notes, insights, one-liners. permanent home for things that do not warrant their own page. -->

In posts talking about how someone made something fast, I see the same idea repeat time after time: it has linear time complexity, has great cache locality, and saturates all available processors.

## cool thoughts / articles / ideas

https://stopa.io

when doing complex stuff, find the simplest code that works and build from there

---

# Cookie cliker

```js
// node
prestigeLvls = Math.cbrt((allTimeCookies + popingWrinklers + sellingBuildings + difference) * 10 ** 18 /* 18 for quintilion cookies*/)/10000
```

```js
// load cookie monster into cookie clicker
Game.LoadMod('https://cookiemonsterteam.github.io/CookieMonster/dist/CookieMonster.js');
```

---

# linux importing pfx windows key files

```bash
IN=path/to/pfx
openssl pkcs12 -in "$IN" -legacy -nocerts -nodes -out out-filename.key
openssl pkcs12 -in "$IN" -legacy -clcerts -nokeys -out out-filename.cer
```

files will be in $PWD
store in `/etc/ssl`
cert and pem might be the same thing

# international parcel tracking

https://parcelsapp.com/en/tracking

can be used to track parcel across different companies and borders

# open rgb QMK support

https://github.com/qmk/qmk_firmware/pull/13036#issuecomment-1030402565

https://github.com/Kasper24/qmk-openrgb/commit/1db98bf63f0eb5b2edf3c65ed21db5fa91c18244

Add `OPENRGB_ENABLE = yes` to `rules.mk` in your keyboard files, in the qmk repo fork `Kasper24/qmk-openrgb`.
Follow standard instructions to compile and flash QMK firmware

# pipewire audio games

```bash
pw-link -i #list inputs
pw-link -o #list outputs
pw-link -l #list links
pw-link output input # create a new sound mapping, usually from game channel to your speaker
```

# QEMU commands

```bash
#  download qcow2 disks from arch-boxes github mirror
qemu-system-x86_64 -m 2048 -accel tcg -usb -device usb-tablet -drive file=disk.qcow2,if=virtio
# snapshot a qcow disk, do NOT use base image after snapshot (hidden file)
qemu-img create -f qcow2 -b .disk.qcow2 -F qcow2 disk-$(date +%Y-%m-%d).qcow2 # add %H-%M to get HH:MM
```

# systemd

`/etc/systemd/system` has symlinks to enabled services, unlink to disable service

journal

When checking journalctl, use `journalctl -r -u <unit>` as root to see all output for `<unit>`
-r means reverse (new on top)
running as regular user hides output

# tmux

Renato Bohler's tmux config
```
set-option -g default-shell /bin/zsh
set -g utf8
set-window-option -g utf8 on
set -g status off
set -g default-terminal "screen-256color"
set -g prefix C-a
unbind C-b
set -sg escape-time 1
set-option -g base-index 1
setw -g pane-base-index 1bind r source-file ~/.tmux.conf \; display "Reloaded!"
bind | split-window -h
bind - split-window -v
```

# Linux android emulators

## [waydroid](https://wiki.archlinux.org/title/Waydroid) android emulator (no arm64 apps)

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

## Redroid

`docker pull redroid/redroid:13.0.0_64only-latest`
https://hub.docker.com/r/redroid/redroid
https://aur.archlinux.org/packages/anbox-modules-dkms

# AWS

samples
https://github.com/aws-samples
cdk
https://github.com/aws-samples/aws-cdk-examples/tree/master/typescript

