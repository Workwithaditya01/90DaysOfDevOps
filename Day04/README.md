# Day 04 – Linux Practice: Processes and Services

Part of the **#90DaysOfDevOps** challenge by **TrainWithShubham**.

Today's goal was to practice Linux fundamentals with real commands: checking processes, inspecting a systemd service, reading logs, and running a small troubleshooting flow.

📄 **Full practice log with outputs and screenshots:** [linux.md](D:\devops\90DaysOfDevops\Day04\linux-practice.md)

---

## Environment

| Item | Details |
|------|---------|
| OS | Ubuntu (systemd-based) |
| Host | AWS EC2 instance (`ubuntu@ip-172-31-35-138`) |
| Service inspected | `cron` |
| Date | 13 Dec 2026 |

---

## What I Practiced

### 1. Process Checks
| Command | Purpose |
|---------|---------|
| `sleep 600 &` | Created a test background process |
| `ps aux \| grep sleep` | Listed all processes and filtered for my test process |
| `pgrep -a sleep` | Found the PID by name with the full command line |
| `top -b -n 1 \| head -15` | Took a one-time snapshot of system load, CPU, memory and top processes |
| `kill <PID>` | Stopped the test process gracefully (SIGTERM) |

### 2. Service Checks (`cron`)
| Command | Purpose |
|---------|---------|
| `systemctl status cron` | Checked state, boot setting, main PID and latest logs |
| `systemctl list-units --type=service --state=running` | Listed all running services (23 on this instance) |
| `systemctl is-active cron` / `is-enabled cron` | Quick one-word checks for scripts |

### 3. Log Checks
| Command | Purpose |
|---------|---------|
| `journalctl -u cron -n 20 --no-pager` | Read the last 20 log lines for the `cron` service |
| `sudo tail -n 50 /var/log/syslog` | Read the most recent system-wide log entries |

### 4. Mini Troubleshooting Flow
Scenario: the `cron` service stopped and scheduled jobs are not running.

```text
stop cron  →  is-active  →  status  →  journalctl -u  →  pgrep  →  start cron  →  verify
```

```bash
sudo systemctl stop cron          # simulate the failure
systemctl is-active cron          # confirm it is down
systemctl status cron             # look for clues
journalctl -u cron -n 20          # find out why
pgrep -a cron                     # confirm no process exists
sudo systemctl start cron         # fix
systemctl status cron             # verify it is back
```

---

## Key Learnings

1. **`systemctl status` is the first stop** when a service misbehaves. It shows whether the service is running, enabled at boot, and its recent logs.
2. **Logs explain the why.** `journalctl -u <service>` showed each stop and start of `cron` with timestamps (e.g. `Stopping...` → `Deactivated successfully` → `Started`).
3. **`ps`/`pgrep` show what is really running,** regardless of what the service manager reports.
4. **`kill` before `kill -9`.** SIGTERM lets a process shut down cleanly; SIGKILL is the last resort.
5. **`start/stop` vs `enable/disable`:** the first pair acts now, the second controls startup at boot.
6. **Not every log line is an error.** The `cron` log showed a harmless warning about an unset `EXTRA_OPTS` variable, and syslog contained AppArmor `DENIED` audit entries for the `who` command. Reading logs means judging which lines actually matter.

**Troubleshooting pattern:** `status → logs → process → fix → verify`

---

## Command Cheat Sheet

```bash
# Processes
ps aux | grep <name>
pgrep -a <name>
top -b -n 1 | head -15
kill <PID>            # graceful
kill -9 <PID>         # force

# Services
systemctl status <service>
systemctl list-units --type=service --state=running
systemctl list-units --type=service --state=failed
systemctl is-active <service>
systemctl is-enabled <service>
sudo systemctl start|stop|restart <service>

# Logs
journalctl -u <service> -n 20 --no-pager
journalctl -u <service> -f
journalctl -u <service> --since "10 minutes ago"
journalctl -p err
sudo tail -n 50 /var/log/syslog
sudo tail -f /var/log/syslog
```

---

## Folder Structure

```text
Day04/
├── README.md        # Summary of the day (this file)
├── linux.md         # Full practice log with outputs
└── Screenshots/     # Screenshots of every command
```

---

## Connect

Sharing my learning in public on LinkedIn.

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham
