
## How to discover local computers on the network
make sure both machines are on the same network, wifi or cable
```bash
ip neighbor
# mac:
arp -a
```

## see your own local ip address
```bash
ip addr show | grep 192
```

To SSH into a neighbor, make sure your username is added to that machine a a allowedUser to ssh, then do
assuming your user is the same
```bash
ssh 192.168.0.213
```
ip is from previous command

ssh copy via rsync
```bash
rsync -re "ssh" $targets user@machineorip:/path/to/destination
```

### CLi dns and brazil registro.br

```
dig a.dns.br // get dns server ip
dig @200.219.148.10 golang.dev.br // use server IP to query a domain in it
```
calls to dig will return more information each time, keep adjusting the invocation with output


## linux networking

if using a GUI, network manager should take care of everything. Any issues can probably be resolved with its config file.
on console
- stop NetworkManager.service, to avoid conflicts over interface. it relies on kwallet which relies on x11.
- use wpa_supplicant to connect
- use `iw dev $INTERFACE link` to check link status
- `ip link` `ip link set $INTERFACE up` to manage interfaces
- check that dhcpcd.service is running on all interfaces, or run `dhcpcd $INTERFACE`

Find your internal ip address

```
ip -4 addr show | grep inet
```

## linux broadcom wifi

kernel module is wl
check `dmesg | grep wl` to find if it's loaded or not
also check `lspci -k` look for `Network controller`
good:
```
 Kernel driver in use: wl
 Kernel modules: bcma, wl
```
bad (no drive in use):
```
 Kernel modules: bcma, wl
```

fix 1: unload wl and load it again
```
sudo rmmod b43
sudo rmmod ssb
sudo rmmod bcma
sudo rmmod wl
sudo modprobe wl
```

fix 2: edit mkinitcpio blacklist to avoid problems causing wl to not load
see arch wiki broadcom wifi

## file sharing

Best is to use samba (smb) setup server and clients and use a file manager.

### netcat

```bash
# Sender (listening on port 12345)
cat file_to_send | nc -l 12345

# Receiver
nc <sender-ip> 12345 > received_file
```

---

## rsync

https://lzone.de/cheat-sheet/rsync

---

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

# Tricks

```bash
nmcli --ask con up ip foo
wpa_supplicant -B -i wlp4s0 -c <(wpa_passphrase china-in-b0x-adm keep....)
groups #to list groups youre in
wpa_supplicant -B -i $IN -c /etc/wpa_supplicant/config
to use wpa_supplicant stop NetworkManager
iw dev $IN link
sys start network-online.target
```
