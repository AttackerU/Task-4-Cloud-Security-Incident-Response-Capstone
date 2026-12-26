# Fictional Security Incident Investigation — Case `IR-2026-0412`

**Case ID:** `IR-2026-0412`  
**Incident Title:** Compromised Cloud Migration Account & Unauthorized Staging Object Storage Access  
**Organization:** SecureCloud Technologies Pvt. Ltd. (Fictional)  
**Date of Simulated Incident:** November 18, 2026  
**Classification:** **P1 – Critical** (Privileged Cloud Account Compromise & Potential Data Exfiltration)  
**Status:** Contained, Eradicated, and Recovered (Simulated Post-Incident Report)

> **ETHICAL & SIMULATION DISCLAIMER:** Every IP address (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` per RFC 5737), domain (`.example` per RFC 2606), employee name, access key (`AKIAIOSFODNN7EXAMPLE`), hash, and log record in this document is **100% FICTIONAL AND SIMULATED** for academic and professional capstone demonstration. None represent real threat intelligence or real organizational data.

---

## 1. Executive Incident Summary

On **November 18, 2026, at 11:24 UTC**, SecureCloud's SIEM correlation rule `SIEM-IAM-014` triggered a **P1 Critical Alert** indicating bulk cloud object storage downloads (`GetObject`) from an unrecognized external IP (`198.51.100.88`, TEST-NET-2) correlated with an impossible-travel authentication event on the account of **Rohan Mehta** (`rohan.mehta@securecloud.example`, Senior Cloud Migration Engineer).

Investigation revealed that at **09:38 UTC**, the employee fell victim to a targeted **Adversary-in-the-Middle (AiTM)** phishing email impersonating SecureCloud's cloud migration SSO portal (`sso-securecloud-auth.example`). The adversary captured the employee's password and TOTP MFA token, hijacked the SSO session from `198.51.100.77`, assumed the over-privileged `MigrationEngineerRole`, created a persistent IAM access key (`AKIAIOSFODNN7EXAMPLE`) on legacy service user `svc-legacy-migrator`, and exfiltrated **1,420 objects (~4.8 GB)** from a misconfigured staging bucket (`sct-migration-staging-prod-backup`)—including staging customer ticket exports, architecture documentation, and a plaintext `.env.migration` file.

The CSIRT contained the breach within **21 minutes** of alert detection (11:45 UTC) by revoking all IdP/STS sessions, deactivating the rogue IAM key, locking down the staging bucket policy, and blocking attacker CIDRs. No production customer databases or immutable backups were modified.

---

## 2. Incident Classification

| Attribute | Classification Detail |
| :--- | :--- |
| **Incident Category** | Unauthorized Access / Account Compromise & Cloud Data Exfiltration |
| **Severity Level** | **P1 – Critical** (Confirmed privileged cloud credential abuse + staging PII/secrets exposure) |
| **Detection Source** | Internal Cloud SIEM (`SIEM-IAM-014`) + GuardDuty Finding (`Exfiltration:IAMUser/AnomalousBehavior`) |
| **Dwell Time** | **2 hours 07 minutes** (Initial hijack 09:38 UTC → Full containment 11:45 UTC) |
| **Compromised Identity** | `rohan.mehta@securecloud.example` (`SC-EMP-047`) & legacy IAM user `svc-legacy-migrator` |

---

## 3. Affected Assets

| Asset ID | Asset Name / Type | Environment | Impact Description | Containment / Remediation Status |
| :--- | :--- | :--- | :--- | :--- |
| **AST-01** | `rohan.mehta@securecloud.example` (SSO Account) | Enterprise IdP | Credentials & session cookie stolen via AiTM phishing proxy. | Sessions revoked; password reset; FIDO2 hardware key enrolled. |
| **AST-02** | `MigrationEngineerRole` (IAM Role) | Cloud Migration | Assumed by attacker; overly broad `s3:*` and `iam:CreateAccessKey` permissions abused. | Role policy stripped to least privilege; Permission Boundary applied. |
| **AST-03** | `svc-legacy-migrator` (Legacy IAM User) | Cloud Migration | Rogue access key `AKIAIOSFODNN7EXAMPLE` created for persistence. | Key deactivated & deleted; legacy IAM user decommissioned. |
| **AST-04** | `sct-migration-staging-prod-backup` (Object Bucket) | Migration Staging | 1,420 objects (~4.8 GB) downloaded (`GetObject`), including `.env.migration` & anonymized/staging ticket snapshots. | Block Public Access enabled; restricted to VPC Endpoint + CMK encryption; `.env` purged. |
| **AST-05** | `SC-LPT-047` (Employee Laptop) | Corporate Endpoint | Used to click phishing link; inspected to rule out local malware/infostealer. | EDR isolated, volatile memory imaged, verified clean of local persistence, reimaged. |

---

## 4. Suspicious Authentication Records (Simulated)

| Timestamp (UTC) | User Identity | Source IP (RFC 5737) | Simulated Geo / ASN | Client / User-Agent | Auth Result & Anomaly |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-11-18 09:05:12` | `rohan.mehta@securecloud.example` | `192.0.2.15` | Bengaluru, IN (Corp ISP) | Chrome 130 / Windows 11 (`SC-LPT-047`) | **Success** — Legitimate morning corporate login. |
| `2026-11-18 09:38:05` | `rohan.mehta@securecloud.example` | `203.0.113.45` | External Proxy ASN | Evilginx-style Reverse Proxy (spoofed UA) | **Success (AiTM)** — Employee entered creds + TOTP on `sso-securecloud-auth.example`. |
| `2026-11-18 09:41:50` | `rohan.mehta@securecloud.example` | `198.51.100.77` | Frankfurt, DE (VPS ASN) | `python-requests/2.31.0` / Headless | **Success (Impossible Travel)** — Replayed stolen session token 36 min after Bengaluru login. |
| `2026-11-18 10:02:18` | `MigrationEngineerRole` | `198.51.100.77` | Frankfurt, DE (VPS ASN) | AWS Console / CLI | **AssumeRole** — Attacker pivoted from SSO to Cloud Migration Role. |
| `2026-11-18 10:15:44` | `svc-legacy-migrator` | `198.51.100.77` | Frankfurt, DE (VPS ASN) | `aws-cli/2.15.0 Python/3.11` | **CreateAccessKey** — Persistent key `AKIAIOSFODNN7EXAMPLE` generated. |
| `2026-11-18 10:29:10` | `svc-legacy-migrator` | `198.51.100.88` | Amsterdam, NL (VPS ASN) | `Boto3/1.34.0 Botocore` | **Bulk S3 Enumeration & GetObject** — 1,420 objects read in 49 minutes. |

---

## 5. Relevant Fictional Log Samples (SIMULATED)

### 5.1 Simulated Enterprise IdP Sign-In Log (JSON)
```json
{
  "simulated": true,
  "timestamp": "2026-11-18T09:41:50Z",
  "eventType": "user.session.start",
  "actor": {
    "id": "SC-EMP-047",
    "alternateId": "rohan.mehta@securecloud.example",
    "displayName": "Rohan Mehta"
  },
  "client": {
    "ipAddress": "198.51.100.77",
    "userAgent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36",
    "geographicalContext": {
      "city": "Frankfurt",
      "country": "Germany"
    }
  },
  "outcome": {
    "result": "SUCCESS",
    "reason": "SESSION_COOKIE_REPLAY"
  },
  "securityContext": {
    "riskLevel": "HIGH",
    "riskReasons": ["IMPOSSIBLE_TRAVEL_FROM_192.0.2.15", "UNMANAGED_DEVICE", "NOVEL_VPS_ASN"]
  }
}
```

### 5.2 Simulated CloudTrail Audit Log — Persistence (`iam:CreateAccessKey`)
```json
{
  "simulated": true,
  "eventVersion": "1.09",
  "userIdentity": {
    "type": "AssumedRole",
    "principalId": "AROASIMULATEDROLEID12:rohan.mehta@securecloud.example",
    "arn": "arn:aws:sts::111122223333:assumed-role/MigrationEngineerRole/rohan.mehta@securecloud.example",
    "accountId": "111122223333"
  },
  "eventTime": "2026-11-18T10:15:44Z",
  "eventSource": "iam.amazonaws.com",
  "eventName": "CreateAccessKey",
  "awsRegion": "ap-south-1",
  "sourceIPAddress": "198.51.100.77",
  "userAgent": "aws-cli/2.15.0 Python/3.11.6 Linux/6.1.0",
  "requestParameters": {
    "userName": "svc-legacy-migrator"
  },
  "responseElements": {
    "accessKey": {
      "userName": "svc-legacy-migrator",
      "accessKeyId": "AKIAIOSFODNN7EXAMPLE",
      "status": "Active"
    }
  }
}
```

### 5.3 Simulated Object Storage Data Event (`s3:GetObject`)
```json
{
  "simulated": true,
  "eventVersion": "1.09",
  "userIdentity": {
    "type": "IAMUser",
    "principalId": "AIDASIMULATEDUSERID99",
    "arn": "arn:aws:iam::111122223333:user/svc-legacy-migrator",
    "accessKeyId": "AKIAIOSFODNN7EXAMPLE"
  },
  "eventTime": "2026-11-18T10:34:12Z",
  "eventSource": "s3.amazonaws.com",
  "eventName": "GetObject",
  "awsRegion": "ap-south-1",
  "sourceIPAddress": "198.51.100.88",
  "userAgent": "Boto3/1.34.0 md/Botocore#1.34.0 Python/3.11.6",
  "requestParameters": {
    "bucketName": "sct-migration-staging-prod-backup",
    "key": "exports/staging-customer-tickets-2026-11.csv.gz"
  },
  "additionalEventData": {
    "bytesTransferredOut": 184529408,
    "CipherSuite": "TLS_AES_128_GCM_SHA256"
  }
}
```

---

## 6. Probable Attack Path & MITRE ATT&CK Mapping

![Incident Attack Path](../11-Diagrams/Incident-Attack-Path.png)

*Figure 1: Reconstructed Attack Path for Simulated Case `IR-2026-0412` ([Incident-Attack-Path.png](../11-Diagrams/Incident-Attack-Path.png)).*

| Attack Stage | Activity Description | MITRE ATT&CK Tactic | MITRE ATT&CK Technique ID & Name |
| :---: | :--- | :--- | :--- |
| **1** | Targeted phishing email mimicking IT Cloud Migration portal sent to engineer. | Initial Access | `T1566.002` – Phishing: Spearphishing Link |
| **2** | AiTM reverse proxy intercepts credentials and TOTP MFA session cookie. | Credential Access | `T1557` – Adversary-in-the-Middle / `T1539` – Steal Web Session Cookie |
| **3** | Attacker replays stolen SSO token to access cloud migration role (`AssumeRole`). | Valid Accounts / Initial Access | `T1078.004` – Valid Accounts: Cloud Accounts |
| **4** | Creates persistent static access key on `svc-legacy-migrator` (`CreateAccessKey`). | Persistence | `T1098.001` – Account Manipulation: Additional Cloud Credentials |
| **5** | Lists cloud storage buckets (`ListBuckets`) to locate migration data repositories. | Discovery | `T1619` – Cloud Storage Object Discovery |
| **6** | Bulk downloads 1,420 objects (4.8 GB) including `.env.migration` and staging snapshots. | Collection / Exfiltration | `T1530` – Data from Cloud Storage / `T1567` – Exfiltration Over Web Service |

---

## 7. Business Impact Assessment

| Impact Dimension | Assessment Rating | Details |
| :--- | :---: | :--- |
| **Confidentiality** | **High** | ~4.8 GB of staging data (internal architecture docs, `.env.migration` staging credentials, and 14,500 simulated staging customer support records) accessed. Production DB and live customer tenants were not breached. |
| **Integrity** | **Low** | Zero `PutObject`, `DeleteObject`, or DB modification events observed in CloudTrail. |
| **Availability** | **Minimal** | Production *SecureDesk Cloud* remained 100% available; migration pipeline paused for 18 hours during hardening. |
| **Financial & Legal** | **Medium** | Estimated incident response, forensic consulting, secret rotation, and customer notification advisory effort (~USD 42,000 simulated estimate); contractual notification review triggered for 3 enterprise pilot customers whose staging test records were in the export. |
| **Reputational** | **Medium** | Transparent disclosure and rapid 21-minute containment preserved enterprise customer trust. |

---

## 8. Recommended Security Controls (Summary)

1. **Immediate (Days 1–14):** Deploy FIDO2 hardware MFA for all privileged roles; enforce SCP blocking `iam:CreateAccessKey`; enable account-wide S3 Block Public Access + VPC Endpoint bucket policies; purge `.env` files from object storage.
2. **Short-Term (Days 15–45):** Implement separate `-adm` identities with JIT PAM; automate SOAR playbook revoking IdP sessions on impossible-travel alerts; deploy Gitleaks & GitHub Push Protection.
3. **Strategic (Days 46–90):** Centralize immutable WORM logging in isolated Security Account; enforce automated 30-day secret rotation; conduct quarterly IR tabletop exercises.
