# Linux Commands

# list open files

files preventing a partition from unmounting
`lsof /media/diskX`

---

# Ports and processes

netstat -tulpn # dump all processes using ports
lsof -i :3100 what on port 3100 on localhost?

---

# ls

to sort by date `ls -t` reverse `ls -tr`

---

```bash
tar -cvf out.tar in.file
tar -xvf out.tar
```
