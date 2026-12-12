# FinPulse Information Security Policy: Access Control

## Document Control
| Attribute | Details |
| :--- | :--- |
| **Document ID** | POL-SEC-002 |
| **Classification** | Internal |
| **Version** | 1.0 (Initial Release) |
| **Effective Date** | December 12, 2026 |
| **Review Cycle** | Annual (or following significant organizational/technical change) |
| **Policy Owner** | Chief Information Security Officer (CISO) |
| **Approving Authority** | Executive Risk & Security Committee |
| **Aligned Frameworks** | ISO/IEC 27001:2022 (`A.5.1`, `A.5.15`–`A.5.18`, `A.6.1`, `A.6.2`, `A.8.2`–`A.8.5`) • NIST CSF 2.0 (`GV.RR-02`, `PR.AA-01`–`PR.AA-06`) • CIS Controls v8 (`Controls 5 & 6`) |

---

## 1. Purpose
This policy establishes the mandatory governance rules and technical control requirements for requesting, approving, provisioning, authenticating, reviewing, and revoking access to **FinPulse** information assets, cloud infrastructure, production applications, and customer financial data. Its objective is to protect confidentiality, integrity, and availability by ensuring only authorized identities access FinPulse resources.

## 2. Scope
This policy applies to:
* **Personnel:** All full-time and part-time employees, executives, contractors, consultants, interns, and third-party vendor personnel requiring logical or physical access to FinPulse assets.
* **Systems & Environments:** All corporate networks, Virtual Private Networks (VPNs), Identity Providers (IdPs), SaaS platforms, source code repositories, production databases, cloud environments (AWS), and administrative interfaces within FinPulse's Information Security Management System (ISMS) scope.
* **Account Types:** Standard user accounts, privileged/administrative accounts, emergency ("break-glass") accounts, and non-human identities (service accounts, API keys, OAuth tokens, and machine certificates).

## 3. Core Access Control Principles
All access decisions across FinPulse **MUST** enforce four foundational security principles:
1. **Least Privilege:** Identities are granted only the minimum permissions strictly required to perform their authorized job functions.
2. **Need-to-Know:** Access to sensitive financial records, cardholder/payment data, and Personally Identifiable Information (PII) is restricted solely to individuals whose duties explicitly require viewing or processing that information.
3. **Segregation of Duties (SoD):** Critical operational and financial workflows—such as code development vs. production deployment, or access request approval vs. technical provisioning—**MUST** be divided among separate roles to prevent fraud or unilateral error.
4. **Unique Accountability:** Every human and non-human identity **MUST** be uniquely attributable. Shared, group, or anonymous login credentials are strictly prohibited.

## 4. Roles and Responsibilities
* **Chief Information Security Officer (CISO):** Maintains this policy, oversees enterprise Identity and Access Management (IAM) governance, approves temporary policy exceptions, and reports access risk metrics to executive leadership.
* **System & Data Owners:** Define role-based permission tiers for their respective applications/databases, approve initial access requests, and execute mandatory quarterly user access reviews.
* **Human Resources (HR) & Vendor Management:** Initiate timely onboarding, role-transfer, and offboarding tickets via the IT Service Management (ITSM) system upon hiring, contract modification, or separation.
* **IT Operations & Security Engineering:** Provision and revoke technical access solely upon documented approval, enforce Multi-Factor Authentication (MFA) and Single Sign-On (SSO) configurations, and maintain tamper-evident IAM audit logs.
* **All Workforce Members:** Protect assigned credentials and MFA authenticators, lock unattended workstations, immediately report suspected credential compromise, and refrain from attempting to bypass access controls.

---

## 5. Policy Requirements

### 5.1 Identity Lifecycle Management (Joiners, Movers, Leavers)
* **Pre-Access Screening & Agreements (Joiners):** Access **MUST NOT** be provisioned until background screening is completed and the individual has signed a Confidentiality/Non-Disclosure Agreement (NDA) and acknowledged the Acceptable Use Policy (`POL-SEC-001`).
* **Formal Request & Approval:** All access requests **MUST** be submitted through an auditable ITSM ticket and approved by the relevant System Owner before provisioning.
* **Contractor & Third-Party Time-Bounding:** All contractor, consultant, and vendor accounts **MUST** be created with an automated expiration date aligned to their Statement of Work (SOW), never exceeding **180 days** without documented sponsor re-approval.
* **Role Transfers (Movers):** When personnel change departments or job roles, HR **MUST** notify IT within **24 hours**. Previous role permissions **MUST** be revoked concurrently with the provisioning of new role permissions to prevent privilege creep.
* **Standard Offboarding (Leavers):** All logical access (SSO, VPN, cloud consoles, SaaS tools, and SSH keys) for departing employees and contractors **MUST** be disabled within **4 hours** of separation or contract completion, following `SOP-IAM-004`.
* **Involuntary Termination:** For involuntary terminations or high-risk exits, HR **MUST** coordinate with IT and Security Operations to revoke all active sessions and credentials **immediately** (prior to or concurrent with employee notification).

### 5.2 Authentication & Credential Management
* **Centralized Authentication (SSO):** Applications supporting SAML 2.0 or OIDC **MUST** integrate with FinPulse's corporate Identity Provider (IdP) to enforce centralized authentication and session revocation.
* **Mandatory MFA:** Phishing-resistant Multi-Factor Authentication (FIDO2/WebAuthn hardware keys or passkeys) or approved time-based authenticator applications **MUST** be enforced for:
  * All remote access (VPN and Zero Trust Network Access).
  * All administrative web portals, cloud management consoles, and production infrastructure.
  * All corporate SSO and email accounts.
  * *Note: SMS and voice-call MFA are prohibited for administrative and production access.*
* **Password Standards (Non-SSO Local Accounts):** Where local authentication is technically unavoidable, passwords **MUST**:
  * Be a minimum of **14 characters** in length (or 16+ characters for local service/admin accounts).
  * Be screened automatically against known breached-password dictionaries.
  * Never be hardcoded in source code, scripts, or configuration files, and never be stored in plain text or unapproved browsers.
* **Default Credentials:** All vendor-supplied default usernames, passwords, and cryptographic keys **MUST** be changed or disabled before any system or appliance is connected to a FinPulse network.
* **Session Management:** User workstations and administrative consoles **MUST** enforce automatic screen locking after **10 minutes** of inactivity. Active web administrative sessions **MUST** time out after **30 minutes** of inactivity.

### 5.3 Authorization & Role-Based Access Control (RBAC)
* **Role-Based Provisioning:** Permissions **MUST** be assigned via standardized RBAC groups mapped to job functions rather than ad-hoc individual user grants.
* **Source Code & Production Segregation:** Engineers with write access to source code repositories **MUST NOT** possess standing unilateral write/deployment access to production environments; production releases **MUST** occur via approved CI/CD pipelines with peer review.
* **Information Restriction:** Access to sensitive database tables (such as customer financial records and authentication stores) **MUST** enforce row- or schema-level restrictions and require encrypted transport (`TLS 1.2+`).

### 5.4 Privileged Access Management (PAM)
* **Dedicated Admin Accounts:** Administrators **MUST** use separate, dedicated privileged accounts for administrative tasks. Standard daily-use accounts used for email and web browsing **MUST NOT** hold administrative privileges.
* **Just-In-Time (JIT) Elevation:** Standing administrative access to production cloud environments and databases is prohibited. Privileged access **MUST** be requested via Just-In-Time (JIT) elevation, scoped to a specific ticket, and automatically revoked after a maximum window of **4 hours**.
* **Emergency ("Break-Glass") Accounts:** Emergency root/break-glass accounts **MUST** be secured with hardware MFA stored in dual-custody physical/digital vaults, monitored with real-time high-severity SOC alerts upon any login attempt, and rotated immediately after use.

### 5.5 Non-Human Identities (Service Accounts & API Keys)
* **Ownership & Inventory:** Every service account, API key, and machine certificate **MUST** be registered in the asset/IAM inventory with a named human System Owner and documented business purpose.
* **Scoped Permissions:** Service accounts **MUST** be restricted to the exact API endpoints or storage buckets required and **MUST** be blocked from interactive human login.
* **Secret Rotation:** Static API keys, database connection strings, and service credentials **MUST** be stored in an approved Secrets Manager and rotated automatically every **90 days** (or immediately upon suspected exposure).

### 5.6 Remote Access & Network Access Control
* **Authorized Devices Only:** Remote access to FinPulse internal networks and production environments is permitted solely from company-managed, encrypted endpoints meeting baseline Endpoint Detection and Response (EDR) health checks.
* **VPN & Split Tunneling:** All administrative connections to internal infrastructure **MUST** traverse the authenticated corporate VPN or bastion host with split-tunneling disabled.

### 5.7 Periodic Access Reviews & Monitoring
* **Quarterly Privileged & Production Reviews:** System Owners **MUST** review and certify all user, contractor, and service account permissions for production systems, databases, VPN groups, and administrative portals every **90 days**.
* **Semi-Annual Standard Reviews:** Department managers **MUST** review standard corporate SaaS and file-share access every **180 days**.
* **Revocation of Uncertified Access:** Any account or permission not explicitly re-certified within **10 business days** of a review cycle deadline **MUST** be automatically suspended.
* **Audit Logging:** All authentication events (successful and failed), privilege escalations, MFA changes, and permission modifications **MUST** be forwarded in real time to the centralized SIEM and retained for a minimum of **365 days** (with at least 90 days in hot/searchable storage).

---

## 6. Policy Exceptions
* **Formal Approval Required:** No employee or team may bypass the controls defined in this policy without an approved Risk Acceptance.
* **Exception Process:** Requests for temporary exceptions **MUST** document the technical justification, specific compensating controls (e.g., IP allowlisting, enhanced SIEM alerting), and a remediation target date.
* **Expiration:** Policy exceptions are valid for a maximum of **90 days**, require written sign-off from both the Business Owner and the CISO, and are tracked in the FinPulse Risk Register.

## 7. Enforcement and Compliance
* **Continuous Monitoring:** Security Operations monitors IAM telemetry and SIEM alerts to detect policy deviations (such as MFA bypass attempts, unapproved admin grants, or dormant accounts inactive for >45 days).
* **Non-Compliance:** Violations of this policy undermine FinPulse's security posture and regulatory obligations and may result in immediate revocation of access, formal disciplinary action up to termination of employment, or termination of vendor contracts.

---

## 8. Framework Traceability Matrix (Reference)
| Policy Section | ISO/IEC 27001:2022 | NIST CSF 2.0 | CIS Controls v8 |
| :--- | :--- | :--- | :--- |
| **5.1 Identity Lifecycle** | `A.5.16`, `A.5.18`, `A.6.1`, `A.6.2` | `PR.AA-01`, `PR.AA-04` | `5.1`, `5.3`, `6.1`, `6.2` |
| **5.2 Authentication & MFA** | `A.5.17`, `A.8.5` | `PR.AA-01`, `PR.AA-03` | `5.2`, `6.3`, `6.4`, `6.5` |
| **5.3 Authorization & RBAC** | `A.5.15`, `A.8.3`, `A.8.4` | `PR.AA-05` | `6.8` |
| **5.4 Privileged Access** | `A.8.2` | `PR.AA-05` | `5.4`, `6.7` |
| **5.5 Non-Human Identities** | `A.5.16`, `A.5.17`, `A.8.5` | `PR.AA-01`, `PR.AA-02` | `5.1`, `5.2` |
| **5.6 Remote Access** | `A.5.15`, `A.6.7`, `A.8.20` | `PR.AA-03`, `PR.AA-06` | `6.4` |
| **5.7 Reviews & Logging** | `A.5.18`, `A.8.15`, `A.8.16` | `DE.CM-01`, `PR.AA-05` | `6.2`, `8.2`, `8.5` |
