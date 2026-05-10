# git worktree/ jujutsu workspaces
```
while setting up the git worktree i ran into the following issues:
files like .env that are not versioned by git were not copied over.
mocks also not versioned and not copied over.
also jj seems to have a different approach to worktree's; they don't seem to be fully compatible. 
I ended up with different changes in git and jj. 
my code editor could only see git changes, this created a conflict on the visualizing the diffs. 
i tried creating a symbolic link to the main repositories git folder, that might have been the cause of the diff conflict. 
i settled for using git worktree directly and not jj as they seem to conflict in my code editor doesn't really view jj diffs.

potential next steps.

look into a way to visualize diff that is compatible with jj. 
```

# OpenClaw Docker Setup — Challenges & Solutions

## 1. Missing `nostr-tools` dependency

**Problem:** `ERR_MODULE_NOT_FOUND: Cannot find package 'nostr-tools'` when running the official image.

**Solution:** The base image doesn't include `nostr-tools`. Tried installing locally in `/app` but npm threw `Cannot read properties of null (reading 'matches')` due to a bug in the bundled npm version. Installing globally with `npm install -g nostr-tools` worked around it. Ultimately solved properly by switching to a clean Node base image and installing openclaw from npm directly.

---

## 2. Alpine vs Debian

**Problem:** Homebrew is an openclaw dependency and is not supported on Alpine (musl libc).

**Solution:** Switched base image from `node:alpine` to `node:24.14.0-bookworm-slim` (Debian 12). Homebrew officially supports Debian/Ubuntu (glibc).

---

## 3. npm permission errors

**Problem:** `npm install -g npm@latest` must run as root (the node base image requires it), but then `/usr/local/lib/node_modules` is owned by root, blocking the unprivileged `openclaw` user from installing skills.

**Solution:** After switching to the `openclaw` user, set a custom npm prefix:
```dockerfile
RUN npm config set prefix /home/openclaw/.npm-global
ENV PATH="/home/openclaw/.npm-global/bin:${PATH}"
```
All subsequent global installs go to a user-owned directory.

---

## 4. Homebrew requires a non-root user

**Problem:** Homebrew refuses to install as root.

**Solution:** Created an `openclaw` user with passwordless sudo and switched to it before running the Homebrew install script:
```dockerfile
RUN useradd -m -s /bin/bash openclaw && \
    echo 'openclaw ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers
USER openclaw
RUN NONINTERACTIVE=1 /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

---

## 5. Private SSH git dependency

**Problem:** openclaw's npm install tried to clone `ssh://git@github.com/whiskeysockets/libsignal-node.git`, failing with `Permission denied (publickey)` even though the repo is public.

**Solution:** Force git to use HTTPS instead of SSH:
```dockerfile
RUN git config --global url."https://github.com/".insteadOf "ssh://git@github.com/"
```

---

## 6. SSL certificate verification failure

**Problem:** After switching to HTTPS, git failed with `server certificate verification failed. CAfile: none`.

**Solution:** The slim Debian image doesn't include CA certificates. Added to apt install:
```
ca-certificates
```

---

## 7. Config volume permissions (rootless Docker)

**Problem:** Bind mounting `.openclaw/` into the container showed the directory as `root:root` inside, even though the host directory was owned by the correct user. `chown` had no effect at runtime.

**Cause:** Rootless Docker remaps UIDs via `/etc/subuid`. Host UID 1000 maps to UID 101000 inside the user namespace, so Docker can't match ownership correctly.

**Solution:** Used `chmod 777` on the mount point via the entrypoint script so the `openclaw` user can write regardless of ownership. Files created inside appear as UID 101000 on the host — use ACLs to access them from the host if needed:
```bash
sudo setfacl -R -m u:vacation:rwx .openclaw/
```

---

## 8. Networking (rootless Docker)

**Setup:** Uses a pre-existing external Docker network called `ai-local`. In rootless Docker, `localhost` on the host is `10.0.2.2` from inside the container.

**Pending:** openclaw's gateway binds to `127.0.0.1:18789` — needs port exposure and possible reconfiguration to work across the network.


## 8. Gateway binding to loopback

**Problem:** OpenClaw gateway was only accessible inside the container (`ws://127.0.0.1:18789`), not from the host.

**Solution:** Changed `"bind": "loopback"` to `"bind": "all"` in `~/.openclaw/openclaw.json`. Also added `allowedOrigins` entries and exposed port 18789 in `docker-compose.yml`.

---

## 9. Verifying WebSocket connectivity from the host

Used `wscat` to confirm the gateway was reachable:

```bash
npx wscat -c "ws://localhost:18789?token=<your-token>"
```

A successful connect + challenge response confirms the gateway is up and accessible.

---

In posts talking about how someone made something fast, I see the same idea repeat time after time: it has linear time complexity, has great cache locality, and saturates all available processors.

## cool thoughts / articles / ideas

https://stopa.io

when doing complex stuff, find the simplest code that works and build from there
