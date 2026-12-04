# Day 6 - IT Service Management with GLPI

## Overview
Installed GLPI (open-source ITSM and asset management) on the RHEL 10 lab VM and used it to practice ITIL-style incident, service request, problem, and change management. All tickets are simulated scenarios created for practice. No production systems or real users are involved.

## Environment
- Host: CachyOS Linux
- Hypervisor: VMware Workstation Pro 25H2
- VM: Red Hat Enterprise Linux 10.1
- Web server: Apache httpd
- PHP: 8.3.37 (php-fpm)
- Database: MariaDB 10.11.19
- Application: GLPI 12.0.3

## Part 1: Installation

### Prerequisites and repository recovery
- The VM had been idle for months. dnf failed with a 403 from Red Hat's CDN.
- `subscription-manager refresh` returned HTTP 410 (Gone): Red Hat had removed the stale system registration.
- Fixed by cleaning local registration data (`subscription-manager clean`) and registering the system again. Repositories worked afterward.
- Verified package versions with `dnf info` before choosing a GLPI release.

### Database
- Installed and enabled MariaDB.
- Ran `mariadb-secure-installation`: removed anonymous users, disabled remote root login, removed the test database.
- Created a dedicated `glpi` database and a `glpi` user limited to that database (least privilege), then tested the login.

### Web and PHP
- Installed php-fpm and the required PHP extensions (mysqlnd, gd, intl, xml, mbstring, ldap, opcache). The installer's requirements check flagged a missing bcmath extension, which I installed.
- Extracted GLPI to /var/www/glpi and set ownership to the apache user.
- Created an Apache virtual host with the document root set to /var/www/glpi/public, so only the public directory is web-accessible.
- Ran `apachectl configtest` before restarting Apache.

### SELinux (left in enforcing mode)
- Labeled GLPI's writable directories (config, files, marketplace, plugins) with `httpd_sys_rw_content_t` using `semanage fcontext` and `restorecon`.
- Enabled the `httpd_can_network_connect_db` boolean so Apache can reach the database.
- Did not disable SELinux to clear the installer's warning.

### Post-install hardening
- Declined usage-statistics and public-directory telemetry options.
- Changed the default account passwords.
- Disabled the demonstration data so the ticket queue and dashboard only reflect my own work.

## Part 2: ITIL practice

All scenarios are simulated.

| Record | Type | Summary |
|---|---|---|
| Ticket 1 | Incident | User reported an "account locked" message and could not log in. Assigned, investigated, resolved. |
| Ticket 2 | Service request | Standard request for a new user account. Handled through the onboarding checklist. |
| Ticket 3 | Incident | Second user locked out within 48 hours. |
| Problem 1 | Problem | Recurring account lockouts after password changes. Linked both lockout incidents. Recorded suspected causes: lockout threshold too low, or cached credentials on other devices. |
| Change 1 | Change | Adjust the account lockout threshold, with a description, deployment plan, backup/rollback plan, and checklist. Linked to Problem 1. |

### Concepts practiced
- **Incident:** an unplanned interruption or degradation. The goal is to restore service quickly.
- **Service request:** a standard ask that is not a failure, such as a new account.
- **Problem:** the root cause behind recurring incidents. The goal is a permanent fix.
- **Change:** a controlled modification with planning, testing, and rollback.
- **Priority:** calculated from urgency and impact, not set by hand.
- **Ticket lifecycle:** requester submits, technician is assigned, followup documents the work, solution is recorded, and the ticket moves to Solved.

## Troubleshooting notes
- Expired Red Hat registration produced dnf 403 errors. Resolved by re-registering (details above).
- Typo in a `tar` command (`-zzf` instead of `-xzf`) produced a usage error. Corrected.
- The installer's requirements page identified a missing PHP extension, which I installed and rechecked.

## Key commands
- subscription-manager status / refresh / clean / register
- dnf info, dnf install
- mariadb-secure-installation, mariadb
- semanage fcontext, restorecon, setsebool -P
- apachectl configtest
- systemctl enable --now, systemctl restart

## Screenshots

### Incident ticket timeline
Followups, task, and solution recorded on the account lockout incident.

![Incident ticket timeline](screenshots/day6-glpi-ticket-timeline.png)

### Problem record with linked incidents
Problem 1 groups the recurring lockout incidents under one root-cause record.

![Problem record with linked incidents](screenshots/day6-glpi-problem-linked-incidents.png)

### Change record
Change 1 adjusts the account lockout threshold and is linked to the problem.

![Change record](screenshots/day6-glpi-change-record.png)
