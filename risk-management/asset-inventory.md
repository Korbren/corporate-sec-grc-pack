# Corporate Asset Inventory

* **Document ID:** SEC-REG-001
* **Company:** FinFlow Systems (Simulated, ~120 staff)
* **Owner:** Information Security & IT Operations
* **Review Cycle:** Quarterly

## Data Classification Levels

* **Confidential:** Customer PII, payment/financial data, production credentials, source code, legal contracts.
* **Internal:** Employee directories, internal runbooks, Jira tickets, Slack discussions.
* **Public:** Marketing website, public documentation, job postings.

## Core Asset Register

| Asset ID | Asset Name | Category | Owner | Data Classification | Criticality | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AST-001 | Google Workspace (IdP / Mail / Drive) | SaaS / Identity | IT Ops | Confidential | Critical | Primary SSO provider and corporate email |
| AST-002 | AWS Production Account | Cloud Infra | DevOps / SRE | Confidential | Critical | Hosts payment APIs and customer databases |
| AST-003 | GitHub Organization | SaaS / Dev | Engineering | Confidential | High | Private application source code and CI/CD |
| AST-004 | Corporate Laptops (macOS / Windows) | Endpoints | IT Ops | Confidential | High | Managed via ABM/MDM, disk encryption required |
| AST-005 | Slack Enterprise | SaaS / Comms | IT Ops | Internal | Medium | Day-to-day comms and incident channels |
| AST-006 | Jira & Confluence | SaaS / Ops | Engineering | Internal | Medium | Access approval tickets, runbooks, architecture docs |
| AST-007 | 1Password Business | SaaS / Security | InfoSec | Confidential | Critical | Shared service accounts and break-glass credentials |
| AST-008 | Wazuh SIEM / Log Storage | Security Tool | InfoSec | Confidential | High | Centralized auth, endpoint, and cloud audit logs |
| AST-009 | Stripe / Banking Portals | SaaS / Finance | Finance | Confidential | Critical | Corporate treasury and vendor payouts |
| AST-010 | HRIS (BambooHR) | SaaS / HR | People Ops | Confidential | High | Employee PII, onboarding/offboarding triggers |
