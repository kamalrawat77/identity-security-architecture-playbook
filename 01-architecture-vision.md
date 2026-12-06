# 01 — Enterprise Identity Architecture Vision

**Document status:** Sample / working draft  
**Version:** 1.0  
**Owner:** Enterprise Identity Architect  
**Reviewers:** Security Architecture, HR Technology, Infrastructure, Application Owners, Risk & Compliance  
**Classification:** Portfolio sample — fictional data only

## 1. Executive summary

Northstar Energy Services is modernizing workforce identity governance and access management across 25,000 workers and approximately 300 applications. The current environment has inconsistent identity lifecycle controls, fragmented application onboarding, manual access fulfillment, and uneven evidence collection.

The target architecture uses **Workday as the authoritative worker source**, **SailPoint Identity Security Cloud (ISC) for identity governance and lifecycle orchestration**, **Okta Workforce Identity for authentication and SSO**, and **AD / Entra ID as directory targets**. Application provisioning is selected according to each application's supported integration pattern and risk tier.

The intended result is a governed identity lifecycle with traceable decisions, consistent access policy, reliable deprovisioning, stronger authentication, and measurable operational control.

## 2. Business context and problem statement

### Current-state observations (fictional baseline)

| Observation | Business / security impact |
|---|---|
| Worker data is distributed across HR, directories, and application-specific stores | Conflicting identity attributes and duplicate accounts |
| Access requests and approvals differ by application | Inconsistent authorization and weak evidence |
| Termination processing depends on multiple queues and manual follow-up | Risk of residual access after worker exit |
| Application onboarding is not standardized | Long delivery lead time and inconsistent controls |
| Access reviews are not uniformly scoped or evidenced | Audit effort and incomplete governance coverage |
| Authentication policies vary across applications | Uneven MFA and session-control posture |

These observations are scenario assumptions for the portfolio. A real engagement would validate them through discovery, interviews, log analysis, application inventory, and control testing.

## 3. Business objectives

1. Establish a single governed workforce identity lifecycle.
2. Reduce the time between an authoritative HR event and required access action.
3. Apply consistent access request, approval, certification, and revocation controls.
4. Standardize workforce SSO and authentication policy through Okta where supported.
5. Improve audit evidence quality and traceability.
6. Introduce reusable application onboarding patterns.
7. Improve operational resilience through reconciliation, exception queues, and measurable service levels.

## 4. Scope

### In scope — initial release

- Employees and contractors with a valid HR / contingent-worker record.
- Joiner, mover, leave-of-absence, rehire, and leaver lifecycle events.
- Identity correlation and account aggregation for in-scope applications.
- Access requests, approval routing, birthright access, and periodic access reviews.
- Provisioning and deprovisioning to AD / Entra ID and selected applications.
- Okta workforce SSO, MFA policy integration, group assignment, and session-control design.
- Operational monitoring, exception management, audit evidence, and reconciliation.

### Out of scope — initial release

- Customer identity and external consumer IAM.
- Full PAM replacement or vault onboarding.
- Complete machine identity governance.
- Replacement of Workday or enterprise directory platforms.
- Automated provisioning for applications that lack a supported or sufficiently secure interface.
- Authorization redesign inside every application. Application owners remain accountable for application entitlements and enforcement.

## 5. Stakeholders and accountability

| Stakeholder | Primary accountability |
|---|---|
| CIO / Technology leadership | Funding, strategic direction, risk acceptance |
| CISO / Security leadership | Security policy, control objectives, risk oversight |
| HR Technology | Workday data quality and employment event correctness |
| Identity product owner | Product backlog, service outcomes, operating model |
| Identity architecture | Target architecture, standards, design decisions, exceptions |
| IAM engineering | Configuration, integrations, automation, testing |
| Application owners | Entitlement definitions, approval decisions, app-side enforcement |
| Service operations | Monitoring, incident response, reconciliation, support |
| Internal audit / compliance | Independent control assessment and evidence expectations |

## 6. Architecture principles

1. **Authoritative-source first:** HR worker attributes originate from Workday or an explicitly approved contingent-worker source.
2. **Least privilege:** Birthright access is narrow; elevated access requires explicit justification and approval.
3. **Governance and authentication are distinct:** ISC governs identity and access decisions; Okta provides workforce authentication and SSO.
4. **Policy before automation:** No automated grant is implemented without a documented entitlement owner, approval rule, and revocation path.
5. **Fail visibly:** Integration failures create observable exceptions; silent drops are unacceptable.
6. **Idempotent operations:** Replaying the same event must not create duplicate identities or unintended access.
7. **Risk-tiered onboarding:** Higher-risk applications receive stronger approval, testing, monitoring, and review controls.
8. **Evidence by design:** Decisions, approvals, provisioning results, and exceptions are retained according to enterprise policy.
9. **Open integration contracts:** Prefer supported APIs and standards-based patterns where practical; avoid fragile screen automation.
10. **Human accountability:** Automation can recommend and execute approved actions, but accountable owners retain risk and access approval authority.

## 7. Target-state capability map

```mermaid
flowchart TB
  HR[Workday HR] --> ID[Identity data and lifecycle]
  CW[Contingent worker source] --> ID
  ID --> GOV[SailPoint ISC]
  GOV --> REQ[Access requests and approvals]
  GOV --> REV[Access certifications]
  GOV --> LIFE[JML lifecycle orchestration]
  GOV --> DIR[AD / Entra ID]
  GOV --> APP[Governed applications]
  GOV <--> OKTA[Okta Workforce Identity]
  OKTA --> SSO[SSO and MFA]
  OKTA --> SAAS[Workforce SaaS applications]
  DIR --> LEGACY[Legacy / on-prem apps]
  GOV --> EVID[Audit evidence and reporting]
  OKTA --> LOG[Security logs / SIEM]
  GOV --> LOG
```

**Interpretation:** ISC is the governance and lifecycle control plane. Okta is the workforce identity provider and SSO control plane. They exchange identity and group / assignment information only through explicitly designed, supported interfaces. Neither platform is assumed to replace the other.

## 8. Success measures and proposed targets

Targets below are **proposed service objectives**, not measured results. Baselines must be established during discovery and targets agreed with service owners.

| Measure | Proposed target | Measurement |
|---|---:|---|
| Standard employee joiner access ready | 95% by agreed start-of-day window | HR event timestamp to required access completion |
| Leaver disablement for connected Tier 0/1 accounts | 99% within 15 minutes of validated termination event | Event-to-disable timestamps |
| Connected application reconciliation | 98% of scheduled runs complete without unresolved critical variance | Reconciliation job results |
| Access review completion | 100% of campaigns closed by approved due date or escalated | Campaign evidence |
| Critical integration monitoring | 99.9% monthly availability objective | Monitoring platform |
| High-severity identity incidents | Downward trend quarter over quarter | Incident management records |
| Evidence retrieval | Standard control evidence retrievable within 1 business day | Audit evidence exercise |

## 9. Key risks, assumptions, and dependencies

| Type | Item | Response |
|---|---|---|
| Assumption | Workday worker records are sufficiently complete and timely | Profile data quality; define reject / quarantine rules |
| Dependency | HR event delivery and API availability | Confirm interface, latency, rate limits, support ownership |
| Risk | Legacy applications cannot automate deprovisioning | Use compensating controls and owner attestation |
| Risk | Identity matching produces false links | Conservative correlation, collision queue, dual validation |
| Risk | Application entitlement owners are unavailable | Establish ownership before onboarding |
| Dependency | Okta / ISC licensing and connector capabilities | Validate with vendor and tenant-specific documentation |
| Risk | Scope expands before patterns are stable | Use application tiers and architecture intake gates |

## 10. Roadmap overview

- **Phase 0 — Discover and baseline:** inventory, source profiling, application tiering, control gaps, ownership.
- **Phase 1 — Foundation:** identity model, source integration, ISC configuration, Okta integration pattern, monitoring.
- **Phase 2 — Core lifecycle:** employee JML, directory targets, first Tier 0/1 applications.
- **Phase 3 — Governance:** request catalog, approval model, certifications, SoD controls, evidence.
- **Phase 4 — Scale:** remaining application waves, exception automation, metrics, optimization.

## 11. Architecture acceptance criteria

The vision is ready for detailed design when:
- Scope, owners, and authoritative sources are approved.
- Application inventory and risk-tiering approach are agreed.
- Identity matching rules and lifecycle event definitions have named owners.
- Security, privacy, retention, and audit requirements are documented.
- Proposed success measures have agreed baselines and owners.
- Major risks and unresolved decisions are recorded in the architecture decision log.

## 12. Open questions

1. Is Workday the authoritative source for every worker population, or is a separate contingent-worker source required?
2. Which applications require sub-15-minute leaver disablement?
3. Which system is authoritative for each entitlement and group?
4. What is the enterprise evidence-retention schedule?
5. Which Okta-to-ISC integration pattern is supported and preferred for the selected tenant and licensing?
