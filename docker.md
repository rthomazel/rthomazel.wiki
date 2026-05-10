```bash
# cp from container
# 5810d91ee2e5 is container id from docker ps 
docker cp 5810d91ee2e5:/out.txt $PWD/out.txt

# open shell
# -it keep stdin open, allocate a tty
docker exec -it <container id or name> bash

# List running containers with ports and names
docker ps

# Check a container's environment variables
docker exec <container> env

# Generic exec one shot command
# Verify Ollama (on host) is reachable from container
docker exec <container> curl http://10.0.2.2:11434/api/tags

# Remove a container by name (no need for ID)
docker rm -f <name>

# Follow container logs
docker logs -f <container>

# Check if a service loaded your systemd drop-in
systemctl --user show docker | grep Environment

# some containers want to clone from git using ssh, need to install ssh to begin with
# but there might be errors regardless, use to force https git
RUN git config --global url."https://github.com/".insteadOf "ssh://git@github.com/"
# additionaly certificates might be missing in the image, this prevents an authed handshake with github
# install to fix, package name under debian
ca-certificates

# on alpine, no curl
wget -qO- http://...
```

## networking

Loopback is a virtual network interface (lo) that points back to the same machine — 127.0.0.1. 
Traffic sent to it never leaves the host/container. 
It's used for processes to communicate with each other on the same machine without exposing anything to the network.
localhost always resolves to the loopback interface (127.0.0.1 for IPv4, ::1 for IPv6 depending on the system). Either way, loopback — unreachable from outside the pod.

```bash
# Check what ports a container is listening on internally
docker exec <container> cat /proc/net/tcp
# hex decode: 0x1F90 = 8080, 0x2C97 = 11414, etc.

# Check a container's network info (which network, IP, gateway)
docker inspect <container> --format '{{json .NetworkSettings.Networks}}'

# Check routing table inside container (no ip/ss needed)
docker exec <container> cat /proc/net/route
# gateway is little-endian hex: 010011AC → AC.11.00.01 → 172.17.0.1

# Check /etc/hosts inside container
docker exec <container> cat /etc/hosts

# Check what Ollama is listening on in the host
ss -tlnp | grep 11434

# If it shows 127.0.0.1:11434, restart with:
# this makes ollama listen on all network interfaces not just localhost
OLLAMA_HOST=0.0.0.0 ollama serve

# Or permanently via systemd:
sudo systemctl edit ollama
# Add: Environment="OLLAMA_HOST=0.0.0.0"

# See what network a container is on
docker inspect <container> --format '{{json .NetworkSettings.Networks}}'

# Connect an existing container to another container's network
docker network connect <network-name> <container-to-add>

# Containers on the same network can reach each other by container name
# e.g. http://jail-mcp-http:8001
```

#### rootless

Rootless Docker runs as your user, not root. 
It uses slirp4netns for networking instead of a kernel bridge, which changes how containers reach the host.
The key flag was --disable-host-loopback — this prevents containers from reaching 127.0.0.1 on the host via the slirp gateway (10.0.2.2). 
It's on by default.
Set environment `DOCKERD_ROOTLESS_ROOTLESSKIT_DISABLE_HOST_LOOPBACK=false` to override.

```bash
# Find the rootlesskit process to see its flags
ps aux | grep rootlesskit
# shen using systemctl --user status docker, child processes and their flag show in grey

```

Rootfull docker uses network adapter `docker0` check using `ip` if it's UP or DOWN.

Bind mounting a volume into the container showed the directory as `root:root` inside, even though the host directory was owned by the correct user. `chown` had no effect at runtime.
Rootless Docker remaps UIDs via `/etc/subuid`. Host UID 1000 maps to UID 101000 inside the user namespace, so Docker can't match ownership correctly.
Used `chmod 777` on the mount point via the entrypoint script so the container user can write regardless of ownership. Files created inside appear as UID 101000 on the host — use ACLs to access them from the host if needed:
```bash
sudo setfacl -R -m u:vacation:rwx .openclaw/
```
ACLs extend linux's file access policy without touching ownership and modes.


### Sql and psql with docker

connect to posgress using psql inside docker
`sudo docker-compose exec postgres psql -U postgres -d hub`

describe table
`\d table`

connect to db
`\c` 

quit
`\q`

list all tables
`\dt`

listall dbs
`\l`

delete row
`DELETE FROM table_name WHERE condition;`

clone db
Name of new database which we have cloning from another database
`create database <name> WITH TEMPLATE old_database_name`

kill off containers and volumes using docker-compose
`docker-compose down --rmi all -v`

if fail, you may need to `docker ps -a` and remove any images that errored with `docker rm <image id>`

dump docker dp to local file
`sudo docker-compose exec postgres pg_dump -h localhost -U "postgres" "hub" --format plain > "hub.dump.sql"`
to restore
`psql -d hub -f hub.dump.sql`

### docker nuke
```bash
removecontainers() {
    docker stop $(docker ps -aq)
    docker rm $(docker ps -aq)
}

armageddon() {
    removecontainers
    docker network prune -f
    docker rmi -f $(docker images --filter dangling=true -qa)
    docker volume rm $(docker volume ls --filter dangling=true -q)
    docker rmi -f $(docker images -qa)
}
```

---

# librechat rootless docker MCP setup challenges

## `pgsql-mcp-server` is stdio-only
 
**Problem:** `pgsql-mcp-server` has no built-in HTTP or SSE transport — it only speaks MCP over stdio. LibreChat needs a URL to connect to.
 
**Fix:** Wrapped it with `mcp-proxy`, which bridges any stdio MCP server to SSE. A minimal `python:3.12-slim` sidecar image installs both packages and runs:
 
```
mcp-proxy --host 0.0.0.0 --port 8080 --named-server-config /tmp/servers.json
```
 
LibreChat connects to `http://mcppostgreslocal:8080/servers/<name>/sse`.

mcpo vs mcp-proxy: The original jail-mcp config used command: docker compose run — a stdio server, not HTTP at all. LibreChat was spawning it directly as a subprocess, so no HTTP protocol mismatch existed. The HTTP wrapper question only came up when we moved to a persistent sidecar.

## Container network isolation (`ai-local` vs default bridge)
 
**Problem:** Added `networks: - ai-local` to `mcppostgreslocal` to try to fix host connectivity. This silently isolated it from the `api` container, which is on the default bridge with no explicit network declaration. LibreChat (`api`) couldn't resolve `mcppostgreslocal` by hostname at all — zero requests hit the container, and the error manifested as repeated SSE disconnects.
 
**Symptom that revealed it:** `mcp-proxy` logs showed a clean startup and no incoming requests whatsoever, while `api` logs showed SSE connecting and immediately dropping.
 
**Fix:** Reverted `mcppostgreslocal` to no explicit `networks:` declaration, putting it back on the default bridge alongside `api`. All sidecar services that need to communicate with `api` must be on the same network.

## Rootless Docker — `host.docker.internal` resolves but traffic is blocked
 
**Problem:** In rootless Docker, container networking is handled by `slirp4netns` (a userspace network stack), not the kernel bridge. This has two consequences:
 
1. `host.docker.internal` resolves to `172.17.0.1` via `extra_hosts: host-gateway`, but traffic to that IP goes through slirp4netns and **bypasses iptables/ufw entirely**
2. Adding UFW rules to allow `172.0.0.0/8` had zero effect — the packets never reached the kernel firewall
The result: `pgsql-mcp-server` resolved the hostname, opened a TCP connection attempt, and got `[Errno 111] Connection refused` because Postgres wasn't listening on that interface — and even after it was, the traffic was being silently dropped at the slirp4netns layer.
 
**Fix:** Use `10.0.2.2` instead of `host.docker.internal`. In rootless Docker with slirp4netns, `10.0.2.2` is the host's loopback address as seen from inside a container — traffic to this address routes correctly through the userspace stack to the host.
 
Also required:
- `listen_addresses = '*'` in `postgresql.conf` (was `localhost` only)
- A `pg_hba.conf` entry allowing connections from `10.0.2.2`:
  ```
  host    all    postgres    10.0.2.2/32    trust
  ```
 
**DSN format used:**
```
postgresql://postgres@10.0.2.2:5432/hub
```

---

# MCP server debugger

You can use the official MCP Inspector tool to visually inspect the tools provided by this server, view their parameters and descriptions, and perform test calls directly.

```bash
# npx @modelcontextprotocol/inspector mcp-server-command...
npx @modelcontextprotocol/inspector uvx pgsql-mcp-server --dsn "postgresql://postgres:@localhost:5432/hub"
```

---

<html><head></head><body><h1>Docker Secret Fix: Removing <code>_GITHUB_ACCESS_TOKEN</code> from Image History</h1>
<h2>The Problem</h2>
<p>Trivy flagged a <strong>CRITICAL</strong> secret leak in the Docker image:</p>
<pre><code>CRITICAL: GitHub (github-app-token)
localbuild/testimage:69f853dcb85f07e1ba72c13f39d3f50c588083ad:57 (offset: 6156 bytes)

"created_by": "ARG _GITHUB_ACCESS_TOKEN=****************************************",
</code></pre>
<p>The original Dockerfile used <code>ARG</code> to receive a GitHub token for authenticating with the GitHub npm registry (<code>npm.pkg.github.com</code>) during <code>yarn install</code>:</p>
<pre><code class="language-dockerfile">ARG _GITHUB_ACCESS_TOKEN

RUN echo "@yourcompany:registry = https://npm.pkg.github.com" &gt; .npmrc &amp;&amp; \
    echo "_authToken = $_GITHUB_ACCESS_TOKEN" &gt;&gt; .npmrc &amp;&amp; \
    yarn install &amp;&amp; \
    rm .npmrc
</code></pre>
<p>Even though the <code>.npmrc</code> was deleted at the end of the <code>RUN</code> step, Docker bakes every <code>ARG</code> value into the image's build metadata. The token was visible in the image manifest under <code>created_by</code>, accessible to anyone who could pull the image or run <code>docker history</code>. This is what Trivy was reading — not the layer filesystem, but the image manifest itself.</p>
<hr>
<h2>The Fix: BuildKit <code>--mount=type=secret</code></h2>
<p>BuildKit's secret mount feature allows a value to be made available to a <code>RUN</code> step as a temporary <code>tmpfs</code> file at <code>/run/secrets/&lt;id&gt;</code>. It is <strong>never written to any image layer or manifest</strong>. Once the <code>RUN</code> step completes, the mount is gone.</p>
<h3>Dockerfile</h3>
<pre><code class="language-dockerfile">RUN --mount=type=secret,id=github_token \
    echo "@yourcompany:registry=https://npm.pkg.github.com" &gt; .npmrc &amp;&amp; \
    echo "//npm.pkg.github.com/:_authToken=$(cat /run/secrets/github_token)" &gt;&gt; .npmrc &amp;&amp; \
    yarn install &amp;&amp; \
    rm .npmrc
</code></pre>
<p>The <code>ARG</code> declaration was removed entirely. The <code>.npmrc</code> format was also corrected to match the real format (<code>//npm.pkg.github.com/:_authToken=</code> without spaces around <code>=</code>).</p>
<hr>
<h2>Passing the Secret in Each Context</h2>
<h3>Local development (<code>yarn docker:build</code>)</h3>
<p>The token is read from the local <code>.npmrc</code> file (already required for <code>yarn install</code> outside Docker) and passed inline:</p>
<pre><code class="language-json">"docker:build": "GITHUB_TOKEN=$(sed -n 's/.*_authToken=//p' .npmrc) DOCKER_BUILDKIT=1 docker build --secret id=github_token,env=GITHUB_TOKEN -t hub-client ."
</code></pre>
<p><code>sed</code> extracts the token from the <code>//npm.pkg.github.com/:_authToken=&lt;token&gt;</code> line. Setting the variable inline (<code>VAR=value command</code>) puts it in the process environment for the <code>docker</code> command, so <code>env=GITHUB_TOKEN</code> can read it.</p>
<h3>Google Cloud Build (<code>cloudbuild.yaml</code>, <code>cloudbuild-qa.yaml</code>)</h3>
<p>Cloud Build fetches the token from GCP Secret Manager via <code>source .env</code>. Because <code>source</code> only sets shell variables (not exported environment variables), <code>env=</code> can't see them. The token is written to a temp file instead:</p>
<pre><code class="language-bash">source .env &amp;&amp; \
printf "%s" "$$_GITHUB_PERSONAL_ACCESS_TOKEN" &gt; /tmp/github_token &amp;&amp; \
DOCKER_BUILDKIT=1 docker build \
  --secret id=github_token,src=/tmp/github_token \
  .
</code></pre>
<p>Note: <code>$$</code> is required in Cloud Build YAML — a single <code>$</code> is consumed by Cloud Build's substitution engine before bash runs, leaving the variable empty. <code>$$</code> passes through as a literal <code>$</code> to the shell.</p>
<h3>GitHub Actions / Trivy workflow (<code>vuln-scanner.yml</code>)</h3>
<p>GitHub Actions <code>env:</code> block sets variables directly in the process environment, so <code>env=</code> works cleanly:</p>
<pre><code class="language-yaml">- name: Build the Container image
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    DOCKER_BUILDKIT=1 docker build . --no-cache --file Dockerfile \
      --secret id=github_token,env=GITHUB_TOKEN \
      --tag localbuild/testimage:${{ github.sha }}
</code></pre>
<hr>
<h2>Bugs Found Along the Way</h2>

Bug | Root Cause | Fix
-- | -- | --
401 in Cloud Build | $_GITHUB_PERSONAL_ACCESS_TOKEN expanded to empty string | Changed to $$ to escape Cloud Build's substitution
401 locally | awk -F'= ' assumed _authToken = value format | Switched to sed -n 's/.*_authToken=//p' to match real .npmrc format
Trivy build failing | vuln-scanner.yml still used --build-arg with the removed ARG | Updated to --secret with env=GITHUB_TOKEN


<hr>
<h2>Rotate the Leaked Token</h2>
<p>The token that appeared in image <code>69f853dcb85f07e1ba72c13f39d3f50c588083ad</code> is burned regardless of this fix. It should be rotated in GitHub and the new value updated in GCP Secret Manager.</p></body></html>

---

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
