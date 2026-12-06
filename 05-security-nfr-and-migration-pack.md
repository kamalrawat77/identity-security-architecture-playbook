# 05 — Security, Non-Functional Requirements, and Migration Pack

**Document status:** Sample / working draft  
**Version:** 1.0  
**Depends on:** Documents 01–04

## 1. Purpose

Define the security architecture controls, measurable non-functional requirements (NFRs), migration waves, test strategy, cutover gates, and rollback approach required to move from design to controlled delivery.

## 2. Threat model

### 2.1 Assets to protect

- Workforce identity records and sensitive attributes.
- Authentication credentials, API secrets, certificates, and service identities.
- Access requests, approvals, certifications, and entitlement assignments.
- Directory accounts, Okta users / groups / assignments, and application accounts.
- Lifecycle event integrity and audit evidence.
- Connector runtimes, integration pipelines, and administrative interfaces.

### 2.2 Threat scenarios and controls

| Threat | Example attack / failure | Preventive controls | Detective / response controls |
|---|---|---|---|
| False identity correlation | Attacker or bad data links an account to the wrong worker | Immutable key, deterministic matching, collision quarantine | Correlation exception alerts, audit review |
| Unauthorized privilege grant | Excessive entitlement approved or mapped | Least privilege, owner approval, SoD, privileged workflow | Certification, entitlement-change monitoring |
| Stale leaver access | Termination event missed or target action fails | Event validation, independent disable paths, bounded processing | Reconciliation, urgent Tier 0/1 alert, incident |
| API credential compromise | Integration secret exposed | Vaulted secrets, scoped permissions, rotation, no repo secrets | Secret-use monitoring, revocation and rotation |
| Malicious admin change | Unauthorized policy / connector modification | Role separation, MFA, privileged admin roles, change control | Admin event export, alerting, periodic review |
| Integration tampering | Event altered, replayed, or duplicated | Authenticated transport, integrity checks, idempotency, event IDs | Duplicate / anomaly detection, replay investigation |
| Data overexposure | Excess HR attributes replicated unnecessarily | Data minimization, field-level access, purpose limitation | Data-access logging, privacy review |
| Service outage | SaaS or connector runtime unavailable | Resilience design, recovery procedures, support contracts | Availability monitoring, incident and backlog tracking |

### 2.3 Security architecture control flow

```mermaid
flowchart LR
  SRC[Trusted HR event] --> VAL[Schema / source validation]
  VAL --> CORR[Deterministic identity correlation]
  CORR --> POL[Lifecycle and access policy]
  POL --> APPROVE{Approval required?}
  APPROVE -->|Yes| HUMAN[Authorized approver]
  APPROVE -->|No| EXEC[Approved birthright action]
  HUMAN -->|Approved| EXEC
  HUMAN -->|Rejected| DENY[No grant / close request]
  EXEC --> TARGET[Directory / Okta / application]
  TARGET --> VERIFY[Aggregation and reconciliation]
  VERIFY --> EVID[Evidence and audit trail]
  VERIFY --> EXC[Exception queue / incident]
```

## 3. Security requirements

| ID | Requirement | Design response | Verification evidence |
|---|---|---|---|
| SEC-01 | All integrations use authenticated and encrypted channels | Supported TLS interfaces; approved auth; scoped identities | Configuration review and transport test |
| SEC-02 | Integration identities follow least privilege | Separate identities by integration / environment where practical | Permission export and access review |
| SEC-03 | Secrets are not stored in source code | Approved secrets manager; no secrets in Git | Secret scan and deployment review |
| SEC-04 | Administrative access is strongly protected | MFA, role separation, controlled admin groups | Admin-role review and sign-on test |
| SEC-05 | High-risk access requires accountable approval | Entitlement owner and risk-based approval policy | Negative / positive approval tests |
| SEC-06 | Leaver access is removed within agreed target | Independent target actions plus reconciliation | Timed end-to-end leaver test |
| SEC-07 | Identity correlation collisions stop automation | Collision quarantine and manual resolution | Duplicate-account test |
| SEC-08 | Relevant events are centrally monitored | ISC / Okta / connector event export to SIEM | SIEM event validation |
| SEC-09 | Personal data is minimized | Attribute allowlist and data classification | Schema / data-flow review |
| SEC-10 | Changes are traceable | Versioned config, peer review, change approvals | Git / ITSM audit evidence |

## 4. Non-functional requirements

Targets are proposed starting points. Confirm with service owners, vendors, application owners, and business stakeholders before baselining.

| ID | NFR | Proposed target | Measurement / acceptance |
|---|---|---|---|
| NFR-01 | Critical leaver processing | 99% of connected Tier 0/1 disable actions within 15 minutes of validated event receipt | Timed test and production telemetry |
| NFR-02 | Joiner readiness | 95% of standard joiners have required baseline access by agreed start-of-day | HR event to target-state report |
| NFR-03 | Governance availability | 99.9% monthly service objective for critical identity governance workflows, subject to vendor SLA | Availability reports |
| NFR-04 | Event processing reliability | 99.5% of valid events processed without manual correction | Event ledger / exception reporting |
| NFR-05 | Reconciliation completeness | 98% of scheduled reconciliations complete within defined window | Job metrics |
| NFR-06 | Audit evidence retrieval | Evidence package available within 1 business day | Timed audit exercise |
| NFR-07 | Integration recovery | Critical integration restored or operating in approved degraded mode within 4 hours | Recovery exercise |
| NFR-08 | Data freshness | Critical worker attributes no more than 30 minutes stale during supported operating window | Source timestamp monitoring |
| NFR-09 | Scalability | Support 25,000 identities and 300 applications with agreed peak event volume | Load / capacity test and vendor validation |
| NFR-10 | Maintainability | All production integrations have owner, runbook, alert, and support path | Operational readiness review |

**NFR caveat:** Availability and processing targets are architecture objectives, not guaranteed vendor commitments. Product SLAs, API limits, connector schedules, and application behavior must be included in final service-level agreements.

## 5. Application risk tiers

| Tier | Example | Minimum onboarding controls |
|---|---|---|
| Tier 0 | Directory admin, security control plane, critical infrastructure access | Automated disable, strong approval, enhanced monitoring, frequent reconciliation, tested recovery |
| Tier 1 | Payroll, finance, HR, production operations | Automated lifecycle where feasible, owner approval, timely leaver target, periodic certification |
| Tier 2 | Standard business SaaS | Governed request / approval, supported provisioning, scheduled reconciliation |
| Tier 3 | Low-risk or limited-use applications | Documented owner, controlled fulfillment, periodic inventory / access validation |

Tier assignment must consider business impact, data sensitivity, privilege, regulatory scope, and operational criticality—not just application name.

## 6. Migration strategy

### 6.1 Migration principles

- Migrate by application readiness and risk, not by connector convenience alone.
- Avoid simultaneous changes to identity correlation, role model, authentication, and provisioning for the same application unless explicitly tested.
- Maintain a clear source-of-authority during coexistence.
- Reconcile before, during, and after cutover.
- Do not decommission the legacy control path until evidence proves the new path is complete and stable.
- Use reversible cutover steps where technically possible.

### 6.2 Proposed waves

| Wave | Scope | Entry criteria | Exit criteria |
|---|---|---|---|
| 0 — Foundation | Identity model, source integration, ISC / Okta integration pattern, monitoring | Architecture and security approval | Identity quality, connectivity, event and audit tests pass |
| 1 — Directory / pilot | AD / Entra and 5–10 representative apps | Owners assigned; test accounts; rollback defined | JML, request, certification, reconciliation pass |
| 2 — Critical apps | Remaining Tier 0 / Tier 1 apps | Wave 1 stable; risk controls approved | Leaver and privilege tests pass; operational sign-off |
| 3 — Business apps | Tier 2 applications in business-aligned batches | Standard pattern and onboarding pack proven | Application owner acceptance and reconciliation pass |
| 4 — Long-tail / manual | Tier 3 and unsupported applications | Compensating controls approved | Owner attestation, exception SLA, inventory evidence |

### 6.3 Migration flow

```mermaid
flowchart TD
  INV[Inventory and classify application] --> OWN[Confirm owner and entitlement model]
  OWN --> PAT[Select approved integration pattern]
  PAT --> DESIGN[Complete interface and security design]
  DESIGN --> BUILD[Configure / develop integration]
  BUILD --> TEST[Functional, negative, security, and failure tests]
  TEST --> GATE{Exit criteria met?}
  GATE -->|No| FIX[Remediate and retest]
  FIX --> TEST
  GATE -->|Yes| CUT[Controlled cutover]
  CUT --> RECON[Reconcile source, ISC, Okta, and target]
  RECON --> STABLE{Stable for agreed period?}
  STABLE -->|No| ROLL[Rollback / restore prior control path]
  STABLE -->|Yes| CLOSE[Owner acceptance and legacy retirement approval]
```

## 7. Test strategy

### 7.1 Test categories

- **Data tests:** required fields, invalid values, stale source, duplicate worker IDs.
- **Correlation tests:** new hire, rehire, email change, duplicate accounts, conflicting links.
- **Lifecycle tests:** future-dated hire, same-day hire, mover, leave, return, termination.
- **Governance tests:** request, approval, rejection, delegation, certification, revocation.
- **Integration tests:** authentication failure, permission failure, timeout, rate limit, malformed payload.
- **Security tests:** least privilege, admin access, secret handling, unauthorized grant, audit events.
- **Resilience tests:** duplicate event, delayed event, replay, target outage, partial leaver failure.
- **Reconciliation tests:** orphan account, unexpected entitlement, stale group, failed disable.
- **Performance tests:** peak event load, bulk aggregation, campaign execution, API throttling.

### 7.2 Critical acceptance scenarios

| Test ID | Scenario | Expected result |
|---|---|---|
| T-001 | Valid employee hire | One identity; approved birthright access only |
| T-002 | Hire missing worker ID | Quarantine; no account provisioning |
| T-003 | Duplicate account candidates | Correlation blocked; manual review created |
| T-004 | Department / manager change | Access recalculated; obsolete access removed under policy |
| T-005 | Termination event | Okta / directory / connected app actions initiated and verified |
| T-006 | Tier 1 target unavailable during leaver | Other safe actions continue; urgent exception escalated |
| T-007 | Request for sensitive entitlement | Approval required; no grant before approval |
| T-008 | Conflicting SoD entitlements | Block or route to approved exception process |
| T-009 | Duplicate event replay | No duplicate identity or duplicate grant |
| T-010 | Target-side manual entitlement change | Reconciliation detects drift and routes for disposition |

## 8. Cutover and rollback

### 8.1 Cutover checklist
- [ ] Approved change record and business owner sign-off.
- [ ] Final source and target data snapshots captured.
- [ ] Existing provisioning path and ownership documented.
- [ ] New integration enabled in controlled scope.
- [ ] Smoke tests pass for create, update, disable, and reconciliation.
- [ ] Monitoring and alert routing are active.
- [ ] Operations runbook and escalation contacts are published.
- [ ] Rollback trigger and decision authority are confirmed.

### 8.2 Rollback triggers
- Unintended privilege grant or mass access removal.
- Identity correlation error above approved threshold.
- Critical leaver disablement failure beyond tolerance.
- Data corruption, duplicate account creation, or uncontrolled event replay.
- Integration instability that prevents reliable reconciliation.
- Security incident or material control failure.

### 8.3 Rollback approach
1. Stop new automated writes for the affected application or integration.
2. Preserve event, request, approval, and target-state evidence.
3. Restore the previously approved fulfillment path if it remains safe.
4. Reconcile actual target access against the last known-good snapshot.
5. Remediate unintended grants or removals with application-owner approval.
6. Re-test in non-production and obtain architecture / security approval before re-enabling.

Rollback must not blindly restore terminated access or re-enable accounts that should remain disabled. Leaver and security controls take precedence over restoring a prior technical state.

## 9. Operational readiness

Every onboarded application must have:
- Named business owner, technical owner, and entitlement owner.
- Integration contract and data classification.
- Monitoring dashboard and actionable alert thresholds.
- Runbook for normal operation, credential rotation, failure, and reconciliation.
- Incident severity and escalation path.
- Reconciliation schedule and variance disposition process.
- Recovery and rollback procedure.
- Evidence-retention and audit retrieval process.

## 10. Architecture sign-off

| Role | Approval focus | Name / date |
|---|---|---|
| Identity Architecture | End-to-end design and standards | [TBD] |
| Security Architecture | Threat model and controls | [TBD] |
| HR Technology | Source data and lifecycle events | [TBD] |
| Okta platform owner | Authentication and integration design | [TBD] |
| SailPoint platform owner | Governance and provisioning design | [TBD] |
| Application owner | Entitlements, testing, operations | [TBD] |
| Service operations | Monitoring, support, recovery | [TBD] |

## 11. Remaining validation items

- Confirm current product capabilities, licensing, connector support, API limits, and service SLAs.
- Confirm exact Okta session revocation and token invalidation behavior for each application.
- Confirm HR event delivery guarantees and source-data quality.
- Agree final NFR targets and operational support hours.
- Validate data retention, privacy, and regulatory obligations with enterprise stakeholders.
