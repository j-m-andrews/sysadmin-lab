# Day 5 - Log Management and the systemd Journal

## Overview
Practiced reading and filtering system logs on the RHEL 10 lab VM using journalctl and the traditional files in /var/log. Focused on the daily-check skills a systems administrator uses: finding errors since boot, narrowing logs to a time window, checking for failed logins, and making the journal persistent across reboots.

## Environment
- VM: Red Hat Enterprise Linux 10.1 (hostname rhel-lab)
- Hypervisor: VMware Workstation Pro 25H2
- Access: SSH from CachyOS as a non-root admin user with sudo

## Tasks

### 1. Checking journal size and log locations
```bash
journalctl --disk-usage
ls /var/log
```
- `journalctl --disk-usage` reports how much disk space the journal is using.
- `ls /var/log` lists the traditional log files and directories, such as `secure` (authentication) and service-specific logs.

### 2. Errors since boot
```bash
journalctl -b -p err
```
- `-b` limits output to the current boot.
- `-p err` shows only entries at priority "err" or more severe.
- Used as a first-pass health check: if this is empty or short, the system booted cleanly.

### 3. Making the journal persistent
```bash
ls -ld /var/log/journal /run/log/journal
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo journalctl --flush
ls -ld /var/log/journal
```
- `ls -ld` shows the directory entries themselves (not their contents), used to check whether the persistent location existed. `/run/log/journal` is the volatile (memory-only) location.
- `mkdir -p` creates `/var/log/journal` if it is missing.
- `systemd-tmpfiles --create --prefix` applies systemd's rules for ownership and permissions to that path.
- `journalctl --flush` moves the current in-memory journal to the persistent location.
- Result: journal history now survives reboots, which matters when diagnosing a problem that happened before a restart.

### 4. Looking for failed logins
```bash
sudo grep -i "failed password" /var/log/secure | tail -5
sudo journalctl -u sshd --since today | grep -i fail
sudo journalctl _COMM=sudo --since today | grep -iE "incorrect|failure"
```
- `grep -i` searches case-insensitively. `tail -5` keeps the last five matches.
- `/var/log/secure` is where RHEL records authentication events.
- `-u sshd --since today` shows only the SSH service's entries from today.
- `_COMM=sudo` filters the journal by the name of the command that wrote the entry, which finds failed sudo attempts.
- Compared the file-based and journal-based approaches, which return the same type of information.

### 5. Narrowing to a time window
```bash
journalctl --since "15:35" --until "15:40" -p warning
journalctl --since "15:37" --until "15:39" -p err
```
- `--since` and `--until` bound the output to a window, used to look at what happened around a specific event.
- Combined with `-p` to cut noise by severity.
- Narrowing the window in steps (five minutes, then two) is a practical way to isolate a cause.

### 6. Summarizing repeated messages
```bash
journalctl -b -p warning -o cat | sort | uniq -c | sort -rn | head -10
journalctl -b -p warning -o cat | grep -v "Unknown line 'grub_" | sort | uniq -c | sort -rn | head -10
journalctl -b -p warning | grep -m2 "Skipping refresh"
```
- `-o cat` prints only the message text with no timestamps, so identical messages can be grouped.
- `sort | uniq -c` counts identical lines; `sort -rn` puts the most frequent first; `head -10` keeps the top ten.
- `grep -v` excludes lines matching a pattern. I used it to remove a repeated GRUB-related warning that was crowding the results, so other warnings became visible.
- `grep -m2` stops after the first two matches, useful for confirming a specific message exists without printing everything.

## Concepts practiced
- The journal (structured, binary, queried with journalctl) versus plain-text logs in /var/log.
- Filtering by unit, boot, time, and priority instead of reading everything.
- Volatile versus persistent logging, and why persistence matters for diagnostics.
- Treating the most frequent log message as a lead, but filtering known noise before concluding anything.

## Key commands
- journalctl -b, -u, -p, --since, --until, -o cat, --disk-usage, --flush
- grep, tail, sort, uniq, head
- systemd-tmpfiles --create
- ls -ld

## Notes
All work was done on my own lab VM. Log entries examined were from the lab system only.
