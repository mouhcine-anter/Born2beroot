# Born2beroot

> Set up and **harden a Linux server** from scratch inside a virtual machine, following a strict security policy — a 1337 (42 Network) system-administration project.

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white)
![Security](https://img.shields.io/badge/security-hardening-3B82F6?style=flat-square)
![1337](https://img.shields.io/badge/1337-42%20Network-000000?style=flat-square)

## Overview

Born2beroot is a **system administration and security** project: install a minimal Linux server in a VM (no graphical interface) and configure it to meet a strict set of rules around partitioning, access control, and password policy. The goal is to understand, hands-on, how a secure server is set up and maintained — and to be able to justify every choice during the defense.

> This repository contains the VM's `signature.txt` (the disk-image signature used for evaluation). The real deliverable is the **configured and hardened machine** described below.

## What was configured

**Disk & boot**
- **LVM** with **encrypted partitions** (LUKS) for data-at-rest protection.
- Minimal install — **no graphical interface**, server only.

**Access & authentication**
- **SSH** enabled on a **non-default port (4242)**, with **root login over SSH disabled**.
- **UFW firewall** enabled, allowing only the SSH port.
- **sudo** hardened: limited authentication attempts, a custom error message, full **input/output logging** to `/var/log/sudo/`, TTY required, and a restricted secure path.

**Password policy** (via `libpam-pwquality` and `login.defs`)
- Expiration every 30 days, minimum 2 days before a change, 7-day warning.
- Minimum length 10, must include upper/lower case and a digit, no more than 3 repeated characters, must differ from the old password, and must not contain the username.

**Monitoring**
- A **`monitoring.sh`** script, run by `cron`, broadcasts system information to all terminals (via `wall`) every 10 minutes: architecture, CPU, RAM and disk usage, active connections, logged-in users, and more.

## What I learned

- **Linux server administration**: installation, partitioning (LVM/LUKS), services, and users/groups.
- **Security hardening** in depth: firewall, SSH policy, sudo policy, and strong password rules.
- Writing an operational **monitoring script** with shell and `cron`.
- Being able to **explain and justify** each security decision — the core of the defense.

## Tech

`Debian/Linux` · `LVM` · `LUKS` · `SSH` · `UFW` · `sudo` · `PAM` · `cron` · `Bash`

---

**Author:** Mouhcine Anter
[LinkedIn](https://www.linkedin.com/in/mouhcine-anter-bb9b712b6/) · [GitHub](https://github.com/mouhcine-anter)

<sub>Built as part of the 1337 (42 Network) curriculum.</sub>
