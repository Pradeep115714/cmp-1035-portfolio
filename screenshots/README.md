# Screenshots — CMP-L035-0 Portfolio Evidence

Screenshots captured from the live ops-01 Ubuntu 24.04.3 LTS virtual machine during the nine-week hardening build, organised by week.

## Layout

| Folder | Content |
|---|---|
| `environment/` | VM setup, first login, SSH access from Mac |
| `week-01/` | Baseline audit — Lynis Hardening Index 61 |
| `week-02/` | Identity hardening — sudoers, PAM pwquality, login.defs |
| `week-03/` | SSH hardening — ED25519 keypair, PasswordAuthentication no |
| `week-04/` | Service hygiene — purge of inetutils-telnetd, vsftpd, rsh |
| `week-05/` | Web TLS hardening — Apache TLSv1.3 + HSTS; legacy tool discovery |
| `week-06/` | Nmap validation of the reduced attack surface |
| `week-07/` | Wireshark plaintext credential decode |
| `week-08/` | Attack simulation — SSH brute force (0 cracked / 10 blocked) |
| `week-09/` | Final Lynis audit — Hardening Index 61 → 64 |

Each screenshot was captured from a real terminal session on ops-01 and anchors the corresponding week's evidence in `../weeks/week-XX/`.
