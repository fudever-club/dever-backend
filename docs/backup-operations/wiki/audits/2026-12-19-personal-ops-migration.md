# Oracle to personal-host scheduler migration — 2026-12-19

**Subsequent change:** after this migration acceptance, the user authorized permanent Oracle cleanup. The old VM and boot disk are now terminated; retention/rollback statements below describe the earlier acceptance snapshot. Use the [decommission audit](2026-12-19-oracle-decommission.md) and current runbook for present recovery instructions.

## Authorization and scope

The user authorized moving the DEVER backup scheduler and necessary setup from Oracle to `${OPS_HOST}`. Only scheduler infrastructure, administrative SSH access, and workspace operations documentation were changed. Application repositories were not edited; `dever-backend` was clean at inspection. No deployment, DNS change, production database mutation, Oracle deletion, or test message was performed.

## Verified destination

- Ubuntu 22.04.5 LTS, x86_64, systemd 249; 1 logical CPU; 23960 MiB RAM; approximately 76 GB disk space available at inspection; NTP synchronized. Host timezone remains UTC.
- Existing owner Ed25519 public key was added to root's authorized keys without replacing other keys. No SSH daemon authentication settings were changed. Passwords/private keys are not recorded here.
- Dedicated `deverops` system account runs jobs. `/etc/dever-ops` is root:deverops 0750 and its `secrets.json` is root:deverops 0640. Configuration traveled through encrypted SSH streams without a local secrets copy; byte equality was checked without reporting its content or digest.
- Official Node.js 22.22.1 Linux x64 archive was checked against the release checksum file, installed under `/usr/local/lib/nodejs/node-v22.22.1-linux-x64`, with `/usr/bin/node` pointing to the installed binary.
- Running Oracle source, installed dependencies, and four systemd definitions were copied. Source/lockfile hashes match the local reference and Oracle. No dependency upgrade was attempted.
- Services retain `User=deverops`, `MemoryMax=650M`, 20-minute timeout, `NoNewPrivileges`, `PrivateTmp`, `ProtectSystem=strict`, `ProtectHome`, and restrictive umask. Timers retain explicit Vietnam timezone and persistence.

## Executed acceptance

1. SSH root identity and administrative permissions verified on destination.
2. JavaScript syntax check and systemd unit verification completed. systemd verification emitted a pre-existing host warning from `/lib/systemd/system/snapd.service:23`: `Unknown key name 'RestartMode' in section 'Service', ignoring.` No DEVER unit validation error was reported; unrelated snapd configuration was not changed.
3. Unprivileged drift probe with `--no-alerts`: all three frontends and Railway backend IN-SYNC, `DRIFT_WATCH_OK`.
4. Isolated backup probe used a temporary copy of the production job, changing only the R2 prefix and adding GET/content/JSON/count checks. Prefix: `migration-validation/2026-12-19-personal/2026-12-19/`. All 30 collection objects matched uploaded bytes, parsed as JSON arrays, and matched the source array lengths. Total 412841 bytes. Job ran in a systemd sandbox with the existing 650 MB memory limit and no alerts; node exited successfully at 13:11:49 UTC. Temporary script and transient unit were removed after validation. The isolated R2 backup is retained as migration evidence.
5. Oracle timers were disabled/stopped; both Oracle jobs were idle before starting destination production services.
6. Destination production backup ran 13:12:31–13:12:57 UTC: `BACKUP_OK date=2026-12-19 collections=30 bytes=412841 verified=HEAD`; systemd journal confirms successful completion. Reported CPU consumption: 1.449 seconds. Peak RAM was not measured; the service limit is not measured consumption.
7. Destination production drift ran 13:12:57–13:13:02 UTC: all four checks IN-SYNC and `DRIFT_WATCH_OK`; systemd journal confirms successful completion.
8. Both production acceptance runs used temporary runtime overrides with `--no-alerts`. Overrides were removed and original ExecStart commands confirmed before enabling timers. Existing scheduled alert configuration is preserved; no Telegram delivery test was performed.
9. Independent GET/JSON readback of production `backups/2026-12-19/`: 30 objects, 471 total records, 412841 bytes. Every expected collection object was readable and its content length matched. No record contents were printed.

## Final state at 2026-12-19 13:13:44 UTC (20:13:44 Vietnam)

- Destination `dever-backup.timer` and `dever-drift.timer`: enabled and active; verified after the final production readback.
- Next drift: 2026-12-19 20:00 UTC = **2026-12-20 03:00 Vietnam**.
- Next backup: 2026-12-19 20:30 UTC = **2026-12-20 03:30 Vietnam**.
- Persistent timer stamps initialized after successful manual acceptance to avoid an immediate duplicate run for today's missed schedule.
- Oracle timers: both disabled and inactive. Oracle host remains available for rollback; its credentials/source remain in place for that purpose.
- Windows `DEVER atlas-backup`, `DEVER drift-watch`, and `DEVER-DB-Backup`: all Disabled on current inspection.
- Atlas and R2 targets unchanged. No wider Atlas IP rule was needed: destination backup connected successfully with existing access configuration.

## Limits and follow-up

- Next autonomous scheduled execution and behavior across a host reboot are not yet observed. Enabled timers and successful manual systemd runs are configuration/acceptance evidence, not evidence of a future run.
- Readback is not a full restoration into an isolated MongoDB database. Existing JSON format, BSON type limitations, and lack of a transactionally consistent snapshot remain unchanged.
- Backups use the UTC date in object keys; another run that day can overwrite those objects. No retention/deletion policy was changed.
- The host must be powered on and able to reach Atlas/R2. Persistent timers catch missed schedules after startup; services retain their existing no-retry behavior.
- No frontend lint, TypeScript build, or browser tests were run: no frontend/backend application source was changed. Infrastructure syntax, remote execution, R2 readback, schedule, and duplicate-scheduler checks were performed instead.
- Rollback instructions and current paths: [operations README](../../ops/cloud-scheduler/README.md). Disable destination timers and wait for active jobs to finish before re-enabling Oracle timers; if destination is unreachable, prevent its scheduler from returning concurrently.

## Documentation and infrastructure revalidation — 2026-12-19 13:18:53 UTC

The user requested a second infrastructure review, an updated knowledge base, complete handover documentation, and publication of reviewed docs. The following checks were performed against the actual hosts, not inferred from the previous audit:

- Destination timers remain enabled/active; Oracle timers remain disabled/inactive. Three known Windows tasks were inspected again and remain Disabled.
- Production journal still contains successful backup and drift markers for 13:12:57/13:13:02 UTC. No `JOB_FAILED`/systemd failure marker was present in the inspected DEVER production logs since 13:00 UTC.
- Both calendar expressions were normalized by `systemd-analyze calendar`; next elapsed times are 20:00/20:30 UTC on December 19, matching 03:00/03:30 Vietnam on December 20.
- A separate transient calendar timer actually triggered the existing drift program under `deverops`, using the production sandbox settings and `--no-alerts`. It checked all four deployments and logged `DRIFT_WATCH_OK` at **13:17:05 UTC**. Transient units were automatically unloaded afterward; the final timer listing contains only the two production timers. This proves a calendar-triggered task works on this host; it does not claim the future daily production timer has already run.
- Runtime is Node 22.22.1. Bundled npm 10.9.4 is callable by its full path; there is no global npm command. Source and lockfile checksums still match the verified migration copy. No dependency/runtime upgrade was performed.
- All application/unit files inspected are root-owned; `/etc/dever-ops/secrets.json` is readable by `deverops` and not readable by `nobody`. Required configuration fields and both alert fields are present; no values were printed. No wider file access or network rule was introduced.
- Both production services still have `Restart=no`, 20-minute timeouts, the original `/usr/bin/node ... jobs.cjs backup|drift` commands, `User=deverops`, 650 MiB memory caps and sandbox protections. `DropInPaths` is empty: acceptance overrides are absent.
- Persistent journal storage is present. No duplicate DEVER scheduler references were found in `/etc/cron.d`, `/etc/crontab` or `/var/spool/cron/crontabs` on the destination. This does not claim an inventory of unrelated schedulers on other machines.
- DEVER unit verification reports no unit error. The unrelated existing snapd `RestartMode` warning remains recorded above.
- Neither Docker nor mongod is installed on this shared host. No database server was installed and no host reboot was performed for documentation acceptance. Full restoration remains a separate verification step.

The new [operations runbook](../concepts/Backup-Operations.md) records incident handling, UTC object dates, secret paths/permissions, safe maintenance, single-scheduler rollback, and the limitations of the historical restore scripts. Readback and successful scheduling are not represented as a guarantee against every future failure.

Documentation validation covered eight changed/new Markdown/JSON files: migration links, balanced code fences, JSON parsing, credential-pattern checks and syntax-only `sh -n` validation of eight shell blocks. These checks did not execute the maintenance/restore snippets. The workspace root README already links to an absent `LICENSE`; this existing link is outside the migration additions and was not treated as a successful link check. No application lint/typecheck/build/browser suite was run for the documentation changes.

## Publication to dever-backend

After the user selected `dever-backend`, a separate linked checkout was created at `LOCAL_DOCS_WORKTREE`, based on clean `origin/main` at `90e30e4`. Seven explicitly staged Markdown/JSON files were committed as `b039cc55442e7b1d4cb89770b4b8bc2278724ee1` and pushed to `origin/docs/personal-backup-migration-20261219`. `git ls-remote` confirmed that exact commit on the remote branch. Main was not changed and no application deployment was requested.

Published entry point: [backend backup operations docs](https://github.com/fudever-club/dever-backend/tree/docs/personal-backup-migration-20261219/docs/backup-operations). Six package files passed local-link/anchor, JSON, host/instance redaction and six shell-block syntax checks. An SSH-side comparison against real configuration values confirmed those secrets are absent from the export. `git diff --cached --check` passed. Existing application source, credentials and backup data were not included in the commit. Workspace knowledge-base pointers and the internal server copy are maintained separately from this public export.
