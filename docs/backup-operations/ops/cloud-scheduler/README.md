# DEVER operations scheduler

## Current host — moved 2026-12-19

- Active host: `${OPS_HOST}`, Ubuntu 22.04.5 LTS, x86_64. SSH administration uses the owner's existing Ed25519 key; jobs run as `deverops`, not root.
- Both timers are enabled and active on this host. All three known Windows backup/drift tasks are disabled. The Oracle VM and its 50 GB boot volume were subsequently deleted with explicit user authorization; both OCI lifecycle states were verified `TERMINATED` at 2026-12-19 13:58:29 UTC. Oracle is no longer a rollback host. See the [decommission audit](../../wiki/audits/2026-12-19-oracle-decommission.md).
- Schedules remain 03:00 (drift) and 03:30 (backup), explicitly `Asia/Ho_Chi_Minh`. The host timezone remains UTC. Next scheduled runs at cutover: 2026-12-20 03:00/03:30 Vietnam time.
- Source, locked dependencies, and service/timer definitions were copied from the running Oracle installation without changes. Configuration was transferred over SSH without a local secrets file; equality and permissions were checked.
- Runtime: official Node.js 22.22.1 Linux x64 archive, checked against the release's `SHASUMS256.txt`, installed under `/usr/local/lib/nodejs/`; `/usr/bin/node` points to this runtime. Dependencies, including Railway CLI, retain the Oracle versions.
- The existing 650 MB per-service memory limit and 20-minute timeout are retained. The machine has 1 logical CPU and approximately 23.4 GiB RAM; this is a shared host, not an allocation reservation for DEVER.
- No Atlas data, R2 bucket, application deployment, DNS, or frontend configuration was migrated. This host runs the scheduler; Atlas and R2 remain the data services.
- Acceptance runs suppressed Telegram alerts using temporary systemd overrides. Those overrides were removed; the original alert configuration remains available to scheduled jobs. No test message was sent.
- Detailed evidence and limitations: [migration audit](../../wiki/audits/2026-12-19-personal-ops-migration.md).
- Daily checks, incident response, secret handling, restore limitations, and future migration procedure: [Vietnamese operations runbook](../../wiki/concepts/Backup-Operations.md).
- Reviewed publication: [dever-backend backup operations docs](https://github.com/fudever-club/dever-backend/tree/docs/personal-backup-migration-20261219/docs/backup-operations), commit `b039cc5`. This is a separate docs branch; it has not been merged into main. Public copies replace host addresses and instance identifiers with placeholders; the internal server copy retains the operational inventory.

### Recovery after Oracle decommission

The previous Oracle VM and boot disk have been permanently terminated. The previous rollback instructions are historical and no longer apply. To recover from an active-host failure, provision a replacement host and follow the single-scheduler migration procedure in the runbook. Source, locked dependencies, runtime version, credentials and documents are present on the active host; the administrator must maintain a separate secure recovery copy of credentials.

Disable timers on the active host and wait for running jobs to finish before enabling a replacement scheduler. If the active host is unreachable, isolate it so it cannot return and run concurrently. Backup keys use a daily UTC date and can be overwritten by another run on the same day. Persistent timers can catch up immediately on activation. Atlas and R2 remain unchanged by the Oracle termination.

## Historical Oracle installation — 2026-11-08

Created 2026-11-08 at the user's request. Replaces Windows tasks `DEVER atlas-backup` and `DEVER drift-watch` after live verification.

- Host: `ubuntu@${ORACLE_FORMER_HOST}`, instance `dever-ops-scheduler`, ap-singapore-2.
- Instance: `REDACTED_RESOURCE_ID`.
- Shape: VM.Standard.E2.1.Micro, 1 GB RAM; new 50 GB boot volume; 1 GB swap.
- Old 200 GB detached ARM boot volume was permanently deleted with explicit user authorization. It was not migrated or retained.
- `/opt/dever-ops/jobs.cjs`, `package.json`, and `package-lock.json`: deployed source and locked dependencies.
- `/etc/dever-ops/secrets.json`: credentials, root:deverops, 0640; directory 0750. Never copy into source control.
- Dedicated unprivileged account `deverops`; systemd protection and 650 MB memory bound.
- `dever-drift.timer`: daily 03:00 Asia/Ho_Chi_Minh, read-only GitHub/Railway comparison; no automatic redeploy.
- `dever-backup.timer`: daily 03:30 Asia/Ho_Chi_Minh, MongoDB collection JSON -> existing R2 `backups/YYYY-MM-DD/` format. Every PUT is checked with HEAD length. Existing date-based overwrite behavior is preserved; this is not a transactionally consistent database snapshot or a restore test.
- Persistent timers catch missed schedules after startup. Services have a 20 minute timeout; no automatic retry loop.
- Existing Telegram alert destination/configuration retained for failure/drift notifications. Acceptance probes use `--no-alerts` before systemd tests.

## Operations

Use the [current runbook](../../wiki/concepts/Backup-Operations.md) first. The paths below remain current, but starting a service can write backup objects and send configured failure/drift alerts. Backup keys use the UTC date, so the 03:30 Vietnam run writes the preceding UTC date. `systemctl show` success fields alone do not prove a recent run; check journal success markers and the matching R2 objects. `inactive` is normal for a completed oneshot service.

```sh
sudo systemctl list-timers 'dever-*' --all
sudo systemctl show dever-backup.service dever-drift.service -p Id -p Result -p ExecMainStatus
sudo journalctl -u dever-backup.service -u dever-drift.service --since today
sudo systemctl start dever-backup.service
sudo systemctl start dever-drift.service
```

Historical installation source is in this directory. The three application source files are `jobs.cjs`, `package.json`, and `package-lock.json`; `install.sh` is a separate installer. It assumes Node/npm are already available, runs `npm install`, and creates units; it does not install Node, transfer secrets, or enable timers. On the current host npm is available at `/usr/local/lib/nodejs/node-v22.22.1-linux-x64/bin/npm`, not as a global command. For a new installation, use locked dependencies, provide credentials separately over SSH, validate with alerts suppressed and an isolated backup prefix, and only then perform a single-host timer cutover. Do not rerun the installer as a general repair action.

## Acceptance evidence (2026-11-08)

- Manual cloud backup: BACKUP_OK, 30 collections, 416995 bytes, all objects HEAD-verified. Counts may change with live database activity.
- Manual drift: all four checks IN-SYNC, DRIFT_WATCH_OK.
- Live systemd acceptance and final timer/Windows state: see migration-status.json in this directory after cutover.
- No application deployment or production database mutation was performed by these jobs. Backup writes target the existing R2 backup prefix.
- Deployment comparison preserves the original latest-GitHub-deployment selection; it does not assert Vercel runtime health.
