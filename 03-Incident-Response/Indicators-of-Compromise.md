# Indicators of Compromise (IOCs) — Case `IR-2026-0412` (Simulated)

**Case ID:** `IR-2026-0412`  
**TLP Classification:** TLP:CLEAR (Simulated Educational Capstone Data)

> **CRITICAL DISCLAIMER:** All IP addresses below strictly belong to **RFC 5737 documentation/test ranges** (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`), domains belong to **RFC 2606 reserved `.example` TLD**, and key IDs use standard documentation placeholders (`AKIAIOSFODNN7EXAMPLE`). **These are NOT real threat intelligence IOCs** and must not be ingested into production blocklists as live attacker infrastructure.

---

## 1. Network & Infrastructure IOCs (Simulated)

| IOC ID | Indicator Type | Simulated Value | Role in Incident | Detection / Blocking Action |
| :--- | :--- | :--- | :--- | :--- |
| **IOC-NET-01** | IPv4 Address | `203.0.113.45` | AiTM phishing proxy hosting spoofed SSO login page (`sso-securecloud-auth.example`). | Blocked at corporate web proxy & WAF; searched across 30-day DNS/proxy logs. |
| **IOC-NET-02** | IPv4 Address | `198.51.100.77` | Attacker VPS used to replay stolen SSO session cookie, `AssumeRole`, and invoke `CreateAccessKey`. | Blocked at WAF/NACL; alerted in SIEM across all IdP & CloudTrail logs. |
| **IOC-NET-03** | IPv4 Address | `198.51.100.88` | Attacker script host performing `ListBuckets` and 1,420 `GetObject` calls on staging storage. | Blocked via bucket policy & NACL; correlated against VPC Flow Logs. |
| **IOC-DOM-01** | Domain Name | `sso-securecloud-auth.example` | Lookalike AiTM phishing domain mimicking `sso.securecloud.example`. | Sinkholed in internal DNS resolver; added to email URL rewrite blocklist. |
| **IOC-DOM-02** | Sender Domain | `securecloud-support.example` | Spoofed email sender domain (`it-migration@securecloud-support.example`). | Quarantined in mail gateway; SPF/DMARC strict reject policy verified. |

---

## 2. Cloud Identity & Behavioral IOCs (Simulated)

| IOC ID | Indicator Type | Simulated Value | Context & Significance |
| :--- | :--- | :--- | :--- |
| **IOC-IAM-01** | IAM Access Key ID | `AKIAIOSFODNN7EXAMPLE` | Unauthorized static access key generated for `svc-legacy-migrator` at `10:15:44 UTC`. Deactivated at `11:45:00 UTC`. |
| **IOC-IAM-02** | Principal ARN | `arn:aws:iam::111122223333:user/svc-legacy-migrator` | Legacy service account lacking MFA or IP condition restrictions, abused for bulk S3 exfiltration. |
| **IOC-UA-01** | User-Agent String | `Boto3/1.34.0 md/Botocore#1.34.0 Python/3.11.6` | Automated Python SDK user-agent originating from external IP `198.51.100.88` (expected only from internal CI/CD runners). |
| **IOC-BEH-01** | Behavioral Pattern | `Impossible Travel` (`192.0.2.15` IN → `198.51.100.77` DE in 36 min) | Session token replayed from foreign VPS ASN while employee laptop remained active on Bengaluru corporate network. |

---

## 3. Endpoint & Artifact IOCs (Simulated)

| IOC ID | Indicator Type | Simulated Value | Context |
| :--- | :--- | :--- | :--- |
| **IOC-EML-01** | Email Subject | `Urgent: Cloud Migration SSO Re-verification Required` | Phishing lure delivered to `rohan.mehta@securecloud.example` at `09:14:22 UTC` (zero other employees clicked). |
| **IOC-FILE-01** | Compromised File Key | `sct-migration-staging-prod-backup/config/.env.migration` | Staging environment file containing non-rotated DB/API test credentials accessed during exfiltration. |
| **IOC-HASH-01** | SHA-256 (Forensic) | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` (sample placeholder pattern) | Verified zero-byte / clean-control reference; actual simulated forensic evidence hashes recorded in `Chain-of-Custody-Template.md`. |
