# Ministry Mapper — Litestream Backup

Replicates the Ministry Mapper PocketBase SQLite database (`data.db`) to Cloudflare R2 with [Litestream](https://litestream.io). It runs as a sidecar next to PocketBase, deployed as one Coolify resource per environment.

## Environments

|  | Dev | Staging | Production |
|---|---|---|---|
| Compose file | `docker-compose.dev.yml` | `docker-compose.staging.yml` | `docker-compose.production.yml` |
| Host data path | `/data/dev` | `/data/staging` | `/data/production` |
| R2 path | `dev` | `staging` | `production` |
| `SYNC_INTERVAL` | `300s` | `60s` | `10s` |
| `SNAPSHOT_RETENTION` | `24h` | `72h` | `168h` |

All environments use the `mm-pb-backups` bucket. `SYNC_INTERVAL` is how often changes are uploaded, so it's the most data you can lose. `SNAPSHOT_RETENTION` is how far back you can restore (units: `s`, `m`, `h` only).

Shared config is in `docker-compose.base.yml`. Per-environment values are hardcoded in each env file.

## Environment variables

Set these in the Coolify UI:

- `R2_ACCESS_KEY_ID`
- `R2_SECRET_ACCESS_KEY`
- `R2_ENDPOINT`: `https://<account_id>.r2.cloudflarestorage.com`
- `HEARTBEAT_URL` (optional): a Sentry cron monitor URL, see [Monitoring](#monitoring). Leave it empty to turn the heartbeat off.

## Deploying with Coolify

1. Add a new resource, connect this repo, and choose the **Docker Compose** build pack.
2. Set the compose file path to the environment's file.
3. Set the environment variables.
4. Deploy.

### Coolify workarounds

- **Hardcoded bind mount paths.** Since v4.0.0-beta.441, Coolify treats `${VAR}` in a bind mount source as a named volume ([#7127](https://github.com/coollabsio/coolify/issues/7127)), so each environment has its own compose file with the path written out.
- **Repeated `environment:` blocks.** Coolify only scans the selected compose file for `${VAR}` references, not the `extends` base, so each env file lists the credentials itself.

## Monitoring

Nothing in Coolify shows whether backups are working (the container reads `running:unknown`).

### Heartbeat

Litestream calls `HEARTBEAT_URL` every 10 minutes, but only while every sync has succeeded within that window. It stops calling when the container is down, R2 rejects uploads, or `data.db` is missing.

1. In Sentry, create a cron monitor for the environment (heartbeat, interval 10 minutes, a few minutes of margin).
2. Set `HEARTBEAT_URL` to its check-in URL with `?status=ok` on the end: `https://<org-ingest>/api/<project-id>/cron/<monitor-slug>/<public-key>/?status=ok`.
3. Redeploy.

### Weekly restore check

The heartbeat shows uploads are happening, not that the backup restores. Add a Coolify scheduled task on the **Backend Engine** app (e.g. `0 3 * * 0`) and turn on Coolify's notification for failed scheduled tasks:

```bash
litestream restore -integrity-check quick -o /tmp/check.db "$LITESTREAM_REPLICA_URL"; rc=$?; rm -f /tmp/check.db /tmp/check.db-wal /tmp/check.db-shm; exit $rc
```

It restores the latest backup into `/tmp`, checks it and deletes it; the task fails if the restore does. It runs in the backend container because a restore needs about as much memory as the database, more than the Litestream container is allowed. Coolify rejects task commands containing `$(...)`, `>` or `&&`.

### When the heartbeat stops

Check the Litestream logs. If they repeat `monitor error` about an `ltx file`, Litestream's local tracking files no longer match R2. Stop Litestream, delete its tracking folder in the environment's host data path, and start it again:

```bash
rm -rf /data/production/.data.db-litestream   # or /data/staging, /data/dev
```

On start it picks up from the latest file in R2 and uploads a fresh snapshot. `auto-recover` would do this reset by itself, but in 0.5.18 it restarts numbering from 1 without checking R2 and leaves the newest backup unrestorable, so it's off.

## Restoring

Don't use PocketBase's dashboard restore while Litestream is running. It swaps every file in `pb_data`, including Litestream's tracking folder, and Litestream keeps reading the old database. Stop Litestream first, restore in PocketBase, then start Litestream; it continues the R2 history with the restored database as the latest point.

### On a new host

The backend restores it. When `data.db` is missing and `LITESTREAM_REPLICA_URL` is set, the backend restores it from R2 before PocketBase starts, and stops instead of starting empty if the restore fails. Litestream waits for `data.db`, then continues the R2 history from it, so deploy both in any order. The backend's logs should show `post-restore integrity check passed`.

Without `LITESTREAM_REPLICA_URL` on the backend, PocketBase creates an empty `data.db` and that becomes the newest backup (restore from before it with `-timestamp`, below).

### To a point in time

```bash
# Restore a copy from inside the running backend container (UTC timestamp)
docker exec <backend-container> sh -c 'litestream restore \
  -timestamp 2026-11-10T12:00:00Z -integrity-check quick \
  -o /app/pb_data/restored.db "$LITESTREAM_REPLICA_URL"'

# Stop PocketBase and Litestream, then on the host:
cd /data/production
mkdir pre-restore && mv data.db* pre-restore/
rm -rf .data.db-litestream
mv restored.db data.db

# Start Litestream, then PocketBase.
```
