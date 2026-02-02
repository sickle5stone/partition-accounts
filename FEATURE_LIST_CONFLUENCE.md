# Treasury Partitions - Feature List

## Product Overview

**Treasury Partitions** enables enterprise treasurers to manage cash across a single HEADER account (Blockchain Deposit Account) with unlimited logical partitions. Each partition has its own unique account number, purpose designation, and policy controls - providing the control and visibility of multiple separate accounts without the operational overhead.

---

## Feature Categories

### 1. Partition Lifecycle Management

| Feature | Description | User Benefit |
|---------|-------------|--------------|
| **Create Partition** | Self-service creation of logical sub-accounts via Treasury Console with configurable purpose, capabilities, and policies | Treasurers can instantly create purpose-specific accounts without banking paperwork |
| **Unique Account Number** | System-generated UUID account number for each partition with no visible relation to HEADER | Enables external parties to send payments to specific partitions securely |
| **Partition Configuration** | Set purpose labels, payment/receipt capabilities, expiry dates, and policies at creation | Full customization of partition behavior based on business requirements |
| **Modify Partition** | Update partition configuration with full audit trail | Adapt to changing business needs while maintaining compliance records |
| **Archive Partition** | Soft-delete partitions with complete history preservation | Clean up unused partitions while retaining historical data for audits |

---

### 2. Partition Capabilities & Configuration

| Feature | Description | Options |
|---------|-------------|---------|
| **Payment Control (Outbound)** | Enable or disable outbound payments per partition | Enabled / Disabled |
| **Receipt Control (Inbound)** | Enable or disable inbound payments per partition | Enabled / Disabled |
| **Expiry Date Management** | Set optional expiry dates after which partitions are fully frozen | None / Specific date |
| **Asset Type Support** | Configure which asset types the partition can hold | Cash / Deposit Token / Both |
| **Multi-Currency Support** | Single partition can hold multiple currencies with separate balance tracking | Multi-select (USD, EUR, GBP, etc.) |

---

### 3. HOLD & Subledger Management

| Feature | Description | User Benefit |
|---------|-------------|--------------|
| **Create HOLD** | Reserve funds from HEADER account to a specific partition | Earmark funds for specific projects or purposes |
| **Release HOLD** | Return reserved funds from partition back to HEADER | Free up funds when project completes or needs change |
| **Real-Time Balance View** | View current HOLD position per partition instantly | Always know exactly how much is allocated to each purpose |
| **Overdraft Policy** | Configurable policy per partition (Hard block / Soft warning / Allow) | Enforce spending limits or allow flexibility as needed |
| **HOLD History** | Complete audit trail of all HOLD movements | Full traceability for compliance and reconciliation |

---

### 4. Transaction Routing (PDR Integration)

| Feature | Description | User Benefit |
|---------|-------------|--------------|
| **Inbound Payment Routing** | PDR recognizes partition account number and routes to HEADER | Incoming payments automatically tagged to correct partition |
| **Partition Tagging** | Every transaction tagged with source partition for reporting | Automatic reconciliation - no manual matching required |
| **Capability Enforcement** | Reject transactions if partition doesn't allow receipts/payments | Automatic policy enforcement prevents unauthorized activity |
| **Expiry Enforcement** | Reject inbound transactions to expired partitions | Prevents funds from entering frozen partitions |
| **Outbound Initiation** | Initiate payments from partition (debits partition HOLD) | Execute payments directly from purpose-specific accounts |

---

### 5. Cross-Partition Transfers

| Feature | Description | User Benefit |
|---------|-------------|--------------|
| **Direct Transfer** | Move HOLD amount from Partition A to Partition B in single operation | Reallocate funds between projects instantly |
| **Partial Transfer** | Transfer any portion of funds (not all-or-nothing) | Flexible fund reallocation without full transfers |
| **Multi-Currency Transfer** | Transfer with FX conversion if currencies differ | Seamless cross-currency fund movement |
| **Transfer Audit Trail** | Full audit trail: source, destination, amount, timestamp, user | Complete traceability of all fund movements |
| **Expired Partition Block** | Block transfers to/from expired partitions | Ensures expired funds remain frozen until admin action |

---

### 6. Expiry Management & Controls

| Feature | Description | User Benefit |
|---------|-------------|--------------|
| **Full Expiry Block** | When partition expires, ALL activity blocked (inbound, outbound, transfers) | Ensures frozen funds cannot move without explicit admin action |
| **HOLD Preservation** | HOLD remains in place on expired partitions until manually released | Funds are safe but frozen - no automatic movement |
| **Admin HOLD Release** | Elevated permission allows admin to release HOLD from expired partition | Controlled process to unlock frozen funds |
| **Visual Status Indicator** | Dashboard shows "EXPIRED" status with visual indicator | Easy identification of expired partitions |
| **Reactivation Path** | Clear process to release HOLD back to HEADER for reallocation | Guided workflow for handling expired partitions |

---

### 7. Notifications & Alerts

| Feature | Description | User Benefit |
|---------|-------------|--------------|
| **Expiry Warning Alerts** | Configurable alerts at 30, 14, and 7 days before partition expires | Proactive notification to take action before funds are frozen |
| **Low Balance Threshold** | Alert when partition balance drops below configured minimum | Proactive funding to avoid operational disruption |
| **Policy Violation Alerts** | Real-time notification when transaction blocked (capability/expiry) | Immediate awareness of rejected transactions |
| **Multi-Channel Delivery** | Email, in-app notifications, and webhooks for integrations | Receive alerts through preferred channels |
| **User-Configurable Preferences** | Set alert preferences per partition or use global defaults | Customize notification behavior to reduce noise |

---

### 8. Reporting & Visibility

| Feature | Description | User Benefit |
|---------|-------------|--------------|
| **Partition Statement** | Statement for single partition that looks like a real bank account statement | Share purpose-specific statements with project stakeholders |
| **Consolidated HEADER Statement** | Complete HEADER statement with partition tags on each transaction | Full picture of all activity with purpose annotations |
| **Real-Time Dashboard** | Live view of all partitions, balances, and key metrics | Instant visibility into treasury position by purpose |
| **Visual Analytics** | Pie/bar charts showing balance breakdown by partition | Quick visual understanding of fund allocation |
| **Export Formats** | CSV, PDF, and MT940 export options | Compatible with existing treasury systems and auditors |
| **Custom Date Ranges** | Historical reporting with selectable periods (MTD, QTD, YTD, custom) | Flexible reporting for any time period |
| **Audit Trail Query** | Query full audit trail by partition, date, action type, or user | Demonstrate controls to auditors with immutable records |

---

### 9. Role-Based Access Control

| Role | Description | Key Permissions |
|------|-------------|-----------------|
| **Admin** | Full system access for senior treasury personnel | Create/modify/archive partitions, configure policies, manage all HOLDs, manage users |
| **Treasurer** | Operational access for day-to-day treasury operations | Create/release HOLDs, initiate transfers, view all reports |
| **Viewer** | Read-only access for stakeholders and observers | View dashboard, balances, and reports only |

---

## Key User Workflows

### Workflow 1: Project Fund Segregation
1. Treasurer creates partition for "Project Alpha" (receipt-only)
2. Treasurer reserves $500,000 from HEADER to partition (creates HOLD)
3. External payments received via partition account number
4. All transactions automatically tagged for reconciliation
5. Generate project-specific statements for stakeholders

### Workflow 2: Multi-Currency Regional Operations
1. Treasurer creates "EMEA Operations" partition with EUR and GBP
2. Separate balance tracking for each currency
3. Receive payments in either currency to single account number
4. Dashboard shows multi-currency position at a glance

### Workflow 3: Time-Limited Campaign
1. Treasurer creates partition with 90-day expiry for marketing campaign
2. System sends alerts at 30, 14, and 7 days before expiry
3. At expiry, all activity blocked automatically
4. Admin releases remaining HOLD back to HEADER for reallocation

### Workflow 4: Cross-Project Fund Reallocation
1. Treasurer initiates transfer from "Project Alpha" to "Project Beta"
2. Single operation moves HOLD between partitions
3. Full audit trail captures source, destination, amount, user, timestamp
4. Both partition statements reflect the transfer

---

## Non-Functional Capabilities

| Capability | Specification |
|------------|---------------|
| **System Availability** | 99.9% uptime for Treasury Console |
| **Performance** | Partition creation in under 2 seconds |
| **Scalability** | Support for 1,000+ partitions per HEADER account |
| **Audit Compliance** | Full audit trail for all partition operations (immutable) |
| **Security** | Role-based access control with elevated permissions for sensitive actions |
| **Regulatory** | SOC 2 compliant, compatible with regulatory reporting requirements |

---

## Summary

Treasury Partitions transforms cash management by providing:

- **Operational Efficiency**: Eliminate need for multiple bank accounts and relationships
- **Real-Time Visibility**: Instant view of cash position by purpose
- **Automatic Reconciliation**: Transactions tagged at source - no manual matching
- **Policy Enforcement**: Configurable controls enforced automatically
- **Complete Audit Trail**: Every action tracked for compliance
- **Flexible Reporting**: Purpose-specific and consolidated views

---

*Document Version: 1.0*
*Product: Treasury Partitions*
*Status: POC Phase*
