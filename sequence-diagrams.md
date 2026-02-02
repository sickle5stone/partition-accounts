# Treasury Partitions - Sequence Diagrams

## 1. Partition Creation Workflow

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Admin User
    participant UI as Treasury Console
    participant Auth as Auth Service (OAuth2/JWT)
    participant API as Partition Service
    participant Cache as Redis Cache
    participant DB as Partition Database (PostgreSQL)
    participant PDR as PDR Integration
    participant Events as Event Bus (Kafka)
    participant Notify as Notification Service

    Note over Admin,UI: === USER INITIATES PARTITION CREATION ===
    Admin->>UI: Click "Create Partition"
    UI->>UI: Load partition creation form<br/>with validation rules

    Admin->>UI: Enter partition details:<br/>• name: "Marketing Q1 Budget"<br/>• purpose: "Campaign expenses"<br/>• capabilities: ["RECEIVE", "TRANSFER_OUT"]<br/>• currencies: ["USD", "EUR", "SGD"]<br/>• expiry_date: "2024-12-31T23:59:59Z"<br/>• metadata: {cost_center: "MKT-001"}

    UI->>UI: Client-side validation:<br/>• name: 3-100 chars, alphanumeric + spaces<br/>• currencies: valid ISO 4217 codes<br/>• expiry: future date within 5 years<br/>• capabilities: valid enum values

    Note over UI,API: === API REQUEST WITH AUTHENTICATION ===
    UI->>API: POST /api/v1/partitions<br/>Headers:<br/>  Authorization: Bearer {jwt_token}<br/>  X-Request-ID: uuid-v4<br/>  X-Idempotency-Key: {client_generated_uuid}<br/>  Content-Type: application/json<br/><br/>Body:<br/>{<br/>  "name": "Marketing Q1 Budget",<br/>  "purpose": "Campaign expenses",<br/>  "capabilities": ["RECEIVE", "TRANSFER_OUT"],<br/>  "currencies": ["USD", "EUR", "SGD"],<br/>  "expiry_date": "2024-12-31T23:59:59Z",<br/>  "metadata": {"cost_center": "MKT-001"},<br/>  "notification_config": {<br/>    "on_receipt": true,<br/>    "threshold_alerts": [{"amount": 10000, "currency": "USD"}]<br/>  }<br/>}

    Note over API,Auth: === AUTHENTICATION & AUTHORIZATION ===
    API->>Auth: Validate JWT token
    Auth->>Auth: Verify token signature (RS256)<br/>Check token expiry<br/>Validate issuer & audience
    Auth-->>API: Token valid<br/>{user_id, org_id, roles, permissions}

    API->>API: RBAC Authorization Check:<br/>• Required permission: "partition:create"<br/>• User roles: ["ADMIN", "TREASURER"]<br/>• Org context: org_id from token

    alt User lacks permission
        API-->>UI: 403 Forbidden<br/>{<br/>  "error": "INSUFFICIENT_PERMISSIONS",<br/>  "code": "AUTH_003",<br/>  "message": "User lacks partition:create permission",<br/>  "required_roles": ["ADMIN", "TREASURER"]<br/>}
        UI-->>Admin: Display error:<br/>"You don't have permission to create partitions"
    end

    Note over API,Cache: === IDEMPOTENCY CHECK ===
    API->>Cache: GET idempotency:{idempotency_key}
    alt Duplicate request (key exists)
        Cache-->>API: Previous response found
        API-->>UI: Return cached response<br/>(prevents duplicate creation)
    else New request
        Cache-->>API: Key not found (proceed)
    end

    Note over API,API: === REQUEST VALIDATION ===
    API->>API: Server-side validation:<br/>• name: required, 3-100 chars, unique per org<br/>• purpose: optional, max 500 chars<br/>• capabilities: array of valid enums:<br/>  - RECEIVE (inbound payments)<br/>  - TRANSFER_OUT (outbound to external)<br/>  - TRANSFER_INTERNAL (between partitions)<br/>  - HOLD (reserve funds)<br/>• currencies: valid ISO 4217, max 10<br/>• expiry_date: ISO 8601, future, max 5 years<br/>• metadata: JSON object, max 4KB

    alt Validation fails
        API-->>UI: 400 Bad Request<br/>{<br/>  "error": "VALIDATION_ERROR",<br/>  "code": "VAL_001",<br/>  "details": [<br/>    {"field": "name", "error": "must be unique"},<br/>    {"field": "expiry_date", "error": "must be future date"}<br/>  ]<br/>}
        UI-->>Admin: Display validation errors<br/>with field highlighting
    end

    Note over API,DB: === CHECK ORGANIZATION LIMITS ===
    API->>DB: SELECT COUNT(*) FROM partitions<br/>WHERE org_id = $1<br/>AND status != 'DELETED'
    DB-->>API: Current count: 45

    API->>API: Check limits:<br/>• Max partitions per org: 100<br/>• Current: 45 → OK

    alt Limit exceeded
        API-->>UI: 429 Too Many Requests<br/>{<br/>  "error": "LIMIT_EXCEEDED",<br/>  "code": "LIM_001",<br/>  "message": "Maximum 100 partitions per organization",<br/>  "current": 100,<br/>  "limit": 100<br/>}
    end

    Note over API,API: === GENERATE IDENTIFIERS ===
    API->>API: Generate identifiers:<br/>• partition_id: UUIDv7 (time-sortable)<br/>• account_number: "VA" + org_prefix + "-" + nanoid(12)<br/>  Example: "VA-ACME-X7K9M2P4Q1R8"<br/>• internal_reference: hash(org_id + name + timestamp)

    Note over API,DB: === DATABASE TRANSACTION START ===
    API->>DB: BEGIN TRANSACTION<br/>ISOLATION LEVEL SERIALIZABLE

    API->>DB: INSERT INTO partitions (<br/>  id, org_id, account_number,<br/>  name, purpose, status,<br/>  capabilities, currencies,<br/>  expiry_date, metadata,<br/>  notification_config,<br/>  created_by, created_at,<br/>  version<br/>) VALUES (<br/>  $1, $2, $3,<br/>  $4, $5, 'ACTIVE',<br/>  $6::jsonb, $7::text[],<br/>  $8, $9::jsonb,<br/>  $10::jsonb,<br/>  $11, NOW(),<br/>  1<br/>)<br/>RETURNING *

    DB-->>API: Partition record created:<br/>{<br/>  id: "01HQ3...",<br/>  account_number: "VA-ACME-X7K9M2P4Q1R8",<br/>  status: "ACTIVE",<br/>  created_at: "2024-01-15T10:30:00Z"<br/>}

    Note over API,DB: === CREATE INITIAL BALANCE RECORDS ===
    API->>DB: INSERT INTO partition_balances (<br/>  partition_id, currency,<br/>  available_balance, held_balance,<br/>  pending_in, pending_out,<br/>  last_updated<br/>)<br/>SELECT $1, unnest($2::text[]),<br/>  0, 0, 0, 0, NOW()

    DB-->>API: Balance records created for USD, EUR, SGD

    Note over API,PDR: === REGISTER WITH PDR ===
    API->>PDR: POST /account-mappings<br/>Headers:<br/>  X-API-Key: {pdr_api_key}<br/>  X-Correlation-ID: {request_id}<br/><br/>Body:<br/>{<br/>  "virtual_account": "VA-ACME-X7K9M2P4Q1R8",<br/>  "header_account": "HEADER-001-USD",<br/>  "routing_rules": {<br/>    "currencies": ["USD", "EUR", "SGD"],<br/>    "capabilities": ["RECEIVE"],<br/>    "validation": {<br/>      "check_expiry": true,<br/>      "check_status": true<br/>    }<br/>  },<br/>  "metadata": {<br/>    "org_id": "acme-corp",<br/>    "partition_id": "01HQ3..."<br/>  }<br/>}

    alt PDR registration fails
        PDR-->>API: 500 Internal Server Error
        API->>DB: ROLLBACK TRANSACTION
        API-->>UI: 502 Bad Gateway<br/>{<br/>  "error": "PDR_REGISTRATION_FAILED",<br/>  "code": "EXT_001",<br/>  "message": "Failed to register with payment router",<br/>  "retry_after": 30<br/>}
        UI-->>Admin: Display error:<br/>"Unable to complete setup. Please try again."
    else PDR registration succeeds
        PDR-->>API: 201 Created<br/>{<br/>  "mapping_id": "pdr-map-789",<br/>  "status": "ACTIVE",<br/>  "effective_from": "2024-01-15T10:30:05Z"<br/>}
    end

    Note over API,DB: === AUDIT LOG ENTRY ===
    API->>DB: INSERT INTO audit_logs (<br/>  id, entity_type, entity_id,<br/>  action, actor_id, actor_type,<br/>  org_id, ip_address, user_agent,<br/>  changes, metadata,<br/>  created_at<br/>) VALUES (<br/>  $1, 'PARTITION', $2,<br/>  'CREATE', $3, 'USER',<br/>  $4, $5, $6,<br/>  $7::jsonb, $8::jsonb,<br/>  NOW()<br/>)

    DB-->>API: Audit log created

    API->>DB: COMMIT TRANSACTION
    DB-->>API: Transaction committed

    Note over API,Cache: === CACHE RESPONSE FOR IDEMPOTENCY ===
    API->>Cache: SETEX idempotency:{key}<br/>TTL: 86400 (24 hours)<br/>Value: {response_json}
    Cache-->>API: OK

    Note over API,Cache: === INVALIDATE RELATED CACHES ===
    API->>Cache: DEL partition_list:{org_id}<br/>DEL dashboard:{org_id}
    Cache-->>API: Deleted

    Note over API,Events: === PUBLISH DOMAIN EVENT ===
    API->>Events: Publish to topic: "partition.events"<br/>{<br/>  "event_type": "PARTITION_CREATED",<br/>  "event_id": "evt-uuid",<br/>  "timestamp": "2024-01-15T10:30:10Z",<br/>  "aggregate_id": "01HQ3...",<br/>  "aggregate_type": "PARTITION",<br/>  "payload": {<br/>    "partition_id": "01HQ3...",<br/>    "account_number": "VA-ACME-X7K9M2P4Q1R8",<br/>    "org_id": "acme-corp",<br/>    "name": "Marketing Q1 Budget",<br/>    "capabilities": ["RECEIVE", "TRANSFER_OUT"],<br/>    "currencies": ["USD", "EUR", "SGD"]<br/>  },<br/>  "metadata": {<br/>    "correlation_id": "{request_id}",<br/>    "causation_id": "{request_id}",<br/>    "actor": "{user_id}"<br/>  }<br/>}
    Events-->>API: Event published

    Note over Events,Notify: === ASYNC NOTIFICATION PROCESSING ===
    Events->>Notify: Consumer receives event
    Notify->>Notify: Determine notification recipients:<br/>• Org admins<br/>• Configured webhooks
    Notify->>Admin: Email notification:<br/>"New partition created: Marketing Q1 Budget"

    Note over API,UI: === RESPONSE TO CLIENT ===
    API-->>UI: 201 Created<br/>Headers:<br/>  X-Request-ID: {request_id}<br/>  Location: /api/v1/partitions/01HQ3...<br/><br/>Body:<br/>{<br/>  "data": {<br/>    "id": "01HQ3...",<br/>    "account_number": "VA-ACME-X7K9M2P4Q1R8",<br/>    "name": "Marketing Q1 Budget",<br/>    "purpose": "Campaign expenses",<br/>    "status": "ACTIVE",<br/>    "capabilities": ["RECEIVE", "TRANSFER_OUT"],<br/>    "currencies": ["USD", "EUR", "SGD"],<br/>    "expiry_date": "2024-12-31T23:59:59Z",<br/>    "balances": {<br/>      "USD": {"available": 0, "held": 0},<br/>      "EUR": {"available": 0, "held": 0},<br/>      "SGD": {"available": 0, "held": 0}<br/>    },<br/>    "metadata": {"cost_center": "MKT-001"},<br/>    "created_at": "2024-01-15T10:30:00Z",<br/>    "created_by": "user-123"<br/>  },<br/>  "links": {<br/>    "self": "/api/v1/partitions/01HQ3...",<br/>    "transactions": "/api/v1/partitions/01HQ3.../transactions",<br/>    "statement": "/api/v1/partitions/01HQ3.../statement"<br/>  }<br/>}

    UI->>UI: Update local state<br/>Add to partition list
    UI-->>Admin: Display success toast:<br/>"✓ Partition 'Marketing Q1 Budget' created"<br/><br/>Show partition details card with:<br/>• Account number for receiving payments<br/>• QR code for account number<br/>• Quick actions (Fund, View, Share)
```

## 2. Fund Partition (Create HOLD) Workflow

```mermaid
sequenceDiagram
    autonumber
    participant Treasurer as Treasurer
    participant UI as Treasury Console
    participant Auth as Auth Service
    participant API as Partition Service
    participant Cache as Redis Cache
    participant DB as Partition Database (PostgreSQL)
    participant BDA as HEADER Account (BDA/Blockchain)
    participant Events as Event Bus (Kafka)
    participant Notify as Notification Service

    Note over Treasurer,UI: === TREASURER INITIATES FUNDING ===
    Treasurer->>UI: Select partition from list<br/>"Marketing Q1 Budget"
    UI->>UI: Load partition details panel

    Treasurer->>UI: Click "Fund Partition" button
    UI->>UI: Open funding modal with:<br/>• Current partition balance<br/>• Available HEADER balance<br/>• Currency selector

    Treasurer->>UI: Enter funding details:<br/>• amount: 50000.00<br/>• currency: "USD"<br/>• reason: "Q1 campaign allocation"<br/>• reference: "PO-2024-001"<br/>• effective_date: null (immediate)

    UI->>UI: Client-side validation:<br/>• amount: positive number, max 2 decimals<br/>• amount: min 0.01, max 999999999.99<br/>• currency: must be in partition currencies<br/>• reason: required, 10-500 chars

    Note over UI,API: === API REQUEST ===
    UI->>API: POST /api/v1/partitions/{partition_id}/holds<br/>Headers:<br/>  Authorization: Bearer {jwt_token}<br/>  X-Request-ID: {uuid}<br/>  X-Idempotency-Key: {client_uuid}<br/>  Content-Type: application/json<br/><br/>Body:<br/>{<br/>  "amount": "50000.00",<br/>  "currency": "USD",<br/>  "reason": "Q1 campaign allocation",<br/>  "reference": "PO-2024-001",<br/>  "effective_date": null,<br/>  "metadata": {<br/>    "approved_by": "CFO",<br/>    "budget_code": "MKT-Q1-2024"<br/>  }<br/>}

    Note over API,Auth: === AUTHENTICATION ===
    API->>Auth: Validate JWT token
    Auth-->>API: Token valid<br/>{user_id: "usr-456", org_id: "acme-corp",<br/>roles: ["TREASURER"], permissions: [...]}

    API->>API: RBAC Check:<br/>• Required: "partition:fund" OR "hold:create"<br/>• User has: ["TREASURER"] → OK<br/>• Must belong to same org as partition

    Note over API,Cache: === IDEMPOTENCY CHECK ===
    API->>Cache: GET idempotency:hold:{idempotency_key}
    alt Duplicate request
        Cache-->>API: Previous response exists
        API-->>UI: Return cached 201 response<br/>(prevents double-funding)
    else New request
        Cache-->>API: Not found → proceed
    end

    Note over API,Cache: === RATE LIMITING ===
    API->>Cache: INCR rate_limit:hold:{user_id}:{minute}
    Cache-->>API: Current count: 5
    API->>API: Check rate limit:<br/>• Max 60 hold operations/minute<br/>• Current: 5 → OK

    alt Rate limit exceeded
        API-->>UI: 429 Too Many Requests<br/>{<br/>  "error": "RATE_LIMIT_EXCEEDED",<br/>  "code": "RATE_001",<br/>  "retry_after": 45,<br/>  "limit": 60,<br/>  "window": "1 minute"<br/>}
    end

    Note over API,DB: === LOAD PARTITION WITH LOCKING ===
    API->>DB: SELECT p.*, pb.available_balance, pb.held_balance<br/>FROM partitions p<br/>JOIN partition_balances pb ON p.id = pb.partition_id<br/>WHERE p.id = $1<br/>  AND p.org_id = $2<br/>  AND pb.currency = $3<br/>FOR UPDATE OF p, pb<br/>NOWAIT

    alt Partition not found
        DB-->>API: No rows returned
        API-->>UI: 404 Not Found<br/>{<br/>  "error": "PARTITION_NOT_FOUND",<br/>  "code": "RES_001",<br/>  "message": "Partition does not exist or access denied"<br/>}
    else Partition locked by another transaction
        DB-->>API: ERROR: could not obtain lock
        API-->>UI: 409 Conflict<br/>{<br/>  "error": "RESOURCE_BUSY",<br/>  "code": "LOCK_001",<br/>  "message": "Partition is being modified, retry",<br/>  "retry_after": 1<br/>}
    else Partition found
        DB-->>API: Partition details:<br/>{<br/>  id: "01HQ3...",<br/>  status: "ACTIVE",<br/>  capabilities: ["RECEIVE", "TRANSFER_OUT"],<br/>  currencies: ["USD", "EUR", "SGD"],<br/>  expiry_date: "2024-12-31T23:59:59Z",<br/>  current_balance: 25000.00,<br/>  held_balance: 5000.00,<br/>  version: 3<br/>}
    end

    Note over API,API: === COMPREHENSIVE VALIDATION ===
    API->>API: Validate partition state:<br/>1. Status check:<br/>   • status == "ACTIVE" → OK<br/>   • if "SUSPENDED" → error "Partition suspended"<br/>   • if "EXPIRED" → error "Partition expired"<br/>   • if "CLOSED" → error "Partition closed"<br/><br/>2. Expiry check:<br/>   • expiry_date > NOW() → OK<br/>   • Buffer: warn if < 7 days to expiry<br/><br/>3. Capability check:<br/>   • "HOLD" in capabilities → OK<br/>   • Note: HOLD implied for all partitions<br/><br/>4. Currency check:<br/>   • "USD" in currencies → OK

    alt Validation fails
        API-->>UI: 400 Bad Request<br/>{<br/>  "error": "VALIDATION_FAILED",<br/>  "code": "VAL_002",<br/>  "details": {<br/>    "partition_status": "EXPIRED",<br/>    "expiry_date": "2024-01-01T00:00:00Z",<br/>    "message": "Cannot fund expired partition"<br/>  }<br/>}
        UI-->>Treasurer: Display error with details
    end

    Note over API,API: === AMOUNT VALIDATION ===
    API->>API: Validate amount:<br/>• Parse as decimal (avoid float)<br/>• amount > 0 → OK<br/>• amount <= 999999999.99 → OK<br/>• Decimal places <= 2 for USD → OK<br/>• No negative amounts

    Note over API,BDA: === CHECK HEADER ACCOUNT BALANCE ===
    API->>BDA: GET /accounts/{header_account_id}/balance<br/>Headers:<br/>  X-API-Key: {bda_api_key}<br/>  X-Correlation-ID: {request_id}<br/><br/>Query: ?currency=USD&include_pending=true

    BDA-->>API: 200 OK<br/>{<br/>  "account_id": "HEADER-001-USD",<br/>  "currency": "USD",<br/>  "balances": {<br/>    "total": "500000.00",<br/>    "available": "450000.00",<br/>    "held": "50000.00",<br/>    "pending_in": "10000.00",<br/>    "pending_out": "5000.00"<br/>  },<br/>  "as_of": "2024-01-15T10:35:00Z"<br/>}

    Note over API,API: === CALCULATE AVAILABLE FUNDS ===
    API->>API: Calculate available for allocation:<br/>• HEADER available: $450,000.00<br/>• Already allocated to partitions:<br/>  - Sum of all partition holds: $200,000.00<br/>• Unallocated: $250,000.00<br/>• Requested: $50,000.00<br/>• After allocation: $200,000.00 → OK

    alt Insufficient unallocated funds
        API-->>UI: 400 Bad Request<br/>{<br/>  "error": "INSUFFICIENT_FUNDS",<br/>  "code": "BAL_001",<br/>  "details": {<br/>    "requested": "50000.00",<br/>    "available_unallocated": "30000.00",<br/>    "currency": "USD",<br/>    "header_total": "450000.00",<br/>    "already_allocated": "420000.00"<br/>  },<br/>  "suggestions": [<br/>    "Reduce amount to 30000.00",<br/>    "Release holds from other partitions",<br/>    "Wait for pending inflows"<br/>  ]<br/>}
        UI-->>Treasurer: Display error with:<br/>• Current available amount<br/>• Quick action to use max available
    end

    Note over API,DB: === BEGIN TRANSACTION ===
    API->>DB: BEGIN TRANSACTION<br/>ISOLATION LEVEL SERIALIZABLE

    Note over API,DB: === CREATE HOLD RECORD ===
    API->>DB: INSERT INTO holds (<br/>  id, partition_id, org_id,<br/>  amount, currency,<br/>  reason, reference,<br/>  status, hold_type,<br/>  effective_date, expiry_date,<br/>  metadata,<br/>  created_by, created_at,<br/>  version<br/>) VALUES (<br/>  $1, $2, $3,<br/>  $4, $5,<br/>  $6, $7,<br/>  'ACTIVE', 'FUNDING',<br/>  COALESCE($8, NOW()), $9,<br/>  $10::jsonb,<br/>  $11, NOW(),<br/>  1<br/>)<br/>RETURNING *

    DB-->>API: Hold created:<br/>{<br/>  id: "hold-789",<br/>  status: "ACTIVE",<br/>  amount: "50000.00",<br/>  created_at: "2024-01-15T10:35:05Z"<br/>}

    Note over API,DB: === UPDATE PARTITION BALANCE ===
    API->>DB: UPDATE partition_balances<br/>SET<br/>  held_balance = held_balance + $1,<br/>  last_updated = NOW(),<br/>  version = version + 1<br/>WHERE partition_id = $2<br/>  AND currency = $3<br/>  AND version = $4<br/>RETURNING *

    alt Optimistic lock failure (version mismatch)
        DB-->>API: 0 rows updated
        API->>DB: ROLLBACK
        API-->>UI: 409 Conflict<br/>{<br/>  "error": "CONCURRENT_MODIFICATION",<br/>  "code": "LOCK_002",<br/>  "message": "Partition was modified, please retry"<br/>}
    else Update successful
        DB-->>API: Updated balance:<br/>{<br/>  available_balance: "25000.00",<br/>  held_balance: "55000.00",<br/>  version: 4<br/>}
    end

    Note over API,DB: === RECORD BALANCE SNAPSHOT ===
    API->>DB: INSERT INTO balance_history (<br/>  id, partition_id, currency,<br/>  balance_type, amount_before, amount_after,<br/>  change_amount, change_type,<br/>  reference_type, reference_id,<br/>  created_at<br/>) VALUES (<br/>  $1, $2, $3,<br/>  'HELD', $4, $5,<br/>  $6, 'CREDIT',<br/>  'HOLD', $7,<br/>  NOW()<br/>)

    DB-->>API: History recorded

    Note over API,BDA: === CREATE HOLD IN HEADER ACCOUNT ===
    API->>BDA: POST /accounts/{header_id}/holds<br/>Headers:<br/>  X-API-Key: {bda_api_key}<br/>  X-Correlation-ID: {request_id}<br/>  X-Idempotency-Key: {hold_id}<br/><br/>Body:<br/>{<br/>  "amount": "50000.00",<br/>  "currency": "USD",<br/>  "reference": "partition:01HQ3...:hold:hold-789",<br/>  "reason": "Partition funding",<br/>  "expiry": "2024-12-31T23:59:59Z",<br/>  "metadata": {<br/>    "partition_id": "01HQ3...",<br/>    "org_id": "acme-corp"<br/>  }<br/>}

    alt BDA hold creation fails
        BDA-->>API: 500 Internal Server Error
        API->>DB: ROLLBACK TRANSACTION
        API-->>UI: 502 Bad Gateway<br/>{<br/>  "error": "HEADER_HOLD_FAILED",<br/>  "code": "EXT_002",<br/>  "message": "Failed to reserve funds in HEADER account",<br/>  "retry_after": 5<br/>}
    else BDA hold succeeds
        BDA-->>API: 201 Created<br/>{<br/>  "hold_id": "bda-hold-456",<br/>  "status": "ACTIVE",<br/>  "amount": "50000.00",<br/>  "expires_at": "2024-12-31T23:59:59Z"<br/>}
    end

    Note over API,DB: === UPDATE HOLD WITH BDA REFERENCE ===
    API->>DB: UPDATE holds<br/>SET bda_hold_id = $1,<br/>    bda_hold_status = 'ACTIVE'<br/>WHERE id = $2

    DB-->>API: Updated

    Note over API,DB: === CREATE AUDIT LOG ===
    API->>DB: INSERT INTO audit_logs (<br/>  id, entity_type, entity_id,<br/>  action, actor_id, actor_type,<br/>  org_id, ip_address, user_agent,<br/>  changes, metadata, created_at<br/>) VALUES (<br/>  $1, 'HOLD', $2,<br/>  'CREATE', $3, 'USER',<br/>  $4, $5, $6,<br/>  jsonb_build_object(<br/>    'amount', $7,<br/>    'currency', $8,<br/>    'partition_id', $9,<br/>    'reason', $10<br/>  ),<br/>  $11::jsonb, NOW()<br/>)

    DB-->>API: Audit logged

    API->>DB: COMMIT TRANSACTION
    DB-->>API: Transaction committed

    Note over API,Cache: === UPDATE CACHES ===
    API->>Cache: SETEX idempotency:hold:{key} 86400 {response}
    API->>Cache: DEL partition:{partition_id}:balance
    API->>Cache: DEL dashboard:{org_id}
    API->>Cache: DEL header:{org_id}:unallocated
    Cache-->>API: Caches invalidated

    Note over API,Events: === PUBLISH EVENTS ===
    API->>Events: Publish to "partition.events"<br/>{<br/>  "event_type": "HOLD_CREATED",<br/>  "event_id": "evt-hold-001",<br/>  "timestamp": "2024-01-15T10:35:10Z",<br/>  "aggregate_id": "hold-789",<br/>  "aggregate_type": "HOLD",<br/>  "payload": {<br/>    "hold_id": "hold-789",<br/>    "partition_id": "01HQ3...",<br/>    "amount": "50000.00",<br/>    "currency": "USD",<br/>    "new_partition_balance": "55000.00",<br/>    "reason": "Q1 campaign allocation"<br/>  },<br/>  "metadata": {<br/>    "correlation_id": "{request_id}",<br/>    "actor": "usr-456"<br/>  }<br/>}

    Events->>Notify: Consumer processes event
    Notify->>Notify: Check notification rules:<br/>• Threshold alert: amount >= 10000 → trigger<br/>• Recipients: org admins, partition watchers

    Notify->>Treasurer: In-app notification:<br/>"$50,000 allocated to Marketing Q1 Budget"

    Note over API,UI: === RESPONSE ===
    API-->>UI: 201 Created<br/>Headers:<br/>  X-Request-ID: {request_id}<br/>  Location: /api/v1/holds/hold-789<br/><br/>Body:<br/>{<br/>  "data": {<br/>    "hold": {<br/>      "id": "hold-789",<br/>      "partition_id": "01HQ3...",<br/>      "amount": "50000.00",<br/>      "currency": "USD",<br/>      "status": "ACTIVE",<br/>      "reason": "Q1 campaign allocation",<br/>      "reference": "PO-2024-001",<br/>      "effective_date": "2024-01-15T10:35:05Z",<br/>      "created_at": "2024-01-15T10:35:05Z",<br/>      "created_by": "usr-456"<br/>    },<br/>    "partition_balance": {<br/>      "currency": "USD",<br/>      "available": "25000.00",<br/>      "held": "55000.00",<br/>      "total": "80000.00"<br/>    },<br/>    "header_unallocated": {<br/>      "currency": "USD",<br/>      "amount": "200000.00"<br/>    }<br/>  },<br/>  "links": {<br/>    "hold": "/api/v1/holds/hold-789",<br/>    "partition": "/api/v1/partitions/01HQ3...",<br/>    "release": "/api/v1/holds/hold-789/release"<br/>  }<br/>}

    UI->>UI: Update UI state:<br/>• Refresh partition balance display<br/>• Update HEADER unallocated indicator<br/>• Add hold to recent activity

    UI-->>Treasurer: Display success:<br/>"✓ $50,000.00 USD allocated to partition"<br/><br/>Show updated balances:<br/>• Partition held: $55,000.00<br/>• HEADER unallocated: $200,000.00
```

## 3. Inbound Transaction Routing Workflow

```mermaid
sequenceDiagram
    autonumber
    participant Sender as External Sender<br/>(Bank/Wire/ACH)
    participant SenderBank as Sender's Bank
    participant PGP as Partner Gateway Platform
    participant SWIFT as SWIFT Network<br/>(or Fedwire/ACH)
    participant PDR as PDR Integration<br/>(Payment Data Router)
    participant API as Partition Service
    participant Cache as Redis Cache
    participant DB as Partition Database
    participant BDA as HEADER Account (BDA)
    participant Events as Event Bus (Kafka)
    participant Notify as Notification Service
    participant Webhook as Client Webhooks

    Note over Sender,SenderBank: === PAYMENT INITIATION ===
    Sender->>SenderBank: Initiate wire transfer<br/>Beneficiary: "ACME Corp"<br/>Account: "VA-ACME-X7K9M2P4Q1R8"<br/>Amount: $25,000.00 USD<br/>Reference: "Invoice INV-2024-001"

    SenderBank->>SenderBank: Validate payment details:<br/>• Beneficiary account format<br/>• AML/KYC checks on sender<br/>• Sufficient sender balance<br/>• Sanctions screening (OFAC/EU)

    Note over SenderBank,SWIFT: === PAYMENT NETWORK ROUTING ===
    SenderBank->>SWIFT: MT103 Single Customer Credit Transfer<br/>{<br/>  :20: Transaction Ref "TXN123456"<br/>  :23B: Bank Operation Code "CRED"<br/>  :32A: Value Date/Currency/Amount<br/>        "240115USD25000,00"<br/>  :50K: Ordering Customer (Sender)<br/>  :59: Beneficiary "VA-ACME-X7K9M2P4Q1R8"<br/>  :70: Remittance Info "INV-2024-001"<br/>  :71A: Details of Charges "SHA"<br/>}

    SWIFT->>SWIFT: Message validation<br/>Routing via correspondent banks

    SWIFT->>PGP: Deliver MT103 to Banking Partner<br/>(as receiving bank)

    Note over PGP,PDR: === PARTNER PROCESSING ===
    PGP->>PGP: Receive and parse MT103:<br/>• Extract beneficiary account<br/>• Identify as virtual account (VA- prefix)<br/>• Route to PDR for virtual account lookup

    PGP->>PGP: Compliance checks:<br/>• Sanctions screening<br/>• AML transaction monitoring<br/>• Fraud detection scoring

    PGP->>PDR: Route inbound payment<br/>POST /transactions/inbound<br/>{<br/>  "message_type": "MT103",<br/>  "transaction_ref": "TXN123456",<br/>  "value_date": "2024-01-15",<br/>  "amount": "25000.00",<br/>  "currency": "USD",<br/>  "beneficiary_account": "VA-ACME-X7K9M2P4Q1R8",<br/>  "ordering_customer": {<br/>    "name": "ABC Supplies Ltd",<br/>    "account": "GB82WEST12345698765432",<br/>    "bank_bic": "WESTGB2L"<br/>  },<br/>  "remittance_info": "INV-2024-001",<br/>  "charges": "SHA",<br/>  "intermediary_bank": null,<br/>  "raw_message": "{base64_encoded_mt103}"<br/>}

    Note over PDR,Cache: === VIRTUAL ACCOUNT LOOKUP ===
    PDR->>Cache: GET va_mapping:VA-ACME-X7K9M2P4Q1R8
    alt Cache hit
        Cache-->>PDR: Cached mapping:<br/>{partition_id, header_account, org_id, status}
    else Cache miss
        Cache-->>PDR: Not found
        PDR->>API: GET /internal/partitions/by-account/{account_number}
        API->>DB: SELECT p.*, pb.available_balance<br/>FROM partitions p<br/>LEFT JOIN partition_balances pb<br/>  ON p.id = pb.partition_id<br/>  AND pb.currency = $2<br/>WHERE p.account_number = $1

        alt Partition not found
            DB-->>API: No rows
            API-->>PDR: 404 Not Found<br/>{<br/>  "error": "ACCOUNT_NOT_FOUND",<br/>  "code": "RTE_001",<br/>  "account": "VA-ACME-X7K9M2P4Q1R8"<br/>}
            PDR-->>PGP: REJECT payment<br/>{<br/>  "reject_code": "AC04",<br/>  "reason": "Account not found"<br/>}
            PGP-->>SWIFT: MT199 Rejection message
            SWIFT-->>SenderBank: Payment rejected
            SenderBank-->>Sender: "Payment failed: Invalid beneficiary account"
        else Partition found
            DB-->>API: Partition details
            API-->>PDR: 200 OK {partition_details}
            PDR->>Cache: SETEX va_mapping:{account} 3600<br/>{partition_id, header, org, status, capabilities, currencies}
        end
    end

    Note over PDR,PDR: === COMPREHENSIVE VALIDATION ===
    PDR->>PDR: Step 1: Status Validation<br/>• partition.status == "ACTIVE"<br/>• If "SUSPENDED" → reject "AC06" (Account blocked)<br/>• If "CLOSED" → reject "AC04" (Account closed)<br/>• If "EXPIRED" → reject "AC04" (Account expired)

    alt Partition not active
        PDR-->>PGP: REJECT<br/>{<br/>  "reject_code": "AC06",<br/>  "reason": "Account blocked/suspended",<br/>  "partition_status": "SUSPENDED",<br/>  "suspended_reason": "Compliance review"<br/>}
        PGP-->>SWIFT: MT199 Rejection
        SWIFT-->>SenderBank: Rejection notification
        SenderBank-->>Sender: "Payment failed: Beneficiary account blocked"
    end

    PDR->>PDR: Step 2: Expiry Validation<br/>• partition.expiry_date > NOW()<br/>• If expired → reject with specific date

    alt Partition expired
        PDR-->>PGP: REJECT<br/>{<br/>  "reject_code": "AC04",<br/>  "reason": "Account expired",<br/>  "expiry_date": "2024-01-01T00:00:00Z"<br/>}
        PGP-->>SWIFT: MT199 Rejection
        SWIFT-->>SenderBank: Rejection
        SenderBank-->>Sender: "Payment failed: Beneficiary account expired"
    end

    PDR->>PDR: Step 3: Capability Validation<br/>• "RECEIVE" in partition.capabilities<br/>• If not → reject (account cannot receive)

    alt Receipts disabled
        PDR-->>PGP: REJECT<br/>{<br/>  "reject_code": "AC06",<br/>  "reason": "Account not enabled for receipts",<br/>  "capabilities": ["TRANSFER_OUT"]<br/>}
        PGP-->>SWIFT: MT199 Rejection
        SWIFT-->>SenderBank: Rejection
        SenderBank-->>Sender: "Payment failed: Account cannot receive payments"
    end

    PDR->>PDR: Step 4: Currency Validation<br/>• "USD" in partition.currencies<br/>• Check if multi-currency or conversion needed

    alt Currency not supported
        PDR-->>PGP: REJECT<br/>{<br/>  "reject_code": "AC07",<br/>  "reason": "Currency not supported",<br/>  "transaction_currency": "USD",<br/>  "supported_currencies": ["EUR", "GBP"]<br/>}
        PGP-->>SWIFT: MT199 Rejection
        SWIFT-->>SenderBank: Rejection
        SenderBank-->>Sender: "Payment failed: Currency not accepted"
    end

    PDR->>PDR: Step 5: Amount Validation<br/>• Check min/max transaction limits<br/>• Check daily/monthly limits if configured

    alt Amount exceeds limits
        PDR-->>PGP: REJECT<br/>{<br/>  "reject_code": "AM02",<br/>  "reason": "Amount exceeds limit",<br/>  "amount": "25000.00",<br/>  "limit": "10000.00",<br/>  "limit_type": "per_transaction"<br/>}
    end

    PDR->>PDR: Step 6: Sender Screening (optional)<br/>• Check sender against blocklist<br/>• Verify sender country allowed

    Note over PDR,PDR: All validations passed ✓

    Note over PDR,BDA: === CREDIT HEADER ACCOUNT ===
    PDR->>BDA: POST /accounts/{header_id}/credits<br/>Headers:<br/>  X-Idempotency-Key: "txn-{transaction_ref}"<br/>  X-Correlation-ID: {correlation_id}<br/><br/>Body:<br/>{<br/>  "amount": "25000.00",<br/>  "currency": "USD",<br/>  "reference": "SWIFT:TXN123456",<br/>  "value_date": "2024-01-15",<br/>  "source": {<br/>    "type": "SWIFT_MT103",<br/>    "bank_bic": "WESTGB2L",<br/>    "account": "GB82WEST12345698765432"<br/>  },<br/>  "metadata": {<br/>    "virtual_account": "VA-ACME-X7K9M2P4Q1R8",<br/>    "partition_id": "01HQ3...",<br/>    "remittance_info": "INV-2024-001"<br/>  }<br/>}

    BDA->>BDA: Process credit:<br/>• Validate account exists<br/>• Apply credit to balance<br/>• Record transaction

    BDA-->>PDR: 201 Created<br/>{<br/>  "credit_id": "bda-cr-789",<br/>  "status": "COMPLETED",<br/>  "amount": "25000.00",<br/>  "new_balance": "525000.00",<br/>  "value_date": "2024-01-15",<br/>  "booked_at": "2024-01-15T10:45:30Z"<br/>}

    Note over PDR,API: === TAG TRANSACTION TO PARTITION ===
    PDR->>API: POST /internal/transactions<br/>Headers:<br/>  X-Internal-API-Key: {internal_key}<br/>  X-Correlation-ID: {correlation_id}<br/>  X-Idempotency-Key: {transaction_ref}<br/><br/>Body:<br/>{<br/>  "partition_id": "01HQ3...",<br/>  "type": "INBOUND",<br/>  "channel": "SWIFT",<br/>  "amount": "25000.00",<br/>  "currency": "USD",<br/>  "external_ref": "TXN123456",<br/>  "bda_credit_id": "bda-cr-789",<br/>  "value_date": "2024-01-15",<br/>  "counterparty": {<br/>    "name": "ABC Supplies Ltd",<br/>    "account": "GB82WEST12345698765432",<br/>    "bank_name": "WESTMINSTER BANK",<br/>    "bank_bic": "WESTGB2L",<br/>    "country": "GB"<br/>  },<br/>  "remittance_info": "INV-2024-001",<br/>  "charges": {<br/>    "type": "SHA",<br/>    "amount": "0.00"<br/>  },<br/>  "raw_data": {<br/>    "message_type": "MT103",<br/>    "message_hash": "sha256:abc123..."<br/>  }<br/>}

    Note over API,DB: === TRANSACTION PROCESSING ===
    API->>DB: BEGIN TRANSACTION

    API->>DB: INSERT INTO transactions (<br/>  id, partition_id, org_id,<br/>  type, channel, direction,<br/>  amount, currency,<br/>  external_ref, bda_ref,<br/>  value_date, booked_at,<br/>  status, counterparty,<br/>  remittance_info, metadata,<br/>  created_at<br/>) VALUES (<br/>  $1, $2, $3,<br/>  'INBOUND', 'SWIFT', 'CREDIT',<br/>  $4, $5,<br/>  $6, $7,<br/>  $8, NOW(),<br/>  'COMPLETED', $9::jsonb,<br/>  $10, $11::jsonb,<br/>  NOW()<br/>)<br/>ON CONFLICT (external_ref, channel) DO NOTHING<br/>RETURNING *

    DB-->>API: Transaction created:<br/>{id: "txn-001", status: "COMPLETED", ...}

    Note over API,DB: === UPDATE PARTITION BALANCE ===
    API->>DB: UPDATE partition_balances<br/>SET<br/>  available_balance = available_balance + $1,<br/>  pending_in = GREATEST(0, pending_in - $1),<br/>  last_transaction_at = NOW(),<br/>  last_updated = NOW(),<br/>  version = version + 1<br/>WHERE partition_id = $2<br/>  AND currency = $3<br/>RETURNING *

    DB-->>API: Updated:<br/>{available_balance: "50000.00", version: 5}

    Note over API,DB: === RECORD BALANCE HISTORY ===
    API->>DB: INSERT INTO balance_history (<br/>  id, partition_id, currency,<br/>  balance_type, amount_before, amount_after,<br/>  change_amount, change_type,<br/>  reference_type, reference_id,<br/>  transaction_id, created_at<br/>) VALUES (<br/>  $1, $2, $3,<br/>  'AVAILABLE', 25000.00, 50000.00,<br/>  25000.00, 'CREDIT',<br/>  'TRANSACTION', $4,<br/>  $4, NOW()<br/>)

    DB-->>API: History recorded

    Note over API,DB: === AUDIT LOG ===
    API->>DB: INSERT INTO audit_logs (<br/>  id, entity_type, entity_id,<br/>  action, actor_id, actor_type,<br/>  org_id, changes, metadata,<br/>  created_at<br/>) VALUES (<br/>  $1, 'TRANSACTION', $2,<br/>  'INBOUND_RECEIVED', 'SYSTEM', 'SYSTEM',<br/>  $3,<br/>  jsonb_build_object(<br/>    'amount', '25000.00',<br/>    'currency', 'USD',<br/>    'counterparty', 'ABC Supplies Ltd',<br/>    'external_ref', 'TXN123456'<br/>  ),<br/>  $4::jsonb,<br/>  NOW()<br/>)

    DB-->>API: Audit logged

    API->>DB: COMMIT TRANSACTION
    DB-->>API: Committed

    Note over API,Cache: === INVALIDATE CACHES ===
    API->>Cache: Multi-key delete:<br/>DEL partition:{id}:balance<br/>DEL partition:{id}:transactions:recent<br/>DEL dashboard:{org_id}<br/>DEL header:{org_id}:balance

    Cache-->>API: Deleted

    API-->>PDR: 201 Created<br/>{<br/>  "transaction_id": "txn-001",<br/>  "status": "COMPLETED",<br/>  "partition_id": "01HQ3...",<br/>  "amount": "25000.00",<br/>  "new_balance": "50000.00"<br/>}

    Note over PDR,Events: === PUBLISH EVENTS ===
    PDR->>Events: Publish to "transaction.events"<br/>{<br/>  "event_type": "INBOUND_TRANSACTION_COMPLETED",<br/>  "event_id": "evt-txn-001",<br/>  "timestamp": "2024-01-15T10:45:35Z",<br/>  "aggregate_id": "txn-001",<br/>  "aggregate_type": "TRANSACTION",<br/>  "payload": {<br/>    "transaction_id": "txn-001",<br/>    "partition_id": "01HQ3...",<br/>    "partition_name": "Marketing Q1 Budget",<br/>    "org_id": "acme-corp",<br/>    "amount": "25000.00",<br/>    "currency": "USD",<br/>    "counterparty": "ABC Supplies Ltd",<br/>    "channel": "SWIFT",<br/>    "reference": "INV-2024-001",<br/>    "new_balance": "50000.00"<br/>  },<br/>  "metadata": {<br/>    "correlation_id": "{correlation_id}",<br/>    "external_ref": "TXN123456"<br/>  }<br/>}

    Note over Events,Notify: === NOTIFICATION PROCESSING ===
    Events->>Notify: Consumer receives event

    Notify->>Notify: Evaluate notification rules:<br/>1. Transaction receipts enabled? → Yes<br/>2. Amount threshold alerts:<br/>   • >= $10,000 → notify admins<br/>3. Specific counterparty alerts? → No<br/>4. User preferences

    Notify->>Notify: Build notification:<br/>• Subject: "Payment received: $25,000.00"<br/>• Body: "ABC Supplies Ltd paid INV-2024-001"

    par Send notifications
        Notify-->>Notify: Email to treasurer@acme.com
        Notify-->>Notify: Push notification to mobile app
        Notify-->>Notify: In-app notification
        Notify-->>Notify: Slack integration (if configured)
    end

    Note over Events,Webhook: === WEBHOOK DELIVERY ===
    Events->>Webhook: Consumer for webhooks

    Webhook->>Webhook: Load org webhook config:<br/>• URL: https://acme.com/webhooks/treasury<br/>• Events: ["transaction.inbound"]<br/>• Secret: {webhook_secret}

    Webhook->>Webhook: Build webhook payload:<br/>{<br/>  "event": "transaction.inbound",<br/>  "timestamp": "2024-01-15T10:45:35Z",<br/>  "data": {<br/>    "transaction_id": "txn-001",<br/>    "partition_id": "01HQ3...",<br/>    "amount": "25000.00",<br/>    "currency": "USD",<br/>    "counterparty": "ABC Supplies Ltd",<br/>    "reference": "INV-2024-001"<br/>  }<br/>}<br/><br/>Sign with HMAC-SHA256

    Webhook->>Webhook: POST to https://acme.com/webhooks/treasury<br/>Headers:<br/>  X-Webhook-Signature: sha256=abc123...<br/>  X-Webhook-ID: wh-001<br/>  X-Webhook-Timestamp: 1705319135

    alt Webhook delivery fails
        Webhook->>Webhook: Retry with exponential backoff:<br/>• Attempt 1: immediate<br/>• Attempt 2: 1 min<br/>• Attempt 3: 5 min<br/>• Attempt 4: 30 min<br/>• Attempt 5: 2 hours<br/>• Max: 24 hours, then dead letter
    else Webhook delivered
        Webhook->>Webhook: Log successful delivery
    end

    Note over PDR,PGP: === CONFIRM TO PAYMENT NETWORK ===
    PDR-->>PGP: Transaction processed<br/>{<br/>  "status": "ACCEPTED",<br/>  "reference": "TXN123456",<br/>  "booked_at": "2024-01-15T10:45:30Z",<br/>  "internal_ref": "txn-001"<br/>}

    PGP-->>PGP: Update transaction status<br/>Prepare confirmation message

    PGP-->>SWIFT: MT199 Confirmation (optional)<br/>or status update

    SWIFT-->>SenderBank: Delivery confirmation

    SenderBank-->>Sender: "Payment successful"<br/>Transaction ref: TXN123456
```

## 4. Partition Statement Report Workflow

```mermaid
sequenceDiagram
    autonumber
    participant User as CFO / Treasurer
    participant UI as Treasury Console
    participant Auth as Auth Service
    participant API as Partition Service
    participant Cache as Redis Cache
    participant DB as Partition Database
    participant S3 as S3 Object Storage
    participant Queue as Job Queue (Bull)
    participant Worker as Report Worker
    participant Events as Event Bus
    participant Notify as Notification Service

    Note over User,UI: === USER INITIATES STATEMENT GENERATION ===
    User->>UI: Navigate to partition details<br/>"Marketing Q1 Budget"

    UI->>UI: Load partition view with:<br/>• Balance summary<br/>• Recent transactions<br/>• Statement generation options

    User->>UI: Click "Generate Statement"
    UI->>UI: Open statement configuration modal

    User->>UI: Configure statement parameters:<br/>• Date range: 2024-01-01 to 2024-01-31<br/>• Format: PDF (options: PDF, CSV, MT940, CAMT.053)<br/>• Include: All transaction types<br/>• Group by: Day<br/>• Currency: USD<br/>• Language: English<br/>• Additional options:<br/>  - Include running balance: Yes<br/>  - Include counterparty details: Yes<br/>  - Include remittance info: Yes

    UI->>UI: Client-side validation:<br/>• Date range: max 12 months<br/>• From date <= To date<br/>• To date <= today<br/>• Format: valid enum

    Note over UI,API: === API REQUEST ===
    UI->>API: POST /api/v1/partitions/{partition_id}/statements<br/>Headers:<br/>  Authorization: Bearer {jwt_token}<br/>  X-Request-ID: {uuid}<br/>  Accept-Language: en-US<br/><br/>Body:<br/>{<br/>  "date_from": "2024-01-01",<br/>  "date_to": "2024-01-31",<br/>  "format": "PDF",<br/>  "currency": "USD",<br/>  "options": {<br/>    "include_running_balance": true,<br/>    "include_counterparty": true,<br/>    "include_remittance": true,<br/>    "group_by": "DAY",<br/>    "timezone": "America/New_York"<br/>  },<br/>  "delivery": {<br/>    "method": "DOWNLOAD",<br/>    "email": null<br/>  }<br/>}

    Note over API,Auth: === AUTHENTICATION & AUTHORIZATION ===
    API->>Auth: Validate JWT token
    Auth-->>API: Token valid<br/>{user_id, org_id, roles, permissions}

    API->>API: RBAC Check:<br/>• Required: "partition:read" AND "statement:generate"<br/>• User roles: ["CFO"] → has permissions<br/>• Verify user belongs to partition's org

    alt Insufficient permissions
        API-->>UI: 403 Forbidden<br/>{<br/>  "error": "INSUFFICIENT_PERMISSIONS",<br/>  "code": "AUTH_003",<br/>  "required": ["partition:read", "statement:generate"]<br/>}
    end

    Note over API,DB: === LOAD PARTITION ===
    API->>DB: SELECT p.*, o.name as org_name, o.address<br/>FROM partitions p<br/>JOIN organizations o ON p.org_id = o.id<br/>WHERE p.id = $1 AND p.org_id = $2

    alt Partition not found
        DB-->>API: No rows
        API-->>UI: 404 Not Found
    else Partition found
        DB-->>API: Partition + org details:<br/>{<br/>  id: "01HQ3...",<br/>  name: "Marketing Q1 Budget",<br/>  account_number: "VA-ACME-X7K9M2P4Q1R8",<br/>  currencies: ["USD", "EUR"],<br/>  org_name: "ACME Corporation",<br/>  org_address: {...}<br/>}
    end

    Note over API,API: === VALIDATE REQUEST ===
    API->>API: Validate statement parameters:<br/>1. Date range validation:<br/>   • Max span: 365 days → 31 days OK<br/>   • From <= To → OK<br/>   • To <= TODAY → OK<br/><br/>2. Currency validation:<br/>   • "USD" in partition.currencies → OK<br/><br/>3. Format validation:<br/>   • PDF → supported<br/><br/>4. Estimate result size:<br/>   • Check transaction count in range

    API->>DB: SELECT COUNT(*) as txn_count,<br/>  SUM(CASE WHEN direction = 'CREDIT' THEN amount ELSE 0 END) as total_in,<br/>  SUM(CASE WHEN direction = 'DEBIT' THEN amount ELSE 0 END) as total_out<br/>FROM transactions<br/>WHERE partition_id = $1<br/>  AND currency = $2<br/>  AND booked_at >= $3<br/>  AND booked_at <= $4

    DB-->>API: Stats:<br/>{txn_count: 156, total_in: 250000, total_out: 175000}

    Note over API,API: === DETERMINE PROCESSING MODE ===
    API->>API: Decide sync vs async:<br/>• Transactions: 156<br/>• Threshold for async: 500<br/>• Mode: SYNCHRONOUS (small report)

    Note over API,DB: === CALCULATE OPENING BALANCE ===
    API->>DB: WITH balance_at_start AS (<br/>  SELECT<br/>    COALESCE(SUM(<br/>      CASE WHEN direction = 'CREDIT' THEN amount<br/>           ELSE -amount END<br/>    ), 0) as balance<br/>  FROM transactions<br/>  WHERE partition_id = $1<br/>    AND currency = $2<br/>    AND booked_at < $3<br/>)<br/>SELECT balance FROM balance_at_start

    DB-->>API: Opening balance: 25000.00

    Note over API,DB: === FETCH TRANSACTIONS ===
    API->>DB: SELECT<br/>  t.id, t.type, t.channel, t.direction,<br/>  t.amount, t.currency,<br/>  t.external_ref, t.value_date, t.booked_at,<br/>  t.counterparty, t.remittance_info,<br/>  t.status, t.metadata<br/>FROM transactions t<br/>WHERE t.partition_id = $1<br/>  AND t.currency = $2<br/>  AND t.booked_at >= $3<br/>  AND t.booked_at <= $4<br/>  AND t.status = 'COMPLETED'<br/>ORDER BY t.booked_at ASC, t.id ASC

    DB-->>API: 156 transaction records:<br/>[<br/>  {id: "txn-001", direction: "CREDIT", amount: 25000, ...},<br/>  {id: "txn-002", direction: "DEBIT", amount: 5000, ...},<br/>  ...<br/>]

    Note over API,DB: === FETCH HOLD HISTORY ===
    API->>DB: SELECT<br/>  h.id, h.amount, h.currency,<br/>  h.reason, h.status, h.hold_type,<br/>  h.created_at, h.released_at,<br/>  h.created_by, u.name as created_by_name<br/>FROM holds h<br/>LEFT JOIN users u ON h.created_by = u.id<br/>WHERE h.partition_id = $1<br/>  AND h.currency = $2<br/>  AND (<br/>    h.created_at BETWEEN $3 AND $4<br/>    OR h.released_at BETWEEN $3 AND $4<br/>  )<br/>ORDER BY h.created_at ASC

    DB-->>API: 8 hold records:<br/>[<br/>  {id: "hold-001", amount: 50000, status: "ACTIVE", ...},<br/>  {id: "hold-002", amount: 10000, status: "RELEASED", ...},<br/>  ...<br/>]

    Note over API,API: === CALCULATE RUNNING BALANCES ===
    API->>API: Process transactions chronologically:<br/><br/>Running balance calculation:<br/>  opening_balance: 25,000.00<br/><br/>  Day 1 (2024-01-02):<br/>    + 25,000.00 (CREDIT) → 50,000.00<br/>    - 5,000.00 (DEBIT) → 45,000.00<br/>  <br/>  Day 2 (2024-01-03):<br/>    + 15,000.00 (CREDIT) → 60,000.00<br/>  <br/>  ... (continue for all transactions)<br/>  <br/>  closing_balance: 100,000.00<br/><br/>Summary calculations:<br/>  • Total credits: 250,000.00<br/>  • Total debits: 175,000.00<br/>  • Net change: +75,000.00<br/>  • Transaction count: 156<br/>  • Avg transaction: 2,724.36

    Note over API,API: === GENERATE PDF STATEMENT ===
    API->>API: Build statement document:<br/><br/>1. Header Section:<br/>   • Organization: ACME Corporation<br/>   • Account: VA-ACME-X7K9M2P4Q1R8<br/>   • Partition: Marketing Q1 Budget<br/>   • Statement Period: Jan 1-31, 2024<br/>   • Generated: 2024-02-01 10:30:00<br/>   • Currency: USD<br/><br/>2. Balance Summary:<br/>   • Opening Balance: $25,000.00<br/>   • Total Credits: $250,000.00<br/>   • Total Debits: $175,000.00<br/>   • Closing Balance: $100,000.00<br/><br/>3. Transaction Table (per day group):<br/>   | Date | Ref | Description | Debit | Credit | Balance |<br/>   |------|-----|-------------|-------|--------|---------|<br/>   | Jan 2 | TXN001 | ABC Supplies | | 25,000 | 50,000 |<br/>   | Jan 2 | TXN002 | Wire to XYZ | 5,000 | | 45,000 |<br/>   | ... |<br/><br/>4. Hold Activity Section:<br/>   | Date | Hold ID | Amount | Status | Reason |<br/>   |------|---------|--------|--------|--------|<br/>   | Jan 5 | HOLD001 | 50,000 | Active | Q1 alloc |<br/><br/>5. Footer:<br/>   • Page X of Y<br/>   • Generated by Treasury Console<br/>   • Confidential

    API->>API: Render PDF using template:<br/>• Apply organization branding<br/>• Format numbers per locale<br/>• Add digital watermark<br/>• Generate checksum for integrity

    Note over API,S3: === STORE GENERATED DOCUMENT ===
    API->>S3: PUT /statements/{org_id}/{partition_id}/{year}/{month}/{statement_id}.pdf<br/>Headers:<br/>  Content-Type: application/pdf<br/>  x-amz-server-side-encryption: AES256<br/>  x-amz-meta-partition-id: 01HQ3...<br/>  x-amz-meta-date-range: 2024-01-01_2024-01-31<br/><br/>Body: {pdf_binary}

    S3-->>API: 200 OK<br/>{<br/>  "key": "statements/acme/.../stmt-001.pdf",<br/>  "etag": "abc123...",<br/>  "size": 245760<br/>}

    API->>S3: Generate presigned download URL<br/>Expiry: 1 hour

    S3-->>API: Presigned URL:<br/>https://s3.../statements/.../stmt-001.pdf?X-Amz-...

    Note over API,DB: === SAVE STATEMENT RECORD ===
    API->>DB: INSERT INTO statements (<br/>  id, partition_id, org_id,<br/>  date_from, date_to,<br/>  format, currency,<br/>  opening_balance, closing_balance,<br/>  total_credits, total_debits,<br/>  transaction_count,<br/>  file_key, file_size, file_checksum,<br/>  options, generated_by,<br/>  created_at, expires_at<br/>) VALUES (<br/>  $1, $2, $3,<br/>  $4, $5,<br/>  'PDF', 'USD',<br/>  25000.00, 100000.00,<br/>  250000.00, 175000.00,<br/>  156,<br/>  $6, 245760, $7,<br/>  $8::jsonb, $9,<br/>  NOW(), NOW() + INTERVAL '90 days'<br/>)<br/>RETURNING *

    DB-->>API: Statement record saved

    Note over API,DB: === AUDIT LOG ===
    API->>DB: INSERT INTO audit_logs (<br/>  id, entity_type, entity_id,<br/>  action, actor_id, actor_type,<br/>  org_id, ip_address,<br/>  changes, metadata, created_at<br/>) VALUES (<br/>  $1, 'STATEMENT', $2,<br/>  'GENERATE', $3, 'USER',<br/>  $4, $5,<br/>  jsonb_build_object(<br/>    'partition_id', $6,<br/>    'date_range', $7,<br/>    'format', 'PDF',<br/>    'transaction_count', 156<br/>  ),<br/>  $8::jsonb, NOW()<br/>)

    DB-->>API: Audit logged

    Note over API,UI: === RESPONSE ===
    API-->>UI: 200 OK<br/>Headers:<br/>  X-Request-ID: {request_id}<br/>  Content-Type: application/json<br/><br/>Body:<br/>{<br/>  "data": {<br/>    "statement_id": "stmt-001",<br/>    "partition_id": "01HQ3...",<br/>    "partition_name": "Marketing Q1 Budget",<br/>    "period": {<br/>      "from": "2024-01-01",<br/>      "to": "2024-01-31"<br/>    },<br/>    "currency": "USD",<br/>    "summary": {<br/>      "opening_balance": "25000.00",<br/>      "closing_balance": "100000.00",<br/>      "total_credits": "250000.00",<br/>      "total_debits": "175000.00",<br/>      "net_change": "75000.00",<br/>      "transaction_count": 156<br/>    },<br/>    "format": "PDF",<br/>    "file": {<br/>      "size": 245760,<br/>      "download_url": "https://s3.../stmt-001.pdf?...",<br/>      "expires_at": "2024-02-01T11:30:00Z"<br/>    },<br/>    "generated_at": "2024-02-01T10:30:00Z",<br/>    "generated_by": "usr-456"<br/>  },<br/>  "links": {<br/>    "self": "/api/v1/statements/stmt-001",<br/>    "partition": "/api/v1/partitions/01HQ3...",<br/>    "regenerate": "/api/v1/partitions/01HQ3.../statements"<br/>  }<br/>}

    UI->>UI: Process response:<br/>• Show statement summary<br/>• Enable download button<br/>• Show preview (first page)

    UI-->>User: Display statement panel:<br/>"✓ Statement generated successfully"<br/><br/>• Preview thumbnail<br/>• Download PDF button<br/>• Summary metrics card<br/>• Option to email statement

    User->>UI: Click "Download PDF"
    UI->>UI: Initiate download from presigned URL
    UI-->>User: PDF downloaded to device

    Note over API,Queue: === ASYNC PROCESSING (FOR LARGE REPORTS) ===
    Note right of API: If transaction_count > 500,<br/>switch to async mode:

    rect rgb(240, 240, 255)
        API->>Queue: Add job to "statement-generation" queue<br/>{<br/>  job_id: "job-001",<br/>  partition_id: "01HQ3...",<br/>  params: {...},<br/>  user_id: "usr-456",<br/>  priority: "normal"<br/>}

        API-->>UI: 202 Accepted<br/>{<br/>  "status": "PROCESSING",<br/>  "job_id": "job-001",<br/>  "estimated_time": 120,<br/>  "poll_url": "/api/v1/statements/jobs/job-001"<br/>}

        UI-->>User: "Generating statement...<br/>This may take a few minutes.<br/>We'll notify you when ready."

        Queue->>Worker: Process job

        Worker->>DB: Fetch all transactions (paginated)
        Worker->>Worker: Generate large PDF
        Worker->>S3: Upload PDF
        Worker->>DB: Save statement record

        Worker->>Events: Publish "statement.ready"
        Events->>Notify: Trigger notification

        Notify-->>User: Email: "Your statement is ready"<br/>Push: "Statement ready for download"
    end
```

## 5. Consolidated HEADER Statement Report Workflow

```mermaid
sequenceDiagram
    autonumber
    participant CFO as CFO
    participant UI as Treasury Console
    participant Auth as Auth Service
    participant API as Partition Service
    participant Cache as Redis Cache
    participant DB as Partition Database
    participant BDA as HEADER Account (BDA)
    participant S3 as S3 Object Storage
    participant Queue as Job Queue
    participant Worker as Report Worker
    participant Events as Event Bus

    Note over CFO,UI: === CFO INITIATES CONSOLIDATED REPORT ===
    CFO->>UI: Navigate to "HEADER Overview" section

    UI->>UI: Display HEADER dashboard:<br/>• Total balance across currencies<br/>• Allocation breakdown pie chart<br/>• Recent transaction summary<br/>• Quick action buttons

    CFO->>UI: Click "Consolidated Statement"
    UI->>UI: Open advanced statement modal

    CFO->>UI: Configure report parameters:<br/>• Date range: 2024-01-01 to 2024-01-31<br/>• Currencies: ["USD", "EUR", "SGD"] (or ALL)<br/>• Partitions: ALL (or select specific)<br/>• Grouping: By partition + by day<br/>• Include: <br/>  - Unallocated transactions<br/>  - Inter-partition transfers<br/>  - Hold activity<br/>• Format: PDF with CSV data export<br/>• Comparison: Include prior period (Dec 2023)

    UI->>UI: Validate configuration:<br/>• Max date range: 12 months<br/>• At least one currency selected<br/>• Valid partition selection

    Note over UI,API: === API REQUEST ===
    UI->>API: POST /api/v1/header/statements<br/>Headers:<br/>  Authorization: Bearer {jwt_token}<br/>  X-Request-ID: {uuid}<br/>  X-Idempotency-Key: {client_uuid}<br/><br/>Body:<br/>{<br/>  "date_from": "2024-01-01",<br/>  "date_to": "2024-01-31",<br/>  "currencies": ["USD", "EUR", "SGD"],<br/>  "partition_filter": {<br/>    "type": "ALL",<br/>    "ids": null<br/>  },<br/>  "grouping": {<br/>    "primary": "PARTITION",<br/>    "secondary": "DAY"<br/>  },<br/>  "include": {<br/>    "unallocated": true,<br/>    "inter_partition_transfers": true,<br/>    "hold_activity": true,<br/>    "pending_transactions": false<br/>  },<br/>  "comparison": {<br/>    "enabled": true,<br/>    "period": "PRIOR_MONTH"<br/>  },<br/>  "format": {<br/>    "primary": "PDF",<br/>    "include_data_export": true,<br/>    "data_format": "CSV"<br/>  },<br/>  "options": {<br/>    "timezone": "America/New_York",<br/>    "language": "en-US",<br/>    "number_format": "en-US"<br/>  }<br/>}

    Note over API,Auth: === AUTHENTICATION & AUTHORIZATION ===
    API->>Auth: Validate JWT token
    Auth-->>API: Token valid<br/>{user_id, org_id, roles: ["CFO"]}

    API->>API: Authorization check:<br/>• Required: "header:read" AND "statement:generate"<br/>• Additional for consolidated: "partition:list"<br/>• CFO role → all permissions granted

    Note over API,Cache: === CHECK FOR CACHED REPORT ===
    API->>Cache: GET consolidated_report:{org_id}:{date_range}:{hash(params)}

    alt Recent identical report exists
        Cache-->>API: Cached report metadata<br/>{statement_id, download_url, expires_at}
        API-->>UI: 200 OK<br/>{cached: true, statement: {...}}
    else No cache or expired
        Cache-->>API: Not found → generate new
    end

    Note over API,DB: === LOAD ALL PARTITIONS ===
    API->>DB: SELECT<br/>  p.id, p.name, p.account_number,<br/>  p.status, p.currencies,<br/>  p.capabilities, p.expiry_date,<br/>  p.metadata, p.created_at<br/>FROM partitions p<br/>WHERE p.org_id = $1<br/>  AND p.status != 'DELETED'<br/>ORDER BY p.name ASC

    DB-->>API: All partitions (15 total):<br/>[<br/>  {id: "p-001", name: "Marketing Q1", ...},<br/>  {id: "p-002", name: "Payroll", ...},<br/>  {id: "p-003", name: "Operations", ...},<br/>  ...<br/>]

    Note over API,BDA: === FETCH HEADER TRANSACTIONS ===
    API->>BDA: GET /accounts/{header_id}/transactions<br/>Query params:<br/>  ?from=2024-01-01<br/>  &to=2024-01-31<br/>  &currencies=USD,EUR,SGD<br/>  &include_pending=false<br/>  &page_size=1000<br/>  &sort=booked_at:asc

    BDA->>BDA: Query HEADER ledger<br/>for all transactions

    BDA-->>API: Paginated transactions (page 1):<br/>{<br/>  "data": [<br/>    {<br/>      "id": "bda-txn-001",<br/>      "type": "CREDIT",<br/>      "amount": "25000.00",<br/>      "currency": "USD",<br/>      "booked_at": "2024-01-02T10:30:00Z",<br/>      "value_date": "2024-01-02",<br/>      "reference": "SWIFT:TXN123456",<br/>      "counterparty": {...},<br/>      "metadata": {<br/>        "virtual_account": "VA-ACME-X7K9M2P4Q1R8",<br/>        "partition_id": "p-001"<br/>      }<br/>    },<br/>    ...<br/>  ],<br/>  "pagination": {<br/>    "total": 450,<br/>    "page": 1,<br/>    "pages": 1,<br/>    "has_more": false<br/>  }<br/>}

    Note over API,DB: === FETCH PARTITION TRANSACTION MAPPINGS ===
    API->>DB: SELECT<br/>  t.id, t.partition_id, t.bda_ref,<br/>  t.type, t.channel, t.direction,<br/>  t.amount, t.currency,<br/>  t.counterparty, t.remittance_info,<br/>  t.booked_at, t.value_date,<br/>  p.name as partition_name,<br/>  p.account_number as partition_account<br/>FROM transactions t<br/>JOIN partitions p ON t.partition_id = p.id<br/>WHERE t.org_id = $1<br/>  AND t.currency = ANY($2::text[])<br/>  AND t.booked_at >= $3<br/>  AND t.booked_at <= $4<br/>  AND t.status = 'COMPLETED'<br/>ORDER BY t.booked_at ASC

    DB-->>API: 380 partition-tagged transactions

    Note over API,DB: === FETCH HOLD ACTIVITY ===
    API->>DB: SELECT<br/>  h.id, h.partition_id, h.amount, h.currency,<br/>  h.reason, h.status, h.hold_type,<br/>  h.created_at, h.released_at,<br/>  p.name as partition_name<br/>FROM holds h<br/>JOIN partitions p ON h.partition_id = p.id<br/>WHERE h.org_id = $1<br/>  AND h.currency = ANY($2::text[])<br/>  AND (<br/>    h.created_at BETWEEN $3 AND $4<br/>    OR h.released_at BETWEEN $3 AND $4<br/>  )<br/>ORDER BY h.created_at ASC

    DB-->>API: 25 hold records

    Note over API,DB: === FETCH INTER-PARTITION TRANSFERS ===
    API->>DB: SELECT<br/>  tr.id, tr.source_partition_id, tr.dest_partition_id,<br/>  tr.amount, tr.currency, tr.reason,<br/>  tr.status, tr.created_at, tr.completed_at,<br/>  sp.name as source_name,<br/>  dp.name as dest_name<br/>FROM transfers tr<br/>JOIN partitions sp ON tr.source_partition_id = sp.id<br/>JOIN partitions dp ON tr.dest_partition_id = dp.id<br/>WHERE tr.org_id = $1<br/>  AND tr.currency = ANY($2::text[])<br/>  AND tr.created_at BETWEEN $3 AND $4<br/>  AND tr.status = 'COMPLETED'<br/>ORDER BY tr.created_at ASC

    DB-->>API: 12 inter-partition transfers

    Note over API,DB: === FETCH COMPARISON PERIOD DATA ===
    API->>DB: Same queries for Dec 2023<br/>(prior month comparison)

    DB-->>API: Prior period:<br/>• 420 transactions<br/>• 30 holds<br/>• 8 transfers

    Note over API,API: === MERGE AND ANNOTATE DATA ===
    API->>API: Step 1: Match BDA transactions to partitions<br/><br/>For each BDA transaction:<br/>• Extract partition_id from metadata<br/>• If no partition_id → mark as "UNALLOCATED"<br/>• Match with partition details (name, account)<br/><br/>Results:<br/>• 380 transactions → matched to partitions<br/>• 70 transactions → unallocated (direct HEADER)

    API->>API: Step 2: Calculate per-partition subtotals<br/><br/>For each partition + currency:<br/>{<br/>  "p-001 (Marketing Q1)": {<br/>    "USD": {<br/>      "credits": 125000.00,<br/>      "debits": 45000.00,<br/>      "net": 80000.00,<br/>      "count": 42,<br/>      "hold_balance": 50000.00<br/>    },<br/>    "EUR": {...}<br/>  },<br/>  "p-002 (Payroll)": {...},<br/>  "UNALLOCATED": {<br/>    "USD": {<br/>      "credits": 15000.00,<br/>      "debits": 8000.00,<br/>      "net": 7000.00,<br/>      "count": 70<br/>    }<br/>  }<br/>}

    API->>API: Step 3: Calculate HEADER totals<br/><br/>HEADER Summary by currency:<br/>{<br/>  "USD": {<br/>    "opening_balance": 350000.00,<br/>    "total_credits": 250000.00,<br/>    "total_debits": 175000.00,<br/>    "closing_balance": 425000.00,<br/>    "allocated_to_partitions": 380000.00,<br/>    "unallocated": 45000.00,<br/>    "total_held": 150000.00<br/>  },<br/>  "EUR": {...},<br/>  "SGD": {...}<br/>}

    API->>API: Step 4: Calculate comparison metrics<br/><br/>Month-over-Month comparison:<br/>{<br/>  "USD": {<br/>    "credits_change": "+15.2%",<br/>    "debits_change": "+8.5%",<br/>    "net_change": "+28.7%",<br/>    "volume_change": "+7.1%"<br/>  }<br/>}

    API->>API: Step 5: Generate daily breakdown<br/><br/>Per-day summary (grouped by partition):<br/>{<br/>  "2024-01-02": {<br/>    "Marketing Q1": [{txn1}, {txn2}],<br/>    "Payroll": [{txn3}],<br/>    "UNALLOCATED": [{txn4}]<br/>  },<br/>  "2024-01-03": {...}<br/>}

    Note over API,API: === GENERATE CONSOLIDATED REPORT ===
    API->>API: Build PDF document structure:<br/><br/>1. Cover Page:<br/>   • "Consolidated HEADER Statement"<br/>   • Organization: ACME Corporation<br/>   • Period: January 1-31, 2024<br/>   • Generated: Feb 1, 2024<br/>   • Prepared for: John Smith (CFO)<br/><br/>2. Executive Summary (Page 2):<br/>   • HEADER balance by currency<br/>   • Total allocated vs unallocated<br/>   • Key metrics & KPIs<br/>   • Month-over-month comparison chart<br/><br/>3. Partition Allocation Overview (Page 3-4):<br/>   • Pie chart: Allocation by partition<br/>   • Table: Partition balances & activity<br/>   • Bar chart: Top partitions by volume<br/><br/>4. Per-Currency Breakdown (Pages 5-7):<br/>   For each currency (USD, EUR, SGD):<br/>   • Opening/closing balance<br/>   • Transaction summary<br/>   • Partition subtotals<br/>   • Daily activity chart<br/><br/>5. Detailed Transaction Listing (Pages 8-20):<br/>   Grouped by partition, then by date:<br/>   | Date | Ref | Type | Partition | Counterparty | Debit | Credit | Balance |<br/>   Subtotals per partition<br/><br/>6. Hold Activity Summary (Page 21):<br/>   | Partition | Currency | Amount | Status | Created | Released |<br/>   Total held by partition<br/><br/>7. Inter-Partition Transfers (Page 22):<br/>   | Date | From | To | Amount | Reason |<br/><br/>8. Comparison Analysis (Page 23):<br/>   • Prior period vs current<br/>   • Trend analysis<br/>   • Variance explanations<br/><br/>9. Appendix:<br/>   • Glossary<br/>   • Report parameters<br/>   • Data integrity checksum

    API->>API: Render PDF with charting library:<br/>• Embed pie charts (D3/Chart.js)<br/>• Embed bar charts for trends<br/>• Apply corporate branding<br/>• Add page numbers & headers

    API->>API: Generate CSV data export:<br/>• transactions.csv (all transactions)<br/>• partitions.csv (partition summary)<br/>• holds.csv (hold activity)<br/>• transfers.csv (inter-partition)<br/>• summary.csv (aggregated metrics)

    API->>API: Create ZIP archive:<br/>consolidated_statement_2024-01.zip<br/>├── statement.pdf<br/>├── data/<br/>│   ├── transactions.csv<br/>│   ├── partitions.csv<br/>│   ├── holds.csv<br/>│   ├── transfers.csv<br/>│   └── summary.csv<br/>└── checksum.sha256

    Note over API,S3: === STORE GENERATED REPORTS ===
    API->>S3: PUT /reports/{org_id}/consolidated/{year}/{month}/<br/>  consolidated_2024-01_{statement_id}.zip<br/>Headers:<br/>  Content-Type: application/zip<br/>  x-amz-server-side-encryption: AES256

    S3-->>API: Upload complete<br/>{key: "...", size: 1245760}

    API->>S3: Generate presigned URL (1 hour expiry)
    S3-->>API: Download URL

    Note over API,DB: === SAVE REPORT METADATA ===
    API->>DB: INSERT INTO consolidated_statements (<br/>  id, org_id, header_id,<br/>  date_from, date_to,<br/>  currencies, partition_ids,<br/>  summary_data,<br/>  comparison_data,<br/>  file_key, file_size,<br/>  generated_by, created_at<br/>) VALUES (...)<br/>RETURNING *

    DB-->>API: Statement record saved

    Note over API,DB: === AUDIT LOG ===
    API->>DB: INSERT INTO audit_logs (<br/>  entity_type: 'CONSOLIDATED_STATEMENT',<br/>  action: 'GENERATE',<br/>  actor_id: {user_id},<br/>  changes: {<br/>    date_range, currencies,<br/>    partition_count: 15,<br/>    transaction_count: 450<br/>  }<br/>)

    DB-->>API: Audit logged

    Note over API,Cache: === CACHE REPORT REFERENCE ===
    API->>Cache: SETEX consolidated_report:{hash}<br/>TTL: 3600 (1 hour)<br/>Value: {statement_id, download_url}

    Cache-->>API: Cached

    Note over API,UI: === RESPONSE ===
    API-->>UI: 200 OK<br/>{<br/>  "data": {<br/>    "statement_id": "cstmt-001",<br/>    "type": "CONSOLIDATED_HEADER",<br/>    "period": {<br/>      "from": "2024-01-01",<br/>      "to": "2024-01-31"<br/>    },<br/>    "currencies": ["USD", "EUR", "SGD"],<br/>    "header_summary": {<br/>      "USD": {<br/>        "opening": "350000.00",<br/>        "closing": "425000.00",<br/>        "credits": "250000.00",<br/>        "debits": "175000.00",<br/>        "allocated": "380000.00",<br/>        "unallocated": "45000.00"<br/>      },<br/>      "EUR": {...},<br/>      "SGD": {...}<br/>    },<br/>    "partition_breakdown": [<br/>      {<br/>        "partition_id": "p-001",<br/>        "name": "Marketing Q1",<br/>        "USD": {credits: 125000, debits: 45000},<br/>        "transaction_count": 42<br/>      },<br/>      ...<br/>    ],<br/>    "comparison": {<br/>      "prior_period": "2023-12-01 to 2023-12-31",<br/>      "credits_change_pct": 15.2,<br/>      "debits_change_pct": 8.5<br/>    },<br/>    "files": {<br/>      "bundle_url": "https://s3.../cstmt-001.zip?...",<br/>      "bundle_size": 1245760,<br/>      "contents": ["statement.pdf", "data/*.csv"],<br/>      "expires_at": "2024-02-01T11:30:00Z"<br/>    },<br/>    "generated_at": "2024-02-01T10:30:00Z"<br/>  }<br/>}

    UI->>UI: Render consolidated report view:<br/>• Executive summary cards<br/>• Interactive pie chart (click to drill down)<br/>• Partition table with expand/collapse<br/>• Currency tabs<br/>• Comparison highlights

    UI-->>CFO: Display comprehensive dashboard:<br/><br/>Header Summary Panel:<br/>┌──────────────────────────────────────┐<br/>│ USD Balance: $425,000.00 (+21.4%)   │<br/>│ Allocated: $380,000 │ Unalloc: $45K │<br/>│ [Chart: Allocation by Partition]    │<br/>└──────────────────────────────────────┘<br/><br/>Partition Breakdown Table:<br/>┌─────────────┬──────────┬──────────┬─────┐<br/>│ Partition   │ Credits  │ Debits   │ Net │<br/>├─────────────┼──────────┼──────────┼─────┤<br/>│ Marketing   │ 125,000  │ 45,000   │ 80K │<br/>│ Payroll     │ 180,000  │ 175,000  │ 5K  │<br/>│ Operations  │ 50,000   │ 30,000   │ 20K │<br/>│ ...         │          │          │     │<br/>└─────────────┴──────────┴──────────┴─────┘<br/><br/>Download Options:<br/>• [Download Full Report (ZIP)]<br/>• [Download PDF Only]<br/>• [Export to Excel]<br/>• [Schedule Monthly Report]

    CFO->>UI: Click partition row to expand
    UI->>UI: Show transaction drill-down<br/>for selected partition

    CFO->>UI: Click "Download Full Report"
    UI->>UI: Download ZIP from presigned URL
    UI-->>CFO: ZIP file saved to device
```

## 6. Cross-Partition Transfer Workflow

```mermaid
sequenceDiagram
    autonumber
    participant Treasurer as Treasurer
    participant UI as Treasury Console
    participant API as Partition Service
    participant DB as Partition Database

    Treasurer->>UI: Select source partition
    Treasurer->>UI: Click "Transfer to Partition"
    Treasurer->>UI: Select destination & amount

    UI->>API: POST /transfers<br/>{source_id, dest_id, amount, currency}

    API->>DB: Get source partition
    DB-->>API: Source details

    API->>DB: Get destination partition
    DB-->>API: Destination details

    API->>API: Validate:<br/>- Source not expired<br/>- Destination not expired<br/>- Sufficient HOLD balance<br/>- Currency compatible<br/>- User permissions

    alt Validation fails
        API-->>UI: 400 Bad Request<br/>{error: "Source partition expired"}
        UI-->>Treasurer: Display error
    else Validation passes
        API->>DB: BEGIN TRANSACTION

        API->>DB: Reduce source HOLD
        DB-->>API: Updated

        API->>DB: Increase destination HOLD
        DB-->>API: Updated

        API->>DB: Insert transfer record
        DB-->>API: Transfer saved

        API->>DB: Log audit (source)
        API->>DB: Log audit (destination)
        DB-->>API: Audits logged

        API->>DB: COMMIT TRANSACTION

        API-->>UI: 200 OK<br/>{transfer_id, new_balances}
        UI-->>Treasurer: Display success<br/>"$X transferred to Partition B"
    end
```

## 7. Real-Time Dashboard Workflow

```mermaid
sequenceDiagram
    autonumber
    participant User as User
    participant UI as Treasury Console
    participant API as Partition Service
    participant DB as Partition Database
    participant BDA as HEADER Account (BDA)

    User->>UI: Open Dashboard

    UI->>API: GET /dashboard

    par Parallel data fetch
        API->>BDA: Get HEADER balance
        BDA-->>API: Total balance
    and
        API->>DB: Get all partitions<br/>(with HOLD amounts)
        DB-->>API: Partition list + balances
    and
        API->>DB: Get expiring partitions<br/>(next 30 days)
        DB-->>API: Expiring list
    and
        API->>DB: Get recent alerts
        DB-->>API: Alert list
    end

    API->>API: Calculate metrics:<br/>- Total allocated (sum HOLDs)<br/>- Unallocated (HEADER - HOLDs)<br/>- By currency breakdown

    API-->>UI: 200 OK<br/>{header_balance, partitions,<br/>allocations, alerts}

    UI-->>User: Display dashboard:<br/>- Partition cards with balances<br/>- Allocation pie chart<br/>- Alert notifications<br/>- Expiry warnings
```

---

## Legend

| Component | Description |
|-----------|-------------|
| **Treasury Console** | Web UI for partition management |
| **Partition Service** | Backend API handling all partition operations |
| **Partition Database** | PostgreSQL storing partition configs, HOLDs, audit logs |
| **PDR Integration** | Payment Data Router for transaction routing |
| **HEADER Account (BDA)** | Blockchain Deposit Account - actual funds |
| **PGP** | Partner Gateway Platform - external transaction entry point |
