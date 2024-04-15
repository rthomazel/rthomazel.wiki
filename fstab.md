# fstab tips & tricks
- user sets nodev, nosuid, noexec, unless you specify dev or suid or exec _after_ user
- defaults already includes auto, rw and nouser
- auto and user in this order makes little sense, auto causes root to mount, blocking users from unmounting.
