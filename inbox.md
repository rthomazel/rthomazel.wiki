> Drop new notes here first. Once a topic grows or finds a home, move it to the right page or create a new one. Nothing should live here permanently

# Learned deploying to fly.io

### 1. Two machines racing on DB migrations
Fly deployed two machines by default for HA. Both tried to run Knex migrations simultaneously, one locked the table and the other crashed.

**Fix:** `fly deploy --ha=false` — one machine only, no race condition.

### 3. Neon direct vs pooled connection string
Neon shows the direct connection string by default. The direct string caused ECONNRESET during Infisical's startup because Neon aggressively resets idle direct connections.
Developers use direct connection strings and machine use pooled connections.

**Fix:** Switch to the pooled string in Neon's Settings — hostname contains `-pooler`.

### 4. Upstash `redis://` vs `rediss://`
Standard `redis://` doesn't use TLS. Upstash requires TLS, silently dropping the connection at startup with ECONNRESET.

**Fix:** `rediss://` — double s for TLS.

### 5. Fly killing the machine mid-boot
Infisical takes 3-4 minutes to cold start (Neon wake + KMS init + migrations). Fly's auto-stop was killing it for having no traffic before it finished booting.

**Fix:** Temporarily set `min_machines_running = 1` during setup, then back to 0.

### 8. TLS error when machine is stopped
Hitting `secrets.golang.dev.br` while the machine was scaled to zero produced a misleading TLS handshake error instead of a clean connection refused.
If the machines are destroyed, they have to be created again. This can be done by a deploy.

**Root cause:** Fly's proxy accepts the TCP connection but has nowhere to route it, dropping it mid-handshake.
