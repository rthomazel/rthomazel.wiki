# New Archlinux setup commands
```bash
sudo pacman -Sy
sudo pacman -S gpm man nano vi
sudo systemctl enable gpm && sudo systemctl start gpm
sudo useradd --create-home --groups wheel --shell /bin/bash vacation
sudo passwd vacation

# add file to /etc/sudoers.d/foo with lines
youruser ALL=(ALL:ALL) ALL # can use sudo with own password
Defaults timestamp_timeout=60 # minutes between passw prompts
```
