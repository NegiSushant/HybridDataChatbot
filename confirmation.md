# Bermudez Group — Multi-Reviewer Order Customization, Audit Tracking & Final Confirmation Blueprint

**Companion documents:** [`readme.md`](./readme.md) | [`ingestionflow.md`](./ingestionflow.md)  
**Scope:** End-to-end order customization, multi-reviewer collaboration, per-reviewer change tracking, SQL Server authentication, lightweight Admin Panel, and final order confirmation (`CONFIRMED`)  
**Target Stack:** ASP.NET Core MVC (.NET 10), Entity Framework Core, SQL Server (`dbo` schema), Cookie Authentication  
**Status:** Design Specification  

---

## Table of Contents

1. [Executive Overview](#1-executive-overview)
2. [Authentication & Role Identification (Built-in SQL Server + Cookie Auth)](#2-authentication--role-identification-built-in-sql-server--cookie-auth)
3. [Stakeholder Roles & Final Approval Authority](#3-stakeholder-roles--final-approval-authority)
4. [End-to-End Order Customization & Confirmation Flow](#4-end-to-end-order-customization--confirmation-flow)
5. [Unified Service & Role-Aware UI Architecture](#5-unified-service--role-aware-ui-architecture)
6. [Multi-Layer Validation (Defense-in-Depth)](#6-multi-layer-validation-defense-in-depth)
7. [SQL Server Schema (`dbo` Schema Only)](#7-sql-server-schema-dbo-schema-only)
8. [Controller Endpoints & Service Contracts](#8-controller-endpoints--service-contracts)
9. [UI / Workbench Specifications (`MarketPlanning/Details.cshtml`)](#9-ui--workbench-specifications-marketplanningdetailscshtml)
10. [Lightweight Admin Panel Plan (`/Admin`)](#10-lightweight-admin-panel-plan-admin)
11. [Implementation Roadmap](#11-implementation-roadmap)

---

## 1. Executive Overview

Once Phase 2 generates a **6-Week Rolling Horizon Forecast**, the AI-recommended quantities (`RecommendedQty`) must be collaboratively reviewed, customized, and approved by multiple stakeholders before becoming a **Confirmed Order** ready for ERP synchronization.

This specification defines how to implement that workflow cleanly with:
- **Built-in SQL Server Login + Cookie Auth**: Server-verified user identity, roles, and market scoping (`ClaimsPrincipal`).
- **One Unified Service (`MarketPlanningService`)**: Single source of truth for all calculations, state transitions, and audit logging—no duplicated per-role services.
- **One Role-Aware Workbench (`MarketPlanning/Details.cshtml`)**: Dynamically adapts visible controls and actions based on the logged-in user's role and the planning cycle's workflow status.
- **Complete Per-Reviewer Change Tracking**: Every quantity edit is recorded immutably in `dbo.order_change_logs` with `OldValue`, `NewValue`, `ReviewerName`, `ReviewerRole`, `RevisionReason`, `RevisionNotes`, and `ChangedAtUtc`.
- **Lightweight Admin Panel (`/Admin`)**: Manages users/roles, product master & AI alias governance, and global audit logs.

---

## 2. Authentication & Role Identification (Built-in SQL Server + Cookie Auth)

User identity and role are **always resolved server-side** from an encrypted ASP.NET Core authentication cookie—never from client-submitted form fields or dropdowns.

### 2.1 Authentication Flow

```mermaid
sequenceDiagram
    autonumber
    participant U as User (Browser)
    participant AC as AccountController
    participant DB as SQL Server (dbo.app_users)
    participant Auth as Cookie Auth Middleware

    U->>AC: POST /Account/Login (Email + Password)
    AC->>DB: Lookup active user by Email
    DB-->>AC: User record + PasswordHash + Role + AssignedMarket
    AC->>AC: Verify password hash (PBKDF2 / ASP.NET PasswordHasher)
    alt Invalid or Inactive
        AC-->>U: Return Login view with error
    else Valid
        AC->>Auth: SignInAsync(ClaimsPrincipal)
        Note over Auth: Claims issued:<br/>- NameIdentifier (UserId)<br/>- Name (FullName)<br/>- Email<br/>- Role (Distributor | Marketing | Coordinator | ExportManager | Admin)<br/>- MarketScope (e.g. "ST VINCENT" for Distributors)
        Auth-->>U: Set HttpOnly Encrypted Cookie + Redirect to Home
    end
```

### 2.2 Claims Issued per Session

| Claim Type | Example Value | Usage |
|---|---|---|
| `ClaimTypes.NameIdentifier` | `4` | Unique user ID from `dbo.app_users` |
| `ClaimTypes.Name` | `Maria Gomez` | Recorded in `reviewer_name` / `actor_name` |
| `ClaimTypes.Email` | `marketing@bermudez.com` | Login & audit identification |
| `ClaimTypes.Role` | `Marketing` | Enforces `[Authorize(Roles = "...")]` & UI permissions |
| `MarketScope` | `ST VINCENT` (or `*` for internal) | Restricts `Distributor` users to their own market |

### 2.3 Future Enterprise Upgrade Path (Microsoft Entra ID)
Because all controllers and services read `User.Identity.Name` and `User.IsInRole(...)`, switching to **Microsoft Entra ID (OIDC)** in production only requires swapping `/Account/Login` for `Microsoft.Identity.Web` and mapping Entra App Roles to `ClaimTypes.Role`. Zero business logic changes are required.

---

## 3. Stakeholder Roles & Final Approval Authority

Four operational roles participate in order customization, plus an `Admin` role for system governance:

| Role | Scope | Primary Responsibility | Typical Reason Codes | Final Confirmation Authority? |
|---|---|---|---|:---:|
| **`Distributor`** | Assigned Market only | Validates AI `RecommendedQty` against local store demand, warehouse space, and submits `OriginalRequestedQty`. | `DEMAND_ADJUSTMENT`, `WAREHOUSE_LIMIT` | **No** |
| **`Marketing`** | All Markets | Adds promotional or seasonal campaign lift not reflected in historical sales. | `PROMO_ADJUSTMENT`, `SEASONAL_BUFFER` | **No** |
| **`Coordinator`** | All Markets | Uploads Stock & Sales sheets, triggers AI forecasts, balances factory supply & container fill, and submits cycle for approval. | `CONTAINER_FIT`, `STOCK_RATIONING` | **No** |
| **`ExportManager`** | All Markets | Reviews cumulative revisions from all reviewers, makes final commercial adjustments, and **confirms/locks** the order. | `COMMERCIAL_AGREEMENT`, `MANAGER_ADJUSTMENT` | **Yes (Exclusive)** |
| **`Admin`** | System-wide | Manages users, roles, market assignments, product masters/aliases, and views global audit logs. | — | **No** (Governance only) |

---

## 4. End-to-End Order Customization & Confirmation Flow

### 4.1 Workflow State Machine

```mermaid
stateDiagram-v2
    [*] --> REVIEW_READY : AI 6-Week Forecast Generated
    REVIEW_READY --> REVISIONS_UNDERWAY : First Reviewer Saves Customization
    REVISIONS_UNDERWAY --> REVISIONS_UNDERWAY : Additional Reviewer Edits (Logged)
    REVISIONS_UNDERWAY --> PENDING_MANAGER_APPROVAL : Coordinator Submits for Approval
    REVIEW_READY --> PENDING_MANAGER_APPROVAL : Coordinator Submits Without Edits
    PENDING_MANAGER_APPROVAL --> REVISIONS_UNDERWAY : Manager Requests Changes / Returns
    PENDING_MANAGER_APPROVAL --> CONFIRMED : ExportManager Final Confirms
    REVIEW_READY --> CONFIRMED : ExportManager Direct Confirm
    REVISIONS_UNDERWAY --> CONFIRMED : ExportManager Direct Confirm
    CONFIRMED --> [*] : Quantities Frozen & Ready for ERP
```

### 4.2 The 4-Quantity Invariant Model

Throughout every state, `dbo.market_planning_lines` preserves all four discrete quantities without overwriting history:

1. **`OriginalRequestedQty`**: Unconstrained distributor request/PO (captured immutably or updated by `Distributor` before confirmation).
2. **`RecommendedQty`**: Original AI Week 1 recommendation (never overwritten).
3. **`AgreedQty`**: Initialized to `RecommendedQty`, then customized collaboratively by `Distributor`, `Marketing`, `Coordinator`, and `ExportManager`, and frozen upon `CONFIRMED`.
4. **`ShippedQty`**: Populated later from ERP invoicing/dispatch sync.

---

## 5. Unified Service & Role-Aware UI Architecture

### 5.1 Why One Unified Service (`MarketPlanningService`)
- **Do NOT duplicate services** (e.g., no separate `DistributorService` vs `MarketingService`).
- All 4 roles read and mutate the exact same `market_planning_records` and `market_planning_lines`.
- `MarketPlanningService` accepts the caller's `ReviewerContext` (`UserId`, `FullName`, `Role`, `MarketScope`) derived from `ClaimsPrincipal` in the controller, ensuring consistent validation, atomic audit logging, and concurrency checks.

### 5.2 Why One Role-Aware Workbench (`MarketPlanning/Details.cshtml`)
- All reviewers need visibility into the same 6-week horizon, current stock, AI rationale, and prior reviewer edits.
- Instead of maintaining 4 separate Razor views, `MarketPlanning/Details.cshtml` renders one unified grid and dynamically adapts controls based on `User.IsInRole(...)` and `Model.Status`:

| UI Capability | `Distributor` | `Marketing` | `Coordinator` | `ExportManager` | When `Status == CONFIRMED` |
|---|:---:|:---:|:---:|:---:|:---:|
| View Assigned Market Plan | Yes | Yes | Yes | Yes | Yes (Read-Only) |
| View Other Markets | **No** | Yes | Yes | Yes | Yes |
| Edit `OriginalRequestedQty` | Yes | No | Yes | Yes | **Locked** |
| Edit `AgreedQty` + Reason | Yes | Yes | Yes | Yes | **Locked** |
| View Per-SKU Change History | Yes | Yes | Yes | Yes | Yes |
| **Save Customizations** button | Yes | Yes | Yes | Yes | Hidden |
| **Submit for Approval** button | No | No | Yes | Yes | Hidden |
| **Final Confirm Order** button | No | No | No | **Yes** | Replaced by `CONFIRMED` Badge |

---

## 6. Multi-Layer Validation (Defense-in-Depth)

Every action is validated on the **server** regardless of UI state:

1. **Authentication & Role Authorization**:
   - All planning endpoints require `[Authorize]`.
   - `SaveAgreedQuantities`: `[Authorize(Roles = "Distributor,Marketing,Coordinator,ExportManager")]`
   - `SubmitForApproval`: `[Authorize(Roles = "Coordinator,ExportManager")]`
   - `Confirm`: `[Authorize(Roles = "ExportManager")]`
   - `AdminController`: `[Authorize(Roles = "Admin")]`
2. **Market Scope Validation**:
   - If `User.IsInRole("Distributor")`, `MarketPlanningService` verifies `record.MarketName.Equals(marketScope, StringComparison.OrdinalIgnoreCase)`. Unauthorized cross-market access returns `403 Forbid`.
3. **Workflow State Validation**:
   - Any attempt to modify quantities when `record.Status == "CONFIRMED"` throws `InvalidOperationException` (`400 Bad Request` / `409 Conflict`).
   - Only `ExportManager` can transition status to `CONFIRMED`.
4. **Input & Business Rule Validation**:
   - `AgreedQty >= 0` and `OriginalRequestedQty >= 0` (no negative cartons).
   - **Mandatory Reason Code**: Whenever `newAgreedQty != oldAgreedQty`, `RevisionReason` **must not** be empty or `"NONE"`.
5. **Optimistic Concurrency (`RowVersion`)**:
   - `dbo.market_planning_lines` includes a `row_version` (`ROWVERSION`) column.
   - If two reviewers edit the same SKU concurrently, the second save receives a concurrency conflict warning with the updated quantity so nothing is silently overwritten.

---

## 7. SQL Server Schema (`dbo` Schema Only)

All new tables and columns live strictly in the **`[dbo]`** schema with `BIGINT IDENTITY(1,1)` primary keys.

### 7.1 `[dbo].[app_users]` — Built-in Users & Roles

```sql
CREATE TABLE [dbo].[app_users] (
    [id]              BIGINT IDENTITY(1,1) NOT NULL,
    [full_name]       NVARCHAR(150) NOT NULL,
    [email]           NVARCHAR(200) NOT NULL,
    [password_hash]   NVARCHAR(500) NOT NULL,
    [role]            NVARCHAR(50)  NOT NULL, -- Distributor | Marketing | Coordinator | ExportManager | Admin
    [assigned_market] NVARCHAR(100) NULL,     -- Required for Distributor (e.g. 'ST VINCENT'); NULL for internal roles
    [is_active]       BIT NOT NULL DEFAULT 1,
    [created_at]      DATETIME2(7) NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT [pk_app_users] PRIMARY KEY CLUSTERED ([id]),
    CONSTRAINT [uq_app_users_email] UNIQUE ([email])
);
```

### 7.2 `[dbo].[order_change_logs]` — Immutable Per-Reviewer SKU Audit Trail

```sql
CREATE TABLE [dbo].[order_change_logs] (
    [id]                        BIGINT IDENTITY(1,1) NOT NULL,
    [market_planning_record_id] BIGINT NOT NULL,
    [market_planning_line_id]   BIGINT NOT NULL,
    [operating_company_code]    NVARCHAR(50)  NOT NULL,
    [product_description]       NVARCHAR(255) NOT NULL,
    [reviewer_user_id]          BIGINT NULL,
    [reviewer_name]             NVARCHAR(150) NOT NULL,
    [reviewer_role]             NVARCHAR(50)  NOT NULL,
    [field_changed]             NVARCHAR(50)  NOT NULL, -- 'AgreedQty' | 'OriginalRequestedQty'
    [old_value]                 DECIMAL(12,2) NOT NULL,
    [new_value]                 DECIMAL(12,2) NOT NULL,
    [revision_reason]           NVARCHAR(50)  NOT NULL,
    [revision_notes]            NVARCHAR(500) NULL,
    [changed_at_utc]            DATETIME2(7)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT [pk_order_change_logs] PRIMARY KEY CLUSTERED ([id]),
    CONSTRAINT [fk_ocl_record] FOREIGN KEY ([market_planning_record_id])
        REFERENCES [dbo].[market_planning_records]([id]) ON DELETE CASCADE,
    CONSTRAINT [fk_ocl_line] FOREIGN KEY ([market_planning_line_id])
        REFERENCES [dbo].[market_planning_lines]([id])
);
```

### 7.3 `[dbo].[order_approval_events]` — Workflow Transitions & Final Confirmation Log

```sql
CREATE TABLE [dbo].[order_approval_events] (
    [id]                        BIGINT IDENTITY(1,1) NOT NULL,
    [market_planning_record_id] BIGINT NOT NULL,
    [actor_user_id]             BIGINT NULL,
    [actor_name]                NVARCHAR(150) NOT NULL,
    [actor_role]                NVARCHAR(50)  NOT NULL,
    [action_type]               NVARCHAR(50)  NOT NULL, -- REVISION_SAVED | SUBMITTED_FOR_APPROVAL | RETURNED_FOR_REVISION | MANAGER_CONFIRMED
    [from_status]               NVARCHAR(50)  NOT NULL,
    [to_status]                 NVARCHAR(50)  NOT NULL,
    [comments]                  NVARCHAR(500) NULL,
    [created_at_utc]            DATETIME2(7)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT [pk_order_approval_events] PRIMARY KEY CLUSTERED ([id]),
    CONSTRAINT [fk_oae_record] FOREIGN KEY ([market_planning_record_id])
        REFERENCES [dbo].[market_planning_records]([id]) ON DELETE CASCADE
);
```

### 7.4 Additions to Existing Planning Tables

```sql
-- On dbo.market_planning_records
ALTER TABLE [dbo].[market_planning_records] ADD [confirmed_by] NVARCHAR(150) NULL;
ALTER TABLE [dbo].[market_planning_records] ADD [confirmed_at_utc] DATETIME2(7) NULL;

-- On dbo.market_planning_lines
ALTER TABLE [dbo].[market_planning_lines] ADD [last_modified_by] NVARCHAR(150) NULL;
ALTER TABLE [dbo].[market_planning_lines] ADD [last_modified_role] NVARCHAR(50) NULL;
ALTER TABLE [dbo].[market_planning_lines] ADD [row_version] ROWVERSION NOT NULL;
```

---

## 8. Controller Endpoints & Service Contracts

### 8.1 `AccountController`
- `GET /Account/Login` & `POST /Account/Login` — Authenticates against `dbo.app_users` and issues Cookie Auth claims.
- `POST /Account/Logout` — Clears session cookie.
- `GET /Account/AccessDenied` — Friendly `403` page explaining role/market restrictions.

### 8.2 `MarketPlanningController`
- `GET /MarketPlanning/Index` — Lists planning cycles (filtered by `MarketScope` for `Distributor`).
- `GET /MarketPlanning/Details/{id}` — Loads the role-aware workbench + `OrderChangeLogs` + `OrderApprovalEvents`.
- `POST /MarketPlanning/SaveAgreedQuantities` — Validates role, market scope, cycle status, mandatory reason codes, and `RowVersion`; writes `order_change_logs` for every changed field and transitions `REVIEW_READY` $\rightarrow$ `REVISIONS_UNDERWAY`.
- `POST /MarketPlanning/SubmitForApproval` (`Coordinator`, `ExportManager`) — Transitions status to `PENDING_MANAGER_APPROVAL` and logs `SUBMITTED_FOR_APPROVAL`.
- `POST /MarketPlanning/ReturnForRevision` (`ExportManager`) — Returns cycle to `REVISIONS_UNDERWAY` with manager comments.
- `POST /MarketPlanning/Confirm` (`ExportManager` only) — Transitions status to `CONFIRMED`, stamps `ConfirmedBy` + `ConfirmedAtUtc`, logs `MANAGER_CONFIRMED`, and freezes all quantities.
- `GET /MarketPlanning/LineHistory/{lineId}` — Returns JSON timeline of all `order_change_logs` for a specific SKU.

---

## 9. UI / Workbench Specifications (`MarketPlanning/Details.cshtml`)

1. **Top Navigation Bar**: Displays logged-in user's **Name**, **Role Badge**, and **Logout** button (plus **Admin Panel** link for `Admin` users).
2. **Workflow Progress Stepper**: Visual progress bar showing `REVIEW_READY` $\rightarrow$ `REVISIONS_UNDERWAY` $\rightarrow$ `PENDING_MANAGER_APPROVAL` $\rightarrow$ `CONFIRMED` (with `ConfirmedBy` and timestamp once confirmed).
3. **Per-Row Customization Controls**:
   - Editable `AgreedQty` (and `OriginalRequestedQty` for `Distributor` / `Coordinator`).
   - Inline `RevisionReason` `<select>` (`DEMAND_ADJUSTMENT`, `PROMO_ADJUSTMENT`, `SEASONAL_BUFFER`, `CONTAINER_FIT`, `STOCK_RATIONING`, `COMMERCIAL_AGREEMENT`, `MANAGER_ADJUSTMENT`) + short `RevisionNotes` input.
   - **Last Modified Badge**: e.g., `Marketing • 750 ctns (PROMO_ADJUSTMENT)` under modified rows.
   - **History Icon (`bi-clock-history`)**: Opens a modal displaying that SKU's full change history (`Old -> New`, reviewer, role, reason, timestamp).
4. **Cycle Activity & Approval Timeline Card**:
   - Displays chronological `order_approval_events` and a filterable table of all `order_change_logs` for the cycle.

---

## 10. Lightweight Admin Panel Plan (`/Admin`)

Protected by `[Authorize(Roles = "Admin")]`, `AdminController` provides three focused management views:

1. **User & Role Management (`/Admin/Users`)**:
   - List all `dbo.app_users` with Role, Assigned Market, and Active status.
   - Create new user, change role (`Distributor`, `Marketing`, `Coordinator`, `ExportManager`, `Admin`), assign/update `AssignedMarket`, reset password, or activate/deactivate account.
   - Default seeded accounts (for immediate testing on first startup if `dbo.app_users` is empty):
     - `admin@bermudez.com` (`Admin`)
     - `distributor@bermudez.com` (`Distributor`, Market: `ST VINCENT`)
     - `marketing@bermudez.com` (`Marketing`)
     - `coordinator@bermudez.com` (`Coordinator`)
     - `manager@bermudez.com` (`ExportManager`)
2. **Product Master & AI Alias Governance (`/Admin/Products` & `/Admin/Aliases`)**:
   - View/add/edit `dbo.product_masters` entries.
   - Review `AI_SUGGESTED` mappings in `dbo.product_aliases`, confirm or re-map aliases, and inspect unmatched SKUs.
3. **Global Audit Log Viewer (`/Admin/AuditLogs`)**:
   - Searchable, paginated read-only view across `dbo.order_change_logs` and `dbo.order_approval_events` filterable by Cycle, Reviewer Role, and Date.

---

## 11. Implementation Roadmap

| Phase | Scope | Key Deliverables |
|---|---|---|
| **Phase A: Auth & Admin Foundation** | User identity, RBAC & `/Admin/Users` | `AppUser` entity, `dbo.app_users` table, `AccountController` + Cookie Auth, default user seeding, `AdminController` (`/Admin/Users`, `/Admin/Products`, `/Admin/AuditLogs`) |
| **Phase B: Audit & Workflow Backend** | Change tracking & confirmation state machine | `OrderChangeLog` & `OrderApprovalEvent` entities, `RowVersion` concurrency, `MarketPlanningService` validation + diff logging + `SubmitForApproval` + `ConfirmPlanAsync` |
| **Phase C: Role-Aware Workbench UI** | Multi-reviewer grid & history timeline | Updated `MarketPlanning/Details.cshtml` with workflow stepper, role-gated buttons, reason/notes inputs, per-SKU history modal, and cycle audit feed |
| **Phase D: Verification** | End-to-end role & concurrency testing | Build verification + end-to-end test across all 4 reviewer roles from `REVIEW_READY` through `CONFIRMED` |
