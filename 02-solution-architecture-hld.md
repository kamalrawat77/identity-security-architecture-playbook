# 02 — Solution Architecture and High-Level Design

**Document status:** Sample / working draft  
**Version:** 1.0  
**Depends on:** `01-architecture-vision.md`

## 1. Purpose

This document translates the architecture vision into a logical solution design. It defines the major components, trust boundaries, responsibilities, and high-level runtime flows. It does not replace vendor-specific configuration guides or application-level low-level designs.

## 2. Design summary

| Capability | Primary platform / system | Responsibility |
|---|---|---|
| Worker source | Workday | Worker identity, manager, organization, status, dates |
| Governance control plane | SailPoint ISC | Identity aggregation, lifecycle state, access requests, approvals, certifications, provisioning orchestration |
| Workforce authentication | Okta | Authentication, SSO, MFA policy, application sign-on |
| Directory | AD / Entra ID | Directory accounts, groups, and downstream identity attributes |
| Applications | 300 enterprise apps | Application-specific accounts, roles, entitlements |
| Monitoring | Enterprise SIEM / observability | Centralized security and integration events |
| ITSM | Enterprise ITSM | Incidents, changes, fulfillment exceptions, service ownership |

**Boundary:** ISC is not the authentication provider. Okta is not the enterprise access-governance system of record. The design coordinates their responsibilities without conflating them.

## 3. Logical context diagram

```mermaid
flowchart LR
  subgraph Sources["Authoritative sources"]
    WD[Workday]
    CW[Contingent worker source]
  end

  subgraph Identity["Identity governance domain"]
    ISC[SailPoint ISC]
    CAT[Access catalog / approval policy]
    CERT[Certification campaigns]
    LIFE[Lifecycle processing]
  end

  subgraph Auth["Authentication domain"]
    OKTA[Okta Workforce Identity]
    MFA[MFA / sign-on policy]
  end

  subgraph Targets["Directories and applications"]
    AD[Active Directory]
    ENTRA[Microsoft Entra ID]
    SAAS[Cloud applications]
    ONPREM[On-prem applications]
  end

  subgraph Ops["Operations and assurance"]
    ITSM[ITSM / exception queue]
    SIEM[SIEM / monitoring]
    AUDIT[Audit evidence]
  end

  WD --> ISC
  CW --> ISC
  ISC --> CAT
  ISC --> CERT
  ISC --> LIFE
  LIFE --> AD
  LIFE --> ENTRA
  LIFE --> SAAS
  LIFE --> ONPREM
  ISC <--> OKTA
  OKTA --> MFA
  OKTA --> SAAS
  AD --> ONPREM
  ISC --> ITSM
  OKTA --> SIEM
  ISC --> SIEM
  ISC --> AUDIT
```

## 4. Component responsibilities

### 4.1 Workday and contingent-worker source
- Publish worker identity, employment status, worker type, manager, organization, location, and effective dates.
- Provide stable source identifiers.
- Correct source-data errors; downstream identity platforms must not silently invent authoritative values.
- Send events or expose scheduled extracts / APIs according to the approved integration contract.

### 4.2 SailPoint ISC
- Aggregate authoritative identity attributes and target account / entitlement state.
- Correlate identities to accounts using approved deterministic rules.
- Calculate lifecycle state and apply approved birthright access policies.
- Orchestrate access requests, approvals, certifications, and provisioning where supported.
- Record task outcomes and expose failures for operations.
- Avoid direct authentication-policy ownership.

### 4.3 Okta Workforce Identity
- Authenticate workforce users and provide SSO to integrated applications.
- Apply sign-on and MFA policies based on enterprise security requirements.
- Manage Okta users, groups, application assignments, and sessions according to the approved ownership model.
- Emit relevant authentication and administrative events to central monitoring.
- Consume governed identity / group changes through a validated integration pattern.

### 4.4 AD / Entra ID
- Provide directory accounts, group membership, and directory services to connected applications.
- Enforce directory-side technical controls.
- Remain subject to reconciliation and ownership rules; avoid unmanaged parallel sources of identity truth.

### 4.5 Applications
- Enforce authorization using their own roles / entitlements.
- Expose supported provisioning and aggregation interfaces where possible.
- Provide named business owners and entitlement owners.
- Participate in testing, certification, and incident response.

## 5. Trust boundaries and security zones

```mermaid
flowchart TB
  subgraph TB1["TB-1: HR / source systems"]
    HR[Workday / worker source]
  end
  subgraph TB2["TB-2: SaaS identity services"]
    ISC[SailPoint ISC]
    OKTA[Okta]
  end
  subgraph TB3["TB-3: Enterprise network"]
    VA[Approved connector runtime / secure gateway]
    AD[AD]
    APP[On-prem applications]
  end
  subgraph TB4["TB-4: Cloud and SaaS targets"]
    SAAS[Cloud applications]
    ENTRA[Entra ID]
  end
  subgraph TB5["TB-5: Security operations"]
    SIEM[SIEM]
    ITSM[ITSM]
  end
  HR -->|Authenticated source interface| ISC
  ISC <-->|Approved API / connector| OKTA
  ISC -->|Secure connector path| VA
  VA --> AD
  VA --> APP
  ISC -->|Supported cloud interface| SAAS
  ISC --> ENTRA
  OKTA --> SAAS
  ISC --> SIEM
  OKTA --> SIEM
  ISC --> ITSM
```

**Security requirements at each boundary**
- Use supported, authenticated interfaces and encrypted transport.
- Store secrets in an approved secrets-management mechanism; do not embed credentials in scripts or repositories.
- Apply least-privilege service identities and rotate credentials per enterprise policy.
- Restrict connector network paths to required destinations and ports.
- Log administrative changes and security-relevant outcomes.
- Validate data residency, privacy, and contractual requirements for SaaS services.

## 6. Core runtime flows

### 6.1 Joiner flow — high level

```mermaid
sequenceDiagram
  autonumber
  participant HR as Workday
  participant ISC as SailPoint ISC
  participant AD as AD / Entra
  participant OK as Okta
  participant APP as Governed apps
  participant OPS as ITSM / SIEM

  HR->>ISC: New worker record / effective date
  ISC->>ISC: Validate required attributes and correlate identity
  ISC->>ISC: Calculate lifecycle state and birthright policy
  ISC->>AD: Create / update directory account
  AD-->>ISC: Provisioning result
  ISC->>OK: Governed user / group change (approved pattern)
  OK-->>ISC: Result / reconciliation state
  ISC->>APP: Provision required application access
  APP-->>ISC: Result or failure
  ISC->>OPS: Record outcomes and exceptions
```

### 6.2 Leaver flow — high level

```mermaid
sequenceDiagram
  autonumber
  participant HR as Workday
  participant ISC as SailPoint ISC
  participant OK as Okta
  participant AD as AD / Entra
  participant APP as Applications
  participant OPS as ITSM / SIEM

  HR->>ISC: Validated termination event
  ISC->>ISC: Verify identity, effective time, and policy
  par Disable authentication
    ISC->>OK: Trigger governed disable / assignment removal
    OK-->>ISC: Result
  and Disable directory access
    ISC->>AD: Disable account / remove access groups
    AD-->>ISC: Result
  and Revoke application access
    ISC->>APP: Deprovision connected accounts
    APP-->>ISC: Result or exception
  end
  ISC->>OPS: Emit completion evidence and unresolved exceptions
  OPS->>OPS: Escalate failed Tier 0/1 actions
```

**Important:** Actual ordering and latency depend on the validated event source, connector behavior, target API, and platform execution model. The implementation must define whether Okta session revocation is a separate action and how it is confirmed. A successful account disable does not automatically prove that all existing sessions or downstream tokens are invalidated.

## 7. Deployment view

| Component | Deployment / hosting model | Design consideration |
|---|---|---|
| Workday | Vendor SaaS | API / event delivery, source availability, data quality |
| SailPoint ISC | Vendor SaaS | Tenant configuration, source connectivity, governance operations |
| Okta | Vendor SaaS | Org separation, sign-on policy, admin roles, event export |
| AD | Enterprise-managed | Connector reachability, service accounts, replication |
| Entra ID | Cloud directory | App registration permissions, conditional access ownership |
| On-prem targets | Enterprise network | Connector runtime placement, firewall, high availability |
| SIEM / ITSM | Enterprise services | Event schema, correlation IDs, alert routing |

## 8. Resilience and failure handling

| Failure | Expected behavior | Operational action |
|---|---|---|
| HR source unavailable | Do not infer worker status; retain last valid state and alert on freshness threshold | Source owner incident |
| Required identity attributes missing | Quarantine / reject record from automatic provisioning | HR data-quality ticket |
| Identity correlation collision | Stop automatic account linking | Manual identity-resolution queue |
| Target provisioning failure | Retry only under bounded, idempotent policy | ITSM exception with target owner |
| Okta API / connector unavailable | Queue or retry per supported platform behavior; monitor stale state | Identity operations escalation |
| Partial leaver completion | Continue independent disable actions where safe; escalate every unresolved Tier 0/1 target | High-priority incident |
| Certification overdue | Escalate to manager / application owner and governance lead | Compliance exception |

## 9. Architecture constraints and validation items

- Validate the exact ISC source and target connectors, supported operations, and limitations.
- Validate Okta lifecycle / group integration pattern and source-of-authority behavior.
- Validate API rate limits, pagination, retry semantics, and eventual consistency.
- Validate connector runtime high availability and network reachability.
- Validate how the selected products expose task status, audit events, and correlation identifiers.
- Validate licensing and feature entitlements before committing to capabilities.

## 10. Design review checklist

- [ ] Each component has a clearly bounded responsibility.
- [ ] Source-of-authority is defined for identity attributes, groups, and entitlements.
- [ ] All trust boundaries have authentication, encryption, authorization, and logging controls.
- [ ] Joiner and leaver paths include partial failure handling.
- [ ] Existing sessions, tokens, and downstream credentials are considered in leaver design.
- [ ] Operations has actionable alerts and ownership.
- [ ] Product-specific behavior has been validated, not assumed.
