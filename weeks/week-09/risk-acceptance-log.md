# Risk Acceptance Log — ops-01

Authoring context: UoR CMP-L035-0 Systems and Network Security portfolio.
Scope: outstanding Lynis warnings not fixed on ops-01 after Week 9.

## RA-01  KRNL-5820  Binaries without PIE compilation
Lab context: Ubuntu 24.04 ARM64 ships many system binaries without PIE.
Residual risk: Low. ASLR active, modern kernel mitigations in place.
Owner: newadmin  Next review: 2027-03-10
Frameworks: NIST CSF PR.PS-01, CIS 4.1, ISO 27001:2022 A.8.9

## RA-02  AUTH-9282  Password aging minor parameters
Lab context: PASS_MAX_DAYS=90, PASS_WARN_AGE=14 set Week 2; pwquality enforces strength.
Residual risk: Low. Compensating control: pwquality minlen=14 + complexity.
Owner: newadmin  Next review: 2027-03-10
Frameworks: NIST CSF PR.AA-01, CIS 5.2, ISO 27001:2022 A.5.17

## RA-03  HRDN-7230  No malware scanner installed
Lab context: ops-01 is on isolated intnet with no routine internet access.
Residual risk: Low (lab); Medium (production). Compensating: no email, no browsers, no uploads.
Owner: newadmin  Next review: 2027-03-10
Frameworks: NIST CSF DE.CM-09, CIS 10.1, ISO 27001:2022 A.8.7

## RA-04  FINT-4310  No file integrity monitoring
Lab context: AIDE not deployed for lab compactness.
Residual risk: Medium. Compensating: TLS ingress, SSH key-only, sudo logging.
Owner: newadmin  Next review: 2027-03-10
Frameworks: NIST CSF DE.CM-03, CIS 3.14, ISO 27001:2022 A.8.34

## RA-05  LOGG-2190  Log rotation uses distribution default
Lab context: Default logrotate accepted; volume minimal.
Residual risk: Low. Disk 25GB, lab period short.
Owner: newadmin  Next review: 2027-03-10
Frameworks: NIST CSF DE.CM-03, CIS 8.3, ISO 27001:2022 A.8.15

## RA-06  NETW-3200  Legacy service warnings in baseline
Lab context: Warning superseded — telnet/rsh/vsftpd purged in Week 4.
Residual risk: Closed. Port 23 confirmed closed in weeks/week-04/telnet-after.txt.
Owner: newadmin  Next review: 2027-03-10
Frameworks: NIST CSF PR.DS-02, CIS 4.8, ISO 27001:2022 A.8.21
