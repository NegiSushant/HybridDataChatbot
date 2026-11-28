# Bermudez Group — AI-Assisted Sales & Export Planning Platform
## Solution Architecture

**Version:** 1.0
**Date:** 28 November 2026
**Customer:** Bermudez Group (Trinidad & Tobago)
**Vendor:** UnifyCloud
**Target Stack:** ASP.NET Core MVC · SQL Server · Azure OpenAI

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Design Principles](#2-problem-statement--design-principles)
3. [Solution Overview](#3-solution-overview)
4. [Logical Architecture](#4-logical-architecture)
5. [Technology Stack & Justification](#5-technology-stack--justification)
6. [Data Architecture — SQL Server Schema](#6-data-architecture--sql-server-schema)
7. [Phase 1 — Export Projection & Confirmed Orders](#7-phase-1--export-projection--confirmed-orders)
8. [Phase 2 — Local Market Sales Planning](#8-phase-2--local-market-sales-planning)
9. [Phase 3 — Container Material & Load Calculation](#9-phase-3--container-material--load-calculation)
10. [AI Layer — Azure OpenAI Integration](#10-ai-layer--azure-openai-integration)
11. [Integration Architecture](#11-integration-architecture)
12. [Application Architecture (ASP.NET Core MVC)](#12-application-architecture-aspnet-core-mvc)
13. [Security, Identity & Compliance](#13-security-identity--compliance)
14. [Non-Functional Requirements](#14-non-functional-requirements)
15. [Deployment & Environments](#15-deployment--environments)
16. [Observability & Operations](#16-observability--operations)
17. [Testing Strategy](#17-testing-strategy)
18. [Delivery Roadmap](#18-delivery-roadmap)
19. [Risks & Mitigations](#19-risks--mitigations)
20. [Appendices](#20-appendices)

---

## 1. Executive Summary

Bermudez Group manufactures biscuits and snacks in Trinidad and exports them to small Caribbean
islands. Because every market is an island reachable only by sea, replenishment is **discrete,
lumpy, and expensive**: a fixed number of containers sail on fixed weekly schedules, and the
planner must decide — weeks in advance — how many cartons of each SKU go into which container.

Today this decision is made by one person in a large Excel workbook. The workbook encodes four
years of judgement, but that judgement is **not testable, not explainable, not auditable, and not
transferable**. The reasoning behind each decision lives in email threads pasted into a single
spreadsheet cell.

This document specifies a **three-phase, AI-assisted planning platform** that:

- **Ingests** distributor stock reports, market plans, and confirmed orders from heterogeneous
  Excel sources into a governed SQL Server database.
- **Computes** all planning arithmetic deterministically (days of stock, proposed quantities,
  container fill) so every number is reproducible and defensible.
- **Assists** with bounded AI only where the input is genuinely messy — parsing, mapping,
  exception summarisation, explanation, and email drafting.
- **Captures** the decision itself — who proposed what, on what basis, what was counter-proposed,
  and why it was finally agreed — as first-class structured data.
- **Integrates** with Dynamics AX/D365, CIS Companion, SharePoint/OneDrive, and email.

The central architectural principle:

> **Deterministic where the answer must be defensible. Probabilistic where the input is messy.
> Human where the consequence is real.**

---

## 2. Problem Statement & Design Principles

### 2.1 The physical reality that drives the design

| Constraint | Architectural Consequence |
|---|---|
| Island markets, sea freight only | Ordering is discrete and lumpy — model it as *shipments*, not continuous demand |
| Fixed weekly sailing schedules | The planning calendar is a first-class entity, not a date column |
| 5–16 day transit, varies by line and market | Transit time is **data**, per company × market × shipping line |
| Container = 20ft/40ft, fixed cost | Container fill % is a KPI; under-fill is direct cash loss |
| Biscuit shelf life | Over-ordering is not "safe" — it is waste |
| Hurricane season Jun–Nov | Stock policy is **seasonal**, not constant |
| Carnival / Christmas / school terms | Calendar events must be modelled explicitly |
| Production & raw-material constraints | The plan can be vetoed downstream — model the veto |

### 2.2 The three-file pipeline (the core domain flow)

```mermaid
flowchart LR
    A["STOCK &amp; SALES<br/>weekly distributor report<br/>opening / receipts / sales /<br/>closing / variance / damage"] --> B["MARKET SHEET<br/>6-week rolling plan<br/>history + forward projection<br/>TO CONFIRM / PROJECTION"]
    B --> C["CONFIRMED ORDERS<br/>weekly sheets<br/>product, qty, container,<br/>sailing, production, port load"]
    C --> D["Production &amp;<br/>Raw Material<br/>Planning"]
    C --> E["Shipping<br/>Booking"]
    B -.->|"negotiation loop"| F["DECISION LOG<br/>audit trail"]
    F -.-> B
```

These are **not three reports**. They are three states of the same object — a *shipment plan* —
moving through a lifecycle:

| State | Source | Meaning |
|---|---|---|
| **Observed** | Stock & Sales | What actually happened |
| **Proposed** | Market Sheet | What we think should happen (`TO CONFIRM` / `PROJECTION`) |
| **Committed** | Confirmed Orders | What will happen; production is now locked |

The transition *Proposed → Committed* is **not automatic**. It is a human negotiation loop that
currently lives in email. **Capturing that loop as structured data is the highest-value outcome of
this project.**

### 2.3 Design principles

| # | Principle | Rationale |
|---|---|---|
| P1 | **Deterministic core** | Every quantity must be reproducible from inputs + rules. No LLM computes an order quantity. |
| P2 | **AI at the edges only** | AI parses, maps, summarises, explains, drafts. It never decides. |
| P3 | **Human approval mandatory** | No order reaches production without an explicit human approval event. |
| P4 | **Rules as data, not code** | Transit times, stock policies, container rules, calendar events live in tables, editable without deployment. |
| P5 | **Capture the decision, not just the number** | Every proposed quantity carries its rationale, constraints hit, and counter-proposals. |
| P6 | **Idempotent ingestion** | Re-uploading the same file must not duplicate data. |
| P7 | **Full lineage** | Every stored number traces back to a source file, sheet, cell range, and ingestion run. |
| P8 | **Substitution honesty** | Original request and shipped quantity are stored separately so demand history is never corrupted. |
| P9 | **Adapter per source** | Five companies × N markets = many layouts. One adapter per layout, not one parser for all. |
| P10 | **Explainability over accuracy** | A simple explainable calculation beats a black-box model that cannot be defended to the factory. |

### 2.4 Explicitly out of scope

- Creating another six-week market sheet (the existing one is the reference, not the target)
- Direct posting into AX/D365
- Live CIS Companion API integration (Phase 2 is read-only unless an API is confirmed)
- Advanced ML forecasting (calendar effects dominate; per-market data is too thin)
- 3D bin-packing optimisation
- Multi-tenant SaaS

---

## 3. Solution Overview

### 3.1 Capability map

```mermaid
flowchart TB
    subgraph L1["Layer 1 — Ingestion"]
        I1["Excel/CSV upload"]
        I2["SharePoint/OneDrive watcher"]
        I3["Email attachment intake"]
        I4["Manual entry forms"]
        I5["D365 / AX extract"]
        I6["CIS Companion extract"]
    end
    subgraph L2["Layer 2 — Normalisation"]
        N1["Format detection"]
        N2["Layout adapters"]
        N3["AI-assisted column mapping"]
        N4["Product/SKU resolution"]
        N5["Validation &amp; quarantine"]
    end
    subgraph L3["Layer 3 — Domain Core (deterministic)"]
        D1["Stock position engine"]
        D2["Days-of-stock engine"]
        D3["Policy engine"]
        D4["Proposal engine"]
        D5["Container fill engine"]
        D6["Calendar engine"]
    end
    subgraph L4["Layer 4 — AI Assistance"]
        A1["Exception summariser"]
        A2["Change explainer"]
        A3["Email drafter"]
        A4["Anomaly detector"]
        A5["Decision-log extractor"]
    end
    subgraph L5["Layer 5 — Workflow"]
        W1["Review &amp; approve"]
        W2["Distributor confirmation"]
        W3["Production validation"]
        W4["Substitution handling"]
        W5["Audit trail"]
    end
    subgraph L6["Layer 6 — Output"]
        O1["Confirmed Orders"]
        O2["Container load plan"]
        O3["Local sales plan"]
        O4["Reports &amp; dashboards"]
    end
    L1 --> L2 --> L3 --> L4 --> L5 --> L6
    L3 --> L5
    L4 --> L5
```

### 3.2 End-to-end flow (one planning cycle)

```mermaid
sequenceDiagram
    autonumber
    participant D as Distributor
    participant SP as SharePoint
    participant ING as Ingestion Service
    participant AI as Azure OpenAI
    participant DB as SQL Server
    participant ENG as Planning Engine
    participant PL as Planner (MVC UI)
    participant PR as Production
    participant OUT as Confirmed Orders

    D->>SP: Uploads weekly Stock & Sales
    SP->>ING: File-created event
    ING->>ING: Detect format, select adapter
    ING->>AI: Map ambiguous columns/headers
    AI-->>ING: Mapping suggestions + confidence
    ING->>DB: Stage raw rows (lineage kept)
    ING->>DB: Validate, resolve SKUs, promote to facts
    ING->>DB: Quarantine failures + report

    ENG->>DB: Read stock position + history
    ENG->>DB: Read policy, transit, calendar rules
    ENG->>ENG: Compute days-of-stock per SKU per week
    ENG->>ENG: Compute proposed quantities
    ENG->>ENG: Compute container fill %
    ENG->>DB: Persist proposal (status = TO CONFIRM)
    ENG->>AI: Summarise exceptions &amp; changes
    AI-->>ENG: Narrative summary
    ENG->>PL: Notify: plan ready for review

    PL->>PL: Review, adjust, annotate rationale
    PL->>DB: Persist decision (who/what/why)
    PL->>D: Send confirmation request (AI-drafted)
    D-->>PL: Confirms / counter-proposes
    PL->>DB: Record counter-proposal + resolution
    PL->>PR: Submit for production validation
    PR-->>PL: Accept / veto (RM constraint)
    PL->>DB: Record veto + reason
    PL->>OUT: Approve → generate Confirmed Orders
    OUT->>DB: Persist committed plan
    OUT->>SP: Publish workbook + notify
```

---

## 4. Logical Architecture

### 4.1 Layered view

```mermaid
flowchart TB
    subgraph PRES["Presentation — ASP.NET Core MVC"]
        P1["Planner Workbench"]
        P2["Ingestion Console"]
        P3["Approval Queue"]
        P4["Container Planner"]
        P5["Local Sales Planner"]
        P6["Admin &amp; Rules"]
        P7["Audit &amp; Reports"]
    end
    subgraph APP["Application — Services &amp; Orchestration"]
        S1["Ingestion Orchestrator"]
        S2["Planning Service"]
        S3["Workflow Service"]
        S4["AI Orchestration Service"]
        S5["Integration Service"]
        S6["Notification Service"]
    end
    subgraph DOM["Domain — Pure Business Logic"]
        DM1["StockPosition"]
        DM2["DaysOfStock"]
        DM3["PolicyResolver"]
        DM4["ProposalCalculator"]
        DM5["ContainerPacker"]
        DM6["CalendarResolver"]
        DM7["DecisionRecorder"]
    end
    subgraph INF["Infrastructure"]
        IF1["EF Core / SQL Server"]
        IF2["Azure OpenAI Client"]
        IF3["Graph API (SharePoint/Email)"]
        IF4["D365 / AX Connector"]
        IF5["CIS Companion Connector"]
        IF6["Blob Storage"]
        IF7["Background Jobs"]
    end
    PRES --> APP --> DOM
    APP --> INF
    DOM --> INF
```

### 4.2 Component responsibilities

| Component | Responsibility | Determinism |
|---|---|---|
| **Ingestion Orchestrator** | Detect file type, select adapter, drive staging → validation → promotion | Deterministic |
| **Layout Adapters** | Per-source parsing of known layouts | Deterministic |
| **AI Mapping Assistant** | Suggest column/header mappings for unknown or drifted layouts | Probabilistic |
| **SKU Resolver** | Map free-text product names to canonical SKU codes | Hybrid (rules first, AI fallback) |
| **Stock Position Engine** | Build opening/receipts/sales/closing/variance per SKU per week | Deterministic |
| **Days-of-Stock Engine** | Compute days of cover at each future week boundary | Deterministic |
| **Policy Engine** | Resolve target stock days by company × market × season × SKU class | Deterministic |
| **Proposal Engine** | Compute proposed quantity to hit policy target | Deterministic |
| **Container Fill Engine** | Compute cubic volume, fill %, weight, overflow | Deterministic |
| **Calendar Engine** | Resolve sailing dates, ETAs, holidays, Carnival, hurricane season | Deterministic |
| **AI Orchestration Service** | Prompt construction, grounding, guardrails, caching, cost control | Probabilistic |
| **Workflow Service** | State machine for proposal → confirm → validate → commit | Deterministic |
| **Decision Recorder** | Persist rationale, counter-proposals, vetoes, substitutions | Deterministic |
| **Integration Service** | Outbound to D365, CIS, SharePoint, email | Deterministic |

---

## 5. Technology Stack & Justification

### 5.1 Core stack

| Layer | Technology | Version | Why |
|---|---|---|---|
| Web framework | ASP.NET Core MVC | .NET 8 (LTS) | Requested; mature, server-rendered, good for data-dense grids |
| Language | C# | 12 | Requested |
| Database | SQL Server | 2019+ / Azure SQL | Requested; strong relational modelling, temporal tables, JSON support |
| ORM | EF Core | 8 | Productivity; raw SQL escape hatch for heavy analytics |
| AI | Azure OpenAI | GPT-4o / GPT-4o-mini | Requested; enterprise data boundary, no public training |
| Auth | Microsoft Entra ID | — | SSO with existing Microsoft 365 estate |
| File storage | Azure Blob Storage + SharePoint | — | Immutable source archive + user-facing collaboration |
| Background work | Azure Functions (isolated) or Hangfire | — | Ingestion, scheduled planning runs, notifications |
| Reporting | ClosedXML / OpenXML SDK | — | Generate Excel outputs matching existing formats |
| Excel reading | ExcelDataReader + ClosedXML | — | Handles both `.xls` and `.xlsx` |
| Charts | Chart.js / ECharts | — | Days-of-stock trend, container fill visualisation |
| Logging | Serilog → Application Insights | — | Structured logs, correlation IDs |
| Testing | xUnit + FluentAssertions + Testcontainers | — | Deterministic engine must be unit-tested hard |

### 5.2 Why MVC (not Blazor/SPA)

- The workload is **data-dense grids with heavy server-side computation** — MVC + server-rendered
  Razor with progressive enhancement fits better than a SPA.
- The user base is small (a handful of planners) — no need for a rich client.
- Faster to build, easier to hand over, simpler to secure.
- Excel-like editing achieved with a JS grid (AG Grid / Handsontable) layered on Razor pages.

### 5.3 Why SQL Server (not Fabric/Databricks)

- The data volume is **small** (~230 weeks × ~40 SKUs × 5 companies ≈ 46k fact rows per market).
- The workload is **transactional + relational**, not big-data analytics.
- SQL Server gives temporal tables, JSON columns, full-text search, and window functions — all
  needed here.
- Fabric remains an option for later analytics; the operational store should stay relational.

---

## 6. Data Architecture — SQL Server Schema

### 6.1 Schema organisation

| Schema | Purpose |
|---|---|
| `ref` | Reference/master data — companies, markets, SKUs, shipping lines, calendars |
| `rule` | Business rules — transit, stock policy, container rules, exceptions taxonomy |
| `stage` | Raw ingested rows, exactly as read from source |
| `fact` | Normalised business facts — stock, sales, proposals, orders |
| `wf` | Workflow — proposals, decisions, approvals, substitutions |
| `ai` | AI interaction records — prompts, responses, confidence, cost |
| `audit` | Lineage, change history, ingestion runs |

### 6.2 Reference data

```sql
-- ============================================================
-- ref schema — master data
-- ============================================================

CREATE TABLE ref.Company (
    CompanyId        INT IDENTITY PRIMARY KEY,
    CompanyCode      VARCHAR(20)  NOT NULL UNIQUE,   -- BBC, HSL, WIB, SOLDANZA, KISS
    CompanyName      NVARCHAR(120) NOT NULL,
    CountryCode      CHAR(2)      NOT NULL,          -- TT, CR, ...
    ErpSystem        VARCHAR(20)  NULL,              -- AX, D365, NONE
    IsActive         BIT          NOT NULL DEFAULT 1,
    CreatedUtc       DATETIME2(3) NOT NULL DEFAULT SYSUTCDATETIME()
);

CREATE TABLE ref.Market (
    MarketId         INT IDENTITY PRIMARY KEY,
    MarketCode       VARCHAR(20)  NOT NULL UNIQUE,   -- STVINCENT, GRENADA, ...
    MarketName       NVARCHAR(120) NOT NULL,
    CountryCode      CHAR(2)      NOT NULL,
    IsIsland         BIT          NOT NULL DEFAULT 1,
    Population       INT          NULL,
    IsActive         BIT          NOT NULL DEFAULT 1
);

CREATE TABLE ref.Sku (
    SkuId            INT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    SkuCode          VARCHAR(30)   NOT NULL,         -- FG10101
    SkuName          NVARCHAR(200) NOT NULL,
    PackDescription  NVARCHAR(120) NULL,             -- 120 x 40g
    CubicFeetPerCarton DECIMAL(10,6) NULL,           -- 1.65
    WeightKgPerCarton  DECIMAL(10,4) NULL,
    ShelfLifeDays    INT           NULL,
    IsCrix           BIT           NOT NULL DEFAULT 0,
    IsActive         BIT           NOT NULL DEFAULT 1,
    CONSTRAINT UQ_Sku_Company_Code UNIQUE (CompanyId, SkuCode)
);

CREATE TABLE ref.SkuAlias (
    SkuAliasId       INT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    AliasText        NVARCHAR(200) NOT NULL,
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    MatchMethod      VARCHAR(20)   NOT NULL,         -- EXACT, FUZZY, AI, MANUAL
    Confidence       DECIMAL(5,4)  NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

CREATE TABLE ref.ShippingLine (
    ShippingLineId   INT IDENTITY PRIMARY KEY,
    LineCode         VARCHAR(20)  NOT NULL UNIQUE,   -- CMA, TROPICAL, CROWLEY, GEEST
    LineName         NVARCHAR(120) NOT NULL,
    SailDayOfWeek    TINYINT       NULL,             -- 2 = Tuesday, 4 = Thursday
    Notes            NVARCHAR(400) NULL
);

CREATE TABLE ref.ContainerType (
    ContainerTypeId  INT IDENTITY PRIMARY KEY,
    TypeCode         VARCHAR(10)  NOT NULL UNIQUE,   -- 20FT, 40FT
    UsableCubicFeet  DECIMAL(10,2) NOT NULL,         -- 48 for HSL racks
    MaxPayloadKg     DECIMAL(10,2) NULL,
    Notes            NVARCHAR(400) NULL
);

CREATE TABLE ref.CalendarEvent (
    CalendarEventId  INT IDENTITY PRIMARY KEY,
    EventCode        VARCHAR(30)  NOT NULL,
    EventName        NVARCHAR(120) NOT NULL,
    EventType        VARCHAR(20)  NOT NULL,          -- HOLIDAY, CARNIVAL, SEASON, SCHOOL, OTHER
    MarketId         INT           NULL REFERENCES ref.Market(MarketId),
    StartDate        DATE          NOT NULL,
    EndDate          DATE          NOT NULL,
    DemandImpact     VARCHAR(20)   NULL,             -- SPIKE, DIP, NONE
    ImpactFactor     DECIMAL(6,3)  NULL,
    Notes            NVARCHAR(600) NULL
);
```

### 6.3 Business rules as data

```sql
-- ============================================================
-- rule schema — editable without deployment
-- ============================================================

CREATE TABLE rule.TransitTime (
    TransitTimeId    INT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    ShippingLineId   INT           NOT NULL REFERENCES ref.ShippingLine(ShippingLineId),
    TransitDays      INT           NOT NULL,         -- 5, 6, 9, 16
    EffectiveFrom    DATE          NOT NULL,
    EffectiveTo      DATE          NULL,
    Notes            NVARCHAR(400) NULL
);

CREATE TABLE rule.StockPolicy (
    StockPolicyId    INT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NULL REFERENCES ref.Market(MarketId),
    SkuClass         VARCHAR(20)   NULL,             -- CRIX, OTHER_BISCUIT, SNACK, BREAD, ALL
    SeasonCode       VARCHAR(20)   NULL,             -- HURRICANE, CARNIVAL, CHRISTMAS, NORMAL
    TargetDaysMin    DECIMAL(6,2)  NOT NULL,         -- 7
    TargetDaysMax    DECIMAL(6,2)  NOT NULL,         -- 8
    EffectiveFrom    DATE          NOT NULL,
    EffectiveTo      DATE          NULL,
    Notes            NVARCHAR(400) NULL
);

CREATE TABLE rule.ContainerRule (
    ContainerRuleId  INT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NULL REFERENCES ref.Market(MarketId),
    RuleType         VARCHAR(30)   NOT NULL,         -- ALLOWED_TYPE, CONSOLIDATION, MIN_FILL
    RuleValue        NVARCHAR(200) NOT NULL,         -- '40FT_ONLY', 'SHARE_WITH_BBC', '0.85'
    EffectiveFrom    DATE          NOT NULL,
    EffectiveTo      DATE          NULL,
    Notes            NVARCHAR(400) NULL
);

CREATE TABLE rule.ExceptionType (
    ExceptionTypeId  INT IDENTITY PRIMARY KEY,
    ExceptionCode    VARCHAR(30)  NOT NULL UNIQUE,   -- RM_SHORTAGE, PROD_VETO, WEATHER,
                                                     -- HOLIDAY, PROMO, SAMPLE_LOAD,
                                                     -- DELAYED_CARGO, VOLCANO, DEMAND_SHIFT
    ExceptionName    NVARCHAR(120) NOT NULL,
    Category         VARCHAR(30)  NOT NULL,          -- SUPPLY, DEMAND, LOGISTICS, EXTERNAL
    Severity         VARCHAR(10)  NOT NULL,          -- LOW, MEDIUM, HIGH, CRITICAL
    RequiresApproval BIT          NOT NULL DEFAULT 0
);
```

### 6.4 Staging (raw ingestion)

```sql
-- ============================================================
-- stage schema — raw, exactly as read
-- ============================================================

CREATE TABLE stage.IngestionRun (
    IngestionRunId   BIGINT IDENTITY PRIMARY KEY,
    SourceType       VARCHAR(30)   NOT NULL,         -- STOCK_SALES, MARKET_SHEET,
                                                     -- CONFIRMED_ORDERS, CIS_EXPORT, D365_EXTRACT
    CompanyId        INT           NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NULL REFERENCES ref.Market(MarketId),
    FileName         NVARCHAR(400) NOT NULL,
    FileHash         CHAR(64)      NOT NULL,         -- SHA-256 for idempotency
    BlobPath         NVARCHAR(600) NOT NULL,         -- immutable archive location
    FileSizeBytes    BIGINT        NULL,
    PeriodStart      DATE          NULL,
    PeriodEnd        DATE          NULL,
    AdapterUsed      VARCHAR(60)   NULL,
    Status           VARCHAR(20)   NOT NULL,         -- RECEIVED, PARSING, STAGED,
                                                     -- VALIDATED, PROMOTED, FAILED, QUARANTINED
    RowsRead         INT           NULL,
    RowsStaged       INT           NULL,
    RowsPromoted     INT           NULL,
    RowsQuarantined  INT           NULL,
    StartedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CompletedUtc     DATETIME2(3)  NULL,
    ErrorMessage     NVARCHAR(2000) NULL,
    TriggeredBy      NVARCHAR(200) NULL
);

CREATE TABLE stage.RawRow (
    RawRowId         BIGINT IDENTITY PRIMARY KEY,
    IngestionRunId   BIGINT        NOT NULL REFERENCES stage.IngestionRun(IngestionRunId),
    SheetName        NVARCHAR(120) NULL,
    RowNumber        INT           NULL,
    ColumnNumber     INT           NULL,
    CellAddress      VARCHAR(20)   NULL,             -- 'BB12'
    RawValue         NVARCHAR(1000) NULL,
    RawValueType     VARCHAR(20)   NULL,             -- TEXT, NUMBER, DATE, BLANK, ERROR
    IsMerged         BIT           NOT NULL DEFAULT 0,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

CREATE TABLE stage.QuarantineRow (
    QuarantineRowId  BIGINT IDENTITY PRIMARY KEY,
    IngestionRunId   BIGINT        NOT NULL REFERENCES stage.IngestionRun(IngestionRunId),
    SheetName        NVARCHAR(120) NULL,
    RowNumber        INT           NULL,
    ReasonCode       VARCHAR(40)   NOT NULL,         -- UNKNOWN_SKU, BAD_DATE, NEGATIVE_QTY,
                                                     -- MISSING_PERIOD, DUPLICATE, TYPE_MISMATCH
    ReasonDetail     NVARCHAR(1000) NULL,
    RawPayloadJson   NVARCHAR(MAX) NULL,
    ResolvedBy       NVARCHAR(200) NULL,
    ResolvedUtc      DATETIME2(3)  NULL,
    ResolutionNote   NVARCHAR(1000) NULL
);
```

### 6.5 Facts

```sql
-- ============================================================
-- fact schema — normalised business facts
-- ============================================================

-- Weekly stock & sales position per company/market/SKU
CREATE TABLE fact.StockPosition (
    StockPositionId  BIGINT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    WeekEndingDate   DATE          NOT NULL,
    OpeningCartons   DECIMAL(14,3) NULL,
    ReceiptsCartons  DECIMAL(14,3) NULL,
    SalesCartons     DECIMAL(14,3) NULL,
    ClosingCartons   DECIMAL(14,3) NULL,
    PhysicalCartons  DECIMAL(14,3) NULL,
    VarianceCartons  DECIMAL(14,3) NULL,
    DamageCartons    DECIMAL(14,3) NULL,
    ExpiryCartons    DECIMAL(14,3) NULL,
    AvgDailySales    DECIMAL(14,4) NULL,
    StockoutDays     DECIMAL(6,2)  NULL,
    IsBlankNotZero   BIT           NOT NULL DEFAULT 0,
    IngestionRunId   BIGINT        NULL REFERENCES stage.IngestionRun(IngestionRunId),
    SourceSheet      NVARCHAR(120) NULL,
    SourceRow        INT           NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_StockPosition UNIQUE (CompanyId, MarketId, SkuId, WeekEndingDate)
);

-- Sailing schedule (the planning calendar)
CREATE TABLE fact.Sailing (
    SailingId        INT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    ShippingLineId   INT           NOT NULL REFERENCES ref.ShippingLine(ShippingLineId),
    SailDate         DATE          NOT NULL,
    EtaDate          DATE          NOT NULL,
    ContainerTypeId  INT           NULL REFERENCES ref.ContainerType(ContainerTypeId),
    ContainerRef     VARCHAR(30)   NULL,             -- BBC342, HS516
    IsSkipped        BIT           NOT NULL DEFAULT 0,
    SkipReason       NVARCHAR(400) NULL,
    Notes            NVARCHAR(600) NULL,
    CONSTRAINT UQ_Sailing UNIQUE (CompanyId, MarketId, ShippingLineId, SailDate)
);

-- Forward projection line (the Market Sheet equivalent)
CREATE TABLE fact.ProjectionLine (
    ProjectionLineId BIGINT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    SailingId        INT           NULL REFERENCES fact.Sailing(SailingId),
    WeekEndingDate   DATE          NOT NULL,
    ProjectedSales   DECIMAL(14,3) NULL,
    ProjectedStock   DECIMAL(14,3) NULL,
    DaysOfStock      DECIMAL(8,2)  NULL,
    ProposedCartons  DECIMAL(14,3) NULL,
    Status           VARCHAR(20)   NOT NULL,         -- PROJECTION, TO_CONFIRM,
                                                     -- CONFIRMED, CANCELLED, SUBSTITUTED
    BasisNote        NVARCHAR(600) NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

-- Confirmed order line (the Confirmed Orders equivalent)
CREATE TABLE fact.ConfirmedOrderLine (
    ConfirmedOrderLineId BIGINT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    SailingId        INT           NULL REFERENCES fact.Sailing(SailingId),
    OrderRef         VARCHAR(40)   NULL,
    InvoiceRef       VARCHAR(40)   NULL,
    OrderedCartons   DECIMAL(14,3) NOT NULL,
    ShippedCartons   DECIMAL(14,3) NULL,             -- may differ due to substitution
    ProductionDate   DATE          NULL,
    PortLoadDate     DATE          NULL,
    AgeAtSailingDays INT           NULL,
    IsSubstituted    BIT           NOT NULL DEFAULT 0,
    ApprovedBy       NVARCHAR(200) NULL,
    ApprovedUtc      DATETIME2(3)  NULL,
    IngestionRunId   BIGINT        NULL REFERENCES stage.IngestionRun(IngestionRunId)
);

-- Local sales (Phase 2)
CREATE TABLE fact.LocalSalesOrder (
    LocalSalesOrderId BIGINT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    RouteId          INT           NULL,
    DriverId         INT           NULL,
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    OrderDate        DATE          NOT NULL,
    DeliveryDate     DATE          NULL,
    OrderedCartons   DECIMAL(14,3) NOT NULL,         -- as entered by driver
    PlannedCartons   DECIMAL(14,3) NULL,             -- after planner cut
    DeliveredCartons DECIMAL(14,3) NULL,
    ReturnedCartons  DECIMAL(14,3) NULL,
    ReturnValueTtd   DECIMAL(14,2) NULL,
    IsHolidayAdjacent BIT          NOT NULL DEFAULT 0,
    SourceSystem     VARCHAR(30)   NOT NULL DEFAULT 'CIS_COMPANION'
);

CREATE TABLE fact.LocalSalesRoute (
    RouteId          INT IDENTITY PRIMARY KEY,
    RouteCode        VARCHAR(30)  NOT NULL UNIQUE,
    RouteName        NVARCHAR(120) NOT NULL,
    DriverId         INT           NULL,
    DriverName       NVARCHAR(120) NULL,
    OverOrderFactor  DECIMAL(6,3)  NULL,             -- learned bias, e.g. 1.67
    IsActive         BIT           NOT NULL DEFAULT 1
);

-- Container load plan (Phase 3)
CREATE TABLE fact.ContainerLoad (
    ContainerLoadId  BIGINT IDENTITY PRIMARY KEY,
    SailingId        INT           NOT NULL REFERENCES fact.Sailing(SailingId),
    ContainerTypeId  INT           NOT NULL REFERENCES ref.ContainerType(ContainerTypeId),
    ContainerRef     VARCHAR(30)   NULL,
    TotalCubicFeet   DECIMAL(12,3) NULL,
    UsableCubicFeet  DECIMAL(12,3) NULL,
    FillPercent      DECIMAL(6,3)  NULL,
    TotalWeightKg    DECIMAL(12,3) NULL,
    IsConsolidated   BIT           NOT NULL DEFAULT 0,
    ConsolidationNote NVARCHAR(400) NULL,
    Status           VARCHAR(20)   NOT NULL,         -- DRAFT, PROPOSED, APPROVED
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

CREATE TABLE fact.ContainerLoadItem (
    ContainerLoadItemId BIGINT IDENTITY PRIMARY KEY,
    ContainerLoadId  BIGINT        NOT NULL REFERENCES fact.ContainerLoad(ContainerLoadId),
    SkuId            INT           NULL REFERENCES ref.Sku(SkuId),
    ItemDescription  NVARCHAR(200) NULL,             -- for non-SKU cargo
    ItemType         VARCHAR(20)   NOT NULL,         -- PRODUCT, SAMPLE, MARKETING, DOCUMENT
    Cartons          DECIMAL(14,3) NULL,
    CubicFeet        DECIMAL(12,3) NULL,
    WeightKg         DECIMAL(12,3) NULL,
    IsOverflow       BIT           NOT NULL DEFAULT 0
);
```

### 6.6 Workflow & decision capture (the crown jewel)

```sql
-- ============================================================
-- wf schema — the decision lifecycle
-- ============================================================

CREATE TABLE wf.PlanCycle (
    PlanCycleId      INT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    CycleCode        VARCHAR(30)   NOT NULL,         -- '2026-W27-STVINCENT'
    PeriodStart      DATE          NOT NULL,
    PeriodEnd        DATE          NOT NULL,
    Status           VARCHAR(20)   NOT NULL,         -- DRAFT, IN_REVIEW, AWAITING_CONFIRM,
                                                     -- CONFIRMED, LOCKED, CANCELLED
    CreatedBy        NVARCHAR(200) NOT NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    LockedUtc        DATETIME2(3)  NULL,
    CONSTRAINT UQ_PlanCycle UNIQUE (CompanyId, MarketId, CycleCode)
);

-- Every proposed quantity, with its rationale
CREATE TABLE wf.Proposal (
    ProposalId       BIGINT IDENTITY PRIMARY KEY,
    PlanCycleId      INT           NOT NULL REFERENCES wf.PlanCycle(PlanCycleId),
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    SailingId        INT           NULL REFERENCES fact.Sailing(SailingId),
    ProposedCartons  DECIMAL(14,3) NOT NULL,
    SystemCartons    DECIMAL(14,3) NULL,             -- what the engine computed
    FinalCartons     DECIMAL(14,3) NULL,             -- what the human agreed
    DaysOfStockBefore DECIMAL(8,2) NULL,
    DaysOfStockAfter  DECIMAL(8,2) NULL,
    PolicyTargetMin  DECIMAL(6,2)  NULL,
    PolicyTargetMax  DECIMAL(6,2)  NULL,
    RationaleText    NVARCHAR(2000) NULL,            -- human-entered why
    AiSummary        NVARCHAR(2000) NULL,            -- AI-generated context
    Status           VARCHAR(20)   NOT NULL,         -- PROPOSED, ADJUSTED, APPROVED,
                                                     -- REJECTED, SUPERSEDED
    ProposedBy       NVARCHAR(200) NOT NULL,
    ProposedUtc      DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    DecidedBy        NVARCHAR(200) NULL,
    DecidedUtc       DATETIME2(3)  NULL
);

-- Counter-proposals from distributor / production
CREATE TABLE wf.CounterProposal (
    CounterProposalId BIGINT IDENTITY PRIMARY KEY,
    ProposalId       BIGINT        NOT NULL REFERENCES wf.Proposal(ProposalId),
    Party            VARCHAR(20)   NOT NULL,         -- DISTRIBUTOR, PRODUCTION, PLANNER
    PartyName        NVARCHAR(200) NULL,
    CounterCartons   DECIMAL(14,3) NULL,
    ReasonText       NVARCHAR(2000) NULL,
    QuantifiedImpact NVARCHAR(600) NULL,             -- 'stock 9/July 8.6d -> 4.2d'
    Outcome          VARCHAR(20)   NULL,             -- ACCEPTED, REJECTED, COMPROMISED
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

-- Exceptions raised during planning
CREATE TABLE wf.PlanException (
    PlanExceptionId  BIGINT IDENTITY PRIMARY KEY,
    PlanCycleId      INT           NOT NULL REFERENCES wf.PlanCycle(PlanCycleId),
    ExceptionTypeId  INT           NOT NULL REFERENCES rule.ExceptionType(ExceptionTypeId),
    SkuId            INT           NULL REFERENCES ref.Sku(SkuId),
    SailingId        INT           NULL REFERENCES fact.Sailing(SailingId),
    DetectedBy       VARCHAR(20)   NOT NULL,         -- ENGINE, AI, HUMAN
    Severity         VARCHAR(10)   NOT NULL,
    Description      NVARCHAR(2000) NOT NULL,
    ResolutionText   NVARCHAR(2000) NULL,
    ResolvedBy       NVARCHAR(200) NULL,
    ResolvedUtc      DATETIME2(3)  NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

-- Substitutions — keeps demand history honest
CREATE TABLE wf.Substitution (
    SubstitutionId   BIGINT IDENTITY PRIMARY KEY,
    PlanCycleId      INT           NOT NULL REFERENCES wf.PlanCycle(PlanCycleId),
    OriginalSkuId    INT           NOT NULL REFERENCES ref.Sku(SkuId),
    SubstituteSkuId  INT           NOT NULL REFERENCES ref.Sku(SkuId),
    OriginalCartons  DECIMAL(14,3) NOT NULL,
    SubstituteCartons DECIMAL(14,3) NOT NULL,
    ReasonText       NVARCHAR(1000) NULL,
    ApprovedBy       NVARCHAR(200) NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

-- Approval events (immutable)
CREATE TABLE wf.ApprovalEvent (
    ApprovalEventId  BIGINT IDENTITY PRIMARY KEY,
    PlanCycleId      INT           NOT NULL REFERENCES wf.PlanCycle(PlanCycleId),
    Stage            VARCHAR(30)   NOT NULL,         -- PLANNER_REVIEW, DISTRIBUTOR_CONFIRM,
                                                     -- PRODUCTION_VALIDATE, FINAL_APPROVE
    ActorName        NVARCHAR(200) NOT NULL,
    ActorRole        NVARCHAR(60)  NULL,
    Decision         VARCHAR(20)   NOT NULL,         -- APPROVED, REJECTED, RETURNED
    CommentText      NVARCHAR(2000) NULL,
    OccurredUtc      DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

-- The structured decision log (replaces the LOG sheet)
CREATE TABLE wf.DecisionLogEntry (
    DecisionLogEntryId BIGINT IDENTITY PRIMARY KEY,
    PlanCycleId      INT           NULL REFERENCES wf.PlanCycle(PlanCycleId),
    CompanyId        INT           NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NULL REFERENCES ref.Market(MarketId),
    EntryDate        DATE          NOT NULL,
    EntryType        VARCHAR(30)   NOT NULL,         -- ORDER_REVISION, CANCELLATION,
                                                     -- ADDITION, PRODUCTION_VETO,
                                                     -- DEMAND_JUDGEMENT, EXTERNAL_EVENT,
                                                     -- POLICY_CHANGE, NOTE
    Summary          NVARCHAR(600) NOT NULL,
    DetailText       NVARCHAR(MAX) NULL,
    SourceChannel    VARCHAR(20)   NULL,             -- EMAIL, MEETING, PHONE, SYSTEM
    SourceReference  NVARCHAR(400) NULL,             -- email subject / message id
    Participants     NVARCHAR(600) NULL,
    ExtractedByAi    BIT           NOT NULL DEFAULT 0,
    AiConfidence     DECIMAL(5,4)  NULL,
    VerifiedBy       NVARCHAR(200) NULL,
    VerifiedUtc      DATETIME2(3)  NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);
```

### 6.7 AI and audit schemas

```sql
-- ============================================================
-- ai schema — every AI interaction is recorded
-- ============================================================

CREATE TABLE ai.Interaction (
    InteractionId    BIGINT IDENTITY PRIMARY KEY,
    Purpose          VARCHAR(40)   NOT NULL,         -- COLUMN_MAPPING, SKU_RESOLUTION,
                                                     -- EXCEPTION_SUMMARY, CHANGE_EXPLAIN,
                                                     -- EMAIL_DRAFT, LOG_EXTRACTION,
                                                     -- ANOMALY_DETECT
    ModelDeployment  VARCHAR(60)   NOT NULL,
    PromptTokens     INT           NULL,
    CompletionTokens INT           NULL,
    TotalTokens      INT           NULL,
    LatencyMs        INT           NULL,
    CostUsd          DECIMAL(10,6) NULL,
    RequestHash      CHAR(64)      NULL,             -- for caching
    PromptText       NVARCHAR(MAX) NULL,
    ResponseText     NVARCHAR(MAX) NULL,
    Confidence       DECIMAL(5,4)  NULL,
    WasAccepted      BIT           NULL,             -- did a human accept the output?
    RelatedEntity    VARCHAR(40)   NULL,
    RelatedEntityId  BIGINT        NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

CREATE TABLE ai.MappingSuggestion (
    MappingSuggestionId BIGINT IDENTITY PRIMARY KEY,
    IngestionRunId   BIGINT        NOT NULL REFERENCES stage.IngestionRun(IngestionRunId),
    SheetName        NVARCHAR(120) NULL,
    SourceHeader     NVARCHAR(300) NOT NULL,
    SuggestedTarget  NVARCHAR(200) NULL,
    SuggestedType    VARCHAR(30)   NULL,
    Confidence       DECIMAL(5,4)  NULL,
    AcceptedBy       NVARCHAR(200) NULL,
    AcceptedUtc      DATETIME2(3)  NULL,
    InteractionId    BIGINT        NULL REFERENCES ai.Interaction(InteractionId)
);

-- ============================================================
-- audit schema — lineage and change history
-- ============================================================

CREATE TABLE audit.EntityChange (
    EntityChangeId   BIGINT IDENTITY PRIMARY KEY,
    EntityName       VARCHAR(80)   NOT NULL,
    EntityId         BIGINT        NOT NULL,
    ChangeType       VARCHAR(10)   NOT NULL,         -- INSERT, UPDATE, DELETE
    ChangedBy        NVARCHAR(200) NULL,
    ChangedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    OldValuesJson    NVARCHAR(MAX) NULL,
    NewValuesJson    NVARCHAR(MAX) NULL,
    CorrelationId    UNIQUEIDENTIFIER NULL
);

CREATE TABLE audit.DataLineage (
    DataLineageId    BIGINT IDENTITY PRIMARY KEY,
    TargetTable      VARCHAR(80)   NOT NULL,
    TargetId         BIGINT        NOT NULL,
    IngestionRunId   BIGINT        NULL REFERENCES stage.IngestionRun(IngestionRunId),
    SourceFile       NVARCHAR(400) NULL,
    SourceSheet      NVARCHAR(120) NULL,
    SourceCellRange  VARCHAR(60)   NULL,
    TransformNote    NVARCHAR(600) NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);
```

### 6.8 Key indexes

```sql
CREATE INDEX IX_StockPosition_Lookup
    ON fact.StockPosition (CompanyId, MarketId, SkuId, WeekEndingDate DESC)
    INCLUDE (ClosingCartons, SalesCartons, AvgDailySales);

CREATE INDEX IX_ProjectionLine_Cycle
    ON fact.ProjectionLine (CompanyId, MarketId, WeekEndingDate, Status);

CREATE INDEX IX_Sailing_Upcoming
    ON fact.Sailing (MarketId, SailDate)
    WHERE IsSkipped = 0;

CREATE INDEX IX_Proposal_Cycle
    ON wf.Proposal (PlanCycleId, Status);

CREATE INDEX IX_DecisionLog_Search
    ON wf.DecisionLogEntry (CompanyId, MarketId, EntryDate DESC, EntryType);

CREATE INDEX IX_IngestionRun_Hash
    ON stage.IngestionRun (FileHash, SourceType);
```

### 6.9 Entity relationship overview

```mermaid
erDiagram
    Company ||--o{ Sku : "owns"
    Company ||--o{ StockPosition : "reports"
    Market ||--o{ StockPosition : "for"
    Sku ||--o{ StockPosition : "of"
    Company ||--o{ Sailing : "sails"
    Market ||--o{ Sailing : "to"
    ShippingLine ||--o{ Sailing : "operates"
    Sailing ||--o{ ProjectionLine : "contains"
    Sailing ||--o{ ConfirmedOrderLine : "commits"
    Sailing ||--o{ ContainerLoad : "loads"
    ContainerLoad ||--o{ ContainerLoadItem : "holds"
    PlanCycle ||--o{ Proposal : "contains"
    Proposal ||--o{ CounterProposal : "receives"
    PlanCycle ||--o{ PlanException : "raises"
    PlanCycle ||--o{ Substitution : "records"
    PlanCycle ||--o{ ApprovalEvent : "audits"
    PlanCycle ||--o{ DecisionLogEntry : "explains"
    IngestionRun ||--o{ RawRow : "stages"
    IngestionRun ||--o{ QuarantineRow : "quarantines"
    IngestionRun ||--o{ MappingSuggestion : "suggests"
    Interaction ||--o{ MappingSuggestion : "produces"
```

---

## 7. Phase 1 — Export Projection & Confirmed Orders

**Effort:** 400 hours · **Pilot:** Holiday Snacks (HSL) → St. Vincent

### 7.1 Phase 1 scope

| In scope | Out of scope |
|---|---|
| Ingest Stock & Sales (5 company layouts) | Creating a new six-week market sheet format |
| Ingest Market Sheet (history + forward plan) | Direct posting to AX/D365 |
| Ingest Confirmed Orders (`.xls` + `.xlsx`) | Live CIS integration |
| Deterministic days-of-stock engine | ML forecasting |
| Policy-driven proposal engine | 3D bin-packing |
| Decision capture & audit trail | Multi-tenant |
| AI-assisted mapping, summarisation, email drafting | |
| Confirmed Orders generation | |

### 7.2 Phase 1 pipeline

```mermaid
flowchart TB
    subgraph ING["1. INGEST"]
        A1["SharePoint watcher / manual upload"]
        A2["Format detection (.xls / .xlsx)"]
        A3["Adapter selection by company+source"]
        A4["Raw staging with cell-level lineage"]
        A5["AI mapping for drifted layouts"]
        A6["Validation + quarantine"]
        A7["Promote to fact tables"]
    end
    subgraph CALC["2. COMPUTE"]
        B1["Build stock position per SKU/week"]
        B2["Resolve transit + sailing calendar"]
        B3["Compute days-of-stock curve"]
        B4["Resolve policy target (company x market x season)"]
        B5["Compute proposed quantity"]
        B6["Compute container fill %"]
    end
    subgraph REV["3. REVIEW"]
        C1["Planner workbench (grid)"]
        C2["AI exception summary"]
        C3["AI change explanation"]
        C4["Human adjust + rationale"]
    end
    subgraph CONF["4. CONFIRM"]
        D1["AI-drafted confirmation email"]
        D2["Distributor response capture"]
        D3["Counter-proposal recording"]
        D4["Production validation"]
        D5["Substitution handling"]
    end
    subgraph OUT["5. COMMIT"]
        E1["Approval event"]
        E2["Confirmed Orders generation"]
        E3["Excel export matching legacy format"]
        E4["Publish to SharePoint + notify"]
    end
    ING --> CALC --> REV --> CONF --> OUT
```

### 7.3 Ingestion detail

**Source adapters required (Phase 1):**

| Adapter | Source | Format | Notes |
|---|---|---|---|
| `StockSalesAdapter_BBC` | Stock and Sales | `.xlsx` | Tab `BERMUDEZ` |
| `StockSalesAdapter_WIB` | Stock and Sales | `.xlsx` | Tab `WIBISCO` |
| `StockSalesAdapter_HSL` | Stock and Sales | `.xlsx` | Tab `HOLIDAY ` (trailing space!) |
| `StockSalesAdapter_SOLDANZA` | Stock and Sales | `.xlsx` | Tab `SOLDANZA` |
| `StockSalesAdapter_KISS` | Stock and Sales | `.xlsx` | Tab `KISS` |
| `MarketSheetAdapter_BBC` | Market Sheet | `.xlsx` | Tab `BBC` — **inflated used range** |
| `MarketSheetAdapter_HSL` | Market Sheet | `.xlsx` | Tab `HSL` |
| `MarketSheetAdapter_WIB` | Market Sheet | `.xlsx` | Tab `WIB` |
| `MarketSheetAdapter_SOLDANZA` | Market Sheet | `.xlsx` | Tab `SOLDANZA` |
| `MarketSheetAdapter_LOG` | Market Sheet | `.xlsx` | Tab `LOG` — email archive |
| `ConfirmedOrdersAdapter_HSL` | Confirmed Orders | `.xls` | 7 weekly sheets `Sheet0`–`Sheet6` |

**Critical ingestion rules:**

1. **Never trust the used range.** The BBC sheet reports `A1:OX1048551`. Adapters must scan for
   the last row containing data in the *key columns only*, with a hard cap (e.g. 5,000 rows) and a
   warning if exceeded.
2. **Blank ≠ zero.** `IsBlankNotZero` flag preserves the distinction.
3. **Merged cells** must be unmerged and forward-filled before parsing.
4. **Header text is not the period key.** Periods are derived from the date row, not the label.
5. **Idempotency by file hash.** Re-uploading the same file is a no-op unless forced.
6. **`.xls` requires a different reader** (ExcelDataReader with `ExcelDataReader.DataSet`).
7. **One column = one shipment.** In Confirmed Orders, country repeats across columns; the
   shipment/container is the unit, not the country.

### 7.4 The days-of-stock engine (deterministic core)

```
For each (company, market, sku):
    stock[0] = latest known closing stock
    For each future week w in the 6-week horizon:
        sales[w]      = projected weekly sales
        arrivals[w]   = sum of confirmed/proposed cartons arriving in week w
        stock[w]      = stock[w-1] + arrivals[w] - sales[w]
        daysOfStock[w]= stock[w] / (sales[w] / 7)
```

**Projected weekly sales** is resolved by a documented, ordered rule set:

| Priority | Basis | When used |
|---|---|---|
| 1 | `Avg.` of last N weeks (N configurable, default 4) | Default |
| 2 | `Wkly.` seasonal average for same calendar week | When ≥2 years of history exist |
| 3 | Calendar-adjusted average | When a `CalendarEvent` overlaps the week |
| 4 | Manual override | Planner explicitly sets it |

**Policy target** is resolved from `rule.StockPolicy` by matching:
`CompanyId` + `MarketId` (or NULL = all) + `SkuClass` + `SeasonCode` (derived from the week's date).

**Proposed quantity:**

```
targetStock   = policyTargetDays * (weeklySales / 7)
gap           = targetStock - stock[w]
proposed[w]   = max(0, round(gap to carton))
```

Then **container rounding**: the proposal is adjusted so the total fits the container type
(20ft/40ft) and respects `rule.ContainerRule` (e.g. HSL = 40ft only).

### 7.5 The planner workbench

A server-rendered Razor page hosting an Excel-like grid:

| Column group | Content |
|---|---|
| Identity | SKU code, product name, pack |
| History | Last 8 weeks sales, current stock |
| Projection | Week-by-week projected sales, stock, days-of-stock |
| Proposal | System-proposed cartons, editable |
| Policy | Target min/max days, variance from target |
| Container | Assigned sailing, container type, fill contribution |
| Status | `PROJECTION` / `TO_CONFIRM` / `CONFIRMED` |
| Rationale | Free-text why (required if human overrides system) |

**Guardrails in the UI:**
- Overriding a system proposal **requires** a rationale (enforced server-side).
- Days-of-stock below policy minimum is highlighted red.
- Container fill below threshold is highlighted amber.
- Any SKU with a substitution is visually flagged.

### 7.6 Confirmed Orders generation

Output must **match the legacy format** so downstream consumers (production, shipping) are
unaffected:

- One sheet per week (`Sheet0`–`Sheet6`), week headings matching the sailing week
- Columns: product code, product name, quantity, country, container size, shipping line,
  order ref, invoice ref, sailing date, production date, port load date, age at sailing
- Generated via ClosedXML from `fact.ConfirmedOrderLine`
- Published to SharePoint with a timestamped filename
- Original legacy file retained for comparison during parallel run

### 7.7 Phase 1 acceptance criteria

| # | Criterion |
|---|---|
| AC1.1 | All 5 Stock & Sales tabs ingest without manual intervention |
| AC1.2 | Market Sheet history (2022→present) loads completely and correctly |
| AC1.3 | Confirmed Orders `.xls` ingests all 7 weekly sheets |
| AC1.4 | Days-of-stock computed by the system matches the legacy sheet within ±0.1 days for 95% of SKU-weeks |
| AC1.5 | Every stored number traces to a source file, sheet, and cell |
| AC1.6 | Re-uploading an identical file creates no duplicates |
| AC1.7 | Generated Confirmed Orders workbook is byte-comparable in structure to the legacy file |
| AC1.8 | Every human override has a recorded rationale |
| AC1.9 | Full audit trail: who proposed, who approved, when, why |
| AC1.10 | AI never computes a quantity — verified by code review and test |

---

## 8. Phase 2 — Local Market Sales Planning

**Effort:** 160 hours

### 8.1 Why Phase 2 is a different problem

| Export (Phase 1) | Local (Phase 2) |
|---|---|
| Discrete, weekly, container-based | Continuous, daily, route-based |
| Planned weeks ahead | Ordered same-day / next-day |
| Distributor-entered | Driver-entered |
| Few large shipments | Many small deliveries |
| Shelf-life tolerant | Bread is daily and perishable |
| Calendar: sailing schedule | Calendar: driver working days |

### 8.2 Phase 2 pipeline

```mermaid
flowchart TB
    subgraph SRC["Sources"]
        S1["CIS Companion export<br/>(orders, deliveries, returns)"]
        S2["Route &amp; driver master"]
        S3["Holiday calendar"]
        S4["Historical returns"]
    end
    subgraph CALC["Deterministic"]
        C1["Driver bias factor per route/SKU"]
        C2["Holiday-adjusted demand"]
        C3["Planned quantity = ordered / bias"]
        C4["Pre-holiday stock build"]
        C5["Bread daily plan"]
    end
    subgraph AI["AI Assistance"]
        A1["Anomaly detection<br/>(unusual order patterns)"]
        A2["Return reason clustering"]
        A3["Route summary narrative"]
    end
    subgraph OUT["Outputs"]
        O1["Daily route plan"]
        O2["Pre-holiday load sheet"]
        O3["Bias dashboard"]
        O4["Returns analysis"]
    end
    SRC --> CALC --> OUT
    CALC --> AI --> OUT
```

### 8.3 Driver bias calibration

The core Phase 2 algorithm:

```
For each (route, sku, trailing window of N deliveries):
    biasFactor = sum(orderedCartons) / sum(deliveredCartons)

plannedCartons = orderedCartons / biasFactor
```

- `biasFactor` is stored on `fact.LocalSalesRoute.OverOrderFactor` and refreshed weekly.
- A **shrinkage estimator** (e.g. James–Stein) is applied when sample size is small, so a route
  with 3 deliveries doesn't get an extreme factor.
- The planner sees both the raw order and the corrected plan, and can override.

### 8.4 Holiday handling

```
If a public holiday falls within the delivery window:
    driversDoNotWork = true
    preHolidayBuild  = demand(holidayDay) + demand(dayAfter)
    plannedCartons  += preHolidayBuild
    If sku.IsBread:
        apply shelfLifeConstraint(preHolidayBuild)
```

`fact.LocalSalesOrder.IsHolidayAdjacent` flags affected orders for reporting.

### 8.5 Returns analysis

Returns are a **signal**, not just a cost:

| Signal | Interpretation | Action |
|---|---|---|
| High return on a route | Driver over-ordering beyond bias | Increase bias factor |
| High return on a SKU | Demand misread or quality issue | Flag for review |
| High return value | Cash leakage | Dashboard + threshold alert |

AI clusters free-text return reasons into categories for trend analysis.

### 8.6 Phase 2 acceptance criteria

| # | Criterion |
|---|---|
| AC2.1 | CIS Companion data ingests (file export or API, whichever is available) |
| AC2.2 | Driver bias factor computed per route and refreshed weekly |
| AC2.3 | Planned quantity reduces over-ordering measurably vs. raw orders |
| AC2.4 | Holiday-adjacent orders are automatically flagged and adjusted |
| AC2.5 | Bread planning respects shelf-life constraints |
| AC2.6 | Returns are captured with reason and value |
| AC2.7 | No writeback to CIS Companion unless an API is confirmed |

---

## 9. Phase 3 — Container Material & Load Calculation

**Effort:** 180 hours

### 9.1 The problem

The current cubic-foot calculation *"hasn't been working too well"* because it ignores:

- Weight limits (payload may bind before volume)
- Stackability differences between cartons
- Non-product cargo (bill books, polos, t-shirts, sample cases)
- Cross-company consolidation (HSL + BBC sharing a container)
- Rack structures (`RACKS = 48 cb` for HSL)

### 9.2 Phase 3 pipeline

```mermaid
flowchart TB
    subgraph IN["Inputs"]
        I1["Approved order lines"]
        I2["SKU cubic feet + weight"]
        I3["Container type capacity"]
        I4["Non-product cargo list"]
        I5["Consolidation rules"]
    end
    subgraph CALC["Deterministic Engine"]
        C1["Volume rollup per SKU"]
        C2["Weight rollup per SKU"]
        C3["Fill % = volume / usable"]
        C4["Weight % = weight / payload"]
        C5["Binding constraint = max(fill%, weight%)"]
        C6["Overflow detection"]
        C7["Consolidation merge"]
    end
    subgraph AI["AI Assistance"]
        A1["Explain why items didn't fit"]
        A2["Suggest rebalance options"]
        A3["Summarise load plan"]
    end
    subgraph OUT["Outputs"]
        O1["Container load plan"]
        O2["Fill % dashboard"]
        O3["Overflow / short-ship report"]
        O4["Consolidation proposal"]
    end
    IN --> CALC --> OUT
    CALC --> AI --> OUT
```

### 9.3 Calculation

```
For each container:
    volumeCf  = Σ (item.Cartons × sku.CubicFeetPerCarton)
    weightKg  = Σ (item.Cartons × sku.WeightKgPerCarton)
    fillPct   = volumeCf / containerType.UsableCubicFeet
    weightPct = weightKg / containerType.MaxPayloadKg
    binding   = max(fillPct, weightPct)

    If binding > 1.0:
        mark overflow items (lowest priority first)
        raise PlanException(CONTAINER_OVERFLOW)
```

**Priority order for overflow resolution** (configurable):
1. Non-product cargo (samples, marketing) — moved or dropped first
2. Lowest days-of-stock impact SKUs
3. Highest cubic-feet-per-carton SKUs
4. Manual planner choice

### 9.4 Consolidation

When `rule.ContainerRule` allows `SHARE_WITH_BBC`:

```
merged = merge(HSL.items, BBC.items)
recompute fill% and weight%
If merged.binding <= 1.0:
    propose consolidated container
Else:
    propose split containers + explain
```

### 9.5 Phase 3 acceptance criteria

| # | Criterion |
|---|---|
| AC3.1 | Cubic volume computed per SKU from master data, not from spreadsheet formulas |
| AC3.2 | Weight constraint evaluated alongside volume |
| AC3.3 | Non-product cargo included in fill calculation |
| AC3.4 | Fill % visible per container with binding constraint identified |
| AC3.5 | Overflow items explicitly listed with reason |
| AC3.6 | Consolidation proposal generated when rules permit |
| AC3.7 | Calculation reproducible and unit-tested |

---

## 10. AI Layer — Azure OpenAI Integration

### 10.1 The boundary (non-negotiable)

```mermaid
flowchart LR
    subgraph DET["DETERMINISTIC — no AI"]
        D1["Days of stock"]
        D2["Proposed quantity"]
        D3["Container fill %"]
        D4["Policy resolution"]
        D5["Calendar resolution"]
        D6["Approval state machine"]
    end
    subgraph PROB["PROBABILISTIC — AI allowed"]
        P1["Column/header mapping"]
        P2["SKU name resolution"]
        P3["Exception summarisation"]
        P4["Change explanation"]
        P5["Email drafting"]
        P6["Decision-log extraction"]
        P7["Anomaly detection"]
    end
    DET -.->|"AI may explain, never compute"| PROB
```

**Hard rule:** No AI output is ever written directly to `fact.ConfirmedOrderLine`,
`fact.ProjectionLine`, or `wf.Proposal.ProposedCartons`. AI output is always advisory and always
passes through a human or a deterministic validator.

### 10.2 AI use cases

| # | Use case | Model | Input | Output | Human gate |
|---|---|---|---|---|---|
| AI-1 | **Column mapping** | GPT-4o-mini | Sheet headers + sample rows | Suggested target columns + confidence | Planner accepts/rejects |
| AI-2 | **SKU resolution** | GPT-4o-mini | Free-text product name + SKU catalogue | Candidate SKU codes + confidence | Auto-accept ≥0.95, else review |
| AI-3 | **Exception summary** | GPT-4o | Plan cycle exceptions + context | Narrative summary | Planner reads |
| AI-4 | **Change explanation** | GPT-4o | Diff of two plan versions | "Why this changed" narrative | Planner reads |
| AI-5 | **Email drafting** | GPT-4o | Proposal + policy + history | Draft confirmation email | Planner edits & sends |
| AI-6 | **Decision-log extraction** | GPT-4o | Email thread text | Structured `DecisionLogEntry` rows | Planner verifies |
| AI-7 | **Anomaly detection** | GPT-4o-mini | Stock/sales series | Flagged anomalies + reason | Planner reviews |

### 10.3 Grounding strategy

Every AI call is **grounded** with retrieved facts — never asked to recall:

```
System: You are a planning assistant for Bermudez Group.
        You must ONLY use the data provided below.
        You must NEVER calculate or invent a quantity.
        If the data is insufficient, say so.

Context (retrieved deterministically):
  - Company: Holiday Snacks (HSL)
  - Market: St. Vincent
  - Policy: keep 7-8 days stock (normal), 12 days on Crix (hurricane season)
  - Transit: Tropical = 6 days via St Croix
  - Current week: 2026-W27
  - Exceptions this cycle: [list]
  - Changes vs last cycle: [diff]

Task: Summarise the exceptions and explain what changed and why.
```

### 10.4 Guardrails

| Guardrail | Implementation |
|---|---|
| **No numeric authority** | Prompts forbid calculation; outputs validated to contain no new numbers not in context |
| **PII/secret scrubbing** | Pre-flight regex + allow-list before any prompt is sent |
| **Prompt injection defence** | Source file content is treated as untrusted data, never as instructions |
| **Cost control** | Per-cycle token budget; caching by request hash; mini model for simple tasks |
| **Rate limiting** | Token-bucket per user and per service |
| **Fallback** | If AI is unavailable, the deterministic path still works; AI features degrade gracefully |
| **Audit** | Every interaction stored in `ai.Interaction` with prompt, response, cost, acceptance |
| **Data residency** | Azure OpenAI in the same region as the app; no public model training |

### 10.5 AI orchestration service

```csharp
public interface IAiOrchestrator
{
    Task<MappingSuggestion[]> SuggestMappingsAsync(IngestionContext ctx, CancellationToken ct);
    Task<SkuMatch[]> ResolveSkusAsync(string[] rawNames, int companyId, CancellationToken ct);
    Task<string> SummariseExceptionsAsync(PlanCycleContext ctx, CancellationToken ct);
    Task<string> ExplainChangesAsync(PlanDiff diff, CancellationToken ct);
    Task<string> DraftConfirmationEmailAsync(ProposalBundle bundle, CancellationToken ct);
    Task<DecisionLogEntry[]> ExtractDecisionsAsync(string emailThread, CancellationToken ct);
    Task<Anomaly[]> DetectAnomaliesAsync(StockSeries series, CancellationToken ct);
}
```

Each method:
1. Builds a grounded prompt from deterministic context
2. Calls Azure OpenAI with retry + circuit breaker
3. Validates the response against a schema
4. Records the interaction in `ai.Interaction`
5. Returns a result that **cannot** be persisted as a business fact without human action

---

## 11. Integration Architecture

### 11.1 Integration map

```mermaid
flowchart TB
    subgraph EXT["External Systems"]
        E1["Dynamics AX / D365"]
        E2["CIS Companion"]
        E3["SharePoint / OneDrive"]
        E4["Exchange Online (email)"]
        E5["Azure Blob Storage"]
    end
    subgraph INT["Integration Layer"]
        I1["D365 Connector<br/>(OData / Dual-write / Batch)"]
        I2["CIS Connector<br/>(file export / API)"]
        I3["Graph API Client<br/>(files, mail, sites)"]
        I4["Blob Client<br/>(immutable archive)"]
        I5["Outbox / Inbox tables"]
        I6["Retry + circuit breaker"]
    end
    subgraph APP["Platform"]
        A1["Ingestion Orchestrator"]
        A2["Planning Service"]
        A3["Notification Service"]
    end
    E1 <--> I1
    E2 <--> I2
    E3 <--> I3
    E4 <--> I3
    E5 <--> I4
    I1 & I2 & I3 & I4 --> I5 --> I6 --> A1 & A2 & A3
```

### 11.2 Integration 1 — SharePoint / OneDrive (primary file channel)

**Why:** The business already works in Excel on SharePoint. Do not fight it — meet them there.

| Aspect | Design |
|---|---|
| **Inbound** | Graph API subscription on a document library; file-created webhook triggers ingestion |
| **Outbound** | Generated workbooks written back to a dated folder |
| **Auth** | App registration with `Sites.ReadWrite.All`, `Files.ReadWrite.All` (application permissions) |
| **Idempotency** | File hash + `stage.IngestionRun` uniqueness |
| **Fallback** | Manual upload page in the MVC app if webhooks fail |
| **Archive** | Every ingested file copied to Blob with immutable retention |

**Folder convention:**

```
/Planning/
  /Inbound/
    /StockAndSales/{Company}/{yyyy-MM-dd}_{filename}.xlsx
    /MarketSheet/{Market}/{yyyy-MM-dd}_{filename}.xlsx
    /ConfirmedOrders/{Company}/{yyyy-MM-dd}_{filename}.xls
    /CIS/{yyyy-MM-dd}_{filename}.csv
  /Outbound/
    /ConfirmedOrders/{Company}/{yyyy-MM-dd}_ConfirmedOrders.xlsx
    /ContainerPlans/{yyyy-MM-dd}_LoadPlan.xlsx
  /Archive/
```

### 11.3 Integration 2 — Dynamics AX / D365

**Context:** Kiss is already on D365. Holiday Snacks and Bermudez Biscuit are migrating within the
financial year (Sept–Aug). This is a **moving target**.

| Aspect | Design |
|---|---|
| **Direction** | Mostly **inbound** (read master data + shipments); outbound is **out of scope** |
| **Master data** | Products, customers, units of measure, warehouses |
| **Transactional** | Shipment confirmations, invoice references |
| **Protocol** | OData v4 (D365 F&O) or Batch Data API; AX 2012 uses AIF/custom service |
| **Abstraction** | `IErpConnector` with `D365Connector` and `AxConnector` implementations |
| **Migration safety** | Connector selected per company via `ref.Company.ErpSystem`; switching is config, not code |
| **Sync mode** | Scheduled pull (nightly) + on-demand refresh; no real-time dependency |
| **Reconciliation** | Daily job compares ERP shipment quantities vs. `fact.ConfirmedOrderLine.ShippedCartons` and raises discrepancies |

**Critical design decision:** Because the ERP migration is in flight, the platform must **not**
depend on ERP availability for planning. ERP is a *source of truth for master data and actual
shipments*, not a runtime dependency. All planning runs off the platform's own tables.

### 11.4 Integration 3 — CIS Companion (local sales)

**Context:** CIS Companion (formerly Office Companion) by CIS Group. Route-based sales/order
capture. **Not an ERP.** API availability is unconfirmed.

| Scenario | Design |
|---|---|
| **API available** | `ICisConnector` with REST client; scheduled pull of orders, deliveries, returns |
| **API unavailable** | Scheduled CSV/Excel export dropped into SharePoint `/Inbound/CIS/`; ingested by adapter |
| **Writeback** | **Not implemented** unless an API is confirmed and the business requests it |
| **Fallback** | Manual entry forms in the MVC app for routes not covered |

The connector is designed behind an interface so the transport can change without touching the
domain.

### 11.5 Integration 4 — Email (Exchange Online)

Email is not a side channel here — it is **the negotiation channel**. It must be integrated.

| Aspect | Design |
|---|---|
| **Inbound** | Graph API mailbox subscription on a shared planning mailbox |
| **Purpose** | Capture distributor confirmations, counter-proposals, production vetoes |
| **Processing** | AI extracts structured `DecisionLogEntry` + `CounterProposal` rows |
| **Human gate** | Extracted entries are `VerifiedBy = NULL` until a planner confirms |
| **Outbound** | AI-drafted confirmation emails sent via Graph `sendMail` after planner approval |
| **Threading** | `InternetMessageId` + `ConversationId` stored for traceability |
| **Retention** | Full thread archived to Blob; only structured extracts stored in SQL |

### 11.6 Integration 5 — Azure Blob Storage

| Purpose | Design |
|---|---|
| Immutable source archive | Every ingested file, write-once, 7-year retention |
| Large payload offload | Raw row dumps for very large sheets |
| Export staging | Generated workbooks before publishing to SharePoint |
| AI prompt/response archive | Full text of AI interactions beyond SQL column limits |

### 11.7 Integration reliability patterns

| Pattern | Application |
|---|---|
| **Transactional outbox** | Outbound messages written to `int.Outbox` in the same transaction as the business change |
| **Idempotent consumers** | Every inbound message carries a natural key; duplicates are no-ops |
| **Retry with backoff** | Polly policies: 3 retries, exponential, jitter |
| **Circuit breaker** | Per external system; opens after N failures, half-opens after cooldown |
| **Dead letter** | Failed messages to `int.DeadLetter` with full context for manual replay |
| **Correlation IDs** | `CorrelationId` propagated across all layers and logged |
| **Reconciliation jobs** | Daily comparison of platform vs. ERP vs. CIS to detect drift |

### 11.8 Integration tables

```sql
CREATE SCHEMA int;

CREATE TABLE int.Outbox (
    OutboxId         BIGINT IDENTITY PRIMARY KEY,
    MessageType      VARCHAR(60)   NOT NULL,
    TargetSystem     VARCHAR(30)   NOT NULL,         -- D365, CIS, GRAPH, BLOB
    PayloadJson      NVARCHAR(MAX) NOT NULL,
    CorrelationId    UNIQUEIDENTIFIER NOT NULL,
    Status           VARCHAR(20)   NOT NULL,         -- PENDING, SENT, FAILED
    Attempts         INT           NOT NULL DEFAULT 0,
    LastError        NVARCHAR(2000) NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    SentUtc          DATETIME2(3)  NULL
);

CREATE TABLE int.Inbox (
    InboxId          BIGINT IDENTITY PRIMARY KEY,
    SourceSystem     VARCHAR(30)   NOT NULL,
    ExternalId       NVARCHAR(200) NOT NULL,
    MessageType      VARCHAR(60)   NOT NULL,
    PayloadJson      NVARCHAR(MAX) NOT NULL,
    ReceivedUtc      DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    ProcessedUtc     DATETIME2(3)  NULL,
    Status           VARCHAR(20)   NOT NULL,         -- RECEIVED, PROCESSED, FAILED
    CONSTRAINT UQ_Inbox UNIQUE (SourceSystem, ExternalId, MessageType)
);

CREATE TABLE int.DeadLetter (
    DeadLetterId     BIGINT IDENTITY PRIMARY KEY,
    SourceTable      VARCHAR(60)   NOT NULL,
    SourceId         BIGINT        NOT NULL,
    Reason           NVARCHAR(2000) NOT NULL,
    PayloadJson      NVARCHAR(MAX) NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    ReplayedUtc      DATETIME2(3)  NULL
);

CREATE TABLE int.SyncCheckpoint (
    SyncCheckpointId INT IDENTITY PRIMARY KEY,
    TargetSystem     VARCHAR(30)   NOT NULL,
    EntityName       VARCHAR(60)   NOT NULL,
    LastSyncUtc      DATETIME2(3)  NULL,
    LastCursor       NVARCHAR(200) NULL,
    CONSTRAINT UQ_SyncCheckpoint UNIQUE (TargetSystem, EntityName)
);
```

---

## 12. Application Architecture (ASP.NET Core MVC)

### 12.1 Solution structure

```
Bermudez.Planning.sln
├── src/
│   ├── Bermudez.Planning.Web/                 # ASP.NET Core MVC
│   │   ├── Controllers/
│   │   ├── Views/
│   │   ├── ViewModels/
│   │   ├── wwwroot/
│   │   └── Program.cs
│   ├── Bermudez.Planning.Application/         # Use cases, orchestration
│   │   ├── Ingestion/
│   │   ├── Planning/
│   │   ├── Workflow/
│   │   ├── Ai/
│   │   └── Integration/
│   ├── Bermudez.Planning.Domain/              # Pure business logic, no dependencies
│   │   ├── Stock/
│   │   ├── Projection/
│   │   ├── Policy/
│   │   ├── Container/
│   │   ├── Calendar/
│   │   └── Decisions/
│   ├── Bermudez.Planning.Infrastructure/      # EF Core, external clients
│   │   ├── Persistence/
│   │   ├── Excel/
│   │   ├── Ai/
│   │   ├── Graph/
│   │   ├── Erp/
│   │   └── Cis/
│   └── Bermudez.Planning.Jobs/                # Background workers
│       ├── IngestionWorker/
│       ├── PlanningScheduler/
│       └── ReconciliationWorker/
├── tests/
│   ├── Bermudez.Planning.Domain.Tests/        # Heavy unit tests on the engine
│   ├── Bermudez.Planning.Application.Tests/
│   ├── Bermudez.Planning.Integration.Tests/   # Testcontainers + SQL Server
│   └── Bermudez.Planning.Architecture.Tests/  # Enforce layering
└── docs/
    └── architecture.md
```

### 12.2 Layering rules (enforced by architecture tests)

| Rule | Enforcement |
|---|---|
| `Domain` has **no** dependencies on other projects | Architecture test |
| `Domain` has **no** EF Core, no HTTP, no AI SDK | Architecture test |
| `Application` depends only on `Domain` abstractions | Architecture test |
| `Infrastructure` implements `Domain`/`Application` interfaces | Architecture test |
| `Web` depends on `Application`, never on `Infrastructure` directly | Architecture test |
| No AI call inside `Domain` | Architecture test |

### 12.3 Key interfaces

```csharp
// Domain — pure, deterministic
public interface IDaysOfStockCalculator
{
    DaysOfStockResult Calculate(StockSeries series, SailingCalendar calendar, SalesBasis basis);
}

public interface IPolicyResolver
{
    StockPolicy Resolve(int companyId, int marketId, string skuClass, DateOnly weekEnding);
}

public interface IProposalCalculator
{
    ProposalResult Calculate(DaysOfStockResult stock, StockPolicy policy, ContainerConstraint container);
}

public interface IContainerFillCalculator
{
    ContainerFillResult Calculate(IEnumerable<LoadItem> items, ContainerType type);
}

// Application — orchestration
public interface IIngestionOrchestrator
{
    Task<IngestionResult> IngestAsync(Stream file, IngestionRequest request, CancellationToken ct);
}

public interface IPlanningService
{
    Task<PlanCycle> BuildPlanAsync(int companyId, int marketId, DateOnly periodStart, CancellationToken ct);
}

public interface IWorkflowService
{
    Task<Proposal> AdjustAsync(long proposalId, decimal cartons, string rationale, string actor, CancellationToken ct);
    Task<ApprovalEvent> ApproveAsync(int planCycleId, string stage, string actor, string? comment, CancellationToken ct);
}

// Infrastructure — external
public interface IErpConnector { Task<ErpMasterData> PullMasterDataAsync(int companyId, CancellationToken ct); }
public interface ICisConnector { Task<CisSalesData> PullSalesAsync(DateOnly from, DateOnly to, CancellationToken ct); }
public interface IGraphFileClient { Task<Stream> DownloadAsync(string driveItemId, CancellationToken ct); }
```

### 12.4 MVC controllers

| Controller | Responsibility |
|---|---|
| `DashboardController` | Cycle status, exceptions, KPIs |
| `IngestionController` | Upload, run history, quarantine resolution, mapping review |
| `PlanController` | Planner workbench, grid edit, rationale capture |
| `ApprovalController` | Approval queue, approve/reject/return |
| `ConfirmationController` | Distributor confirmation tracking, counter-proposals |
| `ContainerController` | Container load planning, fill visualisation, consolidation |
| `LocalSalesController` | Route plans, bias dashboard, holiday loads |
| `DecisionLogController` | Searchable decision history |
| `RulesController` | Transit, policy, container rules, calendar events |
| `AdminController` | Users, roles, AI settings, integration health |
| `ReportController` | Excel exports, PDF reports |

### 12.5 Background jobs

| Job | Schedule | Purpose |
|---|---|---|
| `SharePointWatcher` | Continuous (webhook) | Trigger ingestion on new files |
| `IngestionProcessor` | Queue-driven | Parse, validate, promote |
| `PlanningScheduler` | Weekly (configurable) | Build plan cycles for all company/market pairs |
| `BiasRecalculator` | Weekly | Refresh driver bias factors |
| `ErpSyncWorker` | Nightly | Pull master data and shipments |
| `CisSyncWorker` | Nightly | Pull local sales data |
| `ReconciliationWorker` | Daily | Compare platform vs. ERP vs. CIS |
| `EmailIntakeWorker` | Continuous | Process inbound planning emails |
| `AiCostReporter` | Daily | Token usage and cost report |

---

## 13. Security, Identity & Compliance

### 13.1 Identity

| Aspect | Design |
|---|---|
| **Authentication** | Microsoft Entra ID (OpenID Connect) |
| **SSO** | Same tenant as Microsoft 365 — no separate credentials |
| **MFA** | Enforced by tenant policy |
| **App auth to Graph** | Client credentials with certificate (not secret) |
| **App auth to Azure OpenAI** | Managed Identity — no keys in config |
| **App auth to SQL** | Managed Identity with Entra authentication |

### 13.2 Authorisation

| Role | Permissions |
|---|---|
| `Planner` | Build plans, adjust proposals, submit for confirmation |
| `SeniorPlanner` | All planner rights + final approval |
| `Production` | Validate/veto proposals, view plans |
| `Distributor` (external) | View proposals for own market, confirm/counter-propose |
| `Admin` | Rules, users, integrations, AI settings |
| `Auditor` | Read-only across everything including audit trail |
| `Viewer` | Read-only dashboards |

Authorisation is enforced at the **application layer** (policy-based) and at the **data layer**
(row-level security in SQL Server for market-scoped access).

### 13.3 Data protection

| Concern | Control |
|---|---|
| Data in transit | TLS 1.2+ everywhere |
| Data at rest | TDE on SQL Server; Blob encryption |
| Secrets | Azure Key Vault; no secrets in source or config |
| PII | Minimal collection; email addresses only; scrubbed before AI calls |
| AI data boundary | Azure OpenAI in-tenant; no public training; no data leaves the tenant |
| Audit | Immutable `audit.EntityChange` + `wf.ApprovalEvent` |
| Retention | Source files 7 years; AI interactions 2 years; audit 7 years |
| Backup | SQL automated backups, 35-day PITR; Blob geo-redundant |

### 13.4 Compliance considerations

- **Financial records:** Confirmed Orders feed production and invoicing — treat as financial data.
- **Audit readiness:** Every number must be traceable to source. This is a design requirement, not
  an afterthought.
- **Data residency:** Trinidad-based business; confirm whether data must remain in-region or whether
  Azure US/EU regions are acceptable. **Open question — must be confirmed before deployment.**

---

## 14. Non-Functional Requirements

| # | Requirement | Target |
|---|---|---|
| NFR-1 | Ingestion of a 10 MB workbook | < 60 seconds |
| NFR-2 | Plan cycle build (all SKUs, one market) | < 30 seconds |
| NFR-3 | Planner workbench page load | < 2 seconds (p95) |
| NFR-4 | AI exception summary | < 15 seconds |
| NFR-5 | Concurrent users | 25 (small user base) |
| NFR-6 | Availability | 99.5% during business hours |
| NFR-7 | Data durability | 99.999999999% (Blob), SQL PITR 35 days |
| NFR-8 | Determinism | Same inputs + same rules ⇒ identical outputs, always |
| NFR-9 | Traceability | 100% of stored facts traceable to source |
| NFR-10 | AI cost | < USD 200/month at expected volume |
| NFR-11 | Recovery time objective | < 4 hours |
| NFR-12 | Recovery point objective | < 1 hour |
| NFR-13 | Browser support | Edge, Chrome (latest 2 versions) |
| NFR-14 | Accessibility | WCAG 2.1 AA for core workflows |

---

## 15. Deployment & Environments

### 15.1 Environments

| Environment | Purpose | Data |
|---|---|---|
| **Dev** | Local development | Synthetic |
| **Test** | Automated tests, integration | Synthetic + anonymised samples |
| **UAT** | Business validation, parallel run | Real data, read-only sources |
| **Prod** | Live planning | Real data |

### 15.2 Azure resources

```mermaid
flowchart TB
    subgraph RG["Resource Group: rg-bermudez-planning-prod"]
        APP["App Service (Linux)<br/>ASP.NET Core 8"]
        SQL["Azure SQL Database<br/>General Purpose, 4 vCore"]
        AOAI["Azure OpenAI<br/>GPT-4o + GPT-4o-mini"]
        BLOB["Storage Account<br/>Blob + immutable archive"]
        KV["Key Vault"]
        AI["Application Insights"]
        FUNC["Function App<br/>background jobs"]
        MI["Managed Identity"]
    end
    APP --> SQL
    APP --> AOAI
    APP --> BLOB
    APP --> KV
    APP --> AI
    FUNC --> SQL
    FUNC --> BLOB
    MI -.->|"auth"| SQL
    MI -.->|"auth"| AOAI
    MI -.->|"auth"| BLOB
```

### 15.3 CI/CD

| Stage | Action |
|---|---|
| **Build** | Restore, build, run unit + architecture tests |
| **Test** | Integration tests with Testcontainers SQL Server |
| **Package** | Publish artifact |
| **Deploy Dev** | Auto on main |
| **Deploy Test** | Auto on release branch |
| **Deploy UAT** | Manual approval |
| **Deploy Prod** | Manual approval + change record |
| **DB Migration** | EF Core migrations applied via pipeline with rollback script |

### 15.4 Configuration

All environment-specific settings in App Configuration / App Settings, never in code:

```
ConnectionStrings:PlanningDb
AzureOpenAI:Endpoint
AzureOpenAI:ChatDeployment
AzureOpenAI:EmbeddingDeployment
Graph:TenantId
Graph:ClientId
Graph:CertificateThumbprint
SharePoint:SiteId
SharePoint:DriveId
Erp:D365:BaseUrl
Erp:Ax:BaseUrl
Cis:Mode            # API | FILE
Cis:BaseUrl
Ai:MaxTokensPerCycle
Ai:EnableAnomalyDetection
```

---

## 16. Observability & Operations

### 16.1 Logging

- **Structured logging** with Serilog → Application Insights
- **Correlation ID** on every request, propagated to jobs and integrations
- **Domain events** logged: plan built, proposal adjusted, approval granted, order committed
- **AI interactions** logged with tokens, cost, latency, acceptance

### 16.2 Metrics

| Metric | Purpose |
|---|---|
| Ingestion success rate | Data pipeline health |
| Rows quarantined per run | Data quality trend |
| Plan cycle build duration | Performance |
| Proposals overridden by humans | System trust / accuracy signal |
| AI acceptance rate | AI usefulness |
| AI cost per cycle | Cost control |
| Container fill % distribution | Business KPI |
| Days-of-stock violations | Planning quality |
| ERP/CIS sync lag | Integration health |

### 16.3 Alerts

| Alert | Threshold |
|---|---|
| Ingestion failed | Any failure |
| Quarantine rate | > 5% of rows |
| Plan cycle not built | 24h before deadline |
| AI error rate | > 10% over 15 min |
| ERP sync stale | > 36 hours |
| SQL DTU | > 80% for 15 min |
| Container fill below threshold | < 70% |

### 16.4 Runbooks

- Ingestion failure triage
- Quarantine resolution
- AI outage fallback
- ERP migration cutover
- Plan cycle recovery
- Data correction procedure (with audit)

---

## 17. Testing Strategy

### 17.1 Test pyramid

```mermaid
flowchart TB
    E2E["End-to-End (few)<br/>Playwright: full cycle"]
    INT["Integration (some)<br/>Testcontainers SQL + adapters"]
    UNIT["Unit (many)<br/>Domain engine, rules, calculations"]
    E2E --> INT --> UNIT
```

### 17.2 Critical test areas

| Area | Test type | Why |
|---|---|---|
| Days-of-stock calculation | Unit, property-based | Must match legacy within tolerance |
| Policy resolution | Unit, table-driven | Many combinations |
| Proposal calculation | Unit | Core business value |
| Container fill | Unit | Direct cash impact |
| Excel adapters | Integration, golden files | Real files, real quirks |
| Idempotency | Integration | Re-upload must be safe |
| Lineage | Integration | Every fact traceable |
| Approval state machine | Unit | Cannot skip stages |
| AI guardrails | Unit + integration | AI must never write facts |
| Architecture rules | Architecture tests | Layering enforced |

### 17.3 Golden-file testing for adapters

Each adapter is tested against **real sample files** with expected outputs:

```
tests/Fixtures/
  StockAndSales_2026-06-11.xlsx      → expected StockPosition rows
  MarketSheet_2026-06-15.xlsx        → expected ProjectionLine rows
  ConfirmedOrders_2026-07-01.xls     → expected ConfirmedOrderLine rows
```

This is the only reliable way to handle the layout quirks (inflated ranges, merged cells, trailing
spaces in sheet names, `.xls` format).

### 17.4 Parallel run (critical for acceptance)

For at least **4 planning cycles**, the system runs alongside the existing spreadsheet:

- Both produce a plan
- Differences are logged and explained
- Acceptance requires ≥95% agreement on days-of-stock and ≥90% on proposed quantities
- Every disagreement is reviewed and either fixed or documented as an accepted difference

---

## 18. Delivery Roadmap

```mermaid
gantt
    title Bermudez Planning Platform — Delivery
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section Phase 0 — Foundation
    Discovery &amp; data profiling        :p0a, 2026-12-01, 30d
    Architecture &amp; schema design       :p0b, after p0a, 20d
    Environment setup                  :p0c, after p0a, 15d

    section Phase 1 — Export (400h)
    Ingestion adapters                 :p1a, 2027-01-20, 40d
    Deterministic engine               :p1b, after p1a, 30d
    Planner workbench                  :p1c, after p1b, 30d
    Decision capture &amp; audit           :p1d, after p1c, 20d
    AI assistance layer                :p1e, after p1c, 25d
    Confirmed Orders generation        :p1f, after p1d, 20d
    Parallel run &amp; UAT                 :p1g, after p1f, 40d

    section Phase 2 — Local Sales (160h)
    CIS integration                    :p2a, after p1g, 25d
    Bias calibration                   :p2b, after p2a, 20d
    Holiday &amp; bread planning           :p2c, after p2b, 20d
    Returns analysis                   :p2d, after p2c, 15d

    section Phase 3 — Container (180h)
    Fill engine                        :p3a, after p2d, 25d
    Consolidation                      :p3b, after p3a, 20d
    Load plan UI                       :p3c, after p3b, 25d
    Overflow handling                  :p3d, after p3c, 15d
```

### 18.1 Milestones

| Milestone | Deliverable | Gate |
|---|---|---|
| M0 | Data profiling report | All source layouts documented |
| M1 | Schema deployed | Reference + rule data loaded |
| M2 | Ingestion working | All Phase 1 sources ingest cleanly |
| M3 | Engine validated | Days-of-stock matches legacy ±0.1 |
| M4 | Workbench live | Planner can build a cycle end-to-end |
| M5 | Decision capture live | Every override has a rationale |
| M6 | Confirmed Orders generated | Output matches legacy structure |
| M7 | Parallel run passed | ≥95% agreement over 4 cycles |
| M8 | Phase 1 signed off | Acceptance criteria met |
| M9 | Phase 2 live | Bias + holiday planning working |
| M10 | Phase 3 live | Container fill + consolidation working |

---

## 19. Risks & Mitigations

| # | Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|---|
| R1 | **D365 migration overlaps project** | High | High | ERP is not a runtime dependency; connector abstraction; per-company config switch |
| R2 | **Per-market format drift** | High | High | Adapter-per-layout; AI mapping assistant; quarantine + review workflow |
| R3 | **"Confirmed" is a social state** | High | Medium | Model the negotiation explicitly; capture counter-proposals; soft cutoff as data |
| R4 | **Substitution corrupts demand history** | High | Medium | Separate `OrderedCartons` and `ShippedCartons`; `wf.Substitution` table |
| R5 | **Single-person dependency** | High | High | Decision log capture is a Phase 1 deliverable, not optional |
| R6 | **Inflated used ranges break ingestion** | Medium | High | Key-column scan with hard cap; warning on exceed |
| R7 | **AI hallucinates a quantity** | High | Low | Prompts forbid calculation; output validation; AI never writes facts |
| R8 | **CIS API unavailable** | Medium | Medium | File-based fallback; manual entry forms |
| R9 | **Data residency unclear** | Medium | Medium | Confirm before deployment; region selection is config |
| R10 | **Planner resistance** | High | Medium | Parallel run; planner owns the rationale; system proposes, human decides |
| R11 | **AI cost overrun** | Low | Medium | Token budgets, caching, mini model for simple tasks, daily cost report |
| R12 | **Legacy `.xls` parsing failures** | Medium | Medium | ExcelDataReader; golden-file tests; manual fallback |
| R13 | **Blank vs zero ambiguity** | Medium | High | `IsBlankNotZero` flag; explicit UI treatment |
| R14 | **Scope creep into forecasting** | Medium | Medium | Explicitly out of scope; documented rationale |

---

## 20. Appendices

### Appendix A — Glossary

| Term | Meaning |
|---|---|
| **BBC** | Bermudez Biscuit Company |
| **HSL** | Holiday Snacks |
| **WIB** | Wibisco |
| **SOLDANZA** | Sol Danza |
| **KISS** | Kiss Baking |
| **SKU** | Stock Keeping Unit |
| **Carton / Ctn** | Standard shipping unit |
| **Cubic Feet (cb / cf)** | Volume measure used for container fill |
| **Days of Stock** | Closing stock ÷ average daily sales |
| **Sailing** | A scheduled ship departure |
| **ETA** | Estimated time of arrival |
| **TO CONFIRM** | Proposal awaiting distributor confirmation |
| **PROJECTION** | Forward estimate, not yet proposed |
| **Substitution** | Shipping a different SKU than requested |
| **Consolidation** | Two companies sharing one container |
| **CIS Companion** | Route-based local sales system (not an ERP) |
| **D365** | Microsoft Dynamics 365 Finance & Operations |
| **AX** | Microsoft Dynamics AX (legacy ERP) |

### Appendix B — Business rules catalogue

| Rule | Source | Value |
|---|---|---|
| BBC transit (CMA) | Market Sheet BBC | 5 days |
| HSL transit (Tropical) | Market Sheet HSL | 6 days via St Croix |
| HSL transit (CMA) | Market Sheet HSL | 5 days |
| WIB transit (Crowley) | Market Sheet WIB | 8 days (was 2) |
| WIB transit (Tropical) | Market Sheet WIB | 9 days |
| WIB transit (Geest) | Market Sheet WIB | 2 days |
| SOLDANZA transit (Crowley) | Market Sheet SOLDANZA | 16 days |
| BBC stock policy (hurricane) | Market Sheet BBC | 12 days Crix, 9–10 days other biscuits |
| HSL stock policy (normal) | Market Sheet HSL | 7–8 days |
| WIB stock policy | Market Sheet WIB | 8–10 days |
| HSL container rule | Market Sheet HSL | 40ft only, consolidated |
| HSL rack capacity | Market Sheet HSL | 48 cubic feet |
| HSL container frequency | Market Sheet HSL | 1 container opened per week |
| Carnival | Market Sheet | 6–7 July 2026 |
| Lava Choc constraint | Market Sheet BBC | No Lava Choc until April/May (RM) |
| Pre-sailing change cutoff | 1st call transcript | 3 days (soft) |
| No-response rule | 1st call transcript | Email customer that suggested order is being sent |
| Local over-order | 1st call transcript | Drivers overestimate; planners cut to ~60% |
| Holiday driver rule | 1st call transcript | Stores open, drivers don't work |

### Appendix C — Sample data quirks (verified)

| Quirk | File | Evidence |
|---|---|---|
| Inflated used range | Market Sheet | BBC sheet reports `A1:OX1048551` |
| Legacy format | Confirmed Orders | `.xls`, 7 sheets `Sheet0`–`Sheet6` |
| Trailing space in sheet name | Stock and Sales | Tab named `HOLIDAY ` |
| Merged cells | All | Headers span multiple columns |
| Blank ≠ zero | Stock and Sales | Empty stock cells |
| Stale headings | Stock and Sales | Headings retain older periods |
| Repeated country per column | Confirmed Orders | Country is not a unique key |
| Free text in numeric columns | Market Sheet | `opened 29/5`, `to open 18/7`, `DELAYED` |
| Email archive in a cell | Market Sheet | `LOG` sheet contains full email threads |
| Non-product cargo | Market Sheet | `BILL BOOKS`, `3 T/cloth, 60 polos` |

### Appendix D — Open questions

| # | Question | Owner | Impact |
|---|---|---|---|
| Q1 | When does the invoice number become available? | Bermudez | Confirmed Orders schema |
| Q2 | One app for all companies, or separate implementations? | Bermudez | Multi-tenancy decision |
| Q3 | Local sales writeback to CIS Companion required? | Bermudez | Phase 2 scope |
| Q4 | Are event/marketing orders in scope? | Bermudez | Phase 1 scope |
| Q5 | Azure vs Fabric platform decision? | Bermudez | Architecture (decision after mid-Jan 2027) |
| Q6 | Data residency requirements? | Bermudez | Region selection |
| Q7 | CIS Companion API availability? | CIS Group | Phase 2 integration mode |
| Q8 | D365 migration timeline per company? | Bermudez | Integration sequencing |
| Q9 | Who owns the decision log verification? | Bermudez | Workflow design |
| Q10 | Is the 3-day cutoff hard or soft? | Bermudez | Workflow enforcement |

### Appendix E — Decision log entry types

| Type | Description | Example |
|---|---|---|
| `ORDER_REVISION` | Quantity or SKU changed | "BBC order sailing 30/May revised to remove Dixee" |
| `CANCELLATION` | Order or container cancelled | "Confirming the cancelled HSL 20ft container" |
| `ADDITION` | Ad-hoc items added | "Include Alpha Chipz Lightly Salted – 10 cases/week" |
| `PRODUCTION_VETO` | Factory cannot produce | "Volumes were not sufficient to produce" |
| `DEMAND_JUDGEMENT` | Human read on demand | "Maintain one 40ft/week; Carnival cancelled" |
| `EXTERNAL_EVENT` | Outside shock | "La Soufrière eruption — emergency container" |
| `POLICY_CHANGE` | Rule changed | "Do not send 20ft via HSL, 40ft only" |
| `NOTE` | Context | "School to possibly re-open 12/April 2021" |

### Appendix F — Container fill worked example

```
Container: 40ft, usable 48 cb (HSL racks)
Items:
  Cheeze Stiks Reg 120x40g   400 ctn × 1.65 cf = 660.00 cf
  Shirley Snk 12x8x37g       200 ctn × 0.45 cf =  90.00 cf
  Bill books                  10 ctn × 0.20 cf =   2.00 cf
  ----------------------------------------------------------
  Total volume                                 752.00 cf

  Fill % = 752.00 / 48 = 1566%   ← clearly wrong

Diagnosis: the "usable 48 cb" figure is the RACK capacity, not the
container capacity. The container's true usable volume must be
resolved from ref.ContainerType.UsableCubicFeet, and the rack figure
is a separate constraint.

Corrected:
  Container usable = 2,350 cf (40ft standard)
  Fill % = 752.00 / 2350 = 32.0%
  Rack fill % = 752.00 / 48 = 1566%  ← rack constraint violated

Action: raise PlanException(RACK_CAPACITY_EXCEEDED)
```

This example illustrates exactly why the current calculation *"hasn't been working too well"* —
two different capacity figures are being conflated.

---

## Document Control

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-11-28 | UnifyCloud | Initial solution architecture |

**Related documents:**
- `Bermudez_End_to_End_AI_Scope_of_Work.docx`
- `Bermudez_Sales_AI_Project_Descriptions.docx`
- `Discuss new sales projects with Vishal 1st call.docx`
- `Bermudez 2nd call.docx`
- `Stock and Sales 11TH JUNE 2026.xlsx`
- `ST. VINCENT 15 JUNE 2026- Market Sheet.xlsx`
- `HSL Confirmed Orders and Projections WB 1 JULY 2026.xls`
