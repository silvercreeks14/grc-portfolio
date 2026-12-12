# FinPulse: Identity & Access Management (IAM) Governance

## Scenario Overview
Following the internal security assessment in Module 01 (`F-01: Access Control`), **FinPulse** discovered orphaned VPN accounts belonging to three former contractors and unenforced Multi-Factor Authentication (MFA) on its administrative web portal. To achieve **ISO/IEC 27001:2022** certification and align with **NIST CSF 2.0** and **CIS Controls v8**, FinPulse must transition from ad-hoc IT account management to formal, auditable identity governance.

## Objectives
1. **Policy-to-Procedure Separation:** Establish a clear governance hierarchy separating high-level, executive-approved policy rules (*what* is required) from operational runbooks (*how* teams execute and verify compliance).
2. **Enforceable Access Standards:** Mandate phishing-resistant MFA, least privilege, and strict identity lifecycle SLAs across employees and third-party contractors.
3. **Closed-Loop Offboarding:** Eliminate orphaned accounts by tying HR contract termination triggers directly to IT/Security revocation workflows and verifiable audit logs.

## Deliverables
- [`access-control-policy.md`](./access-control-policy.md) — Executive-approved IAM policy defining authentication, authorization, and access review standards.
- [`contractor-offboarding-sop.md`](./contractor-offboarding-sop.md) — Step-by-step Standard Operating Procedure (SOP) and audit checklist for revoking contractor access within 4 hours of termination.

## Key Takeaways & Skills Demonstrated
- **Governance Hierarchy Design:** Distinguishing normative policy statements (`MUST`/`SHALL`) from step-by-step operational procedures so policies remain stable while technical tools evolve.
- **Multi-Framework Control Operationalization:** Translating abstract requirements from **ISO/IEC 27001:2022** (`A.5.15`, `A.5.16`, `A.5.18`, `A.8.5`), **NIST CSF 2.0** (`PR.AA-01`, `PR.AA-03`, `PR.AA-05`), and **CIS Controls v8** (`Safeguards 5.2, 5.3, 6.3, 6.5`) into measurable SLAs.
- **Audit-Ready Evidence Engineering:** Embedding ticket IDs, timestamps, and dual-sign-off fields directly into operational SOPs so every offboarding event produces self-contained audit evidence.
