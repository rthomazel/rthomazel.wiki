# pacman

## 404 on sys upgrade fix
- google package to find download link with higher version, copy link
- pacman -U \<link\>

## package drowngrade from cache
```bash
find /var/cache/pacman/pkg -iname "pkg"
sudo pacman -U /var/cache/pacman/pkg/qbittorrent-4.6.3-1-x86_64.pkg.tar.zst 
# --asexplicit or --asdeps can be used to correctly save package as dep or not
```

## gpg key error
pacman -S archlinux-keyring will refresh your keys