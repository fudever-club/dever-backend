# Oracle scheduler decommission — 2026-12-19

## Authorization and exact scope

After successful migration, the user explicitly selected option 2: delete the former `dever-ops-scheduler` Oracle VM and its boot disk. No additional confirmation was required. This supersedes the earlier decision to retain Oracle for rollback.

The OCI identity was checked against the known instance ID, display name, `VM.Standard.E2.1.Micro` shape, `ap-singapore-2` region and former public IP `${ORACLE_FORMER_HOST}`. Exactly one attached boot volume was found, named `dever-ops-scheduler (Boot Volume)`, size **50 GB**. No attached data volumes were found. The active server `${OPS_HOST}` was not a deletion target.

## Pre-deletion checks and preserved data

- Active-host backup/drift timers were enabled and active, and `deverops` could read the installed configuration. Internal documentation was present.
- Program source, package lockfile and configuration were compared between Oracle and the destination; all matched. Credential content/digests were not printed.
- No local backup candidates were found in the inspected `/home`, `/root`, `/opt`, `/srv`, `/mnt` and `/var/backups` paths, excluding dependencies/caches, using BSON/archive/DEVER-backup/backup-JSON patterns. This is a scoped file check, not a forensic assertion about every possible filename on the disk. The deployed job writes collection JSON directly to R2.
- Using only the destination's credentials, R2 listing found **1791 objects under `backups/` across 61 UTC dates**, earliest `2026-10-08`, latest `2026-12-19`. All 30 objects in the latest prefix were fetched and parsed: 471 records, 412841 bytes. Counts describe objects/dates found; they do not assert a gap-free daily history or verify every old object's contents.
- Oracle DEVER service journals were transferred over SSH to `/var/log/dever-migration/oracle-scheduler-journal-20261219.log` on the destination: **210941 bytes**, `root:deverops 0640`, parent directory 0750. No raw journal or member records were included in docs/Git.

## Deletion and OCI lifecycle verification

- Termination requested at **2026-12-19 13:57:00 UTC**, with boot-volume preservation explicitly disabled and preservation of any launch-created data volumes explicitly enabled. There were no attached data volumes.
- Oracle accepted the termination request. Both lifecycle states were checked through authenticated OCI CLI reads.
- At **2026-12-19 13:58:29 UTC**: instance **`TERMINATED`**, boot volume **`TERMINATED`**.
- The 50 GB boot disk and VM cannot be reused by turning timers back on. Networking/account resources and any other Oracle resources were outside the deletion scope; this is not a claim that the entire tenancy was emptied or that future billing is zero.
- No Atlas record, R2 backup object, application deployment or active-host service was deleted by this operation.

## Post-deletion acceptance

Completed at **2026-12-19 13:59:06 UTC**:

- Active-host timers remained enabled and active.
- Unprivileged drift execution with `--no-alerts` checked three frontends and the Railway backend: all IN-SYNC, `DRIFT_WATCH_OK`.
- R2 still listed **1791 objects / 61 dates**, with the same earliest/latest dates as before deletion.
- Every JSON object in `backups/2026-12-19/` was fetched again and parsed: **30 collections, 471 records, 412841 bytes**. Content lengths matched the listing sizes. No backup files were downloaded to the workstation or printed.
- Full historical-object readback, full isolated MongoDB restore, Telegram delivery, host reboot and the next production daily timer remain outside the verified results. The earlier migration's separate calendar-trigger acceptance remains valid as dated evidence.

## Current recovery and documentation

Atlas and R2 stay in place. The personal host holds the scheduler, installed dependencies and operational configuration. Maintain a separate secure credentials recovery copy; docs do not contain secrets. If this host fails, provision a replacement and follow the [runbook](../concepts/Backup-Operations.md) and [recovery procedure](../../ops/cloud-scheduler/README.md#recovery-after-oracle-decommission), keeping only one scheduler active.

The [machine-readable decommission report](../../ops/cloud-scheduler/oracle-decommission-20261219.json) records the scoped results. The full identifier inventory is kept in the local internal operations workspace, not the public export. Knowledge-base links, server documentation and the reviewed `dever-backend` docs branch are updated to remove the obsolete Oracle rollback instructions.
