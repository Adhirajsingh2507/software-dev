# 05.02 — Linux Administration

> **Domain:** [05 — Operating Systems and System Programming](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Administer a Linux server securely and confidently from the CLI.
- Know *why* each command works, not just which one to run.

## Topic map

| Topic | What you must understand |
|---|---|
| **Filesystem Hierarchy** | `/etc`, `/var`, `/usr`, `/proc`, `/sys`, `/tmp`, `/home` — what lives where and why. |
| **Users and Groups** | `/etc/passwd`, `/etc/shadow`, UID/GID, `sudo`, service accounts. |
| **Permissions and ACLs** | rwx for user/group/other, octal modes, setuid/setgid/sticky bit, `umask`, POSIX ACLs (`setfacl`). |
| **Processes and Signals** | `ps`, `top`/`htop`, `kill` with SIGTERM vs SIGKILL, job control, `nohup`. |
| **Services and systemd** | Units, `systemctl`, dependencies, restart policies, timers, sandboxing directives. |
| **Package Managers** | apt/dpkg, dnf/rpm, repositories, pinning, unattended upgrades. |
| **Shell Scripting** | Variables, quoting, loops, functions, exit codes, `set -euo pipefail`, `trap`. |
| **Logs and Journal** | `journalctl` filters, `/var/log`, rsyslog, logrotate. |
| **Disk Management** | `lsblk`, partitions, `mkfs`, `mount`, `/etc/fstab`, LVM, `df`/`du`, inode exhaustion. |
| **Memory and CPU Monitoring** | `free`, `vmstat`, `iostat`, `mpstat`, load average vs CPU usage, `sar`. |
| **Firewall Management** | nftables/iptables concepts, `ufw`/`firewalld`, default-deny inbound. |
| **SSH Administration** | Key-based auth, `sshd_config` hardening, agent forwarding risks, `~/.ssh/config`, jump hosts, fail2ban. |

## Practice
- Deploy one of your Node services as a hardened systemd unit (non-root user, `ProtectSystem=strict`, restart policy, journald logging).
- Harden SSH on a VM: keys only, no root login, fail2ban; verify each setting from another machine.
- Write a Bash backup script with `set -euo pipefail`, a cleanup `trap`, and a systemd timer.

## Interview questions
- A server's load average is 20 but CPU is 10% busy. What do you check?
- Disk shows 40% used but writes fail with "No space left on device". Why?

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. What does the setuid bit do, and why is it dangerous on scripts?
2. What's the difference between SIGTERM and SIGKILL, and why does it matter for graceful shutdown?
3. Which systemd directive restarts a crashed service?

## Resources
- *The Linux Command Line* — Shotts (free); *How Linux Works* — Ward; Arch Wiki (excellent even for Ubuntu users).

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Filesystem Hierarchy** — I can explain it from first principles and apply it.
- [ ] **Users and Groups** — I can explain it from first principles and apply it.
- [ ] **Permissions and ACLs** — I can explain it from first principles and apply it.
- [ ] **Processes and Signals** — I can explain it from first principles and apply it.
- [ ] **Services and systemd** — I can explain it from first principles and apply it.
- [ ] **Package Managers** — I can explain it from first principles and apply it.
- [ ] **Shell Scripting** — I can explain it from first principles and apply it.
- [ ] **Logs and Journal** — I can explain it from first principles and apply it.
- [ ] **Disk Management** — I can explain it from first principles and apply it.
- [ ] **Memory and CPU Monitoring** — I can explain it from first principles and apply it.
- [ ] **Firewall Management** — I can explain it from first principles and apply it.
- [ ] **SSH Administration** — I can explain it from first principles and apply it.
