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

## lib is not symbolic link error
running pacman gives ldconfig warnings in form: `lib is not a symbolic link`
the fix is to remove the lib listed in the warning, see the ouput of `ldconfig -p` for the versions cached, and recreate the file as a symlink to the lastest version.
Helper commands
```bash
find /usr/lib -name 'libaetdlss*' -exec md5sum {} \;
lib=libaetdlglib.so.3
version=.7.19.1
root rm /usr/lib/$lib && root ln /usr/lib$lib$version /usr/lib/$lib
```