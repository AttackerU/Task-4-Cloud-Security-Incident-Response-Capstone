# Digital Forensics Chain-of-Custody Template & Sample Records

**Document ID:** `SCT-COC-001`  
**Case Reference:** `IR-2026-0412` (Sample Fictional Records)  
**Lead Investigator:** Priya Nair, Digital Forensics Investigator (`SC-SEC-003`)

> **Simulation Notice:** All Evidence IDs, SHA-256 hashes, timestamps, investigator names, and storage paths below are **fictional sample records** created to demonstrate compliant Chain-of-Custody documentation for simulated incident `IR-2026-0412`.

---

## 1. Evidence Acquisition Inventory (Sample Records — `IR-2026-0412`)

| Evidence ID | Collection Timestamp (UTC) | Collector / Investigator | Source System | Evidence Description | Acquisition Method / Tool | SHA-256 Hash Value (Sample Fictional) | Storage Location |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **EVD-2026-0412-001** | `2026-11-18 11:39:15` | Priya Nair (`SC-SEC-003`) | CloudTrail & S3 Data Events (`ap-south-1`) | Raw immutable CloudTrail management & S3 `GetObject` JSON logs (`2026-11-17` to `2026-11-18 12:00Z`). | Automated forensic log-export script (`aws-forensic-export v2.1`) | `7f83b1657ff1fc53b92dc18148a1d65dfc2d4b1fa3d677284addd200126d9069` | `s3://sct-forensics-evidence-worm/IR-2026-0412/EVD-001/` |
| **EVD-2026-0412-002** | `2026-11-18 11:41:02` | Priya Nair (`SC-SEC-003`) | Enterprise IdP Audit API | Complete IdP authentication, MFA challenge, and session-risk JSON export for `rohan.mehta@securecloud.example`. | IdP Read-Only Forensic API Exporter (`idp-dump v1.4`) | `4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a` | `s3://sct-forensics-evidence-worm/IR-2026-0412/EVD-002/` |
| **EVD-2026-0412-003** | `2026-11-18 11:52:40` | Arjun Rao (`SC-SEC-002`, SOC) | Laptop `SC-LPT-047` (Windows 11) | Live volatile RAM capture (16 GB) acquired prior to network disconnect/reimage. | EDR Live Response + `WinPmem 4.0` | `9c56cc51b374c3ba189210d5b6d4bf57790d351c96c47c02190ecf1e430635ab` | `s3://sct-forensics-evidence-worm/IR-2026-0412/EVD-003/` |
| **EVD-2026-0412-004** | `2026-11-18 12:18:30` | Priya Nair (`SC-SEC-003`) | Laptop `SC-LPT-047` (NVMe SSD) | Bit-for-bit forensic disk image (`.E01`) & browser/email artifact bundle. | FTK Imager CLI (`v4.7.1`) via Write-Blocker | `2c624232cdd221771294dfbb310aca000a0df6ac8b66b696d90ef06fdefb64a3` | Physical Safe Locker #B2 + Encrypted Backup in `s3://.../EVD-004/` |
| **EVD-2026-0412-005** | `2026-11-18 12:35:10` | Vikram Sen (`SC-SEC-001`, CISO) | Staging Bucket `sct-migration-staging-prod-backup` | Bucket policy JSON, ACL snapshot, and full object inventory manifest at time of breach. | Read-only Cloud Config & S3 API snapshot | `19581e27de7ced00ff1ce50b2047e7a567c76b1cbaebabe5ef03f7c3017bb5b7` | `s3://sct-forensics-evidence-worm/IR-2026-0412/EVD-005/` |

---

## 2. Chain of Custody Transfer & Access Log (Sample Records)

| Transfer Seq | Evidence ID | Timestamp (UTC) | Released By (Name & Role) | Received By (Name & Role) | Purpose of Transfer / Access | Hash Verified Match? | Destination / Storage Location |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **1** | `EVD-2026-0412-001` | `2026-11-18 11:40:05` | Automated Forensic Collector | Priya Nair (Forensics Lead) | Initial ingestion into WORM Evidence Locker & SHA-256 baseline registration. | **Yes** (`7f83b165...`) | `s3://sct-forensics-evidence-worm/IR-2026-0412/EVD-001/` |
| **2** | `EVD-2026-0412-001` | `2026-11-18 12:05:00` | Priya Nair (Forensics Lead) | Priya Nair (Analysis VPC) | Cloned read-only working copy to isolated Athena/Plaso forensic sandbox for timeline analysis. | **Yes** (`7f83b165...`) | Isolated Forensic VPC (`10.99.10.5`) |
| **3** | `EVD-2026-0412-003` | `2026-11-18 12:02:18` | Arjun Rao (SOC Analyst) | Priya Nair (Forensics Lead) | Handover of `SC-LPT-047` RAM capture from EDR staging to Forensic WORM Locker. | **Yes** (`9c56cc51...`) | `s3://sct-forensics-evidence-worm/IR-2026-0412/EVD-003/` |
| **4** | `EVD-2026-0412-004` | `2026-11-18 14:15:00` | Priya Nair (Forensics Lead) | Physical Evidence Safe #B2 | Physical NVMe forensic master image sealed in tamper-evident bag `#TEB-99412` and locked. | **Yes** (`2c624232...`) | Bengaluru HQ Security Vault, Safe #B2 |
| **5** | `EVD-2026-0412-001, -002, -005` | `2026-11-19 09:30:00` | Priya Nair (Forensics Lead) | Meera Iyer (External Legal Counsel) | Encrypted read-only package provided for statutory & customer breach notification review. | **Yes** (All 3 matched) | Legal Hold Portal (FIPS 140-3 Encrypted) |

---

## 3. Blank Reusable Chain-of-Custody Form Template

```text
================================================================================
SECURECLOUD TECHNOLOGIES PVT. LTD. — DIGITAL EVIDENCE CHAIN OF CUSTODY FORM
================================================================================
Case ID: ______________________   Incident Severity: [ ] P1 [ ] P2 [ ] P3 [ ] P4
Evidence ID: __________________   Classification: _____________________________
Collection Date/Time (UTC): _____________________   Collected By: ______________
Source System / Hostname / ARN: ________________________________________________
Description of Item / Log Set: _________________________________________________
Acquisition Tool & Version: ____________________________________________________
Original SHA-256 Hash: _________________________________________________________
Storage Location (WORM / Safe ID): _____________________________________________

TRANSFER & ACCESS RECORD:
--------------------------------------------------------------------------------
Date/Time (UTC) | Released By | Received By | Purpose | Hash Match (Y/N) | Sig
--------------------------------------------------------------------------------
                |             |             |         |                  |
                |             |             |         |                  |
================================================================================
```
