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

---

# RWX permissions for directories

- read — lets you list the directory contents (ls). You can see the names of files inside.
- write — lets you create, delete, or rename files inside the directory. Notably, write on the directory (not the file) is what controls deletion — you can delete a file you don't own if you have write on its parent directory.
- execute — lets you traverse it, meaning use it as a path component. You can cd into it, and paths through it resolve. Without x you can't access anything inside, even if you know the exact filename.

That's why o+x without o+r is a valid privacy-preserving pattern: others can traverse /home/vacation to reach a specific known path inside, but can't ls it to discover what's there. That's exactly the minimal permission systemd needed.

---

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

# `kill -0` explained

`kill -0 $PID` sends **signal 0** — which doesn't actually signal anything. The kernel just checks whether the process exists and whether you have permission to send it signals. It returns exit code `0` if the process is alive, non-zero if it's dead or gone. So:

```sh
while kill -0 "$INFISICAL_PID" 2>/dev/null && kill -0 "$VALKEY_PID" 2>/dev/null; do
  sleep 1
done
```

...means: "loop as long as both PIDs are alive. The moment either one dies, the condition fails and we fall through to cleanup." It's a POSIX-safe liveness probe with no side effects.
