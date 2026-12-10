# Framework mapping — Week 6 draft

| Decision | Week | Evidence | NIST CSF | CIS Control | ISO 27001 Annex A |
|---|---|---|---|---|---|
| Telnet purged (port 23) | 4/7 | telnet-plain.pcapng, telnet-after.txt | PR.DS-02 | 4.8 | A.8.21 |
| SSH key auth only | 3 | sshd_hardening.conf | PR.AA-03 | 6.5 | A.5.17 |
| Password quality (pwquality) | 2 | pwquality.conf | PR.AA-01 | 5.2 | A.5.17 |
| TLS 1.2/1.3 + HSTS | 5 | ops-01-tls.conf, headers-check.txt | PR.DS-02 | 3.10 | A.8.24 |
| Legacy report tool stopped | 5 | python8080-after.txt | PR.IR-04 | 2.5 | A.8.9 |
| sudoers logfile + pty | 2 | sudoers-hardening.conf | DE.CM-03 | 8.5 | A.8.15 |
| Lynis baseline (index 61) | 1 | lynis-w1.log | ID.RA-01 | 7.1 | A.5.7 |
| Fingerprint anchor | 0 | fingerprint.txt | ID.AM-01 | 1.1 | A.5.9 |
