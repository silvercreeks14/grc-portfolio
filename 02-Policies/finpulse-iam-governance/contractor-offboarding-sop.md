# Standard Operating Procedure: Contractor Access Offboarding

**Document ID:** SOP-IAM-004  
**Parent Policy:** POL-SEC-002 (Identity & Access Management Policy)  
**Target SLA:** ≤ 4 Hours from Termination Trigger (Immediate for Involuntary)  
**Primary Roles:** Human Resources / Vendor Management, IT Operations, Security Operations  

---

## 1. Objective
Ensure timely, complete, and auditable revocation of all logical and remote access when a third-party contractor concludes an engagement with FinPulse, directly remediating Audit Finding `F-01`.

## 2. Prerequisites & Triggers
* **Trigger Event:** HR or Vendor Management submits an *Offboarding Request Ticket* in the ITSM portal at least 24 hours prior to scheduled contract end, or immediately upon notice of early termination.
* **Required Inputs:** Contractor full name, corporate email, manager/sponsor name, termination timestamp, and termination classification (`Standard` vs. `Urgent/Involuntary`).

---

## 3. Step-by-Step Execution Procedure

### Phase 1: Identity Provider & Remote Access (SLA: Within 1 Hour)
1. **Suspend SSO Account:** Navigate to the Identity Provider (IdP) admin console, locate the contractor profile, and select **Suspend User** (do not immediately delete so audit logs remain intact).
2. **Revoke Active Sessions & Tokens:** Click **Clear Active Sessions** and revoke all OAuth tokens and MFA hardware/app bindings.
3. **Disable VPN Access:** Remove the user from the `VPN-Contractors` security group and verify active VPN tunnel termination on the gateway.

### Phase 2: Production & Application Access (SLA: Within 4 Hours)
4. **Revoke Cloud & Admin Portals:** Remove IAM roles/permissions in AWS and disable accounts in the FinPulse Administrative Web Portal.
5. **Rotate Shared Secrets (If Applicable):** If the contractor had access to shared API keys, database credentials, or deployment secrets, trigger immediate credential rotation via the secrets manager.
6. **Forward/Archive Data:** Transfer ownership of shared cloud drives or code repositories to the contractor's FinPulse sponsor.

### Phase 3: Audit Evidence & Closure (SLA: Within 24 Hours)
7. **Capture Verification Artifacts:** Attach timestamped screenshots or exported JSON audit logs showing `Status: Disabled/Suspended` across the IdP, VPN, and Admin Portal directly to the ITSM offboarding ticket.
8. **Dual Sign-Off:** IT Operations marks the technical checklist complete, and a Security Analyst verifies log termination before closing the ticket.

---

## 4. Audit Verification Checklist (Attach to ITSM Ticket)

| Step | Control Activity | System / Tool | Completed By | Timestamp (UTC) | Evidence Attached? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | IdP account suspended & active sessions cleared | Okta / Entra ID | | | [ ] Yes |
| 2 | VPN access revoked & active sessions dropped | Corporate VPN | | | [ ] Yes |
| 3 | Administrative web portal & cloud IAM disabled | FinPulse Admin / AWS | | | [ ] Yes |
| 4 | API keys / secrets rotated (if applicable) | Secrets Manager | | | [ ] Yes / N/A |
| 5 | Final audit log verification & ticket closure | ITSM Portal | | | [ ] Yes |
