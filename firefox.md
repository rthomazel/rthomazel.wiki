## tmpfs firefox

follow [this page](https://wiki.archlinux.org/title/Firefox/Profile_on_RAM) on how to setup, script is good to use.
about the cache, [here](https://wiki.archlinux.org/title/Firefox/Tweaks#Turn_off_the_disk_cache) reallocate cache to tmpfs _under_ the profile, so the sync script will also sync your cache

```bash
# about:settings add new string key
browser.cache.disk.parent_directory = /dev/shm/firefox-mpakm5ej.dev-edition-default-vacation/
```

when automating script, cron is not required as systemd has timers.
create the templated systemd user service (note the @), enable and start it once.
create a `firefox-sync@.timer` in `~/.config/systemd/user/`
```bash
   1   │ [Unit]
   2   │ Description=Firefox sync timer
   3   │
   4   │ [Timer]
   5   │ OnUnitActiveSec=5min
   6   │ AccuracySec=1us
   7   │ Persistent=false
   8   │
   9   │ [Install]
 10   │ WantedBy=timers.target
```
enable and start the timer `firefox-sync@mpakm5ej.dev-edition-default.timer`

## firefox optimizations
https://bbs.archlinux.org/viewtopic.php?id=45518
https://bbs.archlinux.org/viewtopic.php?id=41624
https://en.wikipedia.org/wiki/Swiftweasel
https://wiki.archlinux.org/title/Firefox/Tweaks
`-O3, -funroll-loops, and -march=native`
accessibility.force_disabled
https://www.howtogeek.com/557929/how-to-see-and-disable-the-telemetry-data-firefox-collects-about-you/
https://www.makeuseof.com/tag/speed-up-firefox-immediately-with-these-6-simple-tweaks/
permissions.default.image | 3 // 2 disable all images
use image disabler extension
network prefetch settings
privacy.resistFingerprinting
https://firefox-source-docs.mozilla.org/contributing/contribution_quickref.html

