# Day 5 - Logs and the systemd Journal

## Overview
Reviewed system logs on RHEL 10, made the systemd journal persistent,
investigated failed authentication attempts, and practiced separating
real issues from log noise.

## Environment
- Host: CachyOS Linux
- Hypervisor: VMware Workstation Pro 25H2
- VM: Red Hat Enterprise Linux 10.1

## Tasks Completed

### Log Locations
- Reviewed /var/log: messages, secure, dnf.log, btmp, wtmp
- Identified rotated logs (date-suffixed files) created by logrotate
- Compared text logs written by rsyslog with the systemd journal

### Persistent Journal
- Found the journal was volatile (/run/log/journal only), lost on reboot
- Confirmed no Storage= override in journald.conf (default: auto)
- Created /var/log/journal and applied ownership and ACLs with systemd-tmpfiles
- Restarted journald and flushed in-memory logs to disk
- Verified the setgid bit and systemd-journal group on the directory

### Failed Login Investigation
- Traced failed SSH attempts in /var/log/secure, the journal, and lastb
- Identified "invalid user" (nonexistent account) vs failed password on a real account
- Correlated attempts by source IP, process ID, and port (single connection)
- Noted lastb truncates usernames to 8 characters and counts PAM events differently
- Found a failed sudo attempt logged with user, UID, and remote tty

### Filtering and Triage
- Filtered by boot (-b), priority (-p), time window (--since/--until),
  unit (-u), and process (_COMM=)
- Learned that failed logins log below error level, so priority-only
  filtering can hide security events
- Read kernel stack traces (vmwgfx) and identified the component before escalating
- Used sort | uniq -c | sort -rn to find the most repeated messages
- Removed known noise with grep -v
- Traced a recurring warning to packagekitd by checking the source process

## Key Commands
- journalctl --disk-usage
- journalctl -b -p err
- journalctl -u sshd --since today
- journalctl _COMM=sudo
- journalctl --since "HH:MM" --until "HH:MM" -p warning
- journalctl -b -p warning -o cat | sort | uniq -c | sort -rn | head
- journalctl --list-boots
- systemd-tmpfiles --create --prefix /var/log/journal
- grep -i "failed password" /var/log/secure
- lastb
