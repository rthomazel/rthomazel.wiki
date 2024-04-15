
## How to discover local computers on the network
make sure both machines are on the same network, wifi or cable
```bash
ip neighbor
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
