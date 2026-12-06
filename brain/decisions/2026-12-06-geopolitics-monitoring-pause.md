# Geopolitics Monitoring Pause — 2026-12-06

**Type:** Service + crontab pause, reversible.
**Decided by:** Oscar, late Sep 2026 — to free the UM890 Pro for the water-prediction
project. Executed here on 2026-12-06 once the box was back online (see below).
**Standing instruction:** claims tagged `[V]` verified this session, `[I]` inferred.

---

## Context: the box had been off for ~70 days

`journalctl --list-boots` showed the prior boot session ended **2026-09-28 12:07 UTC**
and the current one started **2026-12-06 19:19:45 UTC**. `[V]` All three services below
came up automatically on this boot (enabled, not manually started) ~17s after boot,
which is why they were found running at the start of this session — not because
anyone restarted them. `[V]`

This also meant no backups had run since 2026-09-28 (cron never fired — the machine
wasn't up at 02:00/03:00 UTC on any of the intervening days), not because of any
backup failure. `[V]`

**Note on `trading-swarm.service`:** an earlier note in `CLAUDE.md` claimed this
service had never been started. That was out of date — it was one of the three core
services covered by daily checks in Aug–Sep 2026 — and has been corrected in `CLAUDE.md`
in this same session. `[V]`

**Tier-3/Claude check before stopping:** `orchestrator.log` for this boot (cycles at
19:20:03 and 19:30:35 UTC) shows only `Immune system: all agents healthy` /
`No pending signals` — no spawn activity. `agent_registry.json`'s only entry is a stale
`failed` task from 2026-06-04, no tmux session existed, and `git worktree list` showed no
agent worktrees. No tier-3/Claude-calling agent was spawned during this boot's ~16
minutes of uptime before the stop. `[V]`

---

## What changed

### 1. Services — stopped and disabled (unit files untouched)

| Service | Unit file | Action |
|---|---|---|
| `polymarket-monitoring.service` | `/etc/systemd/system/polymarket-monitoring.service` | stopped, disabled |
| `polymarket-observer.service` | `/etc/systemd/system/polymarket-observer.service` | stopped, disabled |
| `trading-swarm.service` | `/etc/systemd/system/trading-swarm.service` | stopped, disabled |

Order: stopped first (ingestion confirmed halted — DB `mtime` static across repeated
checks, `PRAGMA wal_checkpoint(TRUNCATE)` returned `0|0|0` and removed the `-wal`/`-shm`
files) `[V]`, then the two manual backups were run, then all three were disabled.
`polymarket-observer` did not exit cleanly on SIGTERM (30s timeout, then SIGKILLed by
systemd — `Failed with result 'timeout'`) `[V]`; this only affects its own exit code,
not data integrity — `PRAGMA integrity_check` on the live DB returned `ok`. `[V]`
`systemctl reset-failed` was run afterward purely for display hygiene.

### 2. Final manual backups — both succeeded

- **Database backup:** `scripts/cron_wrappers/run_database_backup.sh` run by hand.
  Result: `polymarket_tracker_2026-12-06.db` (23G), exit 0. `[V]`
- **Offsite backup:** `first-repo/scripts/backup_offsite.sh` run by hand. First attempt
  failed (`df: /mnt/backup: No such device`) — the drive is `autofs`-mounted and the
  `mountpoint -q` check passed before the real mount had completed after ~70 days idle;
  no USB/disk errors in `dmesg`. Retried immediately and succeeded: DB backup 6.1G,
  brain/ rsync'd, drive usage 81G used, exit 0. `[V]`

### 3. Crontab — seven lines commented out (parison's crontab only)

Backup taken first: `brain/../logs/crontab.backup.2026-12-06T195556Z.txt` (full copy of
parison's crontab before editing). Each paused line got the same 2026-07-15/2026-08-31
style comment block (inline reason, date, "Reversible: uncomment", ledger pointer) and
is preserved verbatim with a leading `#`. Verified by diff against the backup copy —
only these seven lines changed, nothing else. `[V]`

| # | Job | Original cron line |
|---|---|---|
| 1 | `run_database_backup.sh` | `0 3 * * *` |
| 2 | `run_daily_maintenance.sh` | `0 6 * * *` |
| 3 | `run_feedback_loop.sh` | `0 7 * * 1` |
| 4 | `run_changelog_monitor.sh` | `30 7 * * 1` |
| 5 | `legendary_positions_scan.py` | `30 7 * * 1` |
| 6 | `backup_offsite.sh` | `0 2 * * *` |
| 7 | `weekly_resolution_sweep.sh` | `30 3 * * 0` |

**Not touched, as instructed:** the `@reboot cpupower` line in parison's crontab
(confirmed still present, unmodified); root's crontab (not read this session — Oscar
confirmed its only active line is `@reboot mullvad lan set allow`, left alone); `ollama`,
`mullvad-daemon`, `tailscaled`, `ssh`, `fail2ban`, `auditd`; the database and repo
contents (aside from the DB's own WAL checkpoint, which only merges already-committed
pages into the main file — no data was altered or deleted).

---

## Verification performed

- `diff` of the crontab backup vs. the installed crontab: only the 7 lines above differ. `[V]`
- `systemctl is-enabled` / `is-active` for all three services: `disabled` / `inactive`. `[V]`
- `ps aux` for `start_monitoring.py`, `run_system_observer.py`, `orchestrator.py`: none running. `[V]`
- System load ~20 min after the stop/disable: `load average: 2.20, 2.56, 2.04` (down
  from `polymarket-observer`'s earlier 13.2G memory peak while running). `[V]`

---

## Re-enable commands (exact, for when geopolitics monitoring resumes)

```bash
# 1. Re-enable and start the three services
sudo systemctl enable polymarket-monitoring polymarket-observer trading-swarm
sudo systemctl start polymarket-monitoring polymarket-observer trading-swarm

# 2. Uncomment the seven crontab lines (edit parison's crontab: `crontab -e -u parison`)
#    — remove the leading `#` and the four comment lines above each of:
#      run_database_backup.sh   (0 3 * * *)
#      run_daily_maintenance.sh (0 6 * * *)
#      run_feedback_loop.sh     (0 7 * * 1)
#      run_changelog_monitor.sh (30 7 * * 1)
#      legendary_positions_scan.py (30 7 * * 1)
#      backup_offsite.sh        (0 2 * * *)
#      weekly_resolution_sweep.sh (30 3 * * 0)
#    Or restore wholesale from the pre-edit backup:
#      crontab -u parison /home/parison/trading-swarm/logs/crontab.backup.2026-12-06T195556Z.txt
#    (this also restores anything paused earlier, 2026-07-15/2026-08-31 — re-check those
#    are still meant to stay paused before using the wholesale restore).
```
