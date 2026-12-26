# IoT Security Assessment — SecureCloud Technologies Pvt. Ltd.

**Document ID:** `SCT-IOT-001`  
**Target System:** Office & Server-Room Environmental/Physical Access IoT Monitoring Sensors (~35 devices)  
**Framework Alignment:** NISTIR 8259A, OWASP IoT Top 10, & CIS Controls v8.1

> **Simulation Notice:** The IoT sensor fleet and office network architecture described herein are fictional elements of SecureCloud Technologies Pvt. Ltd.'s environment.

---

## 1. IoT Threat Model & Architecture Overview

SecureCloud operates ~35 IoT-enabled temperature, humidity, power, and smart-badge sensors across its Bengaluru headquarters and server closets, reporting telemetry to a cloud dashboard. Historically, these sensors connected to the shared corporate Wi-Fi network without device-level certificates—creating a lateral-movement risk into engineering laptops and cloud VPNs.

### Primary IoT Threat Surfaces
1. **Device Layer:** Physical tampering, UART/JTAG debug ports, extracted flash firmware, and factory default credentials.
2. **Network Layer:** Unencrypted HTTP/MQTT traffic, ARP spoofing, and lateral pivoting from compromised IoT sensors to corporate endpoints.
3. **Cloud/Backend Layer:** Weak API authentication, shared static API keys across devices, and unvalidated telemetry payloads.

---

## 2. IoT Security Checklist

| Check ID | Security Domain | Requirement | Hypothetical Baseline Status | Control / Remediation |
| :--- | :--- | :--- | :--- | :--- |
| **IOT-CHK-01** | **Weak Auth & Default Creds** | Factory default passwords and Telnet/SSH debug services disabled before deployment. | Not Implemented | Enforce onboarding SOP changing all default credentials and disabling UART/Telnet. |
| **IOT-CHK-02** | **Device Identity** | Each sensor provisioned with unique X.509 certificate in hardware secure element/TPM. | Not Implemented | Issue per-device X.509 certs via Cloud IoT Core CA; revoke immediately on decommission. |
| **IOT-CHK-03** | **Encrypted Communication** | All telemetry transmitted over MQTT over TLS 1.3 with mutual authentication (mTLS). | Partially Implemented | Deprecate plaintext HTTP/MQTT port `1883`; enforce port `8883` mTLS only. |
| **IOT-CHK-04** | **Network Segmentation** | IoT devices isolated on dedicated VLAN (`VLAN 40-IoT`) with deny-all east-west ACLs. | Not Implemented | Move all sensors to `VLAN 40-IoT` permitting egress *only* to Cloud IoT Gateway endpoint. |
| **IOT-CHK-05** | **Insecure Firmware & Updates** | Signed Over-The-Air (OTA) firmware updates with cryptographic signature verification. | Partially Implemented | Require vendor-signed OTA packages and verify SHA-256 + ECDSA signature before flash. |
| **IOT-CHK-06** | **Physical Security** | Tamper-evident enclosures and restricted physical access to server-room gateways. | Implemented | Maintain badge access logs and tamper switch alerts on server closets. |
| **IOT-CHK-07** | **Device Monitoring** | Heartbeat, anomalous traffic, and rogue MAC/IP detection forwarded to SIEM. | Not Implemented | Configure NAC/firewall logs + IoT disconnect alerts into Cloud SIEM. |
| **IOT-CHK-08** | **IoT Supply-Chain Risk** | Vendor SBOM review, active CVE support SLA, and ban on end-of-life hardware. | Not Implemented | Require vendor vulnerability disclosure policy & 5-year firmware support in procurement. |

---

## 3. IoT Risk Assessment Matrix

| Risk ID | Risk Scenario | Likelihood (1–5) | Impact (1–5) | Risk Score | Recommended Security Controls |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **IOT-RSK-01** | **Lateral Movement from Compromised IoT to Corporate LAN** | 4 | 5 | **20 (Critical)** | Isolate IoT fleet on `VLAN 40-IoT` with 802.1X/MAC auth and strict firewall denying RFC 1918 east-west traffic. |
| **IOT-RSK-02** | **Default Credentials / Weak Device Authentication** | 4 | 4 | **16 (High)** | Eliminate shared keys; provision unique per-device X.509 certificates for mTLS authentication. |
| **IOT-RSK-03** | **Unencrypted Telemetry & Credential Sniffing** | 3 | 4 | **12 (High)** | Enforce TLS 1.2/1.3 (mTLS) on MQTT port `8883`; block plaintext `1883`/`80` at switch ACL. |
| **IOT-RSK-04** | **Unpatched / Malicious Firmware & Supply-Chain Compromise** | 3 | 4 | **12 (High)** | Enable cryptographically signed OTA updates; maintain hardware/firmware inventory (`ID.AM-01`) and track vendor CVEs. |
| **IOT-RSK-05** | **Physical Tampering & Unauthorized Local Extraction** | 2 | 3 | **6 (Medium)** | Disable JTAG/UART debug interfaces in production firmware; mount sensors in tamper-resistant enclosures in badge-locked areas. |

---

## 4. Recommended IoT Security Controls Summary
- **Immediate Isolation:** Place all ~35 sensors onto dedicated `VLAN 40-IoT` with zero routing to engineering laptops or cloud admin VPNs.
- **Zero-Trust Device Identity:** Replace shared API tokens with automated X.509 mTLS certificates issued by SecureCloud's IoT Core Private CA.
- **Lifecycle Governance:** Enforce signed OTA firmware updates, quarterly vendor CVE checks, and immediate certificate revocation when a sensor is retired or lost.
