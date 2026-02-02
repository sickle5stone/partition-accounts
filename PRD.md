# Treasury Partitions - Product Requirements Document

## Executive Summary

**Product Name**: Treasury Partitions
**Target Buyer**: Large Enterprise CFOs / Corporate Treasurers (Fortune 500)
**Positioning**: Net-new capability for Blockchain Deposit Accounts
**Timeline**: Exploratory phase - POC required

### The Problem
Large enterprises manage cash across dozens (sometimes hundreds) of bank accounts to achieve purpose-based segregation, entity separation, and project tracking. This creates:
- **Operational overhead**: Managing multiple banking relationships and accounts
- **Poor cash visibility**: Fragmented view of liquidity across purposes
- **Manual reconciliation**: Matching incoming payments to intended purposes
- **Weak policy enforcement**: Difficult to ensure funds are used as designated

### The Solution
**Treasury Partitions** - A single HEADER account (Blockchain Deposit Account) with unlimited logical partitions, each with its own unique account number, purpose designation, and policy controls. Funds never leave the HEADER; partitions represent **HOLDS** that segment the master balance.

> "The control and visibility of 50 separate accounts, without the operational overhead of 50 banking relationships."

---

## Target Persona

### Primary: Enterprise CFO (Large Manufacturing Corp)
- Manages treasury for $10B+ revenue company
- 15+ entities across regions
- Currently juggles 80+ bank accounts globally
- Pain: "I can't see my real-time cash position by purpose"
- Values: Precision, control, audit trails, operational efficiency

### Secondary: Corporate Treasurer
- Executes on CFO's cash management strategy
- Needs day-to-day visibility and controls
- Pain: "Reconciling incoming payments to projects is manual hell"

---

## Core Concepts

### HEADER Account
- The actual Blockchain Deposit Account held with the Banking Partner
- Single source of truth for all funds
- All transactions ultimately settle here

### Treasury Partition
- Logical sub-account with **unique account number**
- Does NOT hold funds - represents a HOLD on HEADER balance
- Fully configurable: purpose, capabilities, expiry, policies

### HOLD Mechanism
- When a partition is "funded," a HOLD is placed on the HEADER
- This segments/earmarks a portion of the HEADER balance
- Partitions show their "available balance" = their HOLD amount

---

## Functional Requirements

### F1: Partition Lifecycle Management

| Feature | Description | Priority |
|---------|-------------|----------|
| F1.1 Create Partition | Self-service creation via Treasury Console | P0 |
| F1.2 Unique Account Number | System-generated account number per partition | P0 |
| F1.3 Partition Configuration | Set purpose, capabilities, policies at creation | P0 |
| F1.4 Modify Partition | Update configuration (with audit trail) | P1 |
| F1.5 Archive Partition | Soft-delete with history preservation | P1 |

### F2: Partition Capabilities (Configurable per Partition)

| Capability | Options | Default |
|------------|---------|---------|
| Payment (Outbound) | Enabled / Disabled | Disabled |
| Receipt (Inbound) | Enabled / Disabled | Enabled |
| Expiry Date | None / Specific date | None |
| Asset Types | Cash / Deposit Token / Both | Cash |
| Currencies | Multi-select (USD, EUR, GBP, etc.) | Inherited from HEADER |

### F3: HOLD & Subledger Management

| Feature | Description | Priority |
|---------|-------------|----------|
| F3.1 Create HOLD | Reserve funds from HEADER to partition | P0 |
| F3.2 Release HOLD | Return reserved funds to HEADER | P0 |
| F3.3 View HOLD Position | Real-time balance per partition | P0 |
| F3.4 Overdraft Policy | Configurable per partition (Hard block / Soft warning / Allow) | P0 |
| F3.5 HOLD History | Audit trail of all HOLD movements | P1 |

### F4: Transaction Routing (PDR Integration)

| Feature | Description | Priority |
|---------|-------------|----------|
| F4.1 Inbound Routing | PDR recognizes partition account number → routes to HEADER | P0 |
| F4.2 Partition Tagging | Transaction tagged with source partition for reporting | P0 |
| F4.3 Capability Check | Reject if partition doesn't allow receipts/payments | P0 |
| F4.4 Expiry Check | Reject inbound if partition is expired | P0 |
| F4.5 Outbound Initiation | Initiate payment from partition (debits HOLD) | P1 |

### F5: Expiry Behavior

| Scenario | Behavior |
|----------|----------|
| Inbound to expired partition | **REJECT** - Transaction fails |
| Outbound from expired partition | **BLOCK** - All activity frozen |
| HOLD on expired partition | Remains in place until manually released |
| Auto-sweep on expiry | **NOT in scope** - Manual release only |
| Cross-partition to/from expired | **BLOCK** - Both directions blocked |

**Resolution Path**: Admin must manually release HOLD back to HEADER before any funds can move.

### F5.1: Cross-Partition Transfers

| Feature | Description | Priority |
|---------|-------------|----------|
| F5.1.1 Direct Transfer | Move HOLD amount from Partition A to Partition B in single operation | P0 |
| F5.1.2 Partial Transfer | Transfer portion of HOLD (not all-or-nothing) | P0 |
| F5.1.3 Multi-currency Transfer | Transfer with FX conversion if currencies differ | P1 |
| F5.1.4 Transfer Audit | Full audit trail: source, destination, amount, timestamp, user | P0 |

### F5.2: Notifications & Alerts

| Feature | Description | Priority |
|---------|-------------|----------|
| F5.2.1 Expiry Warning | Alert X days before partition expires (configurable: 7/14/30 days) | P0 |
| F5.2.2 Low HOLD Threshold | Alert when partition balance drops below configured minimum | P0 |
| F5.2.3 Policy Violation Alert | Real-time notification when transaction blocked (capability/expiry) | P0 |
| F5.2.4 Notification Channels | Email, in-app, webhook (for integrations) | P1 |
| F5.2.5 Alert Preferences | User-configurable per partition or global defaults | P1 |

### F6: Reporting & Visibility

| Feature | Description | Priority |
|---------|-------------|----------|
| F6.1 Partition Statement | Statement as if partition were a real account | P0 |
| F6.2 Consolidated Statement | HEADER statement with partition tags | P0 |
| F6.3 Real-time Dashboard | Live view of all partitions and balances | P0 |
| F6.4 Export Formats | CSV, PDF, MT940 | P1 |
| F6.5 Custom Date Ranges | Historical reporting | P1 |

---

## Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| **Availability** | 99.9% uptime for Treasury Console |
| **Latency** | Partition creation < 2 seconds |
| **Scalability** | Support 1,000+ partitions per HEADER account |
| **Audit** | Full audit trail for all partition operations |
| **Security** | Role-based access control (who can create/fund/transact) |
| **Compliance** | SOC 2, regulatory reporting compatibility |

---

## POC Scope (MVP)

### In Scope
- [ ] Partition CRUD (create, read, update, archive)
- [ ] Unique account number generation (UUID format, no HEADER relation visible)
- [ ] HOLD management (create, release, view)
- [ ] Basic overdraft policy (configurable block/allow)
- [ ] Cash + Deposit Token support
- [ ] Multi-currency partitions (single partition can hold multiple currencies)
- [ ] Cross-partition transfers (direct, single operation)
- [ ] Expiry enforcement (full block on expired partitions)
- [ ] Notifications (expiry warnings, low balance, policy violations)
- [ ] Treasury Console (full UI)
- [ ] Partition-level and consolidated reporting
- [ ] Mock PDR integration (simulated routing)

### Out of Scope (Post-POC)
- Other token asset types beyond Cash + Deposit Tokens
- Auto-sweep on expiry
- API-only access (enterprise integrations)
- Scheduled/recurring HOLDs
- FX conversion for cross-partition multi-currency transfers

---

## User Stories

### Core Partition Operations

#### US1: Create a Project Partition
> As a Treasurer, I want to create a partition for "Project Alpha" that can only receive funds (no payments), so that all incoming payments for this project are tracked separately.

**Acceptance Criteria:**
- Partition created with unique account number (UUID format)
- Capability set to "Receipt only"
- Partition appears in dashboard with $0 balance
- Partition account number has no visible relation to HEADER

#### US2: Fund a Partition
> As a Treasurer, I want to reserve $500,000 from my HEADER account to the "Project Alpha" partition, so that these funds are earmarked for this project.

**Acceptance Criteria:**
- HOLD created on HEADER for $500,000
- Partition shows $500,000 available balance
- HEADER available balance reduced by $500,000
- Audit trail shows HOLD creation with user, timestamp, reason

#### US3: Receive Payment to Partition
> As a system, when a payment is received to a partition's unique account number, I want to route it to the HEADER and tag it with the partition, so that reporting is accurate.

**Acceptance Criteria:**
- PDR routes transaction to HEADER
- Transaction tagged with partition ID
- Partition statement shows the credit
- Consolidated statement shows credit with partition tag

---

### Multi-Currency Scenarios

#### US4: Create Multi-Currency Partition
> As a Treasurer, I want to create a partition for "EMEA Operations" that can hold both EUR and GBP, so that I can manage European operations in a single partition.

**Acceptance Criteria:**
- Partition created with EUR and GBP as enabled currencies
- Dashboard shows separate balance columns for each currency
- HOLD can be created in either EUR or GBP independently
- Single partition account number works for both currencies

#### US5: Receive Foreign Currency Payment
> As a system, when a EUR payment arrives for a partition configured for EUR and GBP, I want to credit it correctly and update the EUR balance.

**Acceptance Criteria:**
- Payment received and tagged to partition
- EUR balance updated; GBP balance unchanged
- Partition statement shows EUR transaction
- Consolidated report reflects multi-currency position

#### US6: Reject Unsupported Currency
> As a system, when a JPY payment arrives for a partition only configured for EUR/GBP, I want to reject the transaction with a clear error.

**Acceptance Criteria:**
- Transaction rejected before settlement
- Error message: "Partition does not support currency: JPY"
- Sender notified of rejection
- Audit log captures rejection with reason

---

### Cross-Partition Transfers

#### US7: Transfer Between Partitions
> As a Treasurer, I want to move $100,000 from "Project Alpha" partition to "Project Beta" partition in a single operation, so that I can reallocate funds between projects.

**Acceptance Criteria:**
- Single operation reduces Project Alpha HOLD by $100,000
- Project Beta HOLD increases by $100,000
- HEADER balance unchanged (HOLD-to-HOLD transfer)
- Audit trail shows: source, destination, amount, user, timestamp
- Both partition statements reflect the transfer

#### US8: Partial Transfer
> As a Treasurer, I want to transfer only a portion of funds from one partition to another (not all-or-nothing).

**Acceptance Criteria:**
- Can specify any amount up to source partition balance
- Remaining funds stay in source partition
- No minimum transfer amount required
- Clear confirmation showing before/after balances

#### US9: Block Transfer from Expired Partition
> As a system, when a user attempts to transfer funds FROM an expired partition, I want to block the operation and notify them.

**Acceptance Criteria:**
- Transfer blocked with error: "Source partition is expired"
- Funds remain in place
- User informed they must release HOLD to HEADER first
- Audit log captures blocked attempt

---

### Expiry & Cleanup Flows

#### US10: Expiry Warning Notification
> As a Treasurer, I want to receive alerts 30, 14, and 7 days before a partition expires, so that I can take action before funds are frozen.

**Acceptance Criteria:**
- Notification sent at configured intervals (default: 30/14/7 days)
- Notification includes: partition name, expiry date, current balance
- Notification channels: email + in-app
- User can configure/disable per partition

#### US11: Partition Expires - Full Block
> As a system, when a partition's expiry date passes, I want to block ALL activity (inbound, outbound, transfers) until the admin releases the HOLD.

**Acceptance Criteria:**
- Inbound payments rejected with "Partition expired" error
- Outbound payments blocked
- Cross-partition transfers blocked (both directions)
- HOLD remains in place; funds are safe but frozen
- Dashboard shows partition status as "EXPIRED" with visual indicator

#### US12: Release HOLD from Expired Partition
> As an Admin, I want to manually release the HOLD from an expired partition back to the HEADER, so that the funds become available again.

**Acceptance Criteria:**
- Admin action (elevated permission required)
- Full HOLD amount returned to HEADER available balance
- Partition balance becomes $0
- Partition can optionally be archived after release
- Audit trail captures: release action, admin user, timestamp

#### US13: Attempt to Fund Expired Partition
> As a system, when a user tries to create a new HOLD on an expired partition, I want to block it with a clear error.

**Acceptance Criteria:**
- HOLD creation blocked
- Error: "Cannot fund expired partition. Release existing HOLD or reactivate partition."
- Audit log captures attempt

---

### Reporting & Audit

#### US14: Generate Partition Statement
> As a CFO, I want to generate a statement for a single partition that looks like a real bank account statement, so that I can share it with project stakeholders.

**Acceptance Criteria:**
- Statement shows: opening balance, all transactions, closing balance
- Transactions include: date, description, amount, running balance
- Exportable as PDF and CSV
- Date range selectable (MTD, QTD, YTD, custom)
- Statement header shows partition name and account number

#### US15: Generate Consolidated HEADER Statement
> As a CFO, I want to see all transactions on my HEADER account with partition tags, so that I have a complete picture with purpose annotations.

**Acceptance Criteria:**
- Single statement showing all HEADER activity
- Each transaction tagged with partition name/ID
- Filter by: partition, date range, transaction type, currency
- Subtotals by partition available
- Exportable as PDF, CSV, MT940

#### US16: Audit Trail Query
> As a Compliance Officer, I want to query the full audit trail for a partition, so that I can demonstrate controls to auditors.

**Acceptance Criteria:**
- Query by: partition, date range, action type, user
- Actions captured: create, modify, archive, HOLD create/release, transfers, blocked transactions
- Each entry includes: timestamp, user, action, before/after state
- Exportable for audit documentation
- Immutable - audit entries cannot be modified or deleted

#### US17: End-of-Quarter Dashboard View
> As a CFO preparing for board meeting, I want a dashboard view showing all partitions, their balances, and key metrics, so that I can present treasury position by purpose.

**Acceptance Criteria:**
- Dashboard shows: all active partitions with current balances
- Summary metrics: total HEADER balance, total allocated (in HOLDs), unallocated
- Visual breakdown by partition (pie/bar chart)
- Filter by: currency, status (active/expired), purpose tag
- Export dashboard view as PDF for presentations

#### US18: Low Balance Alert
> As a Treasurer, I want to be alerted when a partition's balance drops below a threshold I set, so that I can proactively fund it.

**Acceptance Criteria:**
- Threshold configurable per partition (absolute amount or % of initial HOLD)
- Alert triggered when balance crosses threshold
- Notification includes: partition name, current balance, threshold, suggested action
- Alert channels: email, in-app
- Option to auto-dismiss or require acknowledgment

---

## Technical Architecture (High-Level)

```
┌─────────────────────────────────────────────────────────────┐
│                    TREASURY CONSOLE (UI)                     │
│  - Partition management                                      │
│  - HOLD management                                           │
│  - Reporting & dashboards                                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   PARTITION SERVICE (API)                    │
│  - Partition CRUD                                            │
│  - HOLD operations                                           │
│  - Policy enforcement                                        │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
┌──────────────────────────┐    ┌──────────────────────────┐
│   PARTITION DATABASE      │    │   PDR INTEGRATION        │
│  - Partition configs      │    │  - Account number map    │
│  - HOLD records           │    │  - Routing rules         │
│  - Audit logs             │    │  - Transaction tagging   │
└──────────────────────────┘    └──────────────────────────┘
                                              │
                                              ▼
                              ┌──────────────────────────┐
                              │   HEADER ACCOUNT (BDA)   │
                              │  - Actual funds          │
                              │  - Blockchain ledger     │
                              └──────────────────────────┘
```

---

## Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| POC Demo Readiness | Complete | Functional demo for Enterprise CFO persona |
| Partition Creation Time | < 2 sec | End-to-end latency |
| Customer Interest | 3+ enterprise prospects | Sales pipeline |
| Reconciliation Reduction | 80% reduction | Customer feedback |

---

## Resolved Decisions

| Question | Decision | Rationale |
|----------|----------|-----------|
| Outbound from expired partitions | **Block all activity** | Expired = frozen. Forces intentional admin action to release. |
| Cross-partition transfers | **Yes, direct transfer** | Single operation for convenience; simpler than via HEADER |
| Account number format | **Fully random UUID** | No visible relation to HEADER for security/privacy |
| Multi-currency | **Multi-currency per partition** | Single partition can hold multiple currencies |
| Notification system | **Comprehensive** | Expiry warnings, low balance, policy violations - all channels |

---

## Remaining Open Questions (Post-POC)

1. **Reactivation flow** - Deferred to post-POC; decide based on customer feedback
2. **FX handling** - For cross-partition transfers between currencies, what FX rate source?
3. **Partition limits** - Any cap on partitions per HEADER? (1,000 mentioned in NFRs - confirm)
4. **Account number uniqueness scope** - Globally unique (across all Banking Partner accounts) or unique within customer?

---

## Role-Based Access Control (RBAC)

| Role | Permissions |
|------|-------------|
| **Admin** | Full access: create/modify/archive partitions, configure policies, manage HOLDs, view all reports, manage users |
| **Treasurer** | Operational access: create/release HOLDs, initiate transfers, view reports. Cannot modify partition configuration or policies. |
| **Viewer** | Read-only: view dashboard, balances, reports. Cannot perform any actions. |

**Permission Matrix:**

| Action | Admin | Treasurer | Viewer |
|--------|-------|-----------|--------|
| View dashboard & balances | ✓ | ✓ | ✓ |
| Generate reports | ✓ | ✓ | ✓ |
| Create/Release HOLD | ✓ | ✓ | ✗ |
| Cross-partition transfer | ✓ | ✓ | ✗ |
| Create partition | ✓ | ✗ | ✗ |
| Modify partition config | ✓ | ✗ | ✗ |
| Archive partition | ✓ | ✗ | ✗ |
| Release HOLD from expired | ✓ | ✗ | ✗ |
| Manage users/roles | ✓ | ✗ | ✗ |

---

## Next Steps

1. **Finalize PRD** - Resolve remaining open questions with stakeholders
2. **Stakeholder Review** - Present to product, engineering, and compliance
3. **Treasury Console Wireframes** - Design UI/UX for the full console
4. **API Contract Design** - Define Partition Service REST/GraphQL APIs
5. **Data Model** - Design database schema for partitions, HOLDs, audit logs
6. **PDR Integration Spec** - Define interface with PGP/PDR systems
7. **POC Build** - Implement MVP scope with mock integrations

---

## Appendix: Terminology Glossary

| Term | Definition |
|------|------------|
| **HEADER Account** | The actual Blockchain Deposit Account; single source of funds |
| **Treasury Partition** | Logical sub-account with unique account number; represents HOLD on HEADER |
| **HOLD** | Reservation/earmark of funds on HEADER for a specific partition |
| **PDR** | Payment Data Router; internal system that routes transactions based on account numbers |
| **PGP** | Partner Gateway Platform; receives external transactions |
| **Deposit Token** | Tokenized deposit; digital representation of fiat on blockchain |
