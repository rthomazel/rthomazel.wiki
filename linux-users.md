# Linux Users

## groups

add a user to a groups
- usermod -a -G adm vacation

---

# sudoers

```bash
sudo -i
cd /etc
echo "Defaults timestamp_timeout=45" > sudoers.d/timestamp
echo "Defaults editor=/usr/bin/nano" > sudoers.d/editor
```
