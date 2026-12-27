# Day 05 – Linux Troubleshooting Drill

## Target Service / Process

- **Service / process:** [Enter the service or process you selected]
- **Operating system:** [Enter your operating system]
- **Date:** [Enter date]

## 1. Environment Basics

### Command 1
```bash
uname -a
```
**What it does:** Displays system and kernel information.

### Command 2
```bash
lsb_release -a
```
**What it does:** Displays Linux distribution information.

If unavailable, use:
```bash
cat /etc/os-release
```

**Screenshot – Environment basics**

Add a terminal screenshot showing the commands and their output.

![Environment basics](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7715d0d4e0431f4b0035275698b194e49843ff78/Day05/Screenshots/environment-basics.png)

## 2. Filesystem Sanity

### Command 3
```bash
mkdir /tmp/runbook-demo
```
**What it does:** Creates a temporary directory named `runbook-demo`.


### Command 4
```bash
cp /etc/hosts /tmp/runbook-demo/hosts-copy && ls -l /tmp/runbook-demo
```
**What it does:** Copies `/etc/hosts` into the temporary directory and lists the directory contents.


**Screenshot – Filesystem sanity**

Add a terminal screenshot showing the directory creation, copy and listing.

![Filesystem sanity](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7715d0d4e0431f4b0035275698b194e49843ff78/Day05/Screenshots/filesystem-sanity.png)

## 3. CPU and Memory

### Command 5
```bash
top
```
**What it does:** Displays running processes and real-time CPU and memory usage. Press `q` to exit.


### Command 6
```bash
free -h
```
**What it does:** Displays memory and swap usage in human-readable units.


**Screenshot – CPU and memory**

Add a terminal screenshot showing the resource information.

![CPU and memory](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7715d0d4e0431f4b0035275698b194e49843ff78/Day05/Screenshots/free%20-h.png)

## 4. Disk and I/O

### Command 7
```bash
df -h
```
**What it does:** Displays filesystem disk space in human-readable units.

### Command 8
```bash
du -sh /var/log
```
**What it does:** Displays the total size of the `/var/log` directory.


**Screenshot – Disk and I/O**

Add a terminal screenshot showing disk and log-directory usage.

![Disk and I/O](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7715d0d4e0431f4b0035275698b194e49843ff78/Day05/Screenshots/disk-io.png)

## 5. Network

### Command 9
```bash
ss -tulpn
```
**What it does:** Displays listening TCP/UDP sockets, numeric addresses and ports, and associated processes where permitted.

### Command 10
```bash
curl -I <service-endpoint>
```
**What it does:** Sends an HTTP request for response headers from the service endpoint.


**Screenshot – Network**

Add a terminal screenshot showing listening sockets and the endpoint test.

![Network checks](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7715d0d4e0431f4b0035275698b194e49843ff78/Day05/Screenshots/networking.png)

## 6. Logs

### Command 11
```bash
journalctl -u <service> -n 50
```
**What it does:** Displays the latest 50 journal entries for the selected service.


### Command 12
```bash
tail -n 50 /var/log/<file>.log
```
**What it does:** Displays the last 50 lines of the selected log file.


**Screenshot – Service logs**

Add a terminal screenshot showing the service logs you reviewed.

![Service logs](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/7715d0d4e0431f4b0035275698b194e49843ff78/Day05/Screenshots/service%20logs.png)


