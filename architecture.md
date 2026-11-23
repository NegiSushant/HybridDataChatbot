# Bermudez Group: Export Order Forecasting and Planning Platform
## Enterprise System Architecture & End-to-End Implementation Blueprint

---

### Executive Summary & Business Context

**Bermudez Group** is a leading fast-moving consumer goods (FMCG) conglomerate headquartered in Trinidad and Tobago, operating major regional manufacturing and operating companies including:
- **Bermudez Biscuit Company (BBC)** (Trinidad)
- **Holiday Snacks Limited (HSL)** (Trinidad)
- **West India Biscuit Company (WIBISCO)** (Barbados)
- **Kiss Baking Company** (Trinidad)
- **Soldanza** (Costa Rica)

The Group Export Division, operating out of the group center in Trinidad, acts as the centralized logistics and export planning service organization supporting all group operating companies. It manages distribution across dozens of overseas end-markets in the Caribbean (e.g., St. Vincent, Guyana, Antigua, St. Kitts, Suriname, Jamaica, Curacao) and established direct markets in North America (United States and Canada).

#### The Operational Challenge
Currently, the export replenishment process relies on deeply manual, fragile, and siloed spreadsheets:
1. **Unstandardized Weekly Distributor Inputs**: Overseas distributors submit weekly Stock & Sales Excel reports every Friday. These workbooks vary widely in layout, column naming, and structure across distributors.
2. **Spreadsheet Bloat & Cognitive Overload**: Export coordinators manually consolidate these into massive, irregular "Market Planning Sheets" (such as the 9.7MB St. Vincent workbook spanning over 1,500 columns and hundreds of formulas with merged cells).
3. **Pervasive Operational Churn**: As uncovered in the historical HSL confirmed orders workbook, the business operates in high volatility—vessel departures roll due to port congestion, cargo is moved between sailings (e.g., *"Rolled from sailing 2/7/26"*, *"MOVED TO 20/07/26"*), items are cancelled due to container constraints (*"CANCELLED DUE TO ROLLED CONTAINERS"*), and production allocations shift (*"HS1286/2026 WILL BE USED FOR SURINAME TO SAIL 1/6/26"*).
4. **Manual ERP Re-Entry & Desynchronization**: Once quantities are painstakingly negotiated between Coordinators, Overseas Distributors, Export Managers, and Marketing, orders are manually keyed into disparate ERP systems (Dynamics 365 Finance & Operations and legacy Dynamics AX 2012). Subsequent changes made in the ERP or on the factory floor break alignment with the planning record.
5. **Loss of True Demand Signals**: When requested items are stock-rationed or substituted (e.g., substituting Dixee for Caribbean Delight), downstream ERP shipment history records only what was shipped, permanently masking original customer demand and skewing future forecasts.

#### The Solution Objective
This document specifies the complete system architecture for the **Export Order Forecasting and Planning Platform**—a robust, multi-company web platform built on **ASP.NET Core (latest LTS)**, **MySQL**, **Azure OpenAI**, **ASP.NET Core MVC**, **Azure Blob Storage**, and **Microsoft Entra ID**. 

The platform automates distributor file ingestion, applies deterministic inventory forecasting across a rolling 6-week horizon, maintains strict separation of four discrete order quantities (**Original Request Qty**, **Recommended Qty**, **Agreed Qty**, and **Shipped Qty**), manages collaborative approvals and cutoffs, coordinates container consolidation across operating companies, and orchestrates automated, resilient two-way order creation in Dynamics 365 and Dynamics AX.

---

## 1. High-Level Architecture Diagram

The system employs a Modern Modular Monolith architecture adhering strictly to Clean Architecture / Domain-Driven Design (DDD) principles. It bridges external trading partners and enterprise ERP systems through an asynchronous, event-driven integration layer.

```mermaid
flowchart TB
    subgraph External_Entities["External Actors and Systems"]
        Distributor["Overseas Distributor (Email / Web Upload)"]
        Coordinator["Export Coordinator (Web UI)"]
        ExportMgr["Export Manager (Approval UI)"]
        Marketing["Marketing Lead (Promo Input)"]
        D365["Dynamics 365 F&O (Cloud ERP)"]
        DynAX["Dynamics AX 2012 (On-Prem ERP)"]
        ShippingLines["Shipping Lines (Tropical / CMA CGM Schedules)"]
    end

    subgraph Security_Boundary["Security and Identity Boundary"]
        EntraID["Microsoft Entra ID (Azure AD)
- OIDC / OAuth 2.0
- RBAC (Coordinator, Manager, Marketing, Admin)"]
    end

    subgraph Web_Tier["Presentation Tier (ASP.NET Core MVC)"]
        MVC["ASP.NET Core MVC App (.NET 8 LTS)
- Razor Views + ViewModels
- Dynamic Grid Components (HTMX / Alpine.js)
- Real-time Notifications (SignalR)"]
        Controllers["Controllers
- PlanningCycleController
- MarketSheetController
- OrderApprovalController
- ContainerPlanController"]
    end

    subgraph App_Core["Application and Domain Core (Clean Architecture)"]
        subgraph App_Services["Application Services and Orchestration"]
            MediatR["CQRS Pipeline (MediatR / FluentValidation)"]
            UploadHandler["Distributor File Ingestion Service"]
            WorkflowEngine["Planning Workflow State Machine"]
            CutoffWorker["Automated Deadline and Cutoff Engine (Quartz.NET)"]
            AuditService["Cryptographic Order Audit and Change Tracker"]
        end

        subgraph Domain_Services["Domain Core (Pure Business Logic)"]
            ReplenishmentCalc["Deterministic Replenishment Engine
(Run-rate, Cover Days, Lead Times, Seasonality)"]
            FourQtyTracker["4-Quantity State Machine
(Original, Recommended, Agreed, Shipped)"]
            RollingHorizon["6-Week Rolling Horizon Projection Engine"]
            ShelfLifeValidator["Shelf Life and Age-at-Sailing Evaluator"]
        end
    end

    subgraph Optional_Module["Container Optimization Module (Separable Class Library)"]
        ContainerEngine["Volumetric and Weight Packing Engine
- 20ft / 40ft / 40HC Constraints
- Cross-Company Consolidation (BBC + HSL)"]
    end

    subgraph AI_Tier["Azure OpenAI Service"]
        AOAI["Azure OpenAI Service (GPT-4o / GPT-4o-mini)
- Semantic Excel Structure Extractor
- Email Intent and Change Extractor
- Anomaly and Variance Natural Language Explainer"]
    end

    subgraph Storage_Tier["Data and Artifact Storage"]
        MySQL[("MySQL 8.0 Database (InnoDB)
- Transactional Store
- Outbox Table
- Change Logs and Revisions")]
        BlobStorage["Azure Blob Storage
- Raw Distributor Excel Files
- Normalized Data Cache
- Immutable Confirmed Order Workbooks"]
    end

    subgraph Integration_Tier["Enterprise ERP Integration Layer"]
        OutboxProcessor["Transactional Outbox Background Processor"]
        D365Adapter["Dynamics 365 Adapter
(OData v4 / Batch Data Entities)"]
        AXAdapter["Dynamics AX 2012 Adapter
(AIF Web Services / Staging Direct SQL)"]
        ErpSyncWorker["Bi-Directional ERP Change Sync Worker"]
    end

    %% Interactions
    Distributor -->|Uploads Stock & Sales .xlsx| MVC
    Coordinator & ExportMgr & Marketing -->|Review & Revise| MVC
    EntraID -.->|Authenticates| MVC
    MVC --> Controllers
    Controllers --> MediatR
    MediatR --> UploadHandler & WorkflowEngine & AuditService
    UploadHandler -->|Stores Raw File| BlobStorage
    UploadHandler -->|Extracts Messy Layout| AOAI
    WorkflowEngine --> Domain_Services
    WorkflowEngine -.->|Optional Hook| Optional_Module
    Domain_Services --> ReplenishmentCalc
    ReplenishmentCalc --> MySQL
    WorkflowEngine -->|Writes Final Orders| MySQL
    WorkflowEngine -->|Enqueues Integration Events| OutboxProcessor
    OutboxProcessor --> D365Adapter & AXAdapter
    D365Adapter -->|HTTPS / REST OData| D365
    AXAdapter -->|SOAP AIF / Staging| DynAX
    D365 & DynAX -.->|Shipping / Status Updates| ErpSyncWorker
    ErpSyncWorker -->|Updates Shipped Qty & ERP Status| MySQL
    CutoffWorker -->|Enforces 3-Day Rules & Deadlines| WorkflowEngine
```

---

## 2. Detailed Component & Layer Architecture

The solution implements **Clean Architecture** (Ports and Adapters / Onion Architecture) combined with tactical **Domain-Driven Design (DDD)** patterns. This isolates core business invariants from infrastructure mechanisms, database schemas, and external ERP protocols.

```
+-------------------------------------------------------------------------------+
|                       Presentation Layer (Web / MVC)                          |
|   [Razor Views]  [HTMX / Alpine Grid]  [SignalR Hubs]  [Controllers / ViewModels]  |
+-------------------------------------------------------------------------------+
                                        | (invokes)
                                        v
+-------------------------------------------------------------------------------+
|                             Application Layer                                 |
|  - Commands & Queries (CQRS via MediatR)      - Ingestion & Extraction Services|
|  - Domain Event Handlers                      - Workflow Orchestrators         |
|  - Background Hosted Services (Quartz.NET)    - ERP Outbox Enqueueing          |
|  - Validation Pipelines (FluentValidation)    - Export Workbook Generation     |
+-------------------------------------------------------------------------------+
                                        | (depends on)
                                        v
+-------------------------------------------------------------------------------+
|                                Domain Layer                                   |
|  - Aggregates & Entities                      - Value Objects & Enums          |
|  - Pure Domain Services (Replenishment, Cover)- Domain Events (OrderConfirmed) |
|  - Domain Exceptions                          - Invariant Business Rules       |
+-------------------------------------------------------------------------------+
          ^                                                           ^
          | (implements)                                              | (implements)
+-----------------------------------+   +---------------------------------------+
|        Infrastructure Layer       |   | Optional: Container Module (Separate) |
| - EF Core DbContext (Pomelo MySQL)|   | - 3D Bin Packing Algorithms           |
| - Azure Blob Storage Client       |   | - Volumetric/CBM Calculation Engine   |
| - Azure OpenAI REST Clients       |   | - Multi-Company Consolidation Rules   |
| - D365 OData & AX 2012 Adapters   |   | - Container Fill Rate Visualizer      |
| - Transactional Outbox Relays     |   |                                       |
+-----------------------------------+   +---------------------------------------+
```

### 2.1 Layer Responsibilities & Design Contracts

#### 1. Presentation Layer (`Bermudez.ExportPlanning.Web`)
- **Technology**: ASP.NET Core MVC (.NET 8 LTS), Razor Views, HTMX for reactive in-place spreadsheet-like grid editing without full page reloads, Alpine.js for lightweight client state, and SignalR for real-time order roll/lock broadcasts.
- **Tenant & Operating Company Context**: A scoped `ICompanyContextAccessor` inspects user claims, URL route parameters, or session state to resolve the active Operating Company (`BBC`, `HSL`, `WIBISCO`, `KISS`, `SOLDANZA`).
- **Security & Authorization**: Integrated with Microsoft Entra ID. Fine-grained authorization via ASP.NET Core Policy-based Authorization (`Requirements`: `ExportCoordinatorOnly`, `ExportManagerOverride`, `MarketingReviewer`).

#### 2. Application Layer (`Bermudez.ExportPlanning.Application`)
- **Use Case Orchestration**: Clean separation of write operations (Commands) and read operations (Queries) using MediatR.
- **Validation Pipeline**: FluentValidation behaviors automatically validate inbound Excel payloads, sailing dates, and order adjustment constraints before reaching the domain.
- **Background Schedulers**: Hosted services powered by Quartz.NET executing recurring tasks:
  - Weekly distributor submission deadline monitoring (e.g., Friday 4:00 PM / Monday 12:00 PM).
  - Sailing 3-day cutoff evaluation and automatic freezing.
  - Transactional ERP Outbox polling and delivery retry engine.

#### 3. Domain Layer (`Bermudez.ExportPlanning.Domain`)
- **Zero Third-Party Dependencies**: Plain Old C# Objects (POCOs) strictly encapsulating business state and rules.
- **Core Aggregates**:
  - `PlanningCycleAggregate`: Manages the lifecycle of a weekly planning iteration across markets.
  - `MarketPlanningRecordAggregate`: Encapsulates product lines, stock positions, run-rates, and rolling 6-week projections.
  - `ConfirmedSalesOrderAggregate`: Encapsulates final quantities, sailing assignments, approval states, and ERP linkage.
- **Domain Services**:
  - `DeterministicReplenishmentEngine`: Computes daily sales run-rate, stock cover days, lead-time demand, buffer adjustments (hurricane/carnival), and net recommended order quantities rounded to case packs.
  - `FourQuantityLifecycleService`: Guarantees immutability and separation of `OriginalRequestQty`, `RecommendedQty`, `AgreedQty`, and `ShippedQty`.

#### 4. Infrastructure Layer (`Bermudez.ExportPlanning.Infrastructure`)
- **Data Persistence**: Entity Framework Core with `Pomelo.EntityFrameworkCore.MySql` targeting MySQL 8.0.
- **Blob Storage Repository**: Azure Blob Storage SDK (`Azure.Storage.Blobs`) storing immutable original distributor spreadsheets, intermediary calculation snapshots, and final signed confirmed-order workbooks.
- **AI Gateway**: `Azure.AI.OpenAI` SDK configured for managed identity and strictly bounded to unstructured schema mapping, email thread analysis, and variance commentary.
- **ERP Integration Adapters**:
  - `Dynamics365FandOAdapter`: Communicates over OData v4 with Dynamics 365 Finance & Operations data entities.
  - `DynamicsAx2012Adapter`: Communicates via Application Integration Framework (AIF) SOAP services or high-speed SQL staging tables over Azure Hybrid Connection.
- **Transactional Outbox Engine**: Implements the transactional outbox pattern to guarantee at-least-once delivery of confirmed orders to ERPs even in the event of transient network failure.

#### 5. Separable Container Module (`Bermudez.ExportPlanning.ContainerModule`)
- **Architectural Isolation**: Packaged as an independent class library and optional NuGet/Project reference.
- **Pluggable Interface**: Plugs into the core platform via `IContainerOptimizationService`. If disabled or uninstalled, the planning cycle completes smoothly without container constraints.


## 3. Complete Domain Model

The Domain Model represents the heartbeat of the Bermudez Export Planning platform, adhering strictly to Domain-Driven Design (DDD) principles. Aggregates maintain their own invariants, and state modifications are strictly encapsulated through domain methods and events.

```mermaid
classDiagram
    class OperatingCompany {
        +Guid Id
        +string Code
        +string Name
        +ErpType ErpSystem
        +string ErpDataAreaId
        +bool IsActive
    }

    class Market {
        +Guid Id
        +string Code
        +string Name
        +string Region
        +int DefaultTransitDays
        +Guid PrimaryShippingLineId
    }

    class Distributor {
        +Guid Id
        +Guid MarketId
        +string Name
        +string AccountNumber
        +string ContactEmail
        +DayOfWeek DeadlineDay
        +TimeSpan DeadlineTimeUtc
        +bool AutoConfirmOnNoResponse
    }

    class Product {
        +Guid Id
        +Guid OperatingCompanyId
        +string SkuCode
        +string Description
        +int CasePackQty
        +decimal CartonCubicFeet
        +decimal CartonGrossWeightKg
        +int ShelfLifeDays
        +decimal UnitPriceFob
        +decimal UnitPriceCif
    }

    class VesselSailing {
        +Guid Id
        +Guid MarketId
        +string VesselName
        +string VoyageNumber
        +DateTime SailingDate
        +DateTime ArrivalDate
        +DateTime CutoffDateTimeUtc
        +SailingStatus Status
        +Guid? RolledToSailingId
        +LockForSailing()
        +RollSailing(Guid newSailingId, string reason)
    }

    class PlanningCycle {
        +Guid Id
        +int Year
        +int WeekNumber
        +DateTime CycleStartDate
        +DateTime SubmissionDeadlineUtc
        +CycleStatus Status
        +CloseCycle()
    }

    class MarketPlanningRecord {
        +Guid Id
        +Guid PlanningCycleId
        +Guid MarketId
        +Guid OperatingCompanyId
        +PlanningStatus Status
        +string RawSpreadsheetBlobUrl
        +GenerateRecommendations()
        +LockUnderCutoff()
    }

    class MarketPlanningLine {
        +Guid Id
        +Guid ProductId
        +decimal ClosingStock
        +decimal AverageDailySales
        +int TargetCoverDays
        +decimal OriginalRequestedQty
        +decimal RecommendedQty
        +decimal AgreedQty
        +decimal ShippedQty
        +RevisionReason ReasonCode
        +string RevisionNotes
        +SetAgreedQuantity(decimal qty, RevisionReason reason, string notes)
        +RecordShippedQuantity(decimal qty)
    }

    class RollingHorizonWeek {
        +Guid Id
        +int WeekIndex
        +DateTime TargetSailingDate
        +decimal ProjectedStock
        +int DaysOfCover
        +decimal ProjectedOrderQty
    }

    class ConfirmedSalesOrder {
        +Guid Id
        +string OrderNumber
        +string ErpSalesOrderId
        +Guid TargetSailingId
        +OrderStatus Status
        +decimal TotalCartons
        +decimal TotalWeightKg
        +decimal TotalCbm
        +string ControlledSha256
        +ConfirmOrder(string approverId)
        +MarkSentToErp(string erpOrderId)
        +RollOrder(Guid newSailingId, string reason)
    }

    class ConfirmedOrderLine {
        +Guid Id
        +Guid ProductId
        +int LineNumber
        +decimal AgreedCartonQty
        +decimal UnitPrice
        +decimal LineTotal
        +decimal ShippedCartonQty
    }

    class OrderChangeLog {
        +Guid Id
        +ChangeType Type
        +string OldValue
        +string NewValue
        +string Reason
        +string ChangedByUserId
        +DateTime TimestampUtc
    }

    OperatingCompany "1" --> "*" Product
    Market "1" --> "*" Distributor
    Market "1" --> "*" VesselSailing
    PlanningCycle "1" --> "*" MarketPlanningRecord
    MarketPlanningRecord "1" --> "*" MarketPlanningLine
    MarketPlanningLine "1" --> "6" RollingHorizonWeek
    MarketPlanningRecord "1" --> "*" ConfirmedSalesOrder
    ConfirmedSalesOrder "1" --> "*" ConfirmedOrderLine
    ConfirmedSalesOrder "1" --> "*" OrderChangeLog
    Product "1" --> "*" MarketPlanningLine
    VesselSailing "1" --> "*" ConfirmedSalesOrder
```

### 3.1 The 4-Quantity Invariant Model
A central business requirement is that the system **must never overwrite** historical and commercial realities. The four distinct quantities are maintained at the line level:

```
[Distributor Request / Direct Order]
               |
               v
     +--------------------+
     | OriginalRequestedQty |  <-- Captured immutably at intake; represents unconstrained demand
     +--------------------+
               |
       (Deterministic Replenishment Engine)
               v
     +--------------------+
     |   RecommendedQty   |  <-- System calculated: run-rate, target cover, lead-time, container fit
     +--------------------+
               |
     (Collaborative Review: Coordinator + Mgr + Mktg + Distr)
               v
     +--------------------+
     |     AgreedQty      |  <-- Confirmed commercial quantity passed to ERP and Production
     +--------------------+
               |
      (ERP Fulfillment & Post-Shipment Sync)
               v
     +--------------------+
     |     ShippedQty     |  <-- Invoiced & dispatched quantity from Dynamics 365 / AX 2012
     +--------------------+
```

### 3.2 Domain Invariants & Business Rules
1. **The Quantity Preservation Invariant**: Once `OriginalRequestedQty` is parsed from distributor input or direct customer PO, it is read-only. `AgreedQty` can be modified only through explicit domain events recording the user ID, previous value, new value, and mandatory reason code.
2. **The 3-Day Sailing Cutoff Invariant**: Orders assigned to a `VesselSailing` whose `CutoffDateTimeUtc <= Now()` are automatically locked (`Status = LoadingLocked`). No modifications to `AgreedQty` or item additions are permitted unless an explicit domain method `OverrideCutoff(ExportManagerCredentials, JustificationReason)` is invoked.
3. **The No-Response Deadline Invariant**: If a distributor fails to submit revisions by `SubmissionDeadlineUtc`, the system inspects `Distributor.AutoConfirmOnNoResponse`:
   - If `true`: The system promotes `RecommendedQty` -> `AgreedQty` and transitions the record to `AutoConfirmedPendingManagerReview`.
   - If `false`: The order is flagged `EscalatedUnconfirmed`, and if not resolved within 24 hours of cutoff, automatically rolled to the subsequent week's sailing.
4. **The Substitution Audit Invariant**: If an SKU is substituted (e.g. Dixee -> Caribbean Delight), the original line is preserved with `AgreedQty = 0` and reason `Substituted`, and a linked companion line is created referencing `SubstitutedProductId`.

---

## 4. MySQL Database Schema

The database schema is designed for MySQL 8.0+ using InnoDB, `utf8mb4` encoding, strict foreign key constraints, and strategic compound indexes for sub-second query performance.

```sql
-- =============================================================================
-- Bermudez Group Export Order Forecasting and Planning Platform
-- Database Schema DDL for MySQL 8.0+ (InnoDB, UTF8MB4)
-- =============================================================================

CREATE DATABASE IF NOT EXISTS `bermudez_export_planning`
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;

USE `bermudez_export_planning`;

-- -----------------------------------------------------------------------------
-- 1. Master Data: Operating Companies & Markets
-- -----------------------------------------------------------------------------
CREATE TABLE `operating_companies` (
  `id` CHAR(36) NOT NULL,
  `code` VARCHAR(10) NOT NULL COMMENT 'BBC, HSL, WIB, KISS, SOLDANZA',
  `name` VARCHAR(100) NOT NULL,
  `erp_type` ENUM('DYNAMICS_365_FO', 'DYNAMICS_AX_2012') NOT NULL,
  `erp_company_id` VARCHAR(10) NOT NULL COMMENT 'DataAreaId in AX/D365 (e.g., bbc, hsl)',
  `base_currency` VARCHAR(3) NOT NULL DEFAULT 'USD',
  `is_active` TINYINT(1) NOT NULL DEFAULT 1,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `updated_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_operating_companies_code` (`code`)
) ENGINE=InnoDB;

CREATE TABLE `markets` (
  `id` CHAR(36) NOT NULL,
  `code` VARCHAR(10) NOT NULL COMMENT 'SVG (St. Vincent), GUY (Guyana), etc.',
  `name` VARCHAR(100) NOT NULL,
  `region` VARCHAR(50) NOT NULL DEFAULT 'Caribbean',
  `default_transit_days` INT NOT NULL DEFAULT 5,
  `default_buffer_days` INT NOT NULL DEFAULT 8 COMMENT 'Target days of stock coverage',
  `hurricane_season_buffer_days` INT NOT NULL DEFAULT 12,
  `is_active` TINYINT(1) NOT NULL DEFAULT 1,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_markets_code` (`code`)
) ENGINE=InnoDB;

CREATE TABLE `distributors` (
  `id` CHAR(36) NOT NULL,
  `market_id` CHAR(36) NOT NULL,
  `account_number` VARCHAR(50) NOT NULL COMMENT 'ERP Customer Account ID',
  `name` VARCHAR(150) NOT NULL,
  `contact_email` VARCHAR(255) NOT NULL,
  `submission_deadline_day` TINYINT NOT NULL DEFAULT 5 COMMENT '1=Mon, 5=Fri',
  `submission_deadline_time_utc` TIME NOT NULL DEFAULT '20:00:00',
  `auto_confirm_on_no_response` TINYINT(1) NOT NULL DEFAULT 1,
  `is_active` TINYINT(1) NOT NULL DEFAULT 1,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_distributors_account` (`account_number`),
  KEY `ix_distributors_market_id` (`market_id`),
  CONSTRAINT `fk_distributors_market` FOREIGN KEY (`market_id`) REFERENCES `markets` (`id`) ON DELETE RESTRICT
) ENGINE=InnoDB;

-- -----------------------------------------------------------------------------
-- 2. Master Data: Products & Carton Specifications
-- -----------------------------------------------------------------------------
CREATE TABLE `products` (
  `id` CHAR(36) NOT NULL,
  `operating_company_id` CHAR(36) NOT NULL,
  `sku_code` VARCHAR(50) NOT NULL COMMENT 'ERP ItemId (e.g. FG30100)',
  `description` VARCHAR(255) NOT NULL,
  `brand` VARCHAR(100) NOT NULL,
  `category` VARCHAR(100) NOT NULL COMMENT 'Crackers, Snacks, Biscuits',
  `pack_size` VARCHAR(50) NOT NULL COMMENT 'e.g. 120 x 40g, 24 x 5oz',
  `case_pack_qty` INT NOT NULL DEFAULT 1,
  `carton_length_cm` DECIMAL(8,2) NOT NULL DEFAULT 0.00,
  `carton_width_cm` DECIMAL(8,2) NOT NULL DEFAULT 0.00,
  `carton_height_cm` DECIMAL(8,2) NOT NULL DEFAULT 0.00,
  `carton_gross_weight_kg` DECIMAL(8,3) NOT NULL DEFAULT 0.000,
  `carton_cubic_feet` DECIMAL(8,4) NOT NULL DEFAULT 0.0000,
  `shelf_life_days` INT NOT NULL DEFAULT 180,
  `unit_price_fob` DECIMAL(18,4) NOT NULL DEFAULT 0.0000,
  `unit_price_cif` DECIMAL(18,4) NOT NULL DEFAULT 0.0000,
  `is_active` TINYINT(1) NOT NULL DEFAULT 1,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_company_sku` (`operating_company_id`, `sku_code`),
  KEY `ix_products_brand` (`brand`),
  CONSTRAINT `fk_products_company` FOREIGN KEY (`operating_company_id`) REFERENCES `operating_companies` (`id`) ON DELETE RESTRICT
) ENGINE=InnoDB;

-- -----------------------------------------------------------------------------
-- 3. Shipping Lines & Vessel Sailings
-- -----------------------------------------------------------------------------
CREATE TABLE `shipping_lines` (
  `id` CHAR(36) NOT NULL,
  `code` VARCHAR(20) NOT NULL COMMENT 'TROPICAL, CMA_CGM, KING_OCEAN',
  `name` VARCHAR(100) NOT NULL,
  `contact_info` VARCHAR(255) NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_shipping_lines_code` (`code`)
) ENGINE=InnoDB;

CREATE TABLE `vessel_sailings` (
  `id` CHAR(36) NOT NULL,
  `market_id` CHAR(36) NOT NULL,
  `shipping_line_id` CHAR(36) NOT NULL,
  `vessel_name` VARCHAR(100) NOT NULL,
  `voyage_number` VARCHAR(50) NOT NULL,
  `departure_port` VARCHAR(100) NOT NULL DEFAULT 'Port of Spain',
  `arrival_port` VARCHAR(100) NOT NULL,
  `sailing_date` DATE NOT NULL,
  `arrival_date` DATE NOT NULL,
  `cutoff_datetime_utc` DATETIME(6) NOT NULL,
  `status` ENUM('SCHEDULED', 'CUTOFF_LOCKED', 'DEPARTED', 'ROLLED', 'CANCELLED') NOT NULL DEFAULT 'SCHEDULED',
  `rolled_to_sailing_id` CHAR(36) NULL,
  `roll_reason` VARCHAR(255) NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  KEY `ix_sailings_market_date` (`market_id`, `sailing_date`),
  KEY `ix_sailings_status` (`status`),
  CONSTRAINT `fk_sailings_market` FOREIGN KEY (`market_id`) REFERENCES `markets` (`id`) ON DELETE RESTRICT,
  CONSTRAINT `fk_sailings_shipping_line` FOREIGN KEY (`shipping_line_id`) REFERENCES `shipping_lines` (`id`) ON DELETE RESTRICT,
  CONSTRAINT `fk_sailings_rolled_to` FOREIGN KEY (`rolled_to_sailing_id`) REFERENCES `vessel_sailings` (`id`) ON DELETE SET NULL
) ENGINE=InnoDB;

-- -----------------------------------------------------------------------------
-- 4. Planning Cycles & Market Planning Records
-- -----------------------------------------------------------------------------
CREATE TABLE `planning_cycles` (
  `id` CHAR(36) NOT NULL,
  `cycle_year` INT NOT NULL,
  `week_number` INT NOT NULL,
  `start_date` DATE NOT NULL,
  `end_date` DATE NOT NULL,
  `submission_deadline_utc` DATETIME(6) NOT NULL,
  `status` ENUM('OPEN', 'IN_REVIEW', 'CONFIRMED', 'CLOSED', 'ARCHIVED') NOT NULL DEFAULT 'OPEN',
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_planning_cycles_year_week` (`cycle_year`, `week_number`)
) ENGINE=InnoDB;

CREATE TABLE `market_planning_records` (
  `id` CHAR(36) NOT NULL,
  `planning_cycle_id` CHAR(36) NOT NULL,
  `market_id` CHAR(36) NOT NULL,
  `operating_company_id` CHAR(36) NOT NULL,
  `assigned_coordinator_id` VARCHAR(100) NOT NULL,
  `status` ENUM('PENDING_UPLOAD', 'PROCESSING', 'REVIEW_READY', 'REVISIONS_UNDERWAY', 'CONFIRMED', 'EXPORTED_TO_ERP') NOT NULL DEFAULT 'PENDING_UPLOAD',
  `raw_spreadsheet_blob_url` VARCHAR(1000) NULL,
  `market_sheet_blob_url` VARCHAR(1000) NULL,
  `notes` TEXT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `updated_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_cycle_market_company` (`planning_cycle_id`, `market_id`, `operating_company_id`),
  KEY `ix_planning_status` (`status`),
  CONSTRAINT `fk_mpr_cycle` FOREIGN KEY (`planning_cycle_id`) REFERENCES `planning_cycles` (`id`) ON DELETE RESTRICT,
  CONSTRAINT `fk_mpr_market` FOREIGN KEY (`market_id`) REFERENCES `markets` (`id`) ON DELETE RESTRICT,
  CONSTRAINT `fk_mpr_company` FOREIGN KEY (`operating_company_id`) REFERENCES `operating_companies` (`id`) ON DELETE RESTRICT
) ENGINE=InnoDB;

-- -----------------------------------------------------------------------------
-- 5. Market Planning Lines & 4-Quantity Tracking
-- -----------------------------------------------------------------------------
CREATE TABLE `market_planning_lines` (
  `id` CHAR(36) NOT NULL,
  `market_planning_record_id` CHAR(36) NOT NULL,
  `product_id` CHAR(36) NOT NULL,
  `opening_stock` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  `received_orders_stock` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  `closing_physical_stock` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  `stock_variance` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  `average_daily_sales` DECIMAL(12,4) NOT NULL DEFAULT 0.0000,
  `target_cover_days` INT NOT NULL DEFAULT 8,
  `safety_stock_cartons` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  
  -- The 4 Discrete Quantities
  `original_requested_qty` DECIMAL(12,2) NOT NULL DEFAULT 0.00 COMMENT 'Customer / Distributor PO request',
  `recommended_qty` DECIMAL(12,2) NOT NULL DEFAULT 0.00 COMMENT 'Deterministic algorithmic recommendation',
  `agreed_qty` DECIMAL(12,2) NOT NULL DEFAULT 0.00 COMMENT 'Agreed after commercial review',
  `shipped_qty` DECIMAL(12,2) NOT NULL DEFAULT 0.00 COMMENT 'Actual quantity invoiced and shipped from ERP',
  
  `revision_reason` ENUM('NONE', 'DISTRIBUTOR_REVISED', 'PRODUCTION_CONSTRAINT', 'SUBSTITUTED', 'BUFFER_INCREASE', 'CONTAINER_OPTIMIZATION', 'ROLLED_FORWARD') NOT NULL DEFAULT 'NONE',
  `revision_notes` VARCHAR(500) NULL,
  `substituted_product_id` CHAR(36) NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `updated_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_mpr_product` (`market_planning_record_id`, `product_id`),
  CONSTRAINT `fk_mpl_mpr` FOREIGN KEY (`market_planning_record_id`) REFERENCES `market_planning_records` (`id`) ON DELETE CASCADE,
  CONSTRAINT `fk_mpl_product` FOREIGN KEY (`product_id`) REFERENCES `products` (`id`) ON DELETE RESTRICT,
  CONSTRAINT `fk_mpl_sub_product` FOREIGN KEY (`substituted_product_id`) REFERENCES `products` (`id`) ON DELETE SET NULL
) ENGINE=InnoDB;

-- -----------------------------------------------------------------------------
-- 6. Rolling 6-Week Horizon Projections
-- -----------------------------------------------------------------------------
CREATE TABLE `rolling_horizon_projections` (
  `id` CHAR(36) NOT NULL,
  `market_planning_line_id` CHAR(36) NOT NULL,
  `week_index` TINYINT NOT NULL COMMENT '1 to 6',
  `target_sailing_id` CHAR(36) NOT NULL,
  `projected_beginning_stock` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  `forecast_sales_cartons` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  `in_transit_arrival_cartons` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  `projected_ending_stock` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  `projected_days_of_cover` INT NOT NULL DEFAULT 0,
  `recommended_cartons` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_line_week` (`market_planning_line_id`, `week_index`),
  CONSTRAINT `fk_rhp_line` FOREIGN KEY (`market_planning_line_id`) REFERENCES `market_planning_lines` (`id`) ON DELETE CASCADE,
  CONSTRAINT `fk_rhp_sailing` FOREIGN KEY (`target_sailing_id`) REFERENCES `vessel_sailings` (`id`) ON DELETE RESTRICT
) ENGINE=InnoDB;

-- -----------------------------------------------------------------------------
-- 7. Confirmed Sales Orders & ERP Linkage
-- -----------------------------------------------------------------------------
CREATE TABLE `confirmed_sales_orders` (
  `id` CHAR(36) NOT NULL,
  `market_planning_record_id` CHAR(36) NOT NULL,
  `operating_company_id` CHAR(36) NOT NULL,
  `distributor_id` CHAR(36) NOT NULL,
  `target_sailing_id` CHAR(36) NOT NULL,
  `order_number` VARCHAR(50) NOT NULL COMMENT 'Platform Order Ref (e.g. BGP-2026-00452)',
  `erp_sales_order_id` VARCHAR(50) NULL COMMENT 'Returned Dynamics 365 / AX Order ID (e.g. HS1335)',
  `delivery_terms` ENUM('CIF', 'FOB') NOT NULL DEFAULT 'CIF',
  `order_date` DATE NOT NULL,
  `total_cartons` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  `total_weight_kg` DECIMAL(12,3) NOT NULL DEFAULT 0.000,
  `total_cubic_meters` DECIMAL(12,4) NOT NULL DEFAULT 0.0000,
  `total_amount_fob` DECIMAL(18,2) NOT NULL DEFAULT 0.00,
  `total_amount_cif` DECIMAL(18,2) NOT NULL DEFAULT 0.00,
  `status` ENUM('DRAFT', 'CONFIRMED', 'QUEUED_FOR_ERP', 'SENT_TO_ERP', 'SYNCED_WITH_ERP', 'INVOICED_IN_ERP', 'CANCELLED', 'ROLLED') NOT NULL DEFAULT 'DRAFT',
  `approved_by_manager_user_id` VARCHAR(100) NULL,
  `confirmed_at_utc` DATETIME(6) NULL,
  `controlled_document_blob_url` VARCHAR(1000) NULL,
  `controlled_document_sha256` CHAR(64) NULL COMMENT 'Cryptographic hash of approved confirmation sheet',
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `updated_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_order_number` (`order_number`),
  KEY `ix_orders_sailing` (`target_sailing_id`),
  KEY `ix_orders_erp_id` (`erp_sales_order_id`),
  CONSTRAINT `fk_cso_mpr` FOREIGN KEY (`market_planning_record_id`) REFERENCES `market_planning_records` (`id`) ON DELETE RESTRICT,
  CONSTRAINT `fk_cso_company` FOREIGN KEY (`operating_company_id`) REFERENCES `operating_companies` (`id`) ON DELETE RESTRICT,
  CONSTRAINT `fk_cso_distributor` FOREIGN KEY (`distributor_id`) REFERENCES `distributors` (`id`) ON DELETE RESTRICT,
  CONSTRAINT `fk_cso_sailing` FOREIGN KEY (`target_sailing_id`) REFERENCES `vessel_sailings` (`id`) ON DELETE RESTRICT
) ENGINE=InnoDB;

CREATE TABLE `confirmed_order_lines` (
  `id` CHAR(36) NOT NULL,
  `confirmed_sales_order_id` CHAR(36) NOT NULL,
  `market_planning_line_id` CHAR(36) NOT NULL,
  `product_id` CHAR(36) NOT NULL,
  `line_number` INT NOT NULL,
  `agreed_carton_qty` DECIMAL(12,2) NOT NULL,
  `unit_price` DECIMAL(18,4) NOT NULL,
  `line_total_amount` DECIMAL(18,2) NOT NULL,
  `erp_line_number` VARCHAR(50) NULL,
  `shipped_carton_qty` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  `invoiced_carton_qty` DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  `status` ENUM('CONFIRMED', 'IN_PRODUCTION', 'SHIPPED', 'SUBSTITUTED', 'CANCELLED') NOT NULL DEFAULT 'CONFIRMED',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_order_line` (`confirmed_sales_order_id`, `line_number`),
  CONSTRAINT `fk_col_order` FOREIGN KEY (`confirmed_sales_order_id`) REFERENCES `confirmed_sales_orders` (`id`) ON DELETE CASCADE,
  CONSTRAINT `fk_col_product` FOREIGN KEY (`product_id`) REFERENCES `products` (`id`) ON DELETE RESTRICT
) ENGINE=InnoDB;

-- -----------------------------------------------------------------------------
-- 8. Granular Change Logs & Order Movement History
-- -----------------------------------------------------------------------------
CREATE TABLE `order_change_logs` (
  `id` CHAR(36) NOT NULL,
  `confirmed_sales_order_id` CHAR(36) NOT NULL,
  `confirmed_order_line_id` CHAR(36) NULL,
  `change_type` ENUM('REVISED_QTY', 'ROLLED_SAILING', 'SUBSTITUTED_PRODUCT', 'CANCELLED_LINE', 'CUTOFF_OVERRIDE', 'ERP_SYNC_DISCREPANCY') NOT NULL,
  `field_name` VARCHAR(50) NOT NULL,
  `previous_value` VARCHAR(500) NULL,
  `new_value` VARCHAR(500) NOT NULL,
  `reason` VARCHAR(500) NOT NULL COMMENT 'e.g. "Moved to sail 20/07/26 due to vessel delay"',
  `changed_by_user_id` VARCHAR(100) NOT NULL,
  `approved_by_user_id` VARCHAR(100) NULL,
  `timestamp_utc` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  KEY `ix_change_order_id` (`confirmed_sales_order_id`),
  CONSTRAINT `fk_ocl_order` FOREIGN KEY (`confirmed_sales_order_id`) REFERENCES `confirmed_sales_orders` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB;

-- -----------------------------------------------------------------------------
-- 9. Container Load Optimization (Separable Module Schema)
-- -----------------------------------------------------------------------------
CREATE TABLE `container_load_plans` (
  `id` CHAR(36) NOT NULL,
  `target_sailing_id` CHAR(36) NOT NULL,
  `container_number` VARCHAR(50) NOT NULL,
  `container_type` ENUM('20FT', '40FT', '40HC') NOT NULL,
  `max_payload_kg` DECIMAL(10,2) NOT NULL DEFAULT 26000.00,
  `usable_volume_cbm` DECIMAL(10,2) NOT NULL DEFAULT 67.50,
  `allocated_payload_kg` DECIMAL(10,2) NOT NULL DEFAULT 0.00,
  `allocated_volume_cbm` DECIMAL(10,2) NOT NULL DEFAULT 0.00,
  `weight_utilization_pct` DECIMAL(5,2) NOT NULL DEFAULT 0.00,
  `volume_utilization_pct` DECIMAL(5,2) NOT NULL DEFAULT 0.00,
  `is_consolidated` TINYINT(1) NOT NULL DEFAULT 0 COMMENT '1 if multi-company (e.g. BBC + HSL)',
  `status` ENUM('OPEN', 'OPTIMIZED', 'APPROVED', 'DISPATCHED') NOT NULL DEFAULT 'OPEN',
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  KEY `ix_clp_sailing` (`target_sailing_id`),
  CONSTRAINT `fk_clp_sailing` FOREIGN KEY (`target_sailing_id`) REFERENCES `vessel_sailings` (`id`) ON DELETE RESTRICT
) ENGINE=InnoDB;

CREATE TABLE `container_items` (
  `id` CHAR(36) NOT NULL,
  `container_load_plan_id` CHAR(36) NOT NULL,
  `confirmed_order_line_id` CHAR(36) NOT NULL,
  `product_id` CHAR(36) NOT NULL,
  `operating_company_id` CHAR(36) NOT NULL,
  `carton_count` INT NOT NULL,
  `total_weight_kg` DECIMAL(10,2) NOT NULL,
  `total_cbm` DECIMAL(10,4) NOT NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_ci_plan` FOREIGN KEY (`container_load_plan_id`) REFERENCES `container_load_plans` (`id`) ON DELETE CASCADE,
  CONSTRAINT `fk_ci_order_line` FOREIGN KEY (`confirmed_order_line_id`) REFERENCES `confirmed_order_lines` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB;

-- -----------------------------------------------------------------------------
-- 10. ERP Transactional Outbox & Audit Logs
-- -----------------------------------------------------------------------------
CREATE TABLE `erp_outbox_messages` (
  `id` CHAR(36) NOT NULL,
  `operating_company_id` CHAR(36) NOT NULL,
  `aggregate_type` VARCHAR(50) NOT NULL COMMENT 'ConfirmedSalesOrder',
  `aggregate_id` CHAR(36) NOT NULL,
  `event_type` VARCHAR(50) NOT NULL COMMENT 'SalesOrderConfirmed, SalesOrderRolled',
  `payload_json` JSON NOT NULL,
  `created_at_utc` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `processed_at_utc` DATETIME(6) NULL,
  `retry_count` INT NOT NULL DEFAULT 0,
  `max_retries` INT NOT NULL DEFAULT 5,
  `last_error` TEXT NULL,
  `status` ENUM('PENDING', 'PROCESSING', 'SUCCEEDED', 'FAILED', 'DEAD_LETTER') NOT NULL DEFAULT 'PENDING',
  PRIMARY KEY (`id`),
  KEY `ix_outbox_poll` (`status`, `retry_count`, `created_at_utc`)
) ENGINE=InnoDB;

CREATE TABLE `system_audit_logs` (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `entity_name` VARCHAR(100) NOT NULL,
  `entity_id` VARCHAR(36) NOT NULL,
  `action` VARCHAR(50) NOT NULL COMMENT 'CREATE, UPDATE, DELETE, OVERRIDE',
  `actor_user_id` VARCHAR(100) NOT NULL,
  `actor_role` VARCHAR(50) NOT NULL,
  `details_json` JSON NULL,
  `ip_address` VARCHAR(45) NULL,
  `timestamp_utc` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  KEY `ix_audit_entity` (`entity_name`, `entity_id`),
  KEY `ix_audit_time` (`timestamp_utc`)
) ENGINE=InnoDB;


## 5. End-to-End Process Flow

The export order lifecycle orchestrates interaction across external distributors, internal commercial teams, deterministic calculation engines, Azure AI services, and enterprise ERP backends.

```mermaid
sequenceDiagram
    autonumber
    actor Distr as Overseas Distributor
    actor Coord as Export Coordinator
    actor Mgr as Export Manager / Mktg
    participant Web as ASP.NET Core MVC (Web)
    participant Blob as Azure Blob Storage
    participant AI as Azure OpenAI Service
    participant Core as Deterministic Engine
    participant DB as MySQL Database
    participant Outbox as ERP Outbox Worker
    participant ERP as Dynamics 365 / AX 2012

    Note over Distr,Web: Step 1: Ingestion
    Distr->>Web: Uploads weekly Stock & Sales Excel (or emails)
    Web->>Blob: Stores immutable raw file in container
    Web->>AI: Sends file schema / sample rows for semantic extraction
    AI-->>Web: Returns normalized canonical JSON (Stock, Sales, In-Transit)
    
    Note over Web,Core: Step 2: Deterministic 6-Week Planning
    Web->>Core: Invokes Replenishment Engine (Run-rates, Lead times, Buffer days)
    Core->>DB: Loads shipping schedules (Tropical, CMA CGM) & seasonal rules
    Core-->>Web: Generates 6-Week Horizon & Recommended Qty
    Web->>DB: Persists MarketPlanningRecord & Lines (Original = PO, Rec = Calc)
    
    Note over Coord,Mgr: Step 3: Collaborative Review Cycle
    Coord->>Web: Reviews proposed order, adjusts quantities, assigns notes
    Web->>Distr: Dispatches collaborative review sheet / portal access
    Distr->>Web: Submits revisions or signs off
    Mgr->>Web: Approves final agreed quantities and sailing date
    
    Note over Web,DB: Step 4: Cutoff & Confirmation Locking
    Web->>Core: Validates 3-Day Sailing Cutoff Invariant
    Web->>DB: Finalizes ConfirmedSalesOrder (AgreedQty locked)
    Web->>Blob: Generates & stores controlled Confirmed Order Excel + SHA256
    Web->>DB: Enqueues SalesOrderConfirmed into erp_outbox_messages (Atomic Tx)

    Note over Outbox,ERP: Step 5: Automated ERP Order Creation
    Outbox->>DB: Polls pending ERP outbox messages
    Outbox->>ERP: Posts Sales Order Payload (OData v4 / AIF)
    ERP-->>Outbox: Acknowledges Order Creation (Returns ERP OrderId e.g. HS1335)
    Outbox->>DB: Updates ConfirmedSalesOrder with erp_sales_order_id
    
    Note over ERP,DB: Step 6: Post-Shipment Two-Way Sync
    ERP->>Outbox: Reports shipment execution / line substitutions
    Outbox->>DB: Updates ShippedQty & records any ERP discrepancies
```

---

### 5.1 Step-by-Step Detailed Process Description

#### Step 1: Raw Distributor File Intake & Secure Blob Archival
- Every Friday, distributors in markets such as St. Vincent, Antigua, and Guyana submit their Stock & Sales reports.
- Files are received via web upload or ingested automatically through a Microsoft Graph API background listener connecting to the group export shared mailbox.
- The raw file is immediately streamed to **Azure Blob Storage** at the path:
  `distributor-uploads/{year}/W{week}/{distributorId}/{guid}_{filename}.xlsx`
- The file's SHA-256 hash is computed and stored in the database for auditability.

#### Step 2: Semantic Data Extraction & Normalization
- Distributor workbooks have irregular layouts (e.g. St. Vincent has 5 company tabs: BERMUDEZ, WIBISCO, HOLIDAY, SOLDANZA, KISS, with varying header positions and merged cells).
- The `DistributorFileIngestionService` extracts data using `openpyxl` / `ClosedXML`.
- If an unrecognized template layout is detected, the `AzureOpenAiExtractor` maps the irregular sheet columns into a canonical JSON structure:
  - SKU Code / Product Description
  - Opening Stock
  - Orders Received (e.g. `BBC 362`, `HS 1003`)
  - Recent Sales history (e.g. `4-10 JUNE`)
  - Closing Physical Stock & Stock Variances (Damages, Expired, Samples)
- The normalized payload is validated using FluentValidation and staged in the database.

#### Step 3: Deterministic Replenishment & 6-Week Horizon Calculation
Business logic calculations are strictly deterministic and never hallucinated:
1. **Average Daily Sales (ADS)**:
   $$	ext{ADS} = rac{\sum_{i=1}^{n} 	ext{Sales Ctns}_i}{\sum_{i=1}^{n} 	ext{Selling Days}_i}$$
   *Outlier exclusion rule*: Periods flagged with historical notes such as "LOW SALES DUE TO LOW STOCK QTY" or hurricane store closures are excluded from the denominator.
2. **Stock Coverage (Days of Stock)**:
   $$	ext{DaysOfCover} = rac{	ext{ClosingPhysicalStock}}{	ext{ADS}}$$
3. **Safety Stock & Seasonal Buffers**:
   - Standard Caribbean Target: 7 to 8 days stock cover.
   - Hurricane Season Buffer (June 1 - Nov 30): 12 days on Crix crackers, 9 to 10 days on sweet biscuits.
   - Carnival & Local Festival Buffer: Additional 3 to 5 days stock cover added 4 weeks prior to event dates.
4. **Gross Replenishment Requirement**:
   $$	ext{GrossDemand} = (	ext{TargetCoverDays} + 	ext{TransitLeadTimeDays}) 	imes 	ext{ADS}$$
   $$	ext{NetOrderRequirement} = \max(0, 	ext{GrossDemand} - (	ext{ClosingPhysicalStock} + 	ext{GoodsInTransit}))$$
5. **Case-Pack Rounding**:
   $$	ext{RecommendedQty} = \left\lceil rac{	ext{NetOrderRequirement}}{	ext{CasePackQty}} 
ight
ceil 	imes 	ext{CasePackQty}$$
6. **Rolling 6-Week Forward Horizon**:
   For week $w \in \{1, \dots, 6\}$:
   $$	ext{BeginningStock}_{w} = 	ext{EndingStock}_{w-1} + 	ext{ArrivingShipments}_{w}$$
   $$	ext{ForecastDemand}_{w} = 	ext{ADS} 	imes 7$$
   $$	ext{EndingStock}_{w} = 	ext{BeginningStock}_{w} - 	ext{ForecastDemand}_{w}$$
   $$	ext{CoverageDays}_{w} = rac{	ext{EndingStock}_{w}}{	ext{ADS}}$$

#### Step 4: Multi-Party Collaborative Review & Change Tracking
- The Export Coordinator inspects the generated 6-week horizon on an interactive HTMX-powered planning grid.
- Quantities are reviewed across four internal and external stakeholders:
  - **Export Coordinator**: Balances production constraints and container fill rates.
  - **Overseas Distributor**: Confirms market demand or requests upward/downward revisions.
  - **Marketing Lead**: Flags promotional campaigns (e.g. upcoming school reopening promos).
  - **Export Manager**: Reviews and provides commercial approval.
- Every revision requires a mandatory reason code and is logged to `order_change_logs`.

#### Step 5: Deadline Enforcement & 3-Day Sailing Cutoff
- **No-Response Rule**: If the distributor fails to respond before the weekly deadline:
  - If `AutoConfirmOnNoResponse = true`: System auto-accepts the `RecommendedQty` and marks the order `AutoConfirmed`.
  - If `AutoConfirmOnNoResponse = false`: Order is escalated to the Export Manager and flagged for manual intervention.
- **3-Day Sailing Cutoff**: Exactly 72 hours prior to scheduled vessel departure (`CutoffDateTimeUtc`), the order is locked against modifications to allow warehouse staging, container stuffing, and customs clearance. Overrides require Export Manager authentication.

#### Step 6: Order Confirmation & Cryptographic Workbook Generation
- Upon final approval, `AgreedQty` is frozen.
- The system generates an official Confirmed Order Excel Workbook with a tamper-evident SHA-256 watermark and controlled-copy identifier (e.g. `BGP-SVG-2026-W24-BBC`).
- The workbook is permanently archived in Azure Blob Storage.

#### Step 7: ERP Sales Order Creation via Transactional Outbox
- The application writes the confirmed order to the database and enqueues an event into `erp_outbox_messages` in a single ACID transaction.
- A background worker (`OutboxProcessorService`) reads pending messages and executes the target ERP adapter:
  - **Dynamics 365 F&O**: Calls the OData v4 REST API against legal entity entities `SalesOrderHeadersV2` and `SalesOrderLinesV2`.
  - **Dynamics AX 2012**: Calls AIF SOAP web services or posts to high-speed SQL staging tables.
- The returned ERP Sales Order ID (e.g. `HS1335`, `BBC377`) is written back to the order record.

#### Step 8: Post-Fulfillment Synchronization & Discrepancy Reconciliation
- A nightly background worker polls the ERP for shipment and invoicing activity.
- The platform extracts actual invoiced quantities and records them into `shipped_qty`.
- If an item was short-shipped or substituted, an `ERP_SYNC_DISCREPANCY` event is raised, ensuring that future planning algorithms recognize unfulfilled demand.

---

## 6. Key Use Cases

### UC-01: Ingest Irregular Distributor Stock & Sales Spreadsheet
- **Primary Actor**: Export Coordinator (or Automated Mailbox Listener)
- **Preconditions**: Planning cycle is `OPEN`. Distributor master record exists.
- **Main Flow**:
  1. Actor uploads `Stock and Sales 11TH JUNE 2026.xlsx`.
  2. System calculates file SHA-256 and streams file to Azure Blob Storage.
  3. Extraction service inspects workbook sheets. If sheets match known templates (`BERMUDEZ`, `HOLIDAY`, `WIBISCO`), deterministic tabular extraction occurs.
  4. If irregular columns or unmapped headers are detected, Azure OpenAI schema mapper extracts column semantics.
  5. System validates data types, flags negative stock anomalies, and stores closing physical stock and sales in `market_planning_lines`.
  6. MarketPlanningRecord status transitions to `REVIEW_READY`.

### UC-02: Deterministic 6-Week Horizon Recommendation Generation
- **Primary Actor**: System (Calculation Engine)
- **Preconditions**: MarketPlanningRecord status is `REVIEW_READY`.
- **Main Flow**:
  1. System queries shipping schedules for the end-market over the next 42 days.
  2. For each SKU, system pulls historical sales, computes ADS, and factors in active seasonal buffers (e.g., Hurricane Season buffer).
  3. System computes projected ending inventory for Week 1 through Week 6.
  4. Replenishment algorithm generates `RecommendedQty` for each week, rounding to case pack increments.
  5. Projections and recommendations are persisted in `rolling_horizon_projections`.

### UC-03: Multi-Party Collaborative Order Revision & Invariant Preservation
- **Primary Actor**: Export Coordinator / Distributor / Marketing
- **Preconditions**: Order recommendation is generated.
- **Main Flow**:
  1. Export Coordinator views planning sheet.
  2. Distributor requests an increase in Crix 24x5oz from 600 ctns to 800 ctns for an upcoming promo.
  3. Coordinator updates the cell via HTMX grid:
     - `OriginalRequestedQty`: Preserved as 600 (or customer initial PO).
     - `RecommendedQty`: Preserved as 600.
     - `AgreedQty`: Updated to 800.
     - `RevisionReason`: Selected as `BUFFER_INCREASE`.
     - `RevisionNotes`: "Distributor requested additional 200 ctns for national school sports promo".
  4. System logs atomic change record in `order_change_logs`.
  5. SignalR broadcasts updated totals (cartons, weight, CBM) to active session viewers.

### UC-04: Vessel Delay & Order Rolling (The "Rolled Sailing" Domino Effect)
- **Primary Actor**: Shipping Coordinator / System
- **Context**: Carrier notifies Bermudez that Tropical Shipping vessel *Tropic Mist* cannot dock in Kingstown, St. Vincent on July 2 due to berth congestion, rolling departure to July 9.
- **Main Flow**:
  1. User selects `VesselSailing` for July 2 and executes "Roll Sailing".
  2. System prompts for target sailing (July 9) and mandatory reason code ("Port berth congestion").
  3. System executes rolling state machine:
     - Sailing status updated to `ROLLED`, referencing `rolled_to_sailing_id`.
     - All assigned `ConfirmedSalesOrders` are tagged `Status = ROLLED`.
     - System recalculates inventory projections for all end-market SKUs:
       - Goods in transit arrival date moves back 7 days.
       - Ending inventory for week of July 2 drops, triggering potential stockout warning.
     - Reorders or pushes production dates accordingly.
  4. Enqueues an ERP update event to update Delivery Dates in Dynamics 365 / AX 2012.
  5. Audit log records note: *"Rolled from sailing 2/7/26 to 9/7/26"*.

### UC-05: "No Response by Deadline" Automated Handling
- **Primary Actor**: Quartz.NET Background Scheduler
- **Preconditions**: Cycle deadline is reached (e.g., Friday 8:00 PM UTC).
- **Main Flow**:
  1. Scheduler evaluates all `market_planning_records` in `REVISIONS_UNDERWAY` or `PENDING_UPLOAD`.
  2. For distributor Global Distributors Ltd (St. Vincent):
     - System identifies that distributor has not submitted feedback.
     - System reads `Distributor.AutoConfirmOnNoResponse = true`.
     - System sets `AgreedQty = RecommendedQty` across all active SKUs.
     - Status transitions to `CONFIRMED`.
     - Automated notification email dispatched to Distributor and Export Manager: *"Weekly orders auto-confirmed based on group replenishment run-rate due to deadline expiration."*

### UC-06: 3-Day Sailing Cutoff Lockdown & Manager Override
- **Primary Actor**: Export Coordinator / Export Manager
- **Context**: A vessel sails on Friday morning; cutoff occurs on Tuesday at 12:00 PM UTC (72 hours prior).
- **Main Flow**:
  1. Background worker marks sailing as `CUTOFF_LOCKED`.
  2. Export Coordinator attempts to modify `AgreedQty` on Tuesday at 3:00 PM.
  3. UI intercepts action and displays: *"Order is locked under 3-Day Sailing Cutoff. Manager override required."*
  4. Export Manager logs in, enters override justification (*"Emergency stock replenishment approved by VP Sales"*), and authorizes change.
  5. System unlocks line, updates quantity, records `CUTOFF_OVERRIDE` in `order_change_logs`, and immediately re-locks order.

### UC-07: Resilient ERP Sales Order Creation via Outbox Pattern
- **Primary Actor**: Transactional Outbox Background Worker
- **Preconditions**: Order confirmed, record written to `erp_outbox_messages`.
- **Main Flow**:
  1. Worker polls database for messages with `status = 'PENDING'`.
  2. Worker loads target `OperatingCompany` ERP configuration (e.g., `HSL` -> `DYNAMICS_365_FO`, company `hsl`).
  3. Worker acquires OAuth token from Entra ID via Client Credentials grant.
  4. Worker sends OData POST payload to Dynamics 365 `SalesOrderHeadersV2` and `SalesOrderLinesV2`.
  5. If Dynamics 365 returns HTTP 201 Created with SalesOrderNumber `HS1383`:
     - Worker marks outbox message `SUCCEEDED`.
     - Worker updates `confirmed_sales_orders.erp_sales_order_id = 'HS1383'` and `status = 'SENT_TO_ERP'`.
  6. If transient network failure occurs:
     - Worker increments `retry_count`, logs error, and schedules exponential backoff retry.

### UC-08: Cross-Operating Company Container Consolidation (BBC + HSL)
- **Primary Actor**: Group Export Coordinator
- **Context**: St. Vincent distributor has orders for Bermudez Biscuit Company (420 ctns, 18.2 CBM) and Holiday Snacks Limited (310 ctns, 34.5 CBM). Neither fills a 40ft container independently.
- **Main Flow**:
  1. Coordinator opens Container Optimization dashboard.
  2. System identifies compatible orders sailing on the same vessel to Kingstown, St. Vincent.
  3. Container Engine combines BBC and HSL orders into a single 40HC container:
     - Total Volume: $18.2 + 34.5 = 52.7	ext{ CBM}$ (78% volume utilization).
     - Total Weight: $4,800 + 3,200 = 8,000	ext{ kg}$ (well within 26,000 kg payload limit).
  4. Engine suggests adding 120 cartons of fast-moving Crix crackers to achieve optimal 90% volume utilization.
  5. Coordinator approves consolidated plan; system links both orders to `container_load_plans` with `is_consolidated = 1`.


## 7. Azure OpenAI Integration Strategy

### 7.1 Architectural Philosophy: Bounded, Deterministic-First AI
In enterprise supply chain engineering, mathematical integrity is non-negotiable. **Azure OpenAI is strictly barred from performing inventory calculations, replenishment mathematics, or cutoff date logic.** 

The AI layer is strictly bounded to semantic translation, unstructured document normalization, natural language synthesis, and anomaly explanation:

```
[Unstructured Data]               [Deterministic Core]            [AI Explanations]
- Irregular Excel files   ==>     - Run-rate calculations  ==>    - Stockout warnings
- Messy email threads    (AI)    - Lead-time demand      (AI)    - Executive commentary
- Column header mapping           - Case-pack rounding            - Anomaly rationale
                                  - 3-day cutoffs
```

### 7.2 Core AI Use Cases

#### 1. Semantic Excel Structure Extractor (Unstandardized Distributor Sheets)
- **Problem**: Caribbean distributors submit weekly reports with varied formats (different column names, merged headers, unpredictable row offsets, multiple operating company tabs).
- **AI Solution**: The coordinator uploads the workbook. A lightweight parser extracts sheet metadata and sample rows. Azure OpenAI (`gpt-4o-mini`) inspects the text and maps irregular columns into a strictly validated JSON schema.
- **System Prompt**:
  ```text
  You are an enterprise data normalization assistant for Bermudez Group.
  Analyze the provided Excel spreadsheet headers and sample rows.
  Map the columns to our canonical inventory schema:
  - sku_code: SKU identifier or product code
  - description: product name
  - opening_stock: stock at start of period
  - orders_received: shipments received in the period
  - sales_ctns: carton sales during the period
  - closing_stock: physical or system ending stock
  - variance: physical variance or damages
  Return ONLY valid JSON matching the specified JSON Schema. Do not extrapolate or guess missing values.
  ```

#### 2. Email Thread Analysis & Change Intent Extraction
- **Problem**: As evidenced by the St. Vincent `LOG` sheet, commercial negotiations often take place in email threads (e.g. *"Confirming Wibisco orders with removal of 7 cartons of Sodabix... remove Dixee until sailing 6/June, add Caribbean Delight"*).
- **AI Solution**: Coordinators paste email correspondence into the system. Azure OpenAI extracts structured change actions:
  ```json
  {
    "company": "BBC",
    "actions": [
      {
        "action": "REMOVE",
        "product_name": "Dixee",
        "sailing_date": "2026-05-30",
        "reason": "Not available until sailing 6/June"
      },
      {
        "action": "ADD",
        "product_name": "Caribbean Delight",
        "sailing_date": "2026-06-06",
        "reason": "New availability from factory"
      }
    ]
  }
  ```
  The user is presented with a pre-populated revision dialogue to approve with a single click.

#### 3. Anomaly & Demand Distortion Explainer
- **Problem**: When a distributor reports zero sales, a naive statistical algorithm assumes low demand. However, historical notes often indicate *"LOW SALES DUE TO LOW STOCK QTY"* or store closures due to hurricanes.
- **AI Solution**: Azure OpenAI correlates sales dips with stock-out days and coordinator notes, generating executive alerts:
  > *"Warning: Cheeze Stiks 120x40g shows a 45% drop in apparent sales for St. Vincent, but stock on hand was 0 for 4 out of 5 selling days. True underlying demand remains strong (~75 ctns/wk). Replenishment recommendation has preserved normal run-rate."*

### 7.3 Production Implementation Details
- **SDK**: `Azure.AI.OpenAI` (latest v2.x client).
- **Authentication**: Managed Identity (Azure AD token-based, zero hardcoded API keys).
- **Model Deployment**: `gpt-4o` for complex email parsing; `gpt-4o-mini` for high-speed tabular schema extraction.
- **Deterministic Output**: `temperature = 0.0` with `response_format = ChatResponseFormat.CreateJsonSchemaFormat(...)` to guarantee strict JSON schema compliance.
- **Resilience**: Integrated with Polly for rate-limit retries (HTTP 429) and circuit-breaker patterns.

```csharp
// Example: Strongly Typed Azure OpenAI Ingestion Service
public class AzureOpenAiExtractorService : IExcelStructureExtractor
{
    private readonly OpenAIClient _aiClient;
    private readonly ILogger<AzureOpenAiExtractorService> _logger;

    public AzureOpenAiExtractorService(OpenAIClient aiClient, ILogger<AzureOpenAiExtractorService> logger)
    {
        _aiClient = aiClient;
        _logger = logger;
    }

    public async Task<NormalizedSheetMappingDto> ExtractSchemaAsync(string rawHeaderSampleJson, CancellationToken ct)
    {
        var chatOptions = new ChatCompletionsOptions("gpt-4o-mini", new[]
        {
            new ChatRequestSystemMessage("You are an expert data engineer. Extract column mappings strictly as JSON."),
            new ChatRequestUserMessage($"Analyze headers and map to canonical schema: {rawHeaderSampleJson}")
        })
        {
            Temperature = 0.0f,
            ResponseFormat = ChatResponseFormat.CreateJsonSchemaFormat(
                name: "ExcelMappingSchema",
                jsonSchema: BinaryData.FromString(NormalizedSheetMappingDto.JsonSchema),
                strictSchema: true
            )
        };

        var response = await _aiClient.GetChatCompletionsAsync(chatOptions, ct);
        var jsonContent = response.Value.Choices[0].Message.Content;
        return JsonSerializer.Deserialize<NormalizedSheetMappingDto>(jsonContent)!;
    }
}
```

---

## 8. Multi-Company ERP Integration Approach

### 8.1 The Multi-Company, Multi-ERP Landscape
Bermudez Group operates a federated ERP landscape across its business units:
- **Dynamics 365 Finance & Operations (Cloud)**: Bermudez Biscuit Company (`BBC`), Holiday Snacks Limited (`HSL`).
- **Dynamics AX 2012 R3 (On-Premises)**: West India Biscuit Company (`WIBISCO`), legacy group instances.

The integration architecture implements the **Adapter Pattern** via a common domain contract `IErpAdapter`.

```mermaid
flowchart LR
    OutboxWorker["Transactional Outbox Worker"]
    Gateway["IErpIntegrationGateway"]
    D365Adapter["Dynamics 365 F&O Adapter"]
    AXAdapter["Dynamics AX 2012 Adapter"]
    
    D365[(D365 F&O Cloud
OData v4 REST API)]
    AX[(Dynamics AX 2012
AIF SOAP / Staging DB)]

    OutboxWorker --> Gateway
    Gateway -->|Company = BBC, HSL| D365Adapter
    Gateway -->|Company = WIBISCO| AXAdapter
    D365Adapter -->|HTTPS / OAuth2| D365
    AXAdapter -->|SOAP / Azure Hybrid Connection| AX
```

### 8.2 Dynamics 365 Finance & Operations Integration
- **Protocol**: OData v4 REST API via standard D365 Data Entities.
- **Authentication**: Azure Entra ID OAuth 2.0 (Client Credentials Grant with secret stored in Azure Key Vault).
- **Target Entities**:
  - `SalesOrderHeadersV2`: Order header, CustomerAccount (`distributor.account_number`), `dataAreaId` (`bbc`, `hsl`), `DeliveryTerms` (`CIF`/`FOB`), `ConfirmedShippingDate`.
  - `SalesOrderLinesV2`: Line items, `ItemNumber` (`sku_code`), `OrderedSalesQuantity` (`agreed_qty`), `SalesUnit` (`ctn`), `UnitPrice`.
- **Performance Optimization**: Uses OData `$batch` requests to create the order header and all line items within a single HTTP request, eliminating partial order creation failures.

### 8.3 Dynamics AX 2012 Integration
- **Approach**: Dual-mode capability:
  1. **Mode A (AIF Web Services)**: Invokes the standard Application Integration Framework (AIF) `SalesSalesOrderService.create` endpoint over WCF / SOAP via Azure Hybrid Connection.
  2. **Mode B (High-Speed Direct Staging Tables)**: Writes directly to an on-premises AX staging table (`BERMUDEZ_STAGING_SALES_ORDERS` and `BERMUDEZ_STAGING_SALES_LINES`) using an on-premises data gateway or Azure Hybrid Connection. An automated AX batch job processes staging records and invokes standard AX business logic (`AxSalesTable` / `AxSalesLine`).

### 8.4 The Transactional Outbox Pattern
To prevent distributed transaction failures, network timeouts, or ERP downtime from corrupting the planning workflow, the system uses the **Transactional Outbox Pattern**:
1. When an order is confirmed, the domain event is serialized and written to the `erp_outbox_messages` table within the same MySQL database transaction that updates the order status.
2. A dedicated background worker (`OutboxProcessorBackgroundService`) polls for pending messages.
3. The worker executes with exponential backoff and jitter using Polly.
4. Once acknowledged by the ERP, the message status is updated to `SUCCEEDED` and the returned ERP Order ID (e.g. `HS1335`) is recorded on the `confirmed_sales_orders` record.

### 8.5 Post-Fulfillment Synchronization & Inbound Change Tracking
A scheduled background worker (`ErpFulfillmentSyncWorker`) synchronizes order status back to the platform:
- Polls for sales orders where `status = 'SENT_TO_ERP'` or `'SYNCED_WITH_ERP'`.
- Compares invoiced carton quantities in ERP against `confirmed_order_lines.agreed_carton_qty`.
- Updates `shipped_qty` in `market_planning_lines`.
- If an item was short-shipped, cancelled in ERP, or substituted, the system creates an `order_change_logs` entry with change type `ERP_SYNC_DISCREPANCY` and notifies the export coordinator.

---

## 9. Suggested Project Structure

The project structure adheres strictly to Clean Architecture / Domain-Driven Design principles, organized as an enterprise Visual Studio solution targeting **.NET 8 LTS**.

```
Bermudez.ExportPlanning.sln
|
+---src/
|   +---Bermudez.ExportPlanning.Domain/                     # Pure Business Entities & Rules (No external dependencies)
|   |   +---Common/
|   |   |   +---BaseEntity.cs
|   |   |   +---BaseAggregateRoot.cs
|   |   |   +---IDomainEvent.cs
|   |   |   +---ValueObject.cs
|   |   +---Entities/
|   |   |   +---OperatingCompany.cs
|   |   |   +---Market.cs
|   |   |   +---Distributor.cs
|   |   |   +---Product.cs
|   |   |   +---VesselSailing.cs
|   |   |   +---PlanningCycle.cs
|   |   |   +---MarketPlanningRecord.cs
|   |   |   +---MarketPlanningLine.cs
|   |   |   +---RollingHorizonProjection.cs
|   |   |   +---ConfirmedSalesOrder.cs
|   |   |   +---ConfirmedOrderLine.cs
|   |   |   +---OrderChangeLog.cs
|   |   +---Enums/
|   |   |   +---ErpType.cs
|   |   |   +---CycleStatus.cs
|   |   |   +---PlanningStatus.cs
|   |   |   +---OrderStatus.cs
|   |   |   +---RevisionReason.cs
|   |   |   +---ChangeType.cs
|   |   +---Events/
|   |   |   +---OrderConfirmedDomainEvent.cs
|   |   |   +---OrderRolledDomainEvent.cs
|   |   |   +---CutoffLockedDomainEvent.cs
|   |   +---Services/
|   |   |   +---DeterministicReplenishmentEngine.cs
|   |   |   +---FourQuantityLifecycleService.cs
|   |   +---Exceptions/
|   |       +---DomainValidationException.cs
|   |       +---CutoffViolationException.cs
|   |
|   +---Bermudez.ExportPlanning.Application/                 # Application Use Cases & Orchestration
|   |   +---Common/
|   |   |   +---Interfaces/
|   |   |   |   +---IApplicationDbContext.cs
|   |   |   |   +---IBlobStorageService.cs
|   |   |   |   +---IAzureOpenAiService.cs
|   |   |   |   +---IErpIntegrationGateway.cs
|   |   |   |   +---ICompanyContextAccessor.cs
|   |   |   +---Behaviors/
|   |   |       +---ValidationBehavior.cs
|   |   |       +---LoggingBehavior.cs
|   |   +---Features/
|   |   |   +---PlanningCycles/
|   |   |   |   +---Commands/
|   |   |   |   |   +---CreatePlanningCycleCommand.cs
|   |   |   |   |   +---ClosePlanningCycleCommand.cs
|   |   |   |   +---Queries/
|   |   |   |       +---GetActivePlanningCycleQuery.cs
|   |   |   +---MarketPlanning/
|   |   |   |   +---Commands/
|   |   |   |   |   +---UploadDistributorSheetCommand.cs
|   |   |   |   |   +---UpdateAgreedQuantityCommand.cs
|   |   |   |   |   +---RollOrderToSailingCommand.cs
|   |   |   |   |   +---OverrideCutoffCommand.cs
|   |   |   |   +---Queries/
|   |   |   |       +---GetMarketPlanningSheetQuery.cs
|   |   |   |       +---GetRollingHorizonQuery.cs
|   |   |   +---Orders/
|   |   |       +---Commands/
|   |   |       |   +---ConfirmSalesOrderCommand.cs
|   |   |       +---Queries/
|   |   |           +---GetConfirmedOrdersSummaryQuery.cs
|   |   |           +---ExportControlledWorkbookQuery.cs
|   |   +---BackgroundJobs/
|   |       +---DeadlineEnforcementJob.cs
|   |       +---CutoffLockJob.cs
|   |       +---OutboxProcessorJob.cs
|   |       +---ErpStatusSyncJob.cs
|   |
|   +---Bermudez.ExportPlanning.Infrastructure/              # External Concerns (DB, ERP, AI, Storage)
|   |   +---Persistence/
|   |   |   +---ApplicationDbContext.cs
|   |   |   +---Configurations/                             # EF Core Entity Configurations
|   |   |   |   +---OperatingCompanyConfiguration.cs
|   |   |   |   +---MarketPlanningRecordConfiguration.cs
|   |   |   |   +---ConfirmedSalesOrderConfiguration.cs
|   |   |   +---Migrations/
|   |   +---Storage/
|   |   |   +---AzureBlobStorageService.cs
|   |   +---AI/
|   |   |   +---AzureOpenAiExtractorService.cs
|   |   |   +---AzureOpenAiSummaryService.cs
|   |   +---ErpAdapters/
|   |   |   +---ErpIntegrationGateway.cs
|   |   |   +---Dynamics365FandOAdapter.cs
|   |   |   +---DynamicsAx2012Adapter.cs
|   |   +---Identity/
|   |   |   +---CompanyContextAccessor.cs
|   |   +---Excel/
|   |       +---ClosedXmlWorkbookGenerator.cs
|   |
|   +---Bermudez.ExportPlanning.ContainerModule/             # Optional Separable Module (Class Library)
|   |   +---Contracts/
|   |   |   +---IContainerOptimizationService.cs
|   |   |   +---ContainerLoadPlanDto.cs
|   |   +---Domain/
|   |   |   +---ContainerSpecification.cs                   # 20FT, 40FT, 40HC dimensions & limits
|   |   |   +---ContainerLoadEngine.cs                      # 3D bin packing / heuristic algorithms
|   |   +---Services/
|   |       +---ContainerOptimizationService.cs
|   |
|   +---Bermudez.ExportPlanning.Web/                         # ASP.NET Core MVC Application
|       +---Controllers/
|       |   +---HomeController.cs
|       |   +---PlanningCycleController.cs
|       |   +---MarketSheetController.cs
|       |   +---OrderConfirmationController.cs
|       |   +---ContainerPlanningController.cs
|       |   +---AdminController.cs
|       +---Views/
|       |   +---MarketSheet/
|       |   |   +---Index.cshtml
|       |   |   +---_PlanningGridPartial.cshtml             # Reactive HTMX table
|       |   |   +---_RollingHorizonPartial.cshtml
|       |   |   +---_ChangeHistoryModalPartial.cshtml
|       |   +---OrderConfirmation/
|       |   |   +---Index.cshtml
|       |   |   +---Review.cshtml
|       |   +---ContainerPlanning/
|       |       +---Index.cshtml
|       +---Hubs/
|       |   +---PlanningNotificationHub.cs                   # SignalR Real-Time Broadcaster
|       +---Models/                                          # ViewModels
|       +---wwwroot/
|       +---Program.cs
|       +---appsettings.json
|
+---tests/
    +---Bermudez.ExportPlanning.UnitTests/
    |   +---Domain/
    |   |   +---DeterministicReplenishmentEngineTests.cs
    |   |   +---FourQuantityLifecycleTests.cs
    |   +---Application/
    |       +---UploadDistributorSheetCommandTests.cs
    +---Bermudez.ExportPlanning.IntegrationTests/
    |   +---Persistence/
    |   |   +---MySqlDatabaseFixture.cs
    |   +---Erp/
    |       +---Dynamics365MockAdapterTests.cs
    +---Bermudez.ExportPlanning.ArchitectureTests/
        +---CleanArchitectureRuleTests.cs                    # Enforces NetArchTest layer dependencies
```

---

## 10. Separable Container Utilization Module

The **Container Utilization Module** is designed as a loosely coupled, separable class library (`Bermudez.ExportPlanning.ContainerModule`).

### 10.1 Why Separable?
1. **Phased Rollout**: Bermudez leadership decided that automating the 6-week planning cycle and ERP integration is the immediate priority (Phase 1). Advanced container packing is an operational enhancement (Phase 3).
2. **Independent Lifecycle**: Packing algorithms can be enhanced, upgraded to 3D geometric packing, or swapped for third-party optimization services without recompiling or destabilizing core planning.

### 10.2 Architectural Contract
The core application communicates with the module exclusively through an interface:

```csharp
public interface IContainerOptimizationService
{
    Task<ContainerOptimizationResultDto> OptimizeLoadPlanAsync(
        IEnumerable<ConfirmedOrderLineDto> orderLines, 
        ContainerConstraintOptions options, 
        CancellationToken ct);
}
```

If the module is not licensed or disabled in `appsettings.json` (`"Features:EnableContainerOptimization": false`), the platform registers a `NullContainerOptimizationService` and hides container planning UI tabs.

### 10.3 Container Dimensions & Specifications

| Container Type | Internal Volume ($m^3$) | Max Gross Cargo Weight ($kg$) | Primary Use Case in Bermudez |
| :--- | :--- | :--- | :--- |
| **20ft Dry** | $33.2	ext{ m}^3$ ($1,172	ext{ cu ft}$) | $21,770	ext{ kg}$ ($47,900	ext{ lbs}$) | Heavy biscuits (Crix Tins), short-run markets |
| **40ft Dry** | $67.7	ext{ m}^3$ ($2,390	ext{ cu ft}$) | $26,500	ext{ kg}$ ($58,400	ext{ lbs}$) | Standard full-market Caribbean shipments |
| **40ft High Cube (40HC)** | $76.3	ext{ m}^3$ ($2,694	ext{ cu ft}$) | $26,400	ext{ kg}$ ($58,200	ext{ lbs}$) | Bulky, light snacks (Holiday Cheeze Stiks, Soldanza) |

### 10.4 Cross-Company Consolidation Logic (BBC + HSL)
- Bermudez Biscuit Company products are dense and heavy (high weight per cubic foot).
- Holiday Snacks products are light and voluminous (high cubic foot per kilogram).
- When operating separately, BBC containers hit weight limits with empty space, while HSL containers fill volume with underutilized payload.
- The Container Engine combines both orders into a single 40HC container:
  - Packs heavy BBC biscuit cartons on the floor layer.
  - Tops off with lightweight HSL snack cartons up to the ceiling.
  - Achieves $>94\%$ volumetric utilization and $>88\%$ weight payload utilization, significantly reducing group freight costs.

---

## 11. Phased Implementation Roadmap

```mermaid
gantt
    title Bermudez Export Planning Platform Roadmap
    dateFormat  YYYY-MM-DD
    section Phase 1: Pilot & POC
    Requirements & Data Validation      :p1_1, 2026-12-01, 2w
    Core Ingestion & 6-Week Engine     :p1_2, after p1_1, 3w
    St. Vincent Pilot & Review UI       :p1_3, after p1_2, 3w
    section Phase 2: MVP & ERP
    Entra ID SSO & Multi-Tenant Setup   :p2_1, after p1_3, 2w
    Automated D365 & AX Outbox Sync    :p2_2, after p2_1, 4w
    All Caribbean Markets Rollout       :p2_3, after p2_2, 4w
    section Phase 3: Full Enterprise
    Container Utilization Module        :p3_1, after p2_3, 4w
    Azure OpenAI Advanced Assistants    :p3_2, after p3_1, 3w
    Local Route Sales Extension         :p3_3, after p3_2, 5w
```

### Phase 1: Pilot & Proof of Concept (Weeks 1 - 8)
- **Goal**: Validate calculation formulas and automate the St. Vincent market with Bermudez Biscuit Company (BBC) and Holiday Snacks Limited (HSL).
- **Deliverables**:
  - ASP.NET Core MVC application foundation with MySQL 8.0 schema.
  - Distributor Excel ingestion pipeline with Azure Blob archival.
  - Deterministic 6-week rolling horizon replenishment calculator.
  - Interactive web planning sheet (HTMX-based) with 4-quantity tracking.
  - Export of controlled, signed Confirmed Order Excel workbooks.
  - Structured ERP-ready export payload (file-based handoff).

### Phase 2: Minimum Viable Product (MVP) & Automated ERP Integration (Weeks 9 - 18)
- **Goal**: Expand to all Caribbean export markets and automate live ERP order creation.
- **Deliverables**:
  - Full Microsoft Entra ID authentication and role-based access control.
  - Multi-market expansion: Guyana, Antigua, St. Kitts, Suriname, Jamaica, Curacao, North America.
  - Automated ERP Outbox integration:
    - Dynamics 365 F&O OData v4 direct sales order posting.
    - Dynamics AX 2012 staging table integration.
  - Automated 3-day cutoff enforcement and weekly deadline scheduler (Quartz.NET).
  - Inbound ERP status and discrepancy sync worker.

### Phase 3: Full Platform & Advanced Capabilities (Weeks 19 - 28)
- **Goal**: Group-wide optimization, container consolidation, and platform expansion.
- **Deliverables**:
  - Pluggable Container Utilization Module with 3D packing and multi-company consolidation (BBC + HSL).
  - Azure OpenAI natural language email parsing and conversational order adjustment assistant.
  - Direct integration with ocean shipping line schedule APIs (Tropical Shipping, CMA CGM).
  - Foundation expansion for Project 2 (Local Route Sales Forecasting & Reporting for Kiss Baking / CIS Companion).

---

## 12. Architectural Decision Records (ADRs)

### ADR-001: Deterministic C# Calculation Engine vs AI-Generated Order Quantities
- **Status**: Approved
- **Context**: Large Language Models can generate replenishment recommendations, but they are non-deterministic, prone to hallucination, and cannot be audited for regulatory compliance.
- **Decision**: All inventory run-rates, days of cover, safety stock, and recommended quantities must be computed by a deterministic C# calculation engine. Azure OpenAI is restricted to semantic schema normalization, email extraction, and narrative explanations.
- **Consequences**: Complete mathematical dependability, instant computation, zero hallucination risk, and full audit compliance.

### ADR-002: MySQL 8.0 with Pomelo EF Core vs Azure SQL
- **Status**: Approved (per User Technical Mandate)
- **Context**: The client mandate specifies MySQL as the persistence layer.
- **Decision**: Use MySQL 8.0+ running on Azure Database for MySQL (Flexible Server) using InnoDB, utf8mb4 encoding, and the `Pomelo.EntityFrameworkCore.MySql` provider.
- **Consequences**: Adheres strictly to the technology stack requirement while providing ACID transactions, JSON column indexing, and sub-millisecond relational queries.

### ADR-003: ASP.NET Core MVC with Razor + HTMX vs Single Page Application (React/Angular)
- **Status**: Approved
- **Context**: Export coordinators require an Excel-like, highly responsive data grid. Building a heavyweight React/Angular SPA introduces substantial build overhead, state synchronization friction, and dual-model maintenance.
- **Decision**: Build the presentation tier using ASP.NET Core MVC with Razor Views, augmented by **HTMX** for reactive partial rendering and **Alpine.js** for lightweight client state.
- **Consequences**: Drastically lower frontend complexity, zero Node.js build pipelines, native C# model validation reuse, and fast spreadsheet-like inline editing with real-time server validation.

### ADR-004: Transactional Outbox Pattern for Multi-ERP Order Creation
- **Status**: Approved
- **Context**: Creating sales orders directly in Dynamics 365 or AX 2012 within an HTTP web request introduces latency, vulnerability to network drops, and distributed transaction failures.
- **Decision**: Implement the Transactional Outbox Pattern. Confirmed orders are saved to MySQL and an integration event is written to `erp_outbox_messages` in a single ACID transaction. A dedicated background worker asynchronously dispatches payloads to the respective ERP with Polly retries.
- **Consequences**: Guarantees at-least-once delivery, insulates web users from ERP latency, and provides a centralized audit log of all ERP transmissions.

### ADR-005: Four-Quantity Immutability and Granular Change Classification
- **Status**: Approved
- **Context**: Traditional ERP systems capture only the final invoiced quantity. When items are substituted or out of stock, true customer demand is lost.
- **Decision**: Persist four distinct quantities at line level: `OriginalRequestedQty`, `RecommendedQty`, `AgreedQty`, and `ShippedQty`. Every modification to `AgreedQty` must record an explicit reason code and audit log.
- **Consequences**: Preserves unconstrained market demand signals for future statistical forecasting, maintains transparent commercial history, and eliminates disputes over modified quantities.

### ADR-006: Hard vs Soft 3-Day Sailing Cutoff with Cryptographic Audit Trail
- **Status**: Approved
- **Context**: Ocean shipping lines require container packing and port delivery 72 hours prior to vessel departure. Late changes cause missed sailings or high detention costs.
- **Decision**: Enforce an automated hard lock on all orders 72 hours before vessel sailing. Modifications post-cutoff require authenticated Export Manager override with mandatory justification. All finalized orders generate a tamper-evident Excel document with an embedded SHA-256 hash.
- **Consequences**: Disciplines the export workflow, eliminates unauthorized last-minute modifications, and provides an undeniable audit trail for dispute resolution.

### ADR-007: Modular Monolith with Separable Container Planning Assembly
- **Status**: Approved
- **Context**: Container optimization is a Phase 3 requirement and should not complicate initial planning deployment.
- **Decision**: Package the Container Module as a separate class library (`Bermudez.ExportPlanning.ContainerModule`) implementing a clean interface contract (`IContainerOptimizationService`).
- **Consequences**: Zero dependency from the core application to container algorithms, enabling independent testing, phased deployment, and optional licensing.

---

### Conclusion & Next Steps for Engineering
This architectural blueprint provides a comprehensive, production-ready design tailored to Bermudez Group's operational realities. Development teams can immediately commence:
1. Provisioning the Azure Database for MySQL Flexible Server and executing the schema DDL in Section 4.
2. Initializing the ASP.NET Core solution following the Clean Architecture project structure in Section 9.
3. Implementing the core Domain Entities and the Deterministic Replenishment Engine verified against the St. Vincent pilot data.


