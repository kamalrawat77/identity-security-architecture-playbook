# Enterprise Identity Security Architecture Playbook
## Fictional SailPoint + Okta enterprise case study

**Portfolio status:** Synthetic reference architecture — not a description of a real client or production environment  
**Version:** 1.0  
**Date:** 24 November 2024  
**Author:** [Kamal Singh Rawat]  
**Purpose:** Demonstrate end-to-end IAM / IGA architecture thinking, design decisions, security controls, migration planning, and operational readiness.

> **Important portfolio note:** All company names, people, application names, volumes, SLAs, and design details in this case study are fictional. Replace or adapt them only with information you are authorized to disclose. Do not copy client configurations, code, diagrams, or confidential operational details.

## Case study at a glance

Northstar Energy Services is a fictional regulated energy-services enterprise with 25,000 workforce identities, 300 applications, a hybrid Microsoft environment, and a mix of cloud and on-premises applications. It is modernizing identity governance while retaining a subset of legacy integrations during transition.

- **HR authoritative source:** Workday
- **IGA platform:** SailPoint Identity Security Cloud (ISC) as the target governance platform
- **Access / SSO platform:** Okta Workforce Identity
- **Directory and endpoint identity:** Active Directory and Microsoft Entra ID
- **Target applications:** 300, classified into Tier 0–3
- **Workforce types:** Employees, contractors, contingent workers, service identities (service identities are governed through a separate control pattern)
- **Primary outcomes:** reliable joiner/mover/leaver processing, governed access, stronger authentication, auditable approvals, reduced standing access, and resilient integrations

## Document set and reading order

| # | Document | Purpose | Primary outputs |
|---|---|---|---|
| 1 | `01-architecture-vision.md` | Establish business context, scope, outcomes, principles, and target state | Vision, scope, success measures, capability map |
| 2 | `02-solution-architecture-hld.md` | Describe the logical architecture and major runtime flows | Context/container diagrams, components, trust boundaries, deployment view |
| 3 | `03-identity-and-integration-design.md` | Specify identity data, lifecycle, correlation, provisioning, and integration contracts | Data model, JML flows, interface patterns, failure handling |
| 4 | `04-architecture-decision-records.md` | Explain the important design choices and trade-offs | Five ADRs with alternatives and consequences |
| 5 | `05-security-nfr-and-migration-pack.md` | Make the architecture secure, measurable, and deliverable | Threat model, NFRs, controls, migration waves, test and rollback plan |

## How to use this as a working portfolio

1. Read the five documents in order. The assumptions and terminology are intentionally shared.
2. Replace the fictional scenario with a second scenario only after you can defend this one end to end.
3. Add your own diagrams in Mermaid, PlantUML, draw.io, or another tool; keep source files in version control.
4. For each major design choice, be ready to explain the rejected alternatives and operational consequences.
5. Add evidence: sample API payloads, synthetic CSV data, test cases, policy examples, and a short recorded walkthrough.
6. Label every item as **implemented**, **validated in a lab**, **designed**, or **proposed**. Do not imply a lab or production implementation that did not occur.

## Shared assumptions and design boundaries

- Workday is authoritative for worker identity and employment status.
- SailPoint ISC is the target identity governance and administration control plane.
- Okta is the workforce authentication, SSO, and application access control plane.
- AD / Entra ID remain directory services and targets for account and group lifecycle actions.
- Applications are onboarded through the appropriate supported connector, API, SCIM, database, or controlled manual fulfillment pattern. Exact connector availability and feature support must be validated for each application.
- The architecture does not assume that every application supports SCIM, real-time provisioning, or automated deprovisioning.
- Privileged access management (PAM), customer identity, and machine identity lifecycle are outside the initial workforce scope; integrations and control boundaries are documented where relevant.
- SailPoint and Okta product capabilities, licensing, connector behavior, and API limits must be confirmed against the selected tenant, subscription, and current vendor documentation before implementation.

## Portfolio quality checklist

- [ ] Every diagram has a title, scope, and legend where needed.
- [ ] Every interface has an owner, direction, authentication method, data classification, retry behavior, and support contact.
- [ ] Every lifecycle event has a source, trigger, target, expected outcome, and failure path.
- [ ] Every security requirement maps to a control and test.
- [ ] Every NFR has a measurable target and measurement method.
- [ ] Every migration wave has entry criteria, exit criteria, reconciliation, and rollback.
- [ ] No real client names, data, secrets, tenant IDs, or proprietary code are included.
