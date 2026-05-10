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
