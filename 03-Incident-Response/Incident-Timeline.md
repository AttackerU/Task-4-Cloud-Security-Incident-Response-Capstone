# Detailed Incident Timeline — Case `IR-2026-0412` (Simulated)

**Case ID:** `IR-2026-0412`  
**Time Zone:** All timestamps standardized in **UTC (ISO 8601)**  
**Source Logs:** Enterprise IdP, CloudTrail Management & S3 Data Events, SIEM, EDR, CSIRT War-Room Logs

> **Simulation Notice:** All timestamps, events, and log correlations represent a fictional incident reconstruction for SecureCloud Technologies Pvt. Ltd.

---

## 1. Chronological Event Sequence (November 18–19, 2026)

| Seq | Timestamp (UTC) | Phase | Source Telemetry | Event Description |
| :---: | :--- | :--- | :--- | :--- |
| **01** | `2026-11-18 09:05:12` | Baseline | Enterprise IdP | `rohan.mehta@securecloud.example` authenticates legitimately from Bengaluru corporate IP `192.0.2.15` on managed laptop `SC-LPT-047`. |
| **02** | `2026-11-18 09:14:22` | Initial Access | Email Gateway | Spearphishing email (`Subject: Urgent: Cloud Migration SSO Re-verification Required`) arrives from spoofed lookalike domain `it-migration@securecloud-support.example`. |
| **03** | `2026-11-18 09:38:05` | Credential Theft | Proxy / IdP | Employee clicks link to `sso-securecloud-auth.example` (`203.0.113.45`). AiTM reverse proxy captures username, password, and TOTP token, issuing valid IdP session cookie to attacker. |
| **04** | `2026-11-18 09:41:50` | Hijack | Enterprise IdP | Attacker replays captured session token from `198.51.100.77` (Frankfurt VPS ASN). IdP logs `HIGH` risk impossible-travel flag, but lacks automated block policy. |
| **05** | `2026-11-18 10:02:18` | Privilege Use | CloudTrail | Attacker accesses cloud console and invokes `sts:AssumeRole` on `MigrationEngineerRole`. |
| **06** | `2026-11-18 10:15:44` | Persistence | CloudTrail (`iam`) | Attacker calls `iam:CreateAccessKey` for legacy user `svc-legacy-migrator`, generating key `AKIAIOSFODNN7EXAMPLE`. |
| **07** | `2026-11-18 10:24:03` | Discovery | CloudTrail (`s3`) | From `198.51.100.88`, attacker invokes `s3:ListBuckets` and `s3:GetBucketAcl` using `AKIAIOSFODNN7EXAMPLE`, identifying `sct-migration-staging-prod-backup`. |
| **08** | `2026-11-18 10:29:10` | Collection | S3 Data Events | Attacker initiates automated Boto3 script downloading objects from `sct-migration-staging-prod-backup`. |
| **09** | `2026-11-18 11:18:50` | Exfiltration End | S3 Data Events | Automated download completes: **1,420 objects (~4.8 GB)** transferred via `s3:GetObject`, including `exports/staging-customer-tickets-2026-11.csv.gz` and `config/.env.migration`. |
| **10** | `2026-11-18 11:24:00` | **Detection** | Cloud SIEM | Correlation rule `SIEM-IAM-014` (*Impossible Travel + New IAM Access Key + Bulk S3 GetObject*) fires **P1 Critical Alert**. |
| **11** | `2026-11-18 11:32:00` | Triage | SOC Analyst | On-call SOC Analyst confirms unauthorized access via out-of-band phone call with Rohan Mehta; escalates to Incident Commander (CISO) and mobilizes CSIRT bridge. |
| **12** | `2026-11-18 11:39:15` | Preservation | Forensics Lead | Immutable snapshot of CloudTrail + S3 Data Events exported to clean-room Forensic Evidence Locker (`SCT-EVD-001` & `SCT-EVD-002`); EDR memory capture initiated on `SC-LPT-047`. |
| **13** | `2026-11-18 11:45:00` | **Containment** | Cloud Sec Eng | Revokes `rohan.mehta` SSO sessions & suspends account; deactivates `AKIAIOSFODNN7EXAMPLE`; blocks `198.51.100.0/24` & `203.0.113.0/24` at WAF/NACL; locks `sct-migration-staging-prod-backup` to Block Public Access + VPC Endpoint only. |
| **14** | `2026-11-18 12:30:00` | Eradication | DevSecOps Eng | Rotates all staging DB/API credentials found in `.env.migration`; deletes `svc-legacy-migrator`; quarantines phishing email across all ~100 employee mailboxes. |
| **15** | `2026-11-18 15:10:00` | Management Notice | CISO / Legal | Executive briefing delivered to CEO, CTO, and Legal Counsel; pilot customer impact assessment initiated. |
| **16** | `2026-11-19 10:00:00` | Recovery | IT & Cloud Sec | `SC-LPT-047` confirmed clean and reimaged; Rohan Mehta re-enabled with FIDO2 hardware key; `MigrationEngineerRole` replaced with least-privilege scoped role. |
| **17** | `2026-11-19 16:00:00` | Validation | Incident Commander | 24-hour verification confirms zero anomalous authentications or S3 reads; incident transitions to 14-day heightened monitoring and Post-Incident Review scheduled. |

---

## 2. Key Timing Metrics (Simulated)
- **Mean Time to Detect (MTTD):** 1 hour 46 minutes (from 09:38 hijack to 11:24 SIEM alert; 5 minutes from exfiltration completion).
- **Mean Time to Triage (MTTT):** 8 minutes (11:24 alert → 11:32 P1 escalation).
- **Mean Time to Contain (MTTC):** 21 minutes from detection (11:24 alert → 11:45 containment complete).
- **Total Incident Duration (Initial Access to Containment):** 2 hours 07 minutes.
