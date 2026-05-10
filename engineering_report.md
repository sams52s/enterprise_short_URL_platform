# Enterprise Short URL Platform
---

## 1. Executive Project Overview

It is an enterprise short URL platform built for telecom redirect traffic, campaign distribution, partner integrations, and operational governance. The design assumes production ownership from day one: low-latency redirect handling, strong auditability, controlled failure behavior, and on-premise deployment.

| Area | Target |
|---|---|
| Deployment model | Fully on-premise |
| Redirect SLA | 99.99% |
| Redirect latency | P99 < 50 ms |
| Peak redirect load | 50K req/sec |
| URL creation volume | 500K/day |
| Business scope | Telecom, MFS, customer engagement |

## 2. Core Features

| Feature | Purpose |
|---|---|
| Short URL creation | Collision-safe generation and persistence |
| Redirect resolution | Redis-first hot path with DB fallback |
| Bulk URL APIs | Campaign-scale provisioning |
| Anti-phishing checks | Destination screening and policy enforcement |
| Audit trail | Immutable operational traceability |
| Event streaming | Async click, security, and lifecycle events |
| DR readiness | Warm standby failover posture |
| Observability | Metrics, traces, logs, and alerting |

## 3. Architecture Focus

The architecture is optimized for hot-path redirect performance and operational stability. The redirect path stays short, the write path is controlled, and non-critical work is pushed to Kafka consumers.

| Focus | Design Direction |
|---|---|
| Performance | Cache-first redirect resolution |
| Reliability | Stateless services, HA ingress, DR alignment |
| Scale | Horizontal service scaling |
| Security | API governance and destination validation |
| Operations | Metrics-led monitoring and incident response |

## 4. System Architecture Style

| Pattern | Role in the Platform |
|---|---|
| Microservices | Isolate redirect, creation, and security concerns |
| Cache-aside | Redis accelerates read-heavy redirect traffic |
| Event-driven | Kafka carries analytics and audit events |
| Layered design | Clear separation of ingress, services, data, and ops |
| CQRS-lite | Write path and redirect path are operationally distinct |
| HA / DR | Controlled recovery without service ambiguity |

## 5. Enterprise Architecture Overview

```mermaid
flowchart LR
    %% NEXUS-URL Enterprise Architecture Overview

    subgraph Z1["Client / Channel Zone"]
        direction TB
        C1["End Users"]
        C2["Mobile Apps"]
        C3["SMS / Campaign Gateway"]
        C4["Partner Systems"]
    end

    subgraph Z2["Edge and Access Control Zone"]
        direction TB
        E1["HAProxy Cluster"]
        E2["API Gateway"]
        E3{"Policy Guard"}
        E4["Auth / RBAC / Quota / WAF"]
    end

    subgraph Z3["Core Application Zone"]
        direction TB
        S1["Redirect Service
latency-critical hot path"]
        S2["URL Creation Service
write and lifecycle path"]
        S3["Anti-Phishing Engine
domain intelligence"]
        S4["Policy Engine
client, URL, risk decisions"]
        S5["Audit Publisher
immutable event emission"]
    end

    subgraph Z4["Data and Streaming Zone"]
        direction TB
        subgraph CACHE["Redis Cluster"]
            R1[("Primary Redis Shards")]
            R2[("Replica Redis Shards")]
        end
        subgraph DB["MySQL Source-of-Truth"]
            D1[("Primary MySQL")]
            D2[("Replica MySQL")]
        end
        subgraph BUS["Kafka Event Backbone"]
            K1[("Kafka Topics")]
            K2["Schema Registry"]
            K3["Consumer Groups"]
        end
    end

    subgraph Z5["Observability and Governance Zone"]
        direction TB
        O1["Prometheus Metrics"]
        O2["Grafana Dashboards"]
        O3["OpenTelemetry Traces"]
        O4["ELK / Loki Logs"]
        O5["Security Audit Review"]
    end

    subgraph Z6["Warm Standby DR Zone"]
        direction TB
        DR1["Standby App Stack"]
        DR2[("Replicated Data Plane")]
    end

    C1 --> E1
    C2 --> E1
    C3 --> E1
    C4 --> E1

    E1 --> E2 --> E4 --> E3
    E3 -->|allowed redirect| S1
    E3 -->|allowed creation| S2
    E3 -->|blocked / throttled| O5

    S2 --> S3 --> S4
    S4 -->|approved| S2
    S4 -->|reject / quarantine| S5

    S1 -->|cache lookup| R1
    R1 --> R2
    S1 -->|cache miss fallback| D1
    D1 --> D2
    S2 -->|transactional write| D1
    S2 -->|cache warmup| R1

    S1 -->|click event| K1
    S2 -->|creation event| K1
    S3 -->|security event| K1
    S5 -->|audit event| K1
    K1 --> K2
    K1 --> K3

    K3 --> O5
    S1 -. metrics / traces / logs .-> O1
    S2 -. metrics / traces / logs .-> O1
    S3 -. metrics / traces / logs .-> O1
    R1 -. metrics .-> O1
    D1 -. metrics .-> O1
    K1 -. metrics .-> O1
    O1 --> O2
    O3 --> O4

    D2 -. async replication .-> DR2
    R2 -. cache snapshot / rebuild .-> DR2
    K1 -. topic replication .-> DR2
    DR2 --> DR1

    classDef client fill:#eef4ff,stroke:#2563eb,stroke-width:1.2px,color:#172554;
    classDef edge fill:#f8fafc,stroke:#475569,stroke-width:1.2px,color:#0f172a;
    classDef policy fill:#fef2f2,stroke:#dc2626,stroke-width:1.4px,color:#7f1d1d;
    classDef service fill:#ecfdf5,stroke:#059669,stroke-width:1.2px,color:#064e3b;
    classDef data fill:#fff7ed,stroke:#ea580c,stroke-width:1.2px,color:#7c2d12;
    classDef stream fill:#eff6ff,stroke:#2563eb,stroke-width:1.2px,color:#1e3a8a;
    classDef ops fill:#f5f3ff,stroke:#7c3aed,stroke-width:1.2px,color:#3b0764;
    classDef dr fill:#fdf2f8,stroke:#db2777,stroke-width:1.2px,color:#831843;

    class C1,C2,C3,C4 client;
    class E1,E2,E4 edge;
    class E3,S4 policy;
    class S1,S2,S3,S5 service;
    class R1,R2,D1,D2 data;
    class K1,K2,K3 stream;
    class O1,O2,O3,O4,O5 ops;
    class DR1,DR2 dr;

```

## 6. Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Validated
    Validated --> Active
    Active --> Expired
    Active --> Disabled
    Disabled --> Archived
    Expired --> Archived
    Archived --> [*]
```

## 7. High-Level Component Architecture

```mermaid
flowchart TB
    %% High-Level Component Architecture with enforcement, fallback, and audit paths

    subgraph ACCESS["Access Layer"]
        direction LR
        A1["Partner APIs"]
        A2["Campaign Systems"]
        A3["End Users"]
    end

    subgraph INGRESS["Ingress and Governance Layer"]
        direction TB
        B1["HAProxy"]
        B2["API Gateway"]
        B3{"Policy Guard"}
        B4["Rate Limit / API Key / RBAC"]
    end

    subgraph SERVICES["Service Layer"]
        direction LR
        C1["Redirect Service"]
        C2["URL Creation Service"]
        C3["Anti-Phishing Engine"]
        C4["Policy Engine"]
        C5["Audit Publisher"]
    end

    subgraph RESILIENCE["Resilience Controls"]
        direction TB
        F1{"Fallback Guard"}
        F2["stale-while-revalidate"]
        F3["negative cache"]
        F4["circuit breaker"]
    end

    subgraph DATA["Data and Event Layer"]
        direction LR
        D1[("Redis Cluster")]
        D2[("MySQL Cluster")]
        D3[("Kafka Cluster")]
        D4["Schema Registry"]
    end

    subgraph CONSUMERS["Event Consumer Groups"]
        direction TB
        G1["analytics-cg"]
        G2["audit-cg"]
        G3["security-cg"]
        G4["replay-cg"]
    end

    subgraph OPS["Operations Layer"]
        direction LR
        O1["Prometheus"]
        O2["Grafana"]
        O3["OpenTelemetry"]
        O4["ELK / Loki"]
        O5["Audit Store"]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B1
    B1 --> B2 --> B4 --> B3
    B3 -->|redirect allowed| C1
    B3 -->|creation allowed| C2
    B3 -->|policy denied| C5

    C2 --> C3 --> C4
    C4 -->|approve| C2
    C4 -->|deny / quarantine| C5

    C1 -->|lookup| D1
    C1 -->|miss| F1
    F1 -->|read-through| D2
    F1 -->|serve safe stale| F2
    F1 -->|suppress repeat miss| F3
    F1 -->|dependency degraded| F4
    D2 -->|backfill| D1

    C2 -->|canonical write| D2
    C2 -->|warm cache| D1
    C1 -->|click event| D3
    C2 -->|creation event| D3
    C3 -->|security event| D3
    C5 -->|audit event| D3
    D3 --> D4
    D3 --> G1
    D3 --> G2 --> O5
    D3 --> G3
    D3 --> G4

    C1 -. telemetry .-> O1
    C2 -. telemetry .-> O1
    D1 -. metrics .-> O1
    D2 -. metrics .-> O1
    D3 -. metrics .-> O1
    O1 --> O2
    O3 --> O4

    classDef access fill:#eef4ff,stroke:#2563eb,stroke-width:1px,color:#172554;
    classDef ingress fill:#f8fafc,stroke:#475569,stroke-width:1px,color:#0f172a;
    classDef guard fill:#fef2f2,stroke:#dc2626,stroke-width:1.4px,color:#7f1d1d;
    classDef service fill:#ecfdf5,stroke:#059669,stroke-width:1px,color:#064e3b;
    classDef resilience fill:#fffbeb,stroke:#d97706,stroke-width:1px,color:#78350f;
    classDef data fill:#fff7ed,stroke:#ea580c,stroke-width:1px,color:#7c2d12;
    classDef stream fill:#eff6ff,stroke:#2563eb,stroke-width:1px,color:#1e3a8a;
    classDef ops fill:#f5f3ff,stroke:#7c3aed,stroke-width:1px,color:#3b0764;

    class A1,A2,A3 access;
    class B1,B2,B4 ingress;
    class B3,C4 guard;
    class C1,C2,C3,C5 service;
    class F1,F2,F3,F4 resilience;
    class D1,D2 data;
    class D3,D4,G1,G2,G3,G4 stream;
    class O1,O2,O3,O4,O5 ops;

```

## 8. Journey Mapping

### URL creation journey

```mermaid
sequenceDiagram
    autonumber
    actor Client
    box "Ingress and Governance"
        participant Gateway as API Gateway
        participant Guard as Policy Guard
    end
    box "Application Services"
        participant Creator as URL Creation Service
        participant Security as Anti-Phishing Engine
        participant Policy as Policy Engine
        participant Audit as Audit Publisher
    end
    box "Data and Event Plane"
        participant DB as MySQL Source-of-Truth
        participant Cache as Redis Cluster
        participant Bus as Kafka
        participant Registry as Schema Registry
    end

    Client->>Gateway: Submit creation request with idempotency key
    Gateway->>Gateway: Authenticate API key, RBAC, quota
    Gateway->>Guard: Evaluate access policy

    alt Policy denied
        Guard-->>Client: Governed rejection
        Guard->>Audit: Policy denial audit event
        Audit->>Bus: Publish audit.immutable.v1
    else Policy allowed
        Guard->>Creator: Forward governed request
        Creator->>Creator: Validate contract and normalize URL
        Creator->>Security: Scan destination URL
        Security->>Policy: Evaluate blocklist, reputation, tenant policy

        alt Destination blocked or high-risk
            Policy-->>Security: Deny / quarantine
            Security-->>Creator: Security rejection
            Creator->>Bus: Publish security.policy.v1
            Creator-->>Client: Validation error
        else Destination approved
            Policy-->>Security: Approved
            Security-->>Creator: Safe destination
            Creator->>Creator: Generate distributed short code
            Creator->>DB: Persist canonical mapping
            Creator->>Cache: Warm redirect cache
            Creator->>Registry: Validate event schema
            Creator->>Bus: Publish url.created.v1
            Audit->>Bus: Publish audit.immutable.v1
            Creator-->>Client: Return short URL
        end
    end

    opt Idempotent replay
        Client->>Gateway: Retry with same idempotency key
        Gateway->>Creator: Resolve existing request
        Creator-->>Client: Existing short URL
    end
```

### Redirect journey

```mermaid
sequenceDiagram
    autonumber
    actor User
    box "Edge Zone"
        participant Edge as HAProxy
    end
    box "Redirect Runtime"
        participant Redirect as Redirect Service
        participant Guard as Fallback Guard
        participant Policy as Policy Engine
    end
    box "Data and Event Plane"
        participant Cache as Redis Cluster
        participant DB as MySQL Source-of-Truth
        participant Bus as Kafka
        participant Registry as Schema Registry
    end

    User->>Edge: Open short URL
    Edge->>Redirect: Forward short-code request
    Redirect->>Policy: Enforce redirect lifecycle policy

    alt URL disabled or blocked
        Policy-->>Redirect: Deny decision
        Redirect->>Bus: Publish security.policy.v1
        Redirect-->>User: 403 / controlled rejection
    else URL expired
        Policy-->>Redirect: Expired decision
        Redirect-->>User: 410 Gone
    else URL allowed
        Redirect->>Cache: Lookup short code
        alt Cache hit
            Cache-->>Redirect: Destination URL
            Redirect->>Registry: Validate click event schema
            Redirect->>Bus: Publish url.click.v1 asynchronously
            Redirect-->>User: HTTP 302 redirect
        else Cache miss
            Redirect->>Guard: Enter read-through fallback
            Guard->>DB: Resolve canonical mapping
            alt Mapping found
                DB-->>Guard: Destination URL and policy metadata
                Guard->>Cache: Backfill cache with TTL/version
                Guard-->>Redirect: Destination URL
                Redirect->>Bus: Publish url.click.v1 asynchronously
                Redirect-->>User: HTTP 302 redirect
            else DB degraded with safe stale cache
                Guard->>Cache: Check stale-while-revalidate entry
                Cache-->>Guard: Safe stale destination
                Guard-->>Redirect: Serve controlled stale response
                Redirect-->>User: HTTP 302 redirect
            else Not found or unsafe stale
                Guard-->>Redirect: Controlled miss
                Redirect-->>User: 404 / 410 governed response
            end
        end
    end
```

## 9. Role-Based Workflow

```mermaid
flowchart LR
    subgraph PARTNER["Partner / Campaign Role"]
        P1["Submit URL request"]
        P2["Use idempotency key"]
    end

    subgraph PLATFORM["Platform Governance"]
        G1["API Gateway"]
        G2{"Policy Guard"}
        G3["Quota / RBAC / Contract Validation"]
    end

    subgraph SECURITY["Security Operations"]
        S1["Anti-Phishing Engine"]
        S2{"Policy Engine"}
        S3["Quarantine Review"]
    end

    subgraph DATA["Data and Event Ownership"]
        D1[("MySQL canonical record")]
        D2[("Redis warm cache")]
        D3[("Kafka audit / analytics events")]
    end

    subgraph OPS["Operations / Analytics Roles"]
        O1["Campaign Analytics"]
        O2["Security Monitoring"]
        O3["Operations Dashboard"]
        O4["Audit Review"]
    end

    P1 --> P2 --> G1 --> G3 --> G2
    G2 -->|allowed| S1 --> S2
    G2 -->|denied| D3
    S2 -->|approved| D1 --> D2 --> D3
    S2 -->|blocked| S3 --> D3
    D3 --> O1
    D3 --> O2
    D3 --> O3
    D3 --> O4

    classDef partner fill:#eef4ff,stroke:#2563eb,color:#172554;
    classDef governance fill:#f8fafc,stroke:#475569,color:#0f172a;
    classDef policy fill:#fef2f2,stroke:#dc2626,color:#7f1d1d;
    classDef data fill:#fff7ed,stroke:#ea580c,color:#7c2d12;
    classDef ops fill:#f5f3ff,stroke:#7c3aed,color:#3b0764;

    class P1,P2 partner;
    class G1,G3 governance;
    class G2,S1,S2,S3 policy;
    class D1,D2,D3 data;
    class O1,O2,O3,O4 ops;

```

## 10. Redis Caching Strategy

Redis is the hot-path optimization layer for redirects. The service reads Redis first, falls back to MySQL only on cache miss, and repopulates the cache immediately after a miss to preserve latency stability.

```mermaid
flowchart LR
    A[Redirect Request] --> B{Redis}
    B -->|Hit| C[Immediate Redirect]
    B -->|Miss| D[Query MySQL]
    D --> E[Rebuild Cache Entry]
    E --> C
    D -. fallback .-> F[Stale-while-revalidate Guard]
    D -. negative cache .-> G[Suppress Repeat Misses]

    classDef cache fill:#fff7ed,stroke:#ea580c,stroke-width:1px,color:#7c2d12;
    classDef db fill:#fef3c7,stroke:#d97706,stroke-width:1px,color:#78350f;
    classDef control fill:#eff6ff,stroke:#2563eb,stroke-width:1px,color:#1e3a8a;

    class A,B,C,E,G cache;
    class D db;
    class F control;

    linkStyle 0,1,2,3 stroke:#ea580c,stroke-width:1.2px
    linkStyle 4,5 stroke:#2563eb,stroke-width:1px,stroke-dasharray:4 3
```

| Responsibility | Purpose |
|---|---|
| Hot-path lookup | Sub-50 ms redirect response |
| Database offload | Reduce transactional pressure |
| Burst absorption | Handle campaign spikes |
| Cache warming | Improve hit ratio after misses |
| Failure tolerance | Maintain redirect service continuity |

## 11. Kafka Event Strategy

Kafka carries asynchronous work only. Redirect completion is not blocked by downstream analytics, reporting, or audit consumers.

```mermaid
flowchart LR
    A[Redirect or URL Event] --> B[(Kafka Topic)]
    B --> C[Analytics Consumer Group]
    B --> D[Audit Consumer Group]
    B --> E[Security Consumer Group]
    B --> G[Replay / Reprocessing]
    C --> F[BI / Reporting]
    D --> H[Immutable Audit Store]
    E --> I[Threat Triage]
    G --> J[Recovery Jobs]
    B --> K[Schema Registry]

    classDef bus fill:#eff6ff,stroke:#2563eb,stroke-width:1px,color:#1e3a8a;
    classDef consumer fill:#f5f3ff,stroke:#7c3aed,stroke-width:1px,color:#3b0764;
    classDef sink fill:#ecfdf5,stroke:#059669,stroke-width:1px,color:#064e3b;

    class A,B,K bus;
    class C,D,E,G consumer;
    class F,H,I,J sink;

    linkStyle 0,1,2,3,4,9 stroke:#2563eb,stroke-width:1.2px
    linkStyle 5,6,7,8 stroke:#7c3aed,stroke-width:1.1px,stroke-dasharray:3 3
```

| Responsibility | Purpose |
|---|---|
| Click streaming | Analytics and campaign measurement |
| Audit events | Governance and traceability |
| Security events | Threat monitoring and detection |
| Replay support | Reprocessing after recovery |
| Service decoupling | Keep redirect path deterministic |

## 12. MySQL as Source-of-Truth

MySQL owns canonical state for URLs, clients, and governance data. Redis is an acceleration layer, not a system of record.

| Data Area | Role |
|---|---|
| URL mappings | Canonical redirect records |
| URL lifecycle | Active, expired, disabled states |
| API clients | Access control and quota ownership |
| Audit logs | Persistent compliance record |
| Blocklists | Anti-phishing policy data |

| Reason | Engineering Impact |
|---|---|
| Transactional consistency | Reliable mapping updates |
| Mature tooling | Stable replication and recovery options |
| Operational familiarity | Easier enterprise support |
| Clear ownership | Single source for canonical state |

## 13. System Diagrams

```mermaid
flowchart TB
    subgraph CLIENTS[Client Zone]
        direction TB
        A[Client Request]
    end

    subgraph EDGE[Ingress Zone]
        direction TB
        B[HAProxy]
        C[API Gateway]
    end

    subgraph CORE[Service Zone]
        direction TB
        D1[Routing Control]
        D2[Business Services]
        D3[Safety Checks]
    end

    subgraph DATA[Platform Zone]
        direction TB
        E[(Redis)]
        F[(MySQL)]
        G[(Kafka)]
    end

    subgraph OPS[Operations Zone]
        direction TB
        H[Observability]
        I[Analytics]
    end

    A --> B --> C --> D1
    D1 --> D2
    D2 --> D3
    D2 --> E
    D2 --> F
    D2 --> G
    G --> I
    D1 -. telemetry .-> H
    D2 -. telemetry .-> H
    D3 -. telemetry .-> H
    E -. telemetry .-> H
    F -. telemetry .-> H
    G -. telemetry .-> H

    classDef client fill:#eef4ff,stroke:#4c6ef5,stroke-width:1px,color:#102a43;
    classDef edge fill:#f3f4f6,stroke:#6b7280,stroke-width:1px,color:#111827;
    classDef core fill:#ecfdf5,stroke:#059669,stroke-width:1px,color:#064e3b;
    classDef platform fill:#fff7ed,stroke:#ea580c,stroke-width:1px,color:#7c2d12;
    classDef ops fill:#f5f3ff,stroke:#7c3aed,stroke-width:1px,color:#3b0764;

    class A client;
    class B,C edge;
    class D1,D2,D3,D4 core;
    class E,F,G platform;
    class H,I ops;

    linkStyle 0,1,2 stroke:#6b7280,stroke-width:1.2px
    linkStyle 3,4,5,6 stroke:#059669,stroke-width:1.4px
    linkStyle 7 stroke:#ea580c,stroke-width:1.2px
    linkStyle 8,9,10,11,12 stroke:#7c3aed,stroke-width:1px,stroke-dasharray:3 3
```

## 14. Flow Chart

```mermaid
flowchart TD
    %% Governed URL creation flow

    A["Receive URL creation request"] --> B["Authenticate API client"]
    B --> C{"Policy Guard"}
    C -->|quota exceeded / invalid key| X1["Reject with governed error"]
    C -->|allowed| D["Validate request contract"]
    D --> E["Normalize destination URL"]
    E --> F["Anti-phishing scan"]
    F --> G{"Policy Engine decision"}
    G -->|blocked domain / risk hit| X2["Quarantine or reject"]
    G -->|approved| H["Generate distributed short code"]
    H --> I["Persist mapping in MySQL"]
    I --> J["Warm Redis cache"]
    J --> K["Publish creation event"]
    K --> L["Publish immutable audit event"]
    L --> M["Return short URL"]

    X1 --> A1["Audit policy denial"]
    X2 --> A2["Publish security event"]
    A1 --> Z[("Kafka audit topic")]
    A2 --> Z
    K --> Z
    L --> Z

    classDef normal fill:#eef4ff,stroke:#2563eb,stroke-width:1px,color:#172554;
    classDef policy fill:#fef2f2,stroke:#dc2626,stroke-width:1.3px,color:#7f1d1d;
    classDef service fill:#ecfdf5,stroke:#059669,stroke-width:1px,color:#064e3b;
    classDef data fill:#fff7ed,stroke:#ea580c,stroke-width:1px,color:#7c2d12;
    classDef event fill:#f5f3ff,stroke:#7c3aed,stroke-width:1px,color:#3b0764;

    class A,B,D,E,H,M normal;
    class C,F,G,X1,X2 policy;
    class I,J service;
    class Z data;
    class K,L,A1,A2 event;

```

## 15. UML Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User
    box Ingress Layer
        participant Gateway as API Gateway
    end
    box Application Layer
        participant Service as Redirect Service
    end
    box Data Plane
        participant Cache as Redis
        participant DB as MySQL
        participant Bus as Kafka
    end

    participant Guard as Policy Guard

    User->>Gateway: Resolve short URL
    Gateway->>Service: Forward request
    Service->>Cache: Lookup code
    Service->>Service: Enforce redirect policy

    alt Cache hit
        Cache-->>Service: Destination URL
    else Cache miss
        Service->>DB: Query mapping
        DB-->>Service: Destination URL
        Service->>Cache: Backfill cache
    end

    opt Redirect allowed
        Service->>Bus: Publish click event
        Service-->>User: HTTP 302 redirect
    end

    alt Redirect blocked
        Service->>Guard: Publish abuse / policy event
        Guard-->>User: Error response
    end
```

## 16. UML Class Diagram

```mermaid
classDiagram
    direction LR

    class URLMapping {
        +shortCode: string
        +destinationUrl: string
        +state: URLState
        +createdAt: datetime
        +expiresAt: datetime
    }

    class APIClient {
        +apiKey: string
        +clientName: string
        +rateLimit: int
    }

    class ClickEvent {
        +shortCode: string
        +clickedAt: datetime
        +ipHash: string
    }

    class AuditRecord {
        +action: string
        +entityType: string
        +createdAt: datetime
    }

    class BlockedDomain {
        +domain: string
        +reason: string
    }

    class URLState {
        <<enumeration>>
        CREATED
        VALIDATED
        ACTIVE
        DISABLED
        EXPIRED
        ARCHIVED
    }

    class RedirectPolicy {
        +isAllowed(): bool
        +resolveDecision(): string
    }

    APIClient --> URLMapping : creates
    URLMapping --> ClickEvent : emits
    URLMapping --> AuditRecord : logs
    BlockedDomain --> URLMapping : validates
    URLMapping --> URLState : uses
    APIClient ..> BlockedDomain : policy lookup
    RedirectPolicy ..> URLMapping : evaluates
    RedirectPolicy ..> BlockedDomain : consults
```

## 17. ER Diagram

```mermaid
erDiagram
    API_CLIENTS ||--o{ URL_MAPPINGS : creates
    URL_MAPPINGS ||--o{ CLICK_EVENTS : generates
    DOMAIN_BLOCKLIST ||--o{ URL_MAPPINGS : checks
    URL_MAPPINGS ||--o| URL_AUDIT : records
    API_CLIENTS ||--o{ AUDIT_LOGS : emits
    URL_MAPPINGS ||--o{ REDIRECT_POLICIES : governed_by

    API_CLIENTS {
        bigint id
        string api_key
        string client_name
    }

    URL_MAPPINGS {
        bigint id
        string short_code
        string destination_url
        string status
    }

    CLICK_EVENTS {
        bigint id
        string short_code
        datetime clicked_at
    }

    DOMAIN_BLOCKLIST {
        bigint id
        string domain
        string reason
    }

    URL_AUDIT {
        bigint id
        string short_code
        string action
        datetime created_at
    }

    AUDIT_LOGS {
        bigint id
        string actor
        string action
        datetime created_at
    }

    REDIRECT_POLICIES {
        bigint id
        string policy_name
        string decision
        datetime updated_at
    }
```

## 18. Database Design

| Table | Purpose |
|---|---|
| url_mappings | Canonical redirect records |
| click_events | Click analytics and reporting |
| api_clients | Partner access governance |
| domain_blocklist | Security validation policy |
| audit_logs | Immutable compliance history |

## 19. Security Considerations

| Control Area | Implementation |
|---|---|
| Authentication | API key validation |
| Authorization | RBAC |
| Transport security | TLS 1.3 and mTLS |
| Abuse protection | Quotas and throttling |
| Anti-phishing | Destination validation and blocklists |
| Auditability | Immutable audit logs |
| Secret handling | Centralized secret management |

| Risk | Mitigation |
|---|---|
| Phishing URLs | Validation and quarantine |
| API abuse | Rate limiting and client quotas |
| Credential leakage | Rotation and scoped access |
| Cache poisoning | Controlled invalidation |
| Admin misuse | RBAC and audit review |

## 20. Tools, Platforms & Systems

| Layer | Technology | Purpose |
|---|---|---|
| Backend | Java 21 + Spring Boot | Core services |
| Database | MySQL | Source of truth |
| Cache | Redis Cluster | Redirect acceleration |
| Streaming | Kafka | Async event processing |
| Ingress | HAProxy | Traffic distribution |
| Metrics | Prometheus + Grafana | Health and dashboards |
| Tracing | OpenTelemetry | Request correlation |
| Logging | ELK / Loki | Centralized logs |
| Validation | k6 / Gatling / JMeter | Performance testing |

## 21. Corner Cases & Edge Scenarios

| Scenario | Expected Handling |
|---|---|
| Redis outage | MySQL fallback path remains active |
| Kafka lag | Redirects continue without blocking |
| Database failover | Controlled promotion and recovery |
| Cache poisoning | Invalidations and strict write rules |
| Traffic spike | Horizontal service scaling |
| Phishing attempt | Block or quarantine response |
| Expired URL | Controlled expiry response |
| Disabled URL | Safe rejection flow |
| DR activation | Warm standby promotion |

## 22. Resource Estimation & Man-Day Planning

| Role | Count |
|---|---|
| Backend Engineers | 4 |
| DevOps / Platform Engineers | 2 |
| DBA | 1 |
| Kafka / Infrastructure Engineer | 1 |
| Security Engineer | 1 |
| QA / Performance Engineers | 2 |
| Network / Infrastructure Engineer | 1 |

| Workstream | Duration |
|---|---|
| Infrastructure setup | 3 weeks |
| Backend implementation | 4-5 weeks |
| Security hardening | 2 weeks |
| Performance validation | 1-2 weeks |
| DR validation | 3-5 days |
| Final stabilization | 1 week |

| Area | Estimated Man-Days |
|---|---|
| Backend development | 140-180 |
| Infrastructure and deployment | 60-80 |
| QA and load testing | 40-60 |
| Security hardening | 25-40 |
| Observability and DR | 20-30 |


