# 03 — Identity Data and Integration Design

**Document status:** Sample / working draft  
**Version:** 1.0  
**Depends on:** Documents 01 and 02

## 1. Purpose and scope

Define the canonical workforce identity attributes, correlation strategy, lifecycle states, access model, and integration contracts between Workday, SailPoint ISC, Okta, directories, and target applications.

This is a logical design. Exact API endpoints, connector configuration, schema names, and product-specific capabilities must be validated in the selected tenant and application environments.

## 2. Canonical identity model

### 2.1 Core identity record

| Attribute | Example | Source of authority | Required? | Notes |
|---|---|---|---|---|
| `workerId` | `W-104582` | Workday / approved worker source | Yes | Immutable enterprise worker key |
| `workerType` | `EMPLOYEE` | Workday | Yes | EMPLOYEE / CONTRACTOR / CONTINGENT |
| `legalFirstName` | `Avery` | Workday | Yes | Personal data; restrict visibility |
| `legalLastName` | `Morgan` | Workday | Yes | Personal data; restrict visibility |
| `preferredName` | `Avery` | Workday | No | Display name only |
| `workEmail` | `avery.morgan@northstar.example` | Enterprise email service | Conditional | May be unavailable before account creation |
| `managerWorkerId` | `W-100021` | Workday | Conditional | Manager must resolve to valid identity |
| `orgCode` | `OPS-WEST` | Workday | Yes | Drives approved role mapping |
| `locationCode` | `SAN-DIEGO` | Workday | Yes | May drive policy / application needs |
| `employmentStatus` | `ACTIVE` | Workday | Yes | Controlled vocabulary |
| `startDate` | `2027-01-12` | Workday | Conditional | Effective date |
| `endDate` | `null` | Workday | No | Effective termination date |
| `identityStatus` | `ACTIVE` | ISC-calculated | Yes | Derived lifecycle state |
| `sourceLastUpdated` | ISO-8601 timestamp | Workday | Yes | Freshness and reconciliation |

**Data minimization:** Only attributes needed for identity matching, lifecycle, authorization, and operational support should be distributed. Sensitive HR fields must not be copied into identity systems without an approved purpose.

### 2.2 Identity relationship model

```mermaid
erDiagram
  WORKER ||--o{ ACCOUNT : owns
  WORKER ||--o{ ACCESS_ASSIGNMENT : receives
  APPLICATION ||--o{ ACCOUNT : contains
  APPLICATION ||--o{ ENTITLEMENT : defines
  ENTITLEMENT ||--o{ ACCESS_ASSIGNMENT : assigned
  WORKER ||--o{ APPROVAL : requests_or_approves
  WORKER {
    string workerId PK
    string workerType
    string employmentStatus
    string managerWorkerId
    string orgCode
    date startDate
    date endDate
  }
  ACCOUNT {
    string accountId PK
    string applicationId FK
    string nativeIdentity
    string workerId FK
    string accountStatus
  }
  APPLICATION {
    string applicationId PK
    string name
    string riskTier
    string ownerWorkerId
  }
  ENTITLEMENT {
    string entitlementId PK
    string applicationId FK
    string ownerWorkerId
    string riskLevel
  }
  ACCESS_ASSIGNMENT {
    string assignmentId PK
    string workerId FK
    string entitlementId FK
    string assignmentSource
    date effectiveFrom
    date effectiveTo
  }
  APPROVAL {
    string approvalId PK
    string requestId
    string approverWorkerId
    string decision
  }
```

## 3. Identity correlation and account matching

### 3.1 Preferred matching sequence

1. Match using immutable `workerId` when the target account stores it.
2. Where unavailable, use a documented application-specific correlation key that is stable and unique.
3. Use email only as a secondary attribute; email can change, be recycled, or be absent at pre-hire.
4. Never automatically link accounts on display name alone.
5. If multiple accounts match or confidence is insufficient, stop automated correlation and route to identity resolution.

### 3.2 Collision handling

| Condition | Action |
|---|---|
| No account found | Create account if policy and target support it |
| Exactly one deterministic match | Link after validation |
| Multiple matching accounts | Quarantine; no automatic merge |
| Account already linked to another worker | Block; security investigation if unexplained |
| Missing stable identifier | Hold automated provisioning; resolve source data |
| Rehire with old account | Apply rehire policy; verify account ownership and status |

## 4. Lifecycle state model

```mermaid
stateDiagram-v2
  [*] --> PREHIRE
  PREHIRE --> ACTIVE: Effective start / approved activation
  ACTIVE --> LEAVE: Approved leave event
  LEAVE --> ACTIVE: Return from leave
  ACTIVE --> TERMINATING: Validated termination event
  LEAVE --> TERMINATING: Termination during leave
  TERMINATING --> DISABLED: Required disable actions complete
  DISABLED --> ACTIVE: Approved rehire / reactivation
  DISABLED --> [*]: Retention / closure policy
```

**State ownership:** Workday supplies employment facts and effective dates. ISC calculates the governance lifecycle state according to approved policy. A state transition must not be inferred from an email, ticket comment, or manual directory change.

## 5. Joiner / mover / leaver design

### 5.1 Joiner

| Step | Trigger / rule | Action | Evidence |
|---|---|---|---|
| 1 | New valid worker record | Validate mandatory attributes and source freshness | Source record ID and validation result |
| 2 | Unique worker key | Correlate or create identity | Correlation outcome |
| 3 | Future or current start date | Set pre-hire / active state per policy | Lifecycle transition |
| 4 | Approved worker type / org mapping | Calculate birthright access | Policy version and calculated access |
| 5 | Required approvals satisfied | Provision directory and approved applications | Request / task result |
| 6 | Okta account / assignment required | Apply validated Okta integration pattern | Okta change result |
| 7 | Reconciliation | Compare expected and actual state | Variance report |

### 5.2 Mover

- Re-evaluate role / organization-based access when manager, department, location, job code, or worker type changes.
- Distinguish **additive** access from **removal** of obsolete access.
- Apply a defined overlap period only when business-approved; do not allow indefinite accumulation.
- Require application-owner approval for high-risk entitlements.
- Record before / after access state and the policy that drove the change.

### 5.3 Leaver

- Validate the termination event and effective timestamp.
- Disable authentication and revoke relevant sessions according to Okta-supported controls and enterprise policy.
- Disable directory accounts and remove access groups.
- Deprovision connected applications; create urgent exceptions for disconnected or failed targets.
- Preserve records and data according to legal hold and retention policies.
- Confirm final state through aggregation / reconciliation rather than relying only on a successful request submission.

## 6. Access model

### 6.1 Access categories

| Category | Example | Control |
|---|---|---|
| Birthright | Standard collaboration tools | Policy-driven, minimal, periodically validated |
| Role-based | Operations analyst application role | Approved role mapping and owner |
| Requestable | Finance reporting access | Business justification and manager / owner approval |
| Sensitive | Payroll administration | Strong approval, time-bound where feasible, enhanced certification |
| Privileged | Directory administration | PAM / privileged workflow; not ordinary birthright |
| Emergency | Break-glass access | Separate emergency process, alerting, post-use review |

### 6.2 Segregation of duties (illustrative)

| Conflicting entitlement A | Conflicting entitlement B | Risk | Mitigation |
|---|---|---|---|
| Create vendor | Approve vendor payment | Fraud | Block combination or require independent compensating review |
| Grant access | Certify same access | Self-review | Separate requester / approver / certifier where possible |
| Modify payroll | Approve payroll run | Payroll manipulation | SoD policy and monitored exception |

SoD rules must be validated with business process owners and compliance. These examples are illustrative, not a complete control library.

## 7. Integration catalogue

| ID | Producer → Consumer | Purpose | Pattern | Frequency / trigger | Security |
|---|---|---|---|---|---|
| INT-01 | Workday → ISC | Worker identity and lifecycle facts | Supported SaaS source connector / API / approved feed | Event or scheduled, subject to validated capability | OAuth / supported auth, TLS, least privilege |
| INT-02 | ISC ↔ Okta | Governed user and group lifecycle coordination | Supported connector or API integration | Event / task-based, validated per tenant | Scoped API credential / OAuth where supported |
| INT-03 | ISC ↔ AD | Directory account and group lifecycle | Approved connector runtime | Event / scheduled task | Dedicated least-privilege service account |
| INT-04 | ISC ↔ Entra ID | Cloud directory account / group governance | Supported cloud connector / API | Event / scheduled task | App registration with minimal permissions |
| INT-05 | ISC ↔ SaaS applications | Account and entitlement governance | SCIM / vendor API / connector | Per application capability | Per-app service principal / token |
| INT-06 | ISC / Okta → SIEM | Security and administrative events | Log streaming / supported export | Near-real-time where supported | TLS, restricted ingestion identity |
| INT-07 | ISC → ITSM | Failed provisioning / manual fulfillment | Workflow / API / ticket integration | On exception | Service identity, audit trail |

## 8. Interface contract template

Complete this for each production integration.

| Field | Sample — INT-02 ISC ↔ Okta |
|---|---|
| Business purpose | Align governed workforce identity and approved group / app assignment state |
| Data owner | Identity product owner |
| Technical owner | IAM engineering |
| Data classification | Internal; selected personal data |
| Direction | Bidirectional only where explicitly required; otherwise define each flow separately |
| Authentication | Tenant-supported OAuth / API credential pattern with least privilege |
| Encryption | TLS in transit |
| Payload | Stable user key, status, approved groups / assignments, correlation metadata |
| Idempotency | Repeat updates must converge to the same desired state |
| Rate limits | Confirm tenant-specific limits and implement bounded backoff |
| Retry | Retry transient failures only; do not retry authorization / validation failures indefinitely |
| Error queue | Identity operations exception queue |
| Monitoring | Success rate, latency, stale objects, auth failures, rate-limit responses |
| Reconciliation | Scheduled comparison of expected and actual user / group state |
| Retention | Per enterprise log and evidence-retention policy |
| Change control | Versioned contract and approved change record |

## 9. Sample synthetic event payload

This is a vendor-neutral logical event, not a claim about a native Workday, ISC, or Okta payload schema.

```json
{
  "eventId": "evt-2027-00104582-01",
  "eventType": "WORKER_HIRE",
  "eventTimestamp": "2027-01-10T18:42:11Z",
  "effectiveDate": "2027-01-12",
  "sourceSystem": "WORKDAY",
  "worker": {
    "workerId": "W-104582",
    "workerType": "EMPLOYEE",
    "employmentStatus": "ACTIVE",
    "managerWorkerId": "W-100021",
    "orgCode": "OPS-WEST",
    "locationCode": "SAN-DIEGO"
  },
  "correlationId": "corr-7d93c1",
  "schemaVersion": "1.0"
}
```

## 10. Failure and exception matrix

| Error class | Example | Automated response | Human response |
|---|---|---|---|
| Data validation | Missing worker ID | Reject / quarantine; no account creation | HR data owner corrects source |
| Correlation | Duplicate candidate accounts | Stop linking | Identity analyst resolves |
| Authentication | API credential expired | Alert; bounded retry after remediation | Platform owner rotates credential |
| Rate limit | HTTP 429 | Exponential backoff with jitter, bounded attempts | Review throughput / API limit |
| Target validation | Invalid entitlement | Do not retry unchanged request | App owner fixes mapping |
| Partial leaver | One Tier 1 app disable fails | Continue safe independent actions; escalate | Incident commander tracks closure |
| Drift | Target access differs from governed state | Report variance; remediate under policy | App owner validates exception |

## 11. Reconciliation design

- Compare identity source, governed identity, account inventory, and target account / entitlement state.
- Run full and incremental reconciliation according to application risk and platform capability.
- Classify variances: missing account, orphan account, stale attribute, unexpected entitlement, failed disable, duplicate account.
- Prioritize Tier 0 / Tier 1 variances and all leaver-related discrepancies.
- Require owner approval for remediation that could disrupt business operations.
- Track variance age, owner, due date, disposition, and closure evidence.

## 12. Open design questions

1. Which source provides contingent-worker records and end dates?
2. Which stable identifier is present in each target account?
3. Which Okta attributes / groups are mastered by ISC versus Okta administrators?
4. How are Okta sessions, refresh tokens, and downstream application sessions revoked on termination?
5. What are application-specific rate limits and connector limitations?
6. What are the approved retention periods for identity, approval, and audit records?
