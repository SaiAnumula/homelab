# Backup and restore

This is how I back up the homelab and how I check that the backups restore. A backup only counts once a restore from it has worked.

Every job uses [restic](https://restic.net/). restic encrypts and deduplicates each snapshot, and `restic check` can re-read stored data to prove the repository is intact. Each job is a systemd user timer and service. If a job fails, its `OnFailure=` hook posts the unit name to a private Discord channel.

## What gets backed up

| Data | Repository | Schedule | Retention | Check |
|---|---|---|---|---|
| Immich photos and videos, the latest Immich database dump, and the stack's Compose and env files | Google Drive (off-site) | Daily | 30 daily, 12 weekly, 24 monthly, every yearly | Weekly verify job (see below) |
| Jellyfin config and database | HDD on the home server | Daily | 14 daily, 8 weekly, 12 monthly | `restic check --read-data-subset=5%` after each run |
| Obsidian vault | HDD on the home server, plus a separate Google Drive repository | Hourly | 24 hourly, 14 daily, 8 weekly, 12 monthly, 2 yearly | `restic check --read-data-subset=5%` after each run, for both repositories |
| Desktop home directory | HDD on the home server, over SFTP | Daily at 14:00 | Not pruned yet | Restore test (see the log) |

These are left out on purpose:

- Immich thumbnails and encoded video. Immich regenerates them from the originals.
- Jellyfin's cache, logs, and transcode folders.
- The movie and anime library. It can be re-ripped or re-downloaded, and it is too large for the backup targets.
- Rebuildable folders on the desktop, such as build output and virtualenvs.

Repository passwords and the Google Drive credentials stay on the hosts and out of Git.

## Immich (off-site)

Immich writes its own nightly database dump. The backup job runs after it and refuses to start if anything looks wrong:

1. It reads the running container's Compose files and bind mounts from Docker, so a moved folder makes the job fail instead of backing up a stale path.
2. It requires a database dump from the last 26 hours that passes `gzip -t`.
3. It asks the Immich database for every active asset and maps each one to a file on disk.

After the backup, it lists the new snapshot and fails if any asset, the dump, or the Compose and env files are missing from it.

The upload is capped so the backup doesn't saturate the home connection. A separate timer checks every 10 minutes that the newest snapshot is recent and alerts on Discord if it isn't.

The weekly verify job runs `restic check --read-data-subset=1%`, which downloads and re-hashes 1% of the stored data. It then restores a few files from different parts of the snapshot (library, uploads, database dumps, Compose files) and compares their hashes with the live copies.

The monthly retention job runs `restic forget --prune` with the policy in the table above. Snapshots from a library migration in December 2026 carry a `migration-keep` tag, and the retention job never removes them.

## Jellyfin (local)

Jellyfin keeps its library in a SQLite database that it writes while running. The job copies the database with SQLite's online backup API, runs `PRAGMA integrity_check` on the copy, and backs up the copy instead of the live file. It refuses to run if the HDD is not mounted.

## Desktop (local)

The desktop job backs up my home directory to the home server's HDD over SFTP. It skips paths in an exclude file, folders with a `.nobackup` marker or a cache tag, and Python virtualenvs.

The job runs at 14:00 because the desktop's network is often off overnight. Before each backup it runs `restic unlock`, so a lock left behind by an interrupted run doesn't block the next one. If a run fails, systemd retries it every 30 minutes until its start limit (four starts within four hours) refuses another start. The service uses `RestartMode=direct`, so the `OnFailure=` hook posts one Discord alert when systemd gives up and marks the unit failed, instead of one after every attempt.

This repository has no off-site copy and no retention policy yet.

## Restore drills

I run two Immich drills every quarter, and a systemd timer posts the reminder to Discord. Both drills run on the home server in throwaway locations and never touch the live containers or data.

**Database drill.** Start a throwaway Postgres container from the same image the live stack uses, with no network and capped memory. Restore the newest Immich dump into it with Immich's documented restore command and `ON_ERROR_STOP=on`. Pass when the restore exits 0 and the number of active assets equals the number of originals in the matching backup. Then delete the container and its volume.

**File drill.** Pick 20 random originals from the newest off-site snapshot whose live size still matches. Restore them from Google Drive into a temporary folder and compare SHA-256 hashes with the live files. Pass at 20 of 20. Then delete the folder.

When I set up the Jellyfin job, I restored its first snapshot into a temporary folder, ran `integrity_check` on the restored database, and compared the restored files with the live config.

### Restore time

A full restore of the photo library from Google Drive has not been run. Based on the download rates measured during the file drill, restoring the current snapshot (about 160 GiB stored) would take about 2 to 4 hours uncapped, or 8 to 9 hours with the backup job's download cap. That estimate assumes Google Drive and the home connection hold those rates for hours.

## Restore drill log

| Date | Drill | Result |
|---|---|---|
| 2026-12-09 | Immich weekly verify | Pass. `check` on 1% of the data found no errors, and 7 of 7 sampled files matched the live copies. |
| 2026-12-09 | Immich database | Pass. The restore exited 0 in 46 seconds, and the active asset count matched the backup's inventory exactly. |
| 2026-12-09 | Immich files from Google Drive | Pass. 20 of 20 files matched by SHA-256, with and without the download cap. |
| 2026-12-09 | Jellyfin config | Pass. `integrity_check` returned ok, and the users, libraries, item counts, and play history matched the live server. |
| 2026-12-09 | Desktop | Pass. A file restored from the newest snapshot matched the live copy by SHA-256. |
