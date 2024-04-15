## WIFI troubleshooting

List list SSIDS with information
```bash
nmcli dev wifi
```

Connected to network
type password on prompt
```bash
nmcli dev wifi con <SSID>
```

Fix connection to old routers
- sudo systemctl stop dhcpcd
- sudo systemctl stop NetworkManager
- sudo nano /etc/dhcpcd.conf
- add lines `noipv6` and `noipv6rs` to disable ipv6
- sudo systemctl start dhcpcd
- sudo systemctl start NetworkManager

# tricks

```bash
nmcli --ask con up ip foo
wpa_supplicant -B -i wlp4s0 -c <(wpa_passphrase china-in-b0x-adm keep....)
groups #to list groups youre in
wpa_supplicant -B -i $IN -c /etc/wpa_supplicant/config
to use wpa_supplicant stop NetworkManager
iw dev $IN link
sys start network-online.target
```