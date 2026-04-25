## Games

To enable HDR in games in KDE until wayland APIs are merged, add following launch options to steam:
```
DXVK_HDR=1 gamescope -f --hdr-enabled -W 3491 -H 1964 %command%
```
W and H are the values of your desired resolution, gamescope is low res by default, to find your resolutions values use `xrandr --query`.
I suspect the resolution number is odd because of 110% UI scaling in system settings (unconfirmed, should be 3840x2160).
The same command can be used to launch any executable via command line.

Due to bugs in gamescope, the last line of pixels in my oled doesn't get cleared when the game launches. Setting a black desktop background and launching  the game in virtual desktop with only steam fixes.