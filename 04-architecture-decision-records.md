# 04 — Architecture Decision Records

**Document status:** Sample / working draft  
**Version:** 1.0  
**Depends on:** Documents 01–03

> ADRs record decisions and their consequences. These are proposed decisions for the fictional Northstar scenario. A real architecture board must approve them.

## ADR-001 — Select SailPoint ISC as the target IGA control plane

**Status:** Proposed  
**Date:** 2026-11-24  
**Decision owner:** Identity Architecture Board

### Context
Northstar needs a scalable governance platform for identity lifecycle, access requests, certifications, and provisioning across a hybrid application estate. The target state must reduce fragmented governance while allowing a phased transition from legacy integrations.

### Decision
Adopt SailPoint Identity Security Cloud as the target IGA control plane for the in-scope workforce population, subject to capability, licensing, connector, and migration validation.

### Alternatives considered
1. Retain the current legacy IGA platform as the long-term strategic platform.
2. Build custom governance and provisioning orchestration.
3. Adopt ISC as the target and migrate applications in controlled waves.

### Rationale
- A dedicated IGA platform provides a governance control plane rather than distributing approvals and certifications across applications.
- A phased target allows migration by application risk and readiness.
- Custom orchestration would increase long-term maintenance, audit, and control ownership burden.

### Consequences
**Positive**
- Standardized identity governance patterns and central evidence.
- Reusable onboarding and lifecycle patterns.
- Clearer ownership of access policy and certification.

**Negative / risks**
- Migration effort and coexistence complexity.
- Product-specific connector and workflow constraints must be validated.
- Licensing and platform capabilities may constrain scope.

### Validation
- Confirm required lifecycle, certification, request, connector, and API capabilities in the tenant.
- Complete a proof of capability for representative Tier 0, Tier 1, and legacy applications.
- Validate data migration and coexistence approach.

---

## ADR-002 — Use Workday worker ID as the primary identity correlation key

**Status:** Proposed  
**Date:** 2026-11-24  
**Decision owner:** Identity Architecture Board

### Context
Identity duplication and incorrect account linking are high-impact risks. Email and display name are mutable and may be unavailable before hire.

### Decision
Use the immutable enterprise worker identifier (`workerId`) as the primary identity correlation key wherever the target supports it. Define a separately approved stable key for targets that cannot store it. Do not auto-correlate on name alone.

### Alternatives considered
1. Email address as primary key.
2. Name + date of birth as composite key.
3. Worker ID as primary key with controlled application-specific fallbacks.

### Rationale
A stable source identifier minimizes false matches and supports rehire and email-change scenarios. Sensitive personal attributes should not be used as broad matching keys without necessity and privacy approval.

### Consequences
**Positive**
- More reliable matching and auditability.
- Reduced risk of account takeover through false correlation.
- Better support for email changes and preferred-name changes.

**Negative / risks**
- Some applications may not store worker ID.
- Data remediation may be required for existing accounts.
- Fallback matching requires explicit exception governance.

### Validation
- Inventory worker ID availability across targets.
- Measure duplicate / unmatched account population.
- Test rehire, email-change, and duplicate-account cases.

---

## ADR-003 — Separate governance ownership (ISC) from authentication ownership (Okta)

**Status:** Proposed  
**Date:** 2026-11-24  
**Decision owner:** Identity Architecture Board

### Context
Northstar requires centralized access governance and consistent workforce authentication. Overlapping administrative ownership can create drift and unclear accountability.

### Decision
Use ISC for identity governance decisions, access request / approval / certification, and governed lifecycle orchestration. Use Okta for workforce authentication, SSO, and MFA / sign-on policy. Define explicit ownership for attributes, groups, application assignments, and session actions.

### Alternatives considered
1. Make Okta the sole identity lifecycle and governance platform.
2. Make ISC the authentication and SSO platform.
3. Separate governance and authentication responsibilities with controlled integration.

### Rationale
The platforms serve different control objectives. Clear separation avoids treating successful authentication as proof that access is authorized, or treating a governance approval as proof that authentication policy is enforced.

### Consequences
**Positive**
- Clear accountability and reduced policy ambiguity.
- Better separation of access governance from authentication controls.
- Allows each platform to perform its intended role.

**Negative / risks**
- Integration and reconciliation are required.
- Conflicting group / assignment ownership can create drift.
- Termination design must explicitly address sessions and tokens.

### Validation
- Approve source-of-authority matrix.
- Test user disablement, group removal, application assignment removal, and session revocation.
- Reconcile expected ISC state with Okta actual state.

---

## ADR-004 — Use event-driven lifecycle where supported, with scheduled reconciliation

**Status:** Proposed  
**Date:** 2026-11-24  
**Decision owner:** Identity Architecture Board

### Context
Time-sensitive joiner and leaver actions require prompt processing, but not every source or target supports reliable event delivery.

### Decision
Prefer supported event-driven processing for high-priority lifecycle events where the source and target provide reliable, secure mechanisms. Retain scheduled aggregation and reconciliation as a control against missed events and drift. Use scheduled processing where event delivery is unavailable or not operationally reliable.

### Alternatives considered
1. Scheduled batch only.
2. Event-driven only.
3. Hybrid event-driven processing plus scheduled reconciliation.

### Rationale
A hybrid pattern balances responsiveness with completeness. Reconciliation detects missed events, drift, and target-side changes that event delivery alone may not reveal.

### Consequences
**Positive**
- Faster processing for critical events.
- Detection of missed or failed changes.
- Supports heterogeneous application capabilities.

**Negative / risks**
- More complex monitoring and duplicate-event handling.
- Event ordering and replay require design.
- Reconciliation windows must be risk-based.

### Validation
- Test duplicate, delayed, out-of-order, and replayed events.
- Confirm source and target delivery guarantees.
- Define measurable freshness thresholds and escalation rules.

---

## ADR-005 — Tier applications and onboard through reusable integration patterns

**Status:** Proposed  
**Date:** 2026-11-24  
**Decision owner:** Identity Architecture Board

### Context
The application estate contains 300 applications with varied risk, technical capability, and ownership maturity. A single integration approach is not feasible.

### Decision
Classify applications into risk tiers and onboard using approved patterns: supported connector, SCIM, vendor API, database integration, or controlled manual fulfillment. Tier 0 / Tier 1 applications require stronger automation, monitoring, reconciliation, and leaver controls.

### Alternatives considered
1. Require one universal integration protocol.
2. Onboard applications in arbitrary business-priority order.
3. Risk-tiered onboarding with approved patterns and minimum control gates.

### Rationale
Application capability varies. Risk-tiering directs engineering effort to the systems where access failures have the greatest impact while maintaining minimum governance controls for all applications.

### Consequences
**Positive**
- Practical migration across heterogeneous systems.
- Consistent control gates and onboarding artifacts.
- Better focus on critical applications.

**Negative / risks**
- Multiple integration patterns increase support complexity.
- Manual fulfillment creates residual risk and requires compensating controls.
- Application owners must maintain entitlement and interface documentation.

### Validation
- Approve tiering criteria and inventory.
- Pilot each integration pattern.
- Track automation coverage, exception age, and leaver completion by tier.

---

## Decision log summary

| ADR | Decision | Status | Key dependency |
|---|---|---|---|
| ADR-001 | ISC as target IGA control plane | Proposed | Product capability / licensing validation |
| ADR-002 | Worker ID primary correlation key | Proposed | Source and target data quality |
| ADR-003 | ISC governance / Okta authentication separation | Proposed | Ownership matrix and integration |
| ADR-004 | Event-driven where supported + reconciliation | Proposed | Event guarantees and monitoring |
| ADR-005 | Risk-tiered application onboarding | Proposed | Application inventory and owners |
