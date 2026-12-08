# Access Control & User Lifecycle Policy

* **Document ID:** SEC-POL-001
* **Version:** 1.0
* **Owner:** Information Security Team
* **Applies to:** All employees, contractors, and third-party vendors at FinFlow Systems
* **Review Cycle:** Annual (or after major infrastructure changes)

## 1. Purpose and Scope

This policy defines how FinFlow Systems grants, modifies, reviews, and revokes access to corporate accounts, SaaS tools, endpoints, and production infrastructure. The goal is to prevent unauthorized access and keep audit trails clean for ISO 27001 and SOC 2 compliance.

## 2. Core Principles

* **Least Privilege:** Users only get the minimum permissions needed for their current role. Admin rights are never granted by default.
* **Role-Based Access Control (RBAC):** Access is assigned through predefined role groups (e.g., `Support_L1`, `Backend_Eng`, `Finance_Ops`) rather than individual exceptions whenever possible.
* **SSO and MFA by Default:** All corporate SaaS applications must sit behind the central Identity Provider (Google Workspace / SSO). Phishing-resistant MFA (hardware keys or authenticator apps) is mandatory for every account. SMS-based 2FA is not allowed for corporate systems.
* **Separation of Duties:** No single person can both request and approve privileged access, or initiate and approve financial/production changes on their own.
* **No Shared Accounts:** Every user must have a unique ID tied to their corporate email. Shared credentials are prohibited unless technically unavoidable, in which case they must be stored in the company password manager with audit logging enabled.

## 3. User Lifecycle (Joiner - Mover - Leaver)

### 3.1 Joiner (Onboarding)
1. HR creates an onboarding ticket at least 3 business days before the start date, specifying the user's department, manager, and role.
2. IT/InfoSec provisions the base account set (Google Workspace, Slack, Jira, password manager) and enrolls the company laptop via ABM/MDM with disk encryption (FileVault / BitLocker) enforced.
3. Any access outside the standard role bundle requires written manager approval in the ticket.

### 3.2 Mover (Role Change)
1. When an employee changes teams or roles, HR or the receiving manager submits a role-change ticket.
2. Permissions from the previous role must be revoked within 48 hours of the transition to prevent privilege creep.
3. New role permissions are granted only after the new manager approves them.

### 3.3 Leaver (Offboarding)
* **Voluntary departure:** HR notifies IT/InfoSec at least 24 hours before the last working day. Access is revoked at the end of the final shift.
* **Involuntary termination:** HR notifies IT/InfoSec immediately. All active sessions (Google Workspace, SSO, VPN, GitHub, AWS) must be terminated and passwords rotated within **1 hour** of notification.
* **Post-offboarding:** Corporate email is suspended (not deleted immediately) to preserve audit logs, mail forwarding is set up only if approved by Legal/HR, and the company device is locked or wiped via MDM if not returned on time.

## 4. Privileged Access

* Production, cloud console (AWS/GCP), and IAM admin access must use separate privileged accounts or Just-in-Time (JIT) elevation where supported.
* Temporary elevated access expires automatically after the approved window (maximum 24 hours for incident response, 7 days for planned maintenance).
* All privileged actions must be logged and forwarded to the SIEM.

## 5. Access Reviews

* **Quarterly:** InfoSec runs a full review of privileged accounts (production, cloud admins, finance tools, SSO admins).
* **Semi-annually:** Department managers review standard SaaS access for their direct reports.
* Managers have 5 business days to confirm or revoke listed permissions. Unconfirmed privileged access is suspended after the deadline.
* Completed review sheets and revocation tickets are archived as audit evidence.

## 6. Exceptions

Any deviation from this policy requires a written risk exception ticket approved by the Head of Information Security. Exceptions must include a business justification, compensating controls, and an expiration date (maximum 90 days).

## 7. Compliance Mapping & Related Runbooks

* **ISO 27001:2022:** A.5.15 (Access control), A.5.16 (Identity management), A.5.17 (Authentication information), A.5.18 (Access rights), A.8.2 (Privileged access rights).
* **Operational Runbooks:** Step-by-step technical checklists for macOS MDM onboarding and Google Workspace offboarding are maintained in the [it-helpdesk-lab](https://github.com/Korbren/it-helpdesk-lab) repository.
