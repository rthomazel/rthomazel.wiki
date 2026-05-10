# localhost, loopback

localhost always resolves to the loopback interface (127.0.0.1 for IPv4, ::1 for IPv6 depending on the system). Either way, loopback — unreachable from outside the pod.

# Cloud SQL IAM Authentication via cloud-sql-proxy

## Problem

Connecting a Docker container to a Cloud SQL instance requires both network access and database authentication.
Static passwords (built-in Postgres users) work but require secrets management and manual rotation.
Short-lived OAuth tokens work but expire in ~60 minutes, breaking long-running connections.

## Solution

Cloud SQL IAM database authentication combined with `cloud-sql-proxy --auto-iam-authn`.

### How it works

1. `cloud-sql-proxy` runs on the host and creates a Unix socket per instance:
   ```
   ~/.sockets/.s.PGSQL.5432
   ```
2. With `--auto-iam-authn`, the proxy intercepts the Postgres password exchange and substitutes a fresh GCP OAuth token automatically — tokens are refreshed transparently, connections never expire.
3. The socket directory is bind-mounted into the container (read-only). `pgsql-mcp-server` connects via a Unix socket DSN — no TCP, no firewall rules, no password in the DSN.

### DSN format

```
postgresql://thom.ribeiro%company.com@/hub?host=/sockets/project-gcp-436057:us-east1:my-postgres
```

- Username is the Google account (with `@` percent-encoded as `%40`)
- No password field — the proxy handles it
- `host` query parameter points to the socket directory, not the socket file itself (libpq/asyncpg convention)

### Proxy startup

```sh
cloud-sql-proxy <env> --unix-socket "$HOME/<socket path>" --auto-iam-authn
```

Credentials come from Application Default Credentials (ADC), configured once via:

```sh
gcloud auth application-default login
```

ADC handles token refresh automatically — no manual re-authentication needed.

## Why IAM users and not built-in users

Cloud SQL supports two user types:

| Type             | Auth              | Password                          | Rotation          |
| ---------------- | ----------------- | --------------------------------- | ----------------- |
| `BUILT_IN`       | Postgres password | Static, stored in secrets manager | Manual            |
| `CLOUD_IAM_USER` | Google identity   | None — proxy handles it           | Automatic via ADC |

IAM users are provisioned by a GCP admin and tied to a Google account.
Revoking GCP access immediately revokes database access — no separate password to track.
Service accounts that can not do the OAuth flow (Airbyte, application servers) remain as `BUILT_IN` users.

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

# MCP server debugger

You can use the official MCP Inspector tool to visually inspect the tools provided by this server, view their parameters and descriptions, and perform test calls directly.

```bash
# npx @modelcontextprotocol/inspector mcp-server-command...
npx @modelcontextprotocol/inspector uvx pgsql-mcp-server --dsn "postgresql://postgres:@localhost:5432/hub"
```

# RWX permissions for directories

- read — lets you list the directory contents (ls). You can see the names of files inside.
- write — lets you create, delete, or rename files inside the directory. Notably, write on the directory (not the file) is what controls deletion — you can delete a file you don't own if you have write on its parent directory.
- execute — lets you traverse it, meaning use it as a path component. You can cd into it, and paths through it resolve. Without x you can't access anything inside, even if you know the exact filename.

That's why o+x without o+r is a valid privacy-preserving pattern: others can traverse /home/vacation to reach a specific known path inside, but can't ls it to discover what's there. That's exactly the minimal permission systemd needed.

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
