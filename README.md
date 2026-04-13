# 🎨 Expense & Income Tracker — Visual Presentation
### Professional Pitch Deck | Diagram-First Format

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 1 — Title Slide
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│         💰  Expense & Income Tracker                     │
│                                                          │
│   "Smart, Controlled Family Finance —                    │
│    Powered by Spring Boot & Angular"                     │
│                                                          │
│  ┌──────────┬────────────┬────────────┬────────────┐   │
│  │ Java 17  │Spring Boot │ PostgreSQL │  Angular   │   │
│  └──────────┴────────────┴────────────┴────────────┘   │
│                                                          │
│                  Mahmoud Mohamed Matar                   │
└──────────────────────────────────────────────────────────┘
```

**⚡ Bullets:**
- Role-Based Family Finance Platform
- Spring Boot · Angular · PostgreSQL · JWT
- Production-Ready Architecture
- Built for Families. Designed like Fintech.

🗒️ **Speaker Note:** Let the tagline land first. Pause. Then walk through the tech badges one by one. Don't rush slide 1 — first impressions are everything.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 2 — Problem Statement
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Split 3-column cards · each card = 1 actor + their pain · red/amber accent colors · large emoji icons per card

```
┌──────────────┬──────────────┬──────────────┐
│  👨‍👩‍👧 Parent  │  👧 Child    │  🏢 Admin    │
│──────────────│──────────────│──────────────│
│ No spending  │ No spending  │ No system    │
│ controls for │ awareness or │ visibility   │
│ children     │ budget limits│ or analytics │
└──────────────┴──────────────┴──────────────┘

         ↓ THE RESULT ↓

  💸 Overspending  ·  📉 No habits  ·  🚫 No control
```

**⚡ Bullets:**
- Families have no structured financial system
- Children spend without accountability or limits
- Parents have zero visibility into child spending
- Generic apps offer no role-based control
- No platform models the parent-child financial hierarchy

🗒️ **Speaker Note:** *"Imagine handing your teenager a debit card with no limit and no tracking. That's the default state for most families today."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 3 — Solution Overview
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** 2×2 feature card grid · each card has icon + title + 1-line description · dark card background · light accent border

```
┌──────────────────────┬──────────────────────┐
│  🔐 Secure Auth      │  👨‍👩‍👧 Family Hierarchy │
│  JWT + RBAC + Token  │  Parent → Child →     │
│  Blacklisting        │  Wallet → Budget      │
├──────────────────────┼──────────────────────┤
│  💰 Smart Tx         │  📊 Analytics        │
│  Triple-guard        │  12-month trends,    │
│  validation on every │  KPIs, User          │
│  expense transaction │  Distribution        │
└──────────────────────┴──────────────────────┘
```

**⚡ Bullets:**
- Parents govern. Children transact within guardrails. Admins oversee.
- JWT auth with refresh tokens & logout blacklisting
- Every expense checked against 3 financial limits simultaneously
- Real-time analytics dashboard for system administrators
- One API serves web, mobile, and future integrations

🗒️ **Speaker Note:** Lead with *"This isn't a tracker. It's a financial governance platform."* Then walk each quadrant.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 4 — System Architecture
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Full-width architecture diagram · centered · color-coded layers · arrows showing flow

### 🔷 Architecture Diagram

```mermaid
flowchart TD
    subgraph CLIENT["🖥️  Client Layer"]
        A["Angular SPA\n(Role-based UI)"]
    end

    subgraph SECURITY["🔐  Security Layer"]
        B["JWT Interceptor\n(Angular)"]
        C["Spring Security\nFilter Chain"]
        D["JWT Service\n(Validate / Generate)"]
        E["Token Blacklist\nRevoked Tokens DB"]
    end

    subgraph BACKEND["⚙️  Spring Boot Application"]
        F["Controller Layer\n@RestController"]
        G["Service Layer\n@Service + @Transactional"]
        H["Helper Layer\nWalletHelper · BudgetHelper\nCategoryHelper · UserHelper"]
        I["Repository Layer\nSpring Data JPA"]
    end

    subgraph DATA["🗄️  Data Layer"]
        J[("PostgreSQL\nDatabase")]
    end

    subgraph CROSS["🔧  Cross-Cutting"]
        K["Global Exception\nHandler"]
        L["DTO Layer\nRequest / Response"]
        M["OpenAPI / Swagger UI"]
    end

    A -->|"HTTP + Bearer Token"| B
    B -->|"Secured Request"| C
    C --> D
    D --> E
    C -->|"Authenticated"| F
    F --> L
    F --> G
    G --> H
    G --> I
    I --> J
    G -.->|"on error"| K
    F -.-> M

    style CLIENT fill:#1e3a5f,color:#fff,stroke:#3b82f6
    style SECURITY fill:#1a1a2e,color:#fff,stroke:#f59e0b
    style BACKEND fill:#1e2d1e,color:#fff,stroke:#22c55e
    style DATA fill:#2d1b1b,color:#fff,stroke:#ef4444
    style CROSS fill:#2d2040,color:#fff,stroke:#a855f7
```

**⚡ Bullets:**
- Strictly layered: Controller → Service → Repository → DB
- JWT validated on every request before reaching business logic
- Global Exception Handler guarantees uniform error responses
- DTOs decouple the API surface from internal domain models
- Stateless design → horizontally scalable from day one

🗒️ **Speaker Note:** *"Every arrow in this diagram has a purpose. There are no shortcuts. The security filter runs before a single line of business logic executes."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 5 — Use Case Diagram
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Full-width use case diagram · actors on the sides · use cases oval-shaped in center · color-coded by role

### 🔷 Use Case Diagram

```mermaid
flowchart LR
    GUEST(["👤 Guest User"])
    PARENT(["👨‍👩‍👧 Parent"])
    CHILD(["👧 Child"])
    ADMIN(["👔 Admin"])

    subgraph AUTH["🔐 Authentication"]
        UC1["Register as Parent"]
        UC2["Login → Get JWT Token"]
        UC3["Refresh Access Token"]
        UC4["Logout → Revoke Token"]
    end

    subgraph PARENT_UC["👨‍👩‍👧 Parent Features"]
        UC5["Manage Wallets\n(Create / Edit / Delete)"]
        UC6["Assign Wallet to Child"]
        UC7["Create Expense Categories"]
        UC8["Set Monthly Budgets"]
        UC9["Create Child Accounts\n+ Set Spending Limit"]
        UC10["Suspend / Activate\nChild Account"]
        UC11["Perform Income Transaction"]
        UC12["Perform Expense Transaction"]
        UC13["View Own & Child Transactions"]
        UC14["View Spending Analytics"]
    end

    subgraph CHILD_UC["👧 Child Features"]
        UC15["View Assigned Wallets"]
        UC16["Perform Expense Transaction\n✅ Triple-Guard Enforced"]
        UC17["View Transaction History"]
    end

    subgraph ADMIN_UC["👔 Admin Features"]
        UC18["View All Users (Paginated)"]
        UC19["Suspend / Delete Users"]
        UC20["View All Transactions"]
        UC21["View Dashboard Analytics\n(KPIs · Trends · Distribution)"]
    end

    GUEST --> UC1
    GUEST --> UC2
    GUEST --> UC3

    PARENT --> UC2
    PARENT --> UC4
    PARENT --> UC5
    PARENT --> UC6
    PARENT --> UC7
    PARENT --> UC8
    PARENT --> UC9
    PARENT --> UC10
    PARENT --> UC11
    PARENT --> UC12
    PARENT --> UC13
    PARENT --> UC14

    CHILD --> UC2
    CHILD --> UC4
    CHILD --> UC15
    CHILD --> UC16
    CHILD --> UC17

    ADMIN --> UC2
    ADMIN --> UC4
    ADMIN --> UC18
    ADMIN --> UC19
    ADMIN --> UC20
    ADMIN --> UC21

    style AUTH fill:#1e3a5f,color:#fff,stroke:#3b82f6
    style PARENT_UC fill:#1e2d1e,color:#fff,stroke:#22c55e
    style CHILD_UC fill:#2d2040,color:#fff,stroke:#a855f7
    style ADMIN_UC fill:#2d1b1b,color:#fff,stroke:#ef4444
```

**⚡ Bullets:**
- 4 distinct actors · 21 use cases · 0 permission overlaps
- Guest registers once → becomes Parent permanently
- Children can only expense — income is blocked at every level
- Admin inherits all permissions via Spring Security Role Hierarchy
- Every use case maps to a real, tested REST endpoint

🗒️ **Speaker Note:** Walk each actor color. *"Blue = anyone. Green = parent only. Purple = child only. Red = admin only. The system enforces these boundaries — not just in the UI, but in the API itself."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 6 — Backend Engine
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Left column = pattern/principle (bold) · Right side = visual call-out block highlighting the triple-guard logic

```
┌─────────────────────┬─────────────────────────────┐
│  PATTERNS            │   🛡️ TRIPLE GUARD LOGIC     │
│  ─────────────────  │   ─────────────────────────  │
│  Interface + Impl    │                             │
│  @RequiredArgs       │   Is account ACTIVE? ──NO──▶ ❌│
│  @Transactional      │         │YES               │
│  Bean Validation     │   Has wallet access? ─NO──▶ ❌│
│  GlobalException     │         │YES               │
│  Handler             │   Budget limit OK? ──NO───▶ ❌│
│                      │         │YES               │
│  DTO Request/        │   Spending limit OK?─NO───▶ ❌│
│  Response separation │         │YES               │
│                      │   Wallet balance OK?─NO───▶ ❌│
│                      │         │YES               │
│                      │      ✅ Transaction Saved   │
└─────────────────────┴─────────────────────────────┘
```

**⚡ Bullets:**
- Interface-based services → swap implementations without breaking callers
- `@Transactional` on all writes — any failure rolls back the entire operation
- `@Valid` on every request DTO — invalid data never reaches business logic
- Global Exception Handler → one place, consistent JSON errors for all failures
- Helper classes encapsulate reusable validation rules (DRY principle)

🗒️ **Speaker Note:** *"Most beginners only check wallet balance. We enforce 5 independent business rules simultaneously, inside a single atomic transaction. That's the difference between a prototype and a production system."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 7 — Database Design (ERD)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Full-width ERD diagram · entities as boxes · FK arrows between them · junction table visible · highlight self-ref User

### 🔷 Entity Relationship Diagram

```mermaid
erDiagram
    USERS {
        bigint id PK
        varchar name
        varchar email UK
        varchar password
        varchar role
        varchar status
        bigint parent_id FK
        decimal spending_limit
        timestamp created_at
        timestamp updated_at
    }

    WALLETS {
        bigint id PK
        varchar name
        decimal balance
        varchar currency
        bigint owner_id FK
        timestamp created_at
        timestamp updated_at
    }

    WALLET_ASSIGNED_CHILDREN {
        bigint wallet_id FK
        bigint child_id FK
    }

    TRANSACTIONS {
        bigint id PK
        decimal amount
        varchar type
        varchar description
        bigint wallet_id FK
        bigint category_id FK
        bigint created_by FK
        timestamp created_at
    }

    CATEGORIES {
        bigint id PK
        varchar name
        bigint parent_id FK
        timestamp created_at
    }

    BUDGETS {
        bigint id PK
        bigint category_id FK
        decimal monthly_limit
        bigint parent_id FK
        timestamp created_at
    }

    REFRESH_TOKENS {
        bigint id PK
        varchar token UK
        bigint user_id FK
        timestamp expires_at
        timestamp created_at
    }

    REVOKED_TOKENS {
        bigint id PK
        varchar token UK
        timestamp revoked_at
    }

    USERS ||--o{ USERS : "parent has children"
    USERS ||--o{ WALLETS : "parent owns wallets"
    WALLETS ||--o{ WALLET_ASSIGNED_CHILDREN : "wallet assigned to"
    USERS ||--o{ WALLET_ASSIGNED_CHILDREN : "child assigned to"
    WALLETS ||--o{ TRANSACTIONS : "wallet has transactions"
    CATEGORIES ||--o{ TRANSACTIONS : "category classifies"
    USERS ||--o{ TRANSACTIONS : "user creates"
    USERS ||--o{ CATEGORIES : "parent creates categories"
    CATEGORIES ||--o{ BUDGETS : "category has budgets"
    USERS ||--o{ BUDGETS : "parent sets budgets"
    USERS ||--o{ REFRESH_TOKENS : "user has refresh tokens"
```

**⚡ Bullets:**
- Self-referencing `users` table models the entire family hierarchy
- Junction table `wallet_assigned_children` handles many-to-many wallet access
- `BigDecimal` for all monetary fields — zero floating-point risk
- Audit timestamps (`created_at`, `updated_at`) on every entity — Hibernate-managed
- `revoked_tokens` table enables real logout — JWTs can't be reused after sign-out

🗒️ **Speaker Note:** *"Notice one table handles Admin, Parent, and Child — differentiated only by the `role` field and the `parent_id` foreign key. This self-referencing design is elegant, normalized, and perfectly scalable."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 8 — Angular Frontend Architecture
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Left = Angular module tree (code block) · Right = role-to-module mapping table + key patterns

```
┌──────────────────────────┬──────────────────────────┐
│  src/app/                │  Role → Module           │
│  ├── core/               │  ─────────────────────   │
│  │   ├── services/       │  ADMIN  → admin/         │
│  │   ├── guards/         │  PARENT → parent/        │
│  │   ├── interceptors/   │  CHILD  → child/         │
│  │   └── models/         │                          │
│  ├── features/           │  🔒 AuthGuard            │
│  │   ├── auth/           │  Blocks unauthenticated  │
│  │   ├── parent/         │                          │
│  │   ├── child/          │  🎭 RoleGuard            │
│  │   └── admin/          │  Blocks wrong roles      │
│  └── shared/             │                          │
│      ├── components/     │  🔄 JWT Interceptor      │
│      └── pipes/          │  Auto-attaches token     │
└──────────────────────────┴──────────────────────────┘
```

**⚡ Bullets:**
- Feature modules organized by role — mirrors the backend's access model
- HTTP Interceptor auto-attaches `Authorization: Bearer` on every outbound call
- Route Guards enforce access at navigation level — not just API level
- Lazy loaded modules → faster initial load, better performance
- TypeScript interfaces match backend DTOs — compile-time type safety

🗒️ **Speaker Note:** *"The Angular architecture deliberately mirrors the Spring Boot layering. Same separation of concerns, same role boundaries. A developer moving from frontend to backend doesn't need to learn a new mental model."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 9 — User Journey Flow
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Full-width horizontal user journey swimlane · 3 lanes (Parent · Child · Admin) · arrows showing progression

### 🔷 User Journey Diagram

```mermaid
flowchart LR
    subgraph PARENT_J["👨‍👩‍👧 Parent Journey"]
        direction LR
        P1["Register"] --> P2["Login"]
        P2 --> P3["Create Wallet"]
        P3 --> P4["Create Child Account\n+ Set Spending Limit"]
        P4 --> P5["Assign Wallet\nto Child"]
        P5 --> P6["Create Categories\n& Monthly Budgets"]
        P6 --> P7["Perform Transactions\n(Income / Expense)"]
        P7 --> P8["Monitor Child\nSpending"]
        P8 --> P9["View Analytics\nDashboard"]
    end

    subgraph CHILD_J["👧 Child Journey"]
        direction LR
        C1["Login\n(created by parent)"] --> C2["View Assigned\nWallets"]
        C2 --> C3["Select Wallet\n& Category"]
        C3 --> C4{"Triple Guard\nValidation"}
        C4 -->|"✅ All Pass"| C5["Transaction\nCreated"]
        C4 -->|"❌ Any Fail"| C6["Blocked with\nClear Error"]
        C5 --> C7["View Transaction\nHistory"]
    end

    subgraph ADMIN_J["👔 Admin Journey"]
        direction LR
        A1["Login"] --> A2["Dashboard\nKPIs & Charts"]
        A2 --> A3["Browse All\nUsers"]
        A3 --> A4["Suspend /\nDelete User"]
        A2 --> A5["Browse All\nTransactions"]
        A2 --> A6["12-Month\nTrend Analysis"]
    end

    style PARENT_J fill:#1e2d1e,color:#fff,stroke:#22c55e
    style CHILD_J fill:#2d2040,color:#fff,stroke:#a855f7
    style ADMIN_J fill:#2d1b1b,color:#fff,stroke:#ef4444
```

**⚡ Bullets:**
- Parent journey: Register → setup family structure → monitor in real time
- Child journey: Guided, limited, enforced at every transaction step
- Admin journey: Instant system-wide visibility from the moment of login
- Role-based routing means each actor only sees their own journey
- The system teaches children financial discipline by design, not by hope

🗒️ **Speaker Note:** *"The child's journey has a decision diamond — that's the triple guard. It's not UX decoration. It's the core business rule engine showing itself to the user."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 10 — Integration & Request Lifecycle
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Vertical sequence diagram · left-to-right modules · arrows show request + response · error branches in red

### 🔷 Request Lifecycle Diagram

```mermaid
sequenceDiagram
    participant UI as Angular Component
    participant SVC as Angular Service
    participant IX as JWT Interceptor
    participant SEC as Spring Security
    participant CTL as @RestController
    participant BIZ as @Service
    participant DB as PostgreSQL

    UI->>SVC: createTransaction(request)
    SVC->>IX: HTTP POST /api/parent/transactions
    IX->>IX: Attach Authorization: Bearer token
    IX->>SEC: Secured HTTP Request
    SEC->>SEC: Validate JWT signature & expiry
    SEC->>SEC: Check token not revoked
    SEC->>SEC: Verify role = PARENT

    alt Valid & Authorized
        SEC->>CTL: Forward Request
        CTL->>CTL: @Valid → deserialize DTO
        CTL->>BIZ: createTransaction(dto, user)
        BIZ->>BIZ: Check account ACTIVE
        BIZ->>BIZ: Check wallet access
        BIZ->>BIZ: Check category access
        BIZ->>BIZ: Check budget limit
        BIZ->>BIZ: Check spending limit
        BIZ->>DB: UPDATE wallet balance
        BIZ->>DB: INSERT transaction record
        DB-->>BIZ: Saved Transaction
        BIZ-->>CTL: TransactionResponse DTO
        CTL-->>UI: 200 OK + JSON response
        UI->>UI: Update UI state
    else JWT Invalid / Expired
        SEC-->>UI: 401 Unauthorized
        UI->>UI: Interceptor → refresh token or redirect to login
    else Role Forbidden
        SEC-->>UI: 403 Forbidden
        UI->>UI: Show access denied message
    else Validation Failed
        CTL-->>UI: 400 Bad Request + field errors
        UI->>UI: Show inline form errors
    end
```

**⚡ Bullets:**
- Every HTTP request passes through the security filter — no bypass possible
- JWT interceptor works transparently — components never handle tokens directly
- `@Transactional` wraps the entire business operation — partial saves are impossible
- Error codes map directly to UI interactions (401→refresh, 403→deny, 400→form feedback)
- DTOs protect internal entities from leaking through the API boundary

🗒️ **Speaker Note:** *"This diagram shows the full path of one transaction request — 8 layers, each with a clear responsibility. This is what production-grade architecture looks like."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 11 — Technical Strengths
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Icon grid · 3 columns × 4 rows · each cell = principle + 1-line rationale · dark background with colored accent borders

```
┌──────────────────┬──────────────────┬──────────────────┐
│ 🏗️ Clean Arch   │ 🔒 Security First│ 📄 DTOs          │
│ No logic in     │ JWT + BCrypt +   │ API and DB are   │
│ Controllers     │ Token Blacklist  │ fully decoupled  │
├──────────────────┼──────────────────┼──────────────────┤
│ 🔄 Transactional│ 📜 Interfaces   │ ⚠️ Global Errors │
│ All writes are  │ Every service    │ One handler,     │
│ atomic & safe   │ has an interface │ uniform JSON     │
├──────────────────┼──────────────────┼──────────────────┤
│ 📄 Paginated    │ 💰 BigDecimal   │ 🕐 Audit Trail   │
│ All lists are   │ Zero float math  │ created_at +     │
│ paginated       │ rounding errors  │ updated_at auto  │
├──────────────────┼──────────────────┼──────────────────┤
│ 🌍 Env Profiles │ 📖 Swagger UI   │ 🔑 Role Hierarchy│
│ dev / prod YAML │ Live API docs,   │ Admin > Parent   │
│ cleanly separated│ zero manual doc │ via Spring Sec   │
└──────────────────┴──────────────────┴──────────────────┘
```

**⚡ Bullets:**
- 12 engineering best practices — all implemented, not planned
- Token blacklisting on logout — rare in student projects, standard in production
- `BigDecimal` throughout — financial-grade numerical precision
- Self-documenting API via SpringDoc OpenAPI — zero documentation debt
- Environment profiles for clean dev-to-production migration path

🗒️ **Speaker Note:** *"Pick any cell and I can show you the exact class in the codebase. This isn't aspirational. It's already built."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 12 — Business Value
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Left = 3 beneficiary cards with icons · Right = comparison table vs. alternatives

```
┌─────────────────┬──────────────────────────────────────┐
│ WHO BENEFITS    │   VS. ALTERNATIVES                   │
│─────────────────│──────────────────────────────────────│
│ 🏠 Families     │  Feature        │ This │ Greenlight  │
│ Full control,   │  Role-based RBAC│  ✅  │     ✅      │
│ one platform    │  Budget Enforce │  ✅  │     ✅      │
│                 │  API-first      │  ✅  │     ❌      │
│ 🏦 Fintech      │  Custom Stacks  │  ✅  │     ❌      │
│ White-label     │  Admin Analytics│  ✅  │     ❌      │
│ ready API       │  Open Source    │  ✅  │     ❌      │
│                 │─────────────────│──────│─────────────│
│ 🏢 Enterprise   │                 │      │             │
│ Budget mgmt     │  Token Blacklist│  ✅  │     ❓      │
│ dept hierarchy  │  Multi-currency │  ✅  │     ❌      │
└─────────────────┴──────────────────────────────────────┘
```

**⚡ Bullets:**
- Purpose-built for family financial hierarchy — not bolted onto a generic tracker
- API-first design means mobile, web, and third-party integrations are ready now
- Role hierarchy (Admin > Parent) directly maps to real organizational structures
- Automated balance updates eliminate manual reconciliation entirely
- Programmatic budget enforcement — not "soft warnings" like most apps

🗒️ **Speaker Note:** *"Greenlight charges $5–9/month per family. This system provides comparable functionality — built from scratch, open, and extensible. That's the commercial case right there."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 13 — Scalability & Roadmap
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Horizontal timeline / roadmap · Phase 1 (current) · Phase 2 · Phase 3 · Phase 4 with icons

### 🔷 Scalability Roadmap Diagram

```mermaid
flowchart LR
    subgraph P1["✅ Phase 1 — NOW"]
        A1["Stateless JWT\n→ Horizontal Scale"]
        A2["Paginated APIs\n→ DB at scale"]
        A3["PostgreSQL\n→ Proven at scale"]
        A4["Lazy JPA Fetch\n→ No N+1 issues"]
    end

    subgraph P2["🔜 Phase 2 — Next"]
        B1["Redis Cache\nAnalytics layer"]
        B2["Email / SMS\nNotifications"]
        B3["Mobile App\n(Flutter / RN)"]
        B4["PDF / CSV\nExport"]
    end

    subgraph P3["🔮 Phase 3 — Scale"]
        C1["Docker +\nKubernetes"]
        C2["CI/CD Pipeline\nGitHub Actions"]
        C3["Read Replicas\nfor analytics"]
        C4["Kafka Events\nAsync processing"]
    end

    subgraph P4["🚀 Phase 4 — AI"]
        D1["Spending Pattern\nDetection"]
        D2["Budget\nRecommendations"]
        D3["Predictive\nAnalytics"]
        D4["Microservices\nSplit"]
    end

    P1 --> P2 --> P3 --> P4

    style P1 fill:#1e2d1e,color:#fff,stroke:#22c55e
    style P2 fill:#1e3a5f,color:#fff,stroke:#3b82f6
    style P3 fill:#2d2515,color:#fff,stroke:#f59e0b
    style P4 fill:#2d1b1b,color:#fff,stroke:#ef4444
```

**⚡ Bullets:**
- Stateless JWT = zero-change horizontal scaling today
- Paginated queries = handles millions of records without query rewrites
- Redis caching plugs in without changing business logic
- Docker containerization enables cloud-native deployment in one sprint
- AI layer sits on top of existing analytics — no architectural changes needed

🗒️ **Speaker Note:** *"Phase 1 is already done. All of it. Every item in that green box is shipped and running. The architecture was designed to evolve — not to be rewritten."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 14 — API Landscape
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** 3-column API table color-coded by domain · badge-style HTTP method labels

```
┌─────────────────┬──────────────────────┬───────────────┐
│ 🔐 AUTH         │ 👨‍👩‍👧 PARENT            │ 👔 ADMIN      │
│─────────────────│──────────────────────│───────────────│
│ POST /login     │ CRUD /wallets        │ GET /users    │
│ POST /register  │ CRUD /categories     │ PATCH /suspend│
│ POST /refresh   │ CRUD /budgets        │ DELETE /user  │
│ POST /logout    │ CRUD /children       │ GET /txns     │
│                 │ GET /transactions    │ GET /analytics│
│ 👧 CHILD        │ GET /children/txns   │               │
│─────────────────│ GET+PATCH /profile   │ 📊 ANALYTICS  │
│ GET /wallets    │                      │ /dashboard    │
│ POST /txns      │                      │ /distribution │
│                 │                      │ /recent-users │
│                 │                      │ /txn-volume   │
│                 │                      │ /registrations│
└─────────────────┴──────────────────────┴───────────────┘
                  📖 All documented via Swagger UI
```

**⚡ Bullets:**
- 30+ REST endpoints across 4 domains — all role-protected
- Swagger UI live-documents every endpoint automatically
- Consistent response wrapper `ApiResponse<T>` across all endpoints
- Paginated list endpoints throughout — no unbounded data returns
- 5 dedicated analytics endpoints power the admin dashboard

🗒️ **Speaker Note:** *"Every endpoint you see here has a matching Spring Security rule. A child cannot call a parent endpoint — not because we check it in code, but because Spring Security denies it at the filter level before the code even runs."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SLIDE 15 — Conclusion & Final Pitch
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**📐 Layout:** Full-bleed dark slide · large centered headline · 3 achievement pillars · closing tagline bottom · same style as slide 1

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│   "We didn't just build a tracker.                       │
│    We built a financial governance platform."            │
│                                                          │
│  ┌─────────────┬──────────────┬──────────────┐          │
│  │  🔐 SECURE  │ 🏗️ CLEAN    │ 🚀 SCALABLE  │          │
│  │  JWT + RBAC │ 4-layer arch │ Stateless +  │          │
│  │  Blacklist  │ Interfaces   │ Paginated    │          │
│  │  BCrypt     │ Transactional│ Prod-ready   │          │
│  └─────────────┴──────────────┴──────────────┘          │
│                                                          │
│  ✅ Problem Solved  ✅ Architecture Proven               │
│  ✅ Value Delivered  ✅ Ready to Scale                   │
│                                                          │
│     Spring Boot · Angular · PostgreSQL · JWT             │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

**⚡ Bullets:**
- Real problem → Real solution → Real engineering
- Role-based finance: Parents govern, Children transact, Admins oversee
- Production-grade: JWT security, clean architecture, full API documentation
- Not a prototype — a foundation for a commercial fintech product
- Every design decision was intentional. Every line of code has a reason.

🗒️ **Speaker Note — Closing Words:**
> *"Take any piece of this system — the triple validation, the self-referencing User entity, the token blacklist, the gap-filling analytics algorithm. Every one of those is a deliberate engineering decision.*
>
> *This is what separates a codebase from a system. This is what we built."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 📎 APPENDIX — Quick-Reference Diagrams
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### API Security Matrix

| Endpoint Group | Guest | Child | Parent | Admin |
|---|:---:|:---:|:---:|:---:|
| `/api/auth/**` | ✅ | ✅ | ✅ | ✅ |
| `/api/child/**` | ❌ | ✅ | ❌ | ✅ |
| `/api/parent/**` | ❌ | ❌ | ✅ | ✅ |
| `/api/admin/**` | ❌ | ❌ | ❌ | ✅ |
| `/swagger-ui/**` | ✅ | ✅ | ✅ | ✅ |

### Tech Stack Summary

| Layer | Technology | Version |
|---|---|---|
| Language | Java | 17 |
| Framework | Spring Boot | 4.0.3 |
| Security | Spring Security + JJWT | 0.11.5 |
| ORM | Spring Data JPA + Hibernate | Latest |
| Database | PostgreSQL | Latest |
| Code Generation | Lombok | Latest |
| API Docs | SpringDoc OpenAPI | 3.0.2 |
| Frontend | Angular | Latest |
| Build | Maven | 3.x |

### Role Permissions Matrix

| Capability | Admin | Parent | Child |
|---|:---:|:---:|:---:|
| Register (self) | ✅ | ✅ | ❌ |
| Create Wallets | ✅ | ✅ | ❌ |
| Assign Wallets to Children | ✅ | ✅ | ❌ |
| Create Categories | ✅ | ✅ | ❌ |
| Set Budgets | ✅ | ✅ | ❌ |
| Create Child Accounts | ✅ | ✅ | ❌ |
| Suspend Child | ✅ | ✅ | ❌ |
| Perform Income Transaction | ✅ | ✅ | ❌ |
| Perform Expense Transaction | ✅ | ✅ | ✅ |
| View Own Transactions | ✅ | ✅ | ✅ |
| View Children's Transactions | ✅ | ✅ | ❌ |
| View All System Users | ✅ | ❌ | ❌ |
| Suspend Any User | ✅ | ❌ | ❌ |
| Delete Any User | ✅ | ❌ | ❌ |
| View Dashboard Analytics | ✅ | ❌ | ❌ |
