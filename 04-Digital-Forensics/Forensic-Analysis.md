# Forensic Analysis Report — Case `IR-2026-0412` (Simulated)

**Document ID:** `SCT-FA-001`  
**Case ID:** `IR-2026-0412`  
**Lead Investigator:** Priya Nair, Digital Forensics Investigator (`SC-SEC-003`)  
**Scope:** CloudTrail/S3 Data Events (`EVD-001`), Enterprise IdP Logs (`EVD-002`), Endpoint RAM & Disk (`EVD-003`, `EVD-004`), Storage Snapshot (`EVD-005`)

> **Simulation Notice:** This forensic analysis report documents fictional findings from simulated incident `IR-2026-0412`. All evidence items, hashes, and timestamps are illustrative.

---

## 1. Forensic Questions & Investigation Objectives

1. **Initial Compromise:** How did the adversary bypass MFA and authenticate as `rohan.mehta@securecloud.example`?
2. **Endpoint Integrity:** Was corporate laptop `SC-LPT-047` infected with malware, keyloggers, or infostealers?
3. **Persistence:** Did the adversary create backdoor IAM users, roles, SSH keys, or scheduled tasks?
4. **Data Exposure Scope:** Exactly which objects in `sct-migration-staging-prod-backup` were accessed, and was any data modified or deleted?

---

## 2. Examination Findings by Evidence Source

### 2.1 Enterprise IdP & Browser Artifacts (`EVD-002`, `EVD-004`)
- **Browser History & Cache (`SC-LPT-047`):** Chromium `History` SQLite database confirmed navigation at `09:37:41 UTC` from an email link (`it-migration@securecloud-support.example`) to `https://sso-securecloud-auth.example/login`.
- **IdP Session Telemetry (`EVD-002`):** Within 24 seconds (`09:38:05 UTC`), the legitimate IdP recorded a successful authentication originating from reverse-proxy IP `203.0.113.45`. At `09:41:50 UTC`, the exact same session token identifier (`sid_sim_99812a`) reappeared from `198.51.100.77` (Frankfurt VPS ASN) using a Linux headless user-agent—proving **AiTM session cookie hijacking** rather than password brute-force.

### 2.2 Endpoint Memory & Disk Forensics (`EVD-003`, `EVD-004`)
- **Volatility / Process Inspection (`EVD-003`):** Examination of running processes, network sockets, and loaded DLLs in `SC-LPT-047` RAM revealed **zero unauthorized binaries, C2 beacons, or credential-dumping tools**.
- **Persistence Checks (`EVD-004`):** Windows Registry Run keys, Scheduled Tasks, WMI subscriptions, and `%APPDATA%` directories showed no malicious persistence.
- **Conclusion:** Endpoint `SC-LPT-047` was **not infected**; the attack operated purely via cloud session hijacking in the browser. (Laptop was nonetheless reimaged out of caution.)

### 2.3 Cloud Control-Plane & Storage Forensics (`EVD-001`, `EVD-005`)
- **Persistence Discovery:** CloudTrail logs confirmed a single persistence action at `10:15:44 UTC`: `iam:CreateAccessKey` targeting `svc-legacy-migrator` (creating `AKIAIOSFODNN7EXAMPLE`). No additional IAM users, Lambda backdoors, or security group changes were created.
- **Exact Data Exfiltration Inventory (`EVD-001`):**
  - **Total `GetObject` Calls:** `1,420` successful HTTP `200` requests between `10:29:10 UTC` and `11:18:50 UTC` from `198.51.100.88`.
  - **Total Bytes Transferred:** `4,831,838,208 bytes` (~4.50 GiB / 4.83 GB).
  - **Sensitive Files Confirmed Accessed:**
    - `exports/staging-customer-tickets-2026-11.csv.gz` (14,500 simulated staging support records, 3 enterprise pilot tenants)
    - `config/.env.migration` (staging PostgreSQL password & third-party webhook secret — rotated at `12:30 UTC`)
    - `docs/architecture-draft-v0.9.pdf` (internal migration architecture draft)
  - **Integrity Verification:** Zero `PutObject`, `DeleteObject`, `PutBucketPolicy`, or `KMS` key-deletion events occurred.

---

## 3. Forensic Integrity Verification Summary

All five evidence items (`EVD-2026-0412-001` through `EVD-2026-0412-005`) passed SHA-256 verification across acquisition, WORM vault ingestion, and analysis-sandbox cloning (`0` hash mismatches). All working copies inside `10.99.10.5` were cryptographically wiped following final report sign-off, leaving the sealed originals untouched in `s3://sct-forensics-evidence-worm`.
