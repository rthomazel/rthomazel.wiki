# gcloud install

[link](https://cloud.google.com/sdk/docs/install)

## plugin update

```bash
gcloud components install gke-gcloud-auth-plugin
export USE_GKE_GCLOUD_AUTH_PLUGIN=True
gcloud components update
gcloud --project=ele-qa-436057 container clusters --region=us-east1 get-credentials cluster
```

---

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
