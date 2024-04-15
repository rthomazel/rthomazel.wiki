# linux input hardware key remmaping

How to remap keys from somethings such as a keybord or gaming mouse

## scancodes to keycodes
This step maps scancodes (hex that hardware sends) to keycodes (system defined key names)

use `sudo evemu-describe` from `evemu` to get a dump of your current keyboard.
you might need to guess what your keyboard is called here, it's input number `event_` (event15, event4)
also try `ls /dev/input/by-path` the files here can be used as arguments to `sudo udevadm info <file>` this will dump useful
info about the input device.

The `/dev/input/event_` number is the path of your hardware in the system.
[see this](https://wiki.archlinux.org/index.php/Map_scancodes_to_keycodes#Using_udev)
run `sudo evtest` on a new tab, choose the input device from the list. Now when you click a key, it will dump scancodes (called `value` in the output) and keycodes as strings. Scancodes are hexadecimal values.

- make file `/etc/udev/hwdb.d/70-custom-keyboard.hwdb`. In this example, 700e3 scancode is left windows key, it should send `a` now.
```
evdev:input*
 KEYBOARD_KEY_700e3=a
 KEYBOARD_KEY_<scancode>=<keycode>
```
- `evdev:input*` line is a hardware selection, note the *. See link for more info. Try `lsusb` to find bus ID. udevadm also helps here.
- KEYBOARD_KEY_XXXX is a scancode that comes from [`evtest`](https://wiki.archlinux.org/index.php/Keyboard_input#Identifying_scancodes)
- `a` is a keycode. It may be found at `keymap.xkb` file created by `xkbcomp $DISPLAY keymap.xkb`. Or header file `/usr/include/linux/input-event-codes.h`, like this `KEY_A` -> `a`
- once you have the file in place and edited with your changes, do `sudo systemd-hwdb update && sudo udevadm trigger` to load changes to kernel. Wait around 5s.
- do `sudo udevadm info /dev/input/by-path/<your keyboard>` expect to see `KEYBOARD_KEY_700e3=a` (your changes) in the output. Using the keyboard should also reflect the keys remaped at this point. If you don't see changes in output try a reboot, sometimes it works with no reboot, sometimes it doesn't.

## keycodes to symbols
You might not need this step, if it works already, good.
This step maps keycodes to symbols, locale and user oriented input characters.

- make file `keymap.xkb` by `xkbcomp $DISPLAY keymap.xkb` if you have not already. Open it in a text editor.
- search for a keycode, expect a line like this
```
<LWIN> = 121;
```
- search for `<LWIN>` now. Expect something like this
```
key <LWIN> {         [         Meta_L ] };
```
- this means  keycode 121 maps to LWIN (left windows) which maps to left meta key.
- search around the file and make changes.
- to test it do `xkbcomp output.xkb $DISPLAY`

## testing

- use `xev` and put mouse on top of the little window to see what keycodes and symbols are being sent.
