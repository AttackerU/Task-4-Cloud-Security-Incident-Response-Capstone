# Cloud Security Assessment Checklist — SecureCloud Technologies Pvt. Ltd.

**Document ID:** `SCT-CHK-001`  
**Assessment Type:** Hypothetical Pre-Remediation Baseline Assessment  
**Organization:** SecureCloud Technologies Pvt. Ltd.

> **Disclaimer:** The statuses below (**Implemented**, **Partially Implemented**, **Not Implemented**) represent **hypothetical baseline assessment results** designed to align realistically with SecureCloud's ongoing cloud migration and the simulated security incident (`IR-2026-0412`).

---

## Assessment Summary

| Status | Count | Percentage |
| :--- | :---: | :---: |
| **Implemented** | 8 | 22.2% |
| **Partially Implemented** | 16 | 44.4% |
| **Not Implemented** | 12 | 33.3% |
| **Total Controls Assessed** | **36** | **100%** |

---

## Detailed Cloud Security Checklist (12 Domains)

### 1. Identity and Access Management (IAM)
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **IAM-01** | Centralized Enterprise SSO | All cloud console and SaaS access federated through centralized IdP (SAML 2.0 / OIDC). | Inspect IAM Identity Provider config and IdP app assignments. | Critical | Partially Implemented | Migrate remaining 4 legacy local IAM users into SSO immediately. |
| **IAM-02** | Least-Privilege Role Policies | IAM roles grant only minimum required actions/resources; no `AdministratorAccess` or wildcard `*` in production/migration. | Run IAM Access Analyzer and review attached JSON policies. | Critical | Not Implemented | Refactor `MigrationEngineerRole` to scoped actions and enforce IAM Permission Boundaries. |
| **IAM-03** | Elimination of Static IAM Access Keys | Human and CI/CD workloads use ephemeral STS/OIDC tokens instead of long-lived access keys. | Query IAM credential report for active `access_key_1/2_active`. | Critical | Not Implemented | Revoke all static keys; enforce SCP denying `iam:CreateAccessKey`; configure GitHub OIDC. |

### 2. Multi-Factor Authentication (MFA)
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **MFA-01** | Universal Workforce MFA | 100% of employees required to authenticate with MFA for email, VPN, and cloud SSO. | Export IdP MFA enrollment report across all ~100 employees. | Critical | Implemented | Maintain 100% coverage; audit contractor accounts weekly. |
| **MFA-02** | Phishing-Resistant Admin MFA | Privileged users and cloud engineers must use FIDO2/WebAuthn hardware tokens instead of SMS/TOTP/push. | Verify IdP authentication policy enforces `WebAuthn/FIDO2` for privileged groups. | Critical | Not Implemented | Procure and enroll FIDO2 security keys for all IT, SecOps, and Cloud Engineers within 14 days. |
| **MFA-03** | Root Account Hardware MFA & Lock | Cloud root accounts protected with hardware MFA and restricted via Organization SCPs. | Verify root MFA status in IAM summary and test SCP denial. | High | Implemented | Keep hardware key in physical executive safe; alert on any root login attempt. |

### 3. Privileged Access Management (PAM)
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **PAM-01** | Separate Admin & Standard Accounts | Engineers use standard non-privileged accounts for email/browsing and separate accounts for cloud admin tasks. | Audit IdP user directory for dual-account separation on privileged staff. | Critical | Not Implemented | Issue dedicated `-adm` identities for all 12 Cloud Ops/IT staff; block webmail on admin accounts. |
| **PAM-02** | Just-In-Time (JIT) Privilege Elevation | Production admin roles require ticket-linked approval and expire automatically after 1 hour. | Review PAM elevation workflow logs and STS `MaxSessionDuration`. | High | Not Implemented | Deploy JIT PAM workflow requiring peer approval for production role assumption. |
| **PAM-03** | Session Recording for Admin Access | All interactive shell/console sessions on servers are recorded and archived centrally. | Inspect Systems Manager Session Manager logs in Security S3 bucket. | High | Partially Implemented | Disable legacy SSH bastion; mandate Session Manager with S3/CloudWatch logging for all VMs. |

### 4. Storage Security
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **STR-01** | Account-Level Block Public Access | Public ACLs and public bucket policies blocked across all accounts and regions. | Check S3 Account Public Access Block settings and Org SCPs. | Critical | Partially Implemented | Enabled in Prod account, disabled in Migration sandbox—enable globally via SCP immediately. |
| **STR-02** | Bucket Policies Restricted to VPC Endpoint | Sensitive storage buckets reject requests outside authorized VPC Endpoints and corporate IPs. | Inspect bucket policy `Condition` blocks (`aws:SourceVpce`). | Critical | Not Implemented | Apply strict `aws:SourceVpce` + TLS-only conditions on all production and staging buckets. |
| **STR-03** | Object Versioning & Lifecycle Governance | Versioning enabled on critical buckets to recover from accidental deletion or overwrite. | Verify bucket versioning status via CLI/Config rule. | Medium | Implemented | Enforce MFA Delete on backup and archive buckets. |

### 5. Encryption at Rest and in Transit
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **ENC-01** | Encryption at Rest with CMKs | All databases, EBS volumes, and object storage encrypted using HSM-backed Customer Managed Keys (CMKs). | Check RDS, EBS, and S3 default encryption metadata for KMS CMK ARNs. | High | Partially Implemented | Migrate staging buckets and legacy snapshots from provider-managed keys to CMKs. |
| **ENC-02** | TLS 1.2/1.3 In-Transit Enforcement | All external and internal APIs enforce TLS 1.2+ (prefer TLS 1.3) with strong AEAD ciphers; HTTP redirects to HTTPS. | Run SSL/TLS configuration scan on ALB/API Gateway; verify S3 `aws:SecureTransport`. | High | Partially Implemented | Deprecate TLS 1.0/1.1 on legacy migration endpoints and enforce `aws:SecureTransport` everywhere. |
| **ENC-03** | Annual Cryptographic Key Rotation | Automated annual rotation enabled on all KMS CMKs with separation of key administration vs. usage. | Inspect KMS key rotation status and IAM key policies. | Medium | Implemented | Maintain annual rotation; audit KMS `Decrypt` CloudTrail events for anomalies. |

### 6. Network Security
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **NET-01** | Three-Tier VPC Subnet Segmentation | Public, private application, and isolated data subnets separated with distinct route tables. | Inspect VPC route tables, subnet CIDR allocations, and IGW attachments. | High | Implemented | Document VPC topology as IaC baseline to prevent drift. |
| **NET-02** | Private Endpoints for Cloud Services | Storage, Secrets Manager, and KMS traffic routed over VPC PrivateLink/Gateway Endpoints, not public internet. | Inspect VPC Endpoints list and private DNS settings. | High | Partially Implemented | Provision missing VPC endpoints for Secrets Manager and ECR in private subnets. |
| **NET-03** | IoT & Guest Network Isolation | IoT sensors and guest Wi-Fi isolated on dedicated VLANs with zero east-west access to corporate/cloud VPNs. | Review firewall ACLs and VLAN routing tables. | High | Not Implemented | Segment IoT devices onto isolated VLAN and enforce mTLS to IoT Cloud Gateway. |

### 7. Firewalls and Security Groups
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **FW-01** | Managed WAF with OWASP Rule Sets | WAF deployed in front of all public web apps and APIs in blocking mode. | Review WAF WebACL rules, action mode (Count vs. Block), and ALB association. | High | Partially Implemented | Switch OWASP SQLi/XSS rule groups from `Count` (audit) mode to `Block` mode. |
| **FW-02** | Strict Security Group Ingress Rules | No `0.0.0.0/0` ingress allowed on administrative ports (`22`, `3389`) or database ports (`5432`, `3306`). | Run CSPM/Config rule `restricted-ssh` and audit all SG ingress rules. | Critical | Partially Implemented | Remove temporary `0.0.0.0/0` port `22` rule on two migration VMs immediately. |
| **FW-03** | Network ACLs (NACLs) & Egress Filtering | Subnet NACLs and egress proxies restrict outbound traffic from private subnets to approved domains/CIDRs. | Inspect NACL rules and egress proxy/NAT firewall logs. | Medium | Not Implemented | Implement egress domain allowlisting for private app subnets to block unauthorized C2/exfiltration. |

### 8. Logging and Monitoring
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **LOG-01** | Organization-Wide Audit & Data-Plane Logging | CloudTrail management events, S3 data events, VPC Flow Logs, and IdP logs enabled across all accounts. | Verify CloudTrail multi-region status and S3 data-event selectors. | Critical | Partially Implemented | Enable S3 data-plane (`GetObject`) logging on all migration and staging buckets. |
| **LOG-02** | Immutable Centralized Log Archive | Logs streamed to an isolated Security Account with S3 Object Lock (WORM) preventing deletion. | Inspect Security Account bucket policy and Object Lock configuration. | High | Not Implemented | Provision dedicated Security Log Archive account with WORM retention (365 days hot / 7 years cold). |
| **LOG-03** | SIEM Correlation & 24/7 Alerting | SIEM correlates impossible travel, IAM key creation, and bulk storage downloads with automated alerting. | Test SIEM detection rules via benign tabletop/purple-team simulation. | High | Partially Implemented | Tune SIEM rule `SIEM-IAM-014` for sub-5-minute alerting and add SOAR session-revocation playbook. |

### 9. Secrets Management
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **SEC-01** | Centralized Secrets Vault | All database passwords, API keys, and service tokens stored in managed Secrets Manager, never `.env` files. | Audit codebase, S3 buckets, and ECS task definitions for hardcoded secrets. | Critical | Partially Implemented | Purge `.env.migration` from staging buckets; inject all runtime secrets via Secrets Manager. |
| **SEC-02** | Automated Secret Rotation | Database and API credentials automatically rotated every 30 days. | Check rotation status and Lambda rotator execution history in Secrets Manager. | High | Not Implemented | Enable 30-day automatic rotation for RDS and third-party API credentials. |
| **SEC-03** | Pre-Commit & CI Secret Detection | Git hooks and CI pipelines block commits containing credentials or tokens. | Inspect GitHub branch settings (Push Protection) and Gitleaks CI workflow. | High | Partially Implemented | Enable GitHub Secret Scanning + Push Protection across all repositories and deploy Gitleaks in CI. |

### 10. Backup and Recovery
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **BKP-01** | Automated Daily Backups & PITR | Automated daily snapshots + 15-minute RPO point-in-time recovery enabled for all production DBs. | Inspect RDS backup retention period and Backup plan schedules. | High | Implemented | Extend backup policy to cover new migration staging databases. |
| **BKP-02** | Immutable & Cross-Region Backup Vault | Backups replicated to `ap-southeast-1` in an immutable WORM vault separated from production admin roles. | Verify Vault Lock policy and cross-region copy job logs. | High | Not Implemented | Implement cross-account, cross-region Backup Vault Lock to mitigate ransomware/admin wipe. |
| **BKP-03** | Periodic Recovery Testing | Full restoration drills performed quarterly to verify RTO (2 hours) and data integrity. | Review signed quarterly DR restoration test reports. | Medium | Partially Implemented | Schedule and document formal Q1 2027 DR tabletop and full sandbox restore exercise. |

### 11. Vulnerability Management
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **VUL-01** | Automated OS & Container Vulnerability Scanning | Continuous vulnerability scanning for EC2 instances, container images, and OS packages. | Inspect Inspector/Trivy scan reports and SLA compliance dashboard. | High | Partially Implemented | Block container image promotion in CI if Critical/High CVEs with fixes are present. |
| **VUL-02** | Patch Management SLAs | Critical patches applied within 7 days (24h for CISA KEV), High within 14 days, Medium within 30 days. | Audit patch compliance reports via Systems Manager Patch Manager. | High | Implemented | Automate weekly maintenance windows for non-production and blue/green patching for production. |
| **VUL-03** | Code, Dependency & IaC Scanning | SAST, SCA, and IaC misconfiguration scans integrated into every pull request. | Verify Semgrep, Dependabot, and Trivy/Checkov checks on PR status rules. | High | Not Implemented | Deploy `security-workflow.yml` GitHub Actions pipeline with mandatory PR security gates. |

### 12. Incident Readiness
| Control ID | Security Requirement | Description | Verification Method | Priority | Hypothetical Status | Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **IR-01** | Documented Incident Response Plan & Playbooks | Formal IRP covering all 6 lifecycle phases plus cloud-specific playbooks (compromised IAM, S3 leak). | Review IRP version history, RACI matrix, and playbook completeness. | High | Partially Implemented | Adopt `SCT-IRP-001` formally and publish cloud containment runbooks to SecOps wiki. |
| **IR-02** | Tabletop Exercises & Simulation Drills | Semi-annual IR tabletop exercises involving Engineering, Legal, and Executive Leadership. | Inspect attendance records and after-action reports from past exercises. | Medium | Not Implemented | Conduct mandatory executive & engineering IR tabletop simulation within 60 days. |
| **IR-03** | Forensic Readiness & Chain-of-Custody Tooling | Pre-staged isolated forensic VPC, clean S3 evidence locker, and SHA-256 chain-of-custody templates. | Verify clean-room forensic account access and test snapshot-copy automation. | High | Implemented | Maintain offline copy of chain-of-custody templates and validate quarterly. |
