# Day 04 – Linux Practice: Processes and Services
 
## 1. Process Checks
 
### Setup: create a test process
```bash
sleep 600 &
```
**What it does:** starts a dummy process that waits 10 minutes. `&` runs it in the background so the terminal stays free. The shell prints the job number and PID.
 
**Output:**
```
ubuntu@ip-172-31-35-138:~$ sleep 600 &
[1] 1321
```
📸 **Screenshot:**
![sleep process started](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/Sleep%20600%20%26.png)
 
---
 
### Command 1: `ps aux | grep sleep`
```bash
ps aux | grep sleep
```
**What it does:** lists all processes (`a` = all users, `u` = detailed format, `x` = include non-terminal processes) and filters for my `sleep` process.
 
**Output:**
```text
ubuntu@ip-172-31-35-138:~$ ps aux | grep sleep
ubuntu      1321  0.0  0.8  17400  7596 pts/0    S    05:04   0:00 sleep 600
ubuntu      1327  0.0  0.2   7144  2320 pts/0    S+   05:04   0:00 grep --color=auto sleep
```
📸 **Screenshot:**
![ps aux](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/ps%20aux%20%26%20grep%20sleep.png)
 
**What I learned:** the PID is the 2nd column, `STAT` shows the state (`S` = sleeping, `R` = running, `Z` = zombie). The second line in the output is `grep` matching itself.
 
---
 
### Command 2: `pgrep -a sleep`
```bash
pgrep -a sleep
```
**What it does:** finds PIDs by process name. `-a` also shows the full command line.
 
**Output:**
```text
ubuntu@ip-172-31-35-138:~$ pgrep -a sleep
1321 sleep 600
```
📸 **Screenshot:**
![pgrep](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/pgrep.png)
 
**What I learned:** cleaner than `ps | grep`, and useful in scripts, e.g. `kill $(pgrep sleep)`.
 
---
 
### Command 3: `top -b -n 1 | head -15`
```bash
top -b -n 1 | head -15
```
**What it does:** takes one snapshot of `top` (batch mode) so it can be captured. Shows load average, CPU, memory and the busiest processes.
 
**Output:**
```text
ubuntu@ip-172-31-35-138:~$ top -b -n 1 | head -15
top - 05:05:57 up 5 min,  1 user,  load average: 0.00, 0.08, 0.05
Tasks: 119 total,   1 running, 118 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  0.0 sy,  0.0 ni,100.0 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :    908.6 total,    313.7 free,    328.1 used,    376.3 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.    580.5 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
      1 root      20   0   25248  16100  10936 S   0.0   1.7   0:02.21 systemd
      2 root      20   0       0      0      0 S   0.0   0.0   0:00.00 kthreadd
      3 root      20   0       0      0      0 S   0.0   0.0   0:00.00 pool_wo+
      4 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker+
      5 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker+
      6 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker+
      7 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker+
      8 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker+
```
📸 **Screenshot:**
![top](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/Top.png)
 
**What I learned:** in interactive `top`, `P` sorts by CPU, `M` by memory, `k` kills a PID, `q` quits.
 
---
 
### Command 4: Stop the test process
```bash
kill <PID>
pgrep sleep
```
**What it does:** `kill` sends SIGTERM (a graceful stop). `pgrep` afterwards returns nothing if the process is gone.
 
**Output:**
```text
ubuntu@ip-172-31-35-138:~$ kill 1321
[1]+  Terminated                 sleep 600
```
📸 **Screenshot:**
![kill process](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/kill%20pid.png)
 
**What I learned:** try `kill <PID>` first; use `kill -9 <PID>` (SIGKILL) only if the process ignores it.
 
---
 
## 2. Service Checks (cron)
 
### Command 5: `systemctl status cron`
```bash
systemctl status cron
```
**What it does:** shows whether the service is running, if it is enabled at boot, its main PID and the latest log lines.
 
**Output:**
```text
ubuntu@ip-172-31-35-138:~$ systemctl status cron
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-12-13 05:00:26 UTC; 6min ago
 Invocation: 3f60ae95a08645b191ee476d832b2995
       Docs: man:cron(8)
   Main PID: 710 (cron)
      Tasks: 1 (limit: 627)
     Memory: 432K (peak: 1.9M)
        CPU: 10ms
     CGroup: /system.slice/cron.service
             └─710 /usr/sbin/cron -f -P

Dec 13 05:00:26 ip-172-31-35-138 systemd[1]: Started cron.service - Regular background program processing daemon.
Dec 13 05:00:26 ip-172-31-35-138 (cron)[710]: cron.service: Referenced but unset environment variable evaluates to an empty string: EX>
Dec 13 05:00:26 ip-172-31-35-138 cron[710]: (CRON) INFO (pidfile fd = 3)
Dec 13 05:00:26 ip-172-31-35-138 cron[710]: (CRON) INFO (Running @reboot jobs)

```
📸 **Screenshot:**
![systemctl status cron](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/Systemctl%20status%20cron.png)
 
**What I learned:**
- `Loaded: ... enabled` means it starts at boot
- `Active: active (running)` means it is up right now
- `Main PID` is the process behind the service
 
---
 
### Command 6: `systemctl list-units --type=service --state=running`
```bash
systemctl list-units --type=service --state=running
```
**What it does:** lists all services currently running on the system.
 
**Output:**
```text
ubuntu@ip-172-31-35-138:~$ systemctl list-units --type=service --state=running
  UNIT                                           LOAD   ACTIVE SUB     DESCRIPTION
  acpid.service                                  loaded active running ACPI event daemon
  chrony.service                                 loaded active running chrony, an NTP client/server
  cron.service                                   loaded active running Regular background program processing daemon
  dbus.service                                   loaded active running D-Bus System Message Bus
  getty@tty1.service                             loaded active running Getty on tty1
  irqbalance.service                             loaded active running irqbalance daemon
  ModemManager.service                           loaded active running Modem Manager
  multipathd.service                             loaded active running Device-Mapper Multipath Device Controller
  networkd-dispatcher.service                    loaded active running Dispatcher daemon for systemd-networkd
  polkit.service                                 loaded active running Authorization Manager
  rsyslog.service                                loaded active running System Logging Service
  serial-getty@ttyS0.service                     loaded active running Serial Getty on ttyS0
  snap.amazon-ssm-agent.amazon-ssm-agent.service loaded active running Service for snap application amazon-ssm-agent.amazon-ssm-agent
  snapd.service                                  loaded active running Snap Daemon
  ssh.service                                    loaded active running OpenBSD Secure Shell server
  systemd-journald.service                       loaded active running Journal Service
  systemd-logind.service                         loaded active running User Login Management
  systemd-networkd.service                       loaded active running Network Management
  systemd-resolved.service                       loaded active running Network Name Resolution
  systemd-udevd.service                          loaded active running Rule-based Manager for Device Events and Files
  udisks2.service                                loaded active running Disk Manager
  unattended-upgrades.service                    loaded active running Unattended Upgrades Shutdown
  user@1000.service                              loaded active running User Manager for UID 1000

Legend: LOAD   → Reflects whether the unit definition was properly loaded.
        ACTIVE → The high-level unit activation state, i.e. generalization of SUB.
        SUB    → The low-level unit activation state, values depend on unit type.

23 loaded units listed.
```
📸 **Screenshot:**
![list running services](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/Systemctl%20list.png)
 
**What I learned:** swapping `--state=running` for `--state=failed` is a quick way to find broken services.
 
---
 
### Command 7: Check enabled/active state
```bash
systemctl is-active cron
systemctl is-enabled cron
```
**What it does:** prints a one-word answer, handy for scripts and quick checks.
 
**Output:**
```text
ubuntu@ip-172-31-35-138:~$ sudo systemctl is-enabled cron
enabled
ubuntu@ip-172-31-35-138:~$ sudo systemctl is-active cron
active
```
📸 **Screenshot:**
![is-active and is-enabled](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/Systemctl%20is-active%20and%20is-enable.png)
 
**What I learned:** `start/stop` change the service *now*; `enable/disable` change whether it starts at *boot*.
 
---
 
## 3. Log Checks
 
### Command 8: `journalctl -u cron -n 20 --no-pager`
```bash
journalctl -u cron -n 20 --no-pager
```
**What it does:** shows the last 20 log lines for the `cron` service only.
 
**Output:**
```text
ubuntu@ip-172-31-35-138:~$ journalctl -u cron -n 20 --no-pager
Dec 13 05:00:26 ip-172-31-35-138 systemd[1]: Started cron.service - Regular background program processing daemon.
Dec 13 05:00:26 ip-172-31-35-138 (cron)[710]: cron.service: Referenced but unset environment variable evaluates to an empty string: EXTRA_OPTS
Dec 13 05:00:26 ip-172-31-35-138 cron[710]: (CRON) INFO (pidfile fd = 3)
Dec 13 05:00:26 ip-172-31-35-138 cron[710]: (CRON) INFO (Running @reboot jobs)
Dec 13 05:07:45 ip-172-31-35-138 systemd[1]: Stopping cron.service - Regular background program processing daemon...
Dec 13 05:07:45 ip-172-31-35-138 systemd[1]: cron.service: Deactivated successfully.
Dec 13 05:07:45 ip-172-31-35-138 systemd[1]: Stopped cron.service - Regular background program processing daemon.
Dec 13 05:08:07 ip-172-31-35-138 systemd[1]: Started cron.service - Regular background program processing daemon.
Dec 13 05:08:07 ip-172-31-35-138 (cron)[1437]: cron.service: Referenced but unset environment variable evaluates to an empty string: EXTRA_OPTS
Dec 13 05:08:07 ip-172-31-35-138 cron[1437]: (CRON) INFO (pidfile fd = 3)
Dec 13 05:08:07 ip-172-31-35-138 cron[1437]: (CRON) INFO (Skipping @reboot jobs -- not system startup)
Dec 13 05:08:28 ip-172-31-35-138 systemd[1]: Stopping cron.service - Regular background program processing daemon...
Dec 13 05:08:28 ip-172-31-35-138 systemd[1]: cron.service: Deactivated successfully.
Dec 13 05:08:28 ip-172-31-35-138 systemd[1]: Stopped cron.service - Regular background program processing daemon.
Dec 13 05:08:28 ip-172-31-35-138 systemd[1]: Started cron.service - Regular background program processing daemon.
Dec 13 05:08:28 ip-172-31-35-138 (cron)[1456]: cron.service: Referenced but unset environment variable evaluates to an empty string: EXTRA_OPTS
Dec 13 05:08:28 ip-172-31-35-138 cron[1456]: (CRON) INFO (pidfile fd = 3)
Dec 13 05:08:28 ip-172-31-35-138 cron[1456]: (CRON) INFO (Skipping @reboot jobs -- not system startup)
```
📸 **Screenshot:**
![journalctl cron](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/Journalctl%20.png)
 
**What I learned:** `-u` filters by service, `-n` limits lines, `-f` follows live, `--since "10 minutes ago"` narrows by time, `-p err` shows only errors.
 
---
 
### Command 9: `tail -n 50 /var/log/syslog`
```bash
sudo tail -n 50 /var/log/syslog
```
**What it does:** shows the last 50 lines of the system log.
 
**Output:**
```text
ubuntu@ip-172-31-35-138:~$ sudo tail -n 50 /var/log/syslog
2026-12-13T05:02:28.206841+00:00 ip-172-31-35-138 systemd[1]: Started user@1000.service - User Manager for UID 1000.
2026-12-13T05:02:28.212359+00:00 ip-172-31-35-138 systemd[1]: Started session-1.scope - Session 1 of User ubuntu.
2026-12-13T05:02:28.789159+00:00 ip-172-31-35-138 kernel: audit: type=1400 audit(1797138148.788:190): apparmor="DENIED" operation="open" class="file" profile="who" name="/etc/nsswitch.conf" pid=1209 comm="who" requested_mask="r" denied_mask="r" fsuid=0 ouid=0
2026-12-13T05:02:28.789182+00:00 ip-172-31-35-138 kernel: audit: type=1400 audit(1797138148.788:191): apparmor="DENIED" operation="open" class="file" profile="who" name="/etc/passwd" pid=1209 comm="who" requested_mask="r" denied_mask="r" fsuid=0 ouid=0
2026-12-13T05:02:28.790136+00:00 ip-172-31-35-138 kernel: audit: type=1400 audit(1797138148.789:192): apparmor="DENIED" operation="open" class="file" profile="who" name="/etc/nsswitch.conf" pid=1209 comm="who" requested_mask="r" denied_mask="r" fsuid=0 ouid=0
2026-12-13T05:02:28.790149+00:00 ip-172-31-35-138 kernel: audit: type=1400 audit(1797138148.789:193): apparmor="DENIED" operation="open" class="file" profile="who" name="/etc/passwd" pid=1209 comm="who" requested_mask="r" denied_mask="r" fsuid=0 ouid=0
2026-12-13T05:02:32.625775+00:00 ip-172-31-35-138 amazon-ssm-agent.amazon-ssm-agent[1082]: 2026-12-13 05:02:32.6252 INFO [CredentialRefresher] Next credential rotation will be in 27.981114845466667 minutes
2026-12-13T05:03:32.659687+00:00 ip-172-31-35-138 amazon-ssm-agent.amazon-ssm-agent[1082]: 2026-12-13 05:03:32.6592 INFO [CredentialRefresher] Next credential rotation will be in 26.9805477619 minutes
2026-12-13T05:03:38.976802+00:00 ip-172-31-35-138 irqbalance[720]: Cannot change IRQ 25 affinity: Permission denied
2026-12-13T05:03:38.976983+00:00 ip-172-31-35-138 irqbalance[720]: IRQ 25 affinity is now unmanaged
2026-12-13T05:04:32.635886+00:00 ip-172-31-35-138 amazon-ssm-agent.amazon-ssm-agent[1082]: 2026-12-13 05:04:32.6352 INFO [CredentialRefresher] Next credential rotation will be in 25.980946958766665 minutes
2026-12-13T05:05:21.229313+00:00 ip-172-31-35-138 systemd[1]: Starting update-notifier-download.service - Download data for packages that failed at package install time...
2026-12-13T05:05:21.358257+00:00 ip-172-31-35-138 systemd[1]: update-notifier-download.service: Deactivated successfully.
2026-12-13T05:05:21.358550+00:00 ip-172-31-35-138 systemd[1]: Finished update-notifier-download.service - Download data for packages that failed at package install time.
2026-12-13T05:05:32.679871+00:00 ip-172-31-35-138 amazon-ssm-agent.amazon-ssm-agent[1082]: 2026-12-13 05:05:32.6793 INFO [CredentialRefresher] Next credential rotation will be in 24.98021158525 minutes
2026-12-13T05:05:35.643422+00:00 ip-172-31-35-138 dbus-daemon[711]: [system] Activating via systemd: service name='org.freedesktop.timedate1' unit='dbus-org.freedesktop.timedate1.service' requested by ':1.11' (uid=0 pid=728 comm="/usr/lib/snapd/snapd" label="unconfined")

```
📸 **Screenshot:**
![tail syslog](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/System%20logs.png)
 
**What I learned:** `tail -f` streams new lines live. On RHEL/Amazon Linux the file is `/var/log/messages`.
 
---
 
## 4. Mini Troubleshooting Flow
 
**Scenario:** the `cron` service has stopped and scheduled jobs are not running.
 
### Step 1: Break it (simulate the failure)
```bash
sudo systemctl stop cron
```
### Step 2: Check if it is running
```bash
systemctl is-active cron
```
### Step 3: Read the status for clues
```bash
systemctl status cron
```
### Step 4: Check the logs for the reason
```bash
journalctl -u cron -n 20 --no-pager
```
### Step 5: Confirm no process exists
```bash
pgrep -a cron
```
### Step 6: Fix it
```bash
sudo systemctl start cron
```
### Step 7: Verify
```bash
systemctl status cron
pgrep -a cron
```
 
**Output:**
```text
<paste output of the full flow here>
```
📸 **Screenshot (failed state):**
![cron stopped](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/cron%20stop.png)
 
📸 **Screenshot (after fix):**
![cron restored](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/303e05de7871d6e3dce77f8deee4a5f86893cb8b/Day04/Screenshots/cron%20restart.png)
 
**Troubleshooting pattern I learned:**
`status → logs → process → fix → verify`
 
---
 
## 5. Summary
 
| Area | Commands used |
|------|---------------|
| Processes | `ps aux`, `pgrep`, `top`, `kill` |
| Services | `systemctl status`, `systemctl list-units`, `is-active`, `is-enabled`, `start/stop` |
| Logs | `journalctl -u`, `tail -n 50` |
 
**Key takeaways:**
1. `systemctl status` is always the first stop when a service misbehaves.
2. Logs (`journalctl -u <service>`) explain *why* it failed.
3. `ps`/`pgrep` confirm what is actually running, regardless of what the service manager says.
 
**Challenges I faced:** `<write anything that didn't work, e.g. needed sudo, systemd not enabled in WSL>`
 
#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham
 
