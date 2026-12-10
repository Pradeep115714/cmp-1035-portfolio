# CMP-L035-0 — Systems and Network Security Portfolio

Module: CMP-L035-0 Systems and Network Security
Institution: University of Roehampton London
Target host: ops-01 (Ubuntu 24.04.3 LTS, aarch64)

## Environment Fingerprint

| Field | Value |
|---|---|
| Hostname | ops-01 |
| Kernel | Linux 6.8.0-142-generic aarch64 |
| OS | Ubuntu 24.04.3 LTS |
| MAC bridged (enp0s8) | 08:00:27:3b:40:ce |
| MAC intnet (enp0s9) | 08:00:27:1d:97:0f |
| SSH ED25519 (baseline, W0) | SHA256:HepZJs856soi5wpFjFjoT0hBwyHM7yNcxxE6BgU2LXk |
| SSH ED25519 (newadmin, W3) | SHA256:UlVtDZdKH7BKTIwKXq9p0uavQXANbhzO8TyLkJokn/c |
| Baseline hardening index | 61 (249 tests, Week 1) |
| Final hardening index | 64 (256 tests, Week 9) |

## Scope

Nine-week hardening build covering: baseline audit, identity and privilege hardening,
SSH lockdown, insecure service purge, web TLS, Nmap scanning, Wireshark plaintext
decode, attack simulation and final risk acceptance.

## Ethical note

Week 8 attack simulation was executed only against ops-01 over loopback and the
intnet isolated network. The Computer Misuse Act 1990 applies regardless of intent.

## Layout

- weeks/week-01..week-09/   per-week lab evidence
- configs/                  sanitised snapshots (private keys REDACTED)
- logs/                     fingerprint and audit logs
- screenshots/              lab screenshots
