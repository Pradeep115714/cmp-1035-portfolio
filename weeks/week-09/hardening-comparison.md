# ops-01 Hardening Comparison

## Headline

| Measurement | Week 1 Baseline | Week 9 Final | Change |
|---|---|---|---|
| Lynis hardening index | 61 | 64 | +3 |
| Tests performed | 249 | 256 | — |
| Services on hostile ports | telnet/23, legacy/8080 | none | -2 |
| SSH authentication | password | ed25519 only | key |
| Web transport | — | TLSv1.3 + HSTS | + |
| Password quality | default | pwquality minlen=14 | + |

## Attack-surface deltas by week

- Week 2: login.defs tuned, PAM pwquality enforced, sudoers logged
- Week 3: SSH password auth disabled, ED25519 key enforced, MaxAuthTries 3
- Week 4: inetutils-telnetd / telnetd / rsh / vsftpd / xinetd purged
- Week 5: Apache TLSv1.3, HSTS, security headers, /opt/legacy-report-tool stopped
- Week 7: pcap evidence of plaintext telnet credentials (newadmin / TelnetPlainText123)
- Week 8: 0 cracked / 10 blocked in SSH brute force
