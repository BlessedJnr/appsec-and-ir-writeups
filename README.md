# `appsec-and-ir-writeups`

Offensive and defensive security assessment portfolio covering **Web/API Penetration Testing**, **Linux Privilege Escalation Methodology**, **Packet Analysis**, and **Incident Response Postmortems**—all conducted strictly in isolated local labs and authorized platforms.

## Planned Contents

- **`web-api-audit/`** — Pentest-style Vulnerability Report on local OWASP Juice Shop (`[KALI → ROCKY]`): *Executive Summary → Finding → Reproduction Steps → Impact → Concrete Fix*.
- **`privesc-methodology/`** — Structured Linux privilege escalation walkthroughs (`sudo -l`, SUID, capabilities, cron/PATH abuse) with enumeration checklists and remediation.
- **`incident-response/`** — 1-Page Incident Response Postmortem from a full simulated `[KALI → ROCKY]` intrusion (UTC timeline, raw `/var/log/secure` & `auditd` log evidence, containment, and permanent Ansible fix).
- **`packet-analysis/`** — Annotated Wireshark/`tcpdump` analyses comparing normal traffic, SYN scans, plaintext HTTP vs. TLS 1.3 handshakes, and brute-force auth bursts.
