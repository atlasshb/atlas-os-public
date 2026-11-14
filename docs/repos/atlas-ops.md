## atlas-ops

Ops scripts for the Atlas Corporation server (atlas-01; paths baked in under `/opt/atlas/`, `/var/atlas/`). Private repo, shell only, branch `main`.

- **`db_dump.sh`** — dumps all Atlas databases to `/var/atlas/backups/dbdumps/YYYYMMDD/`: PostgreSQL from six docker containers (odoo, ak, pl, docs, memory, academy-staging), Nextcloud + Firefly MySQL, Forgejo sqlite. Non-zero exit on any dump failure.
- **`run_backup.sh`** — nightly chain: `db_dump.sh`, then `restic backup` over dumps + config/secrets/app trees, then `restic forget --keep-daily 30 --keep-weekly 12 --keep-monthly 12 --prune`; alerts on failure, logs to `/var/log/atlas/backup.log`.
- **`disk_watch.sh`** — root-disk watchdog: warn ≥88%, critical ≥96% with top-10 space hogs; every 30 min via `/etc/cron.d/atlas-diskwatch`.

Run on the target host: `bash run_backup.sh`. No manifest or installer.

Status 2026-11-14: atlas-01 is decommissioned (HQ moved to nebula); scripts kept as reference.
