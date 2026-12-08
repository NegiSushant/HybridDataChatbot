# Bermudez Group — Project Status, Implemented Scope & Remaining Implementation Blueprint

**Date:** 8 December 2026  
**Companion Documents:** [`readme.md`](./readme.md) | [`ingestionflow.md`](./ingestionflow.md) | [`confirmation.md`](./confirmation.md)  
**Solution:** `bermudez_case/BermudezPlatform.slnx` (.NET 10 MVC + Clean Architecture + SQL Server `dbo` schema)

---

## 1. Executive Progress Scorecard

| Milestone / Track | Completion | Summary |
|---|:---:|---|
| **Core Architecture & Repository Pattern** | **100%** | Clean 4-layer solution (`Domain`, `Application`, `Infrastructure`, `Web`) + `TestRunner`, DI, EF Core 9, SQL Server `dbo` schema. |
| **Phase 1: Dynamic Excel Ingestion & Storage** | **90%** | Dynamic multi-tab ClosedXML parser, zero hardcoded companies, `TOTAL` row reconciliation, `IBlobStorageService` (local impl ready to swap for Azure Blob). |
| **Master Data & AI Product Matching** | **85%** | `dbo.product_masters`, `dbo.product_aliases`, `dbo.product_sales_history`, `ProductMatchingService` (exact + alias + Azure OpenAI fallback), non-exact review UI. |
| **Phase 2: 6-Week AI Forecasting Engine** | **95%** | Azure OpenAI (`gpt-5.6-terra` / `gpt-4o`) rolling 6-week replenishment, 6-month `product_sales_history` + `distributor_historical_sales` fallback, paginated UI. |
| **Multi-Reviewer Customization & Confirmation** | **95%** | Built-in SQL Auth + Cookie Claims, 4-role workflow (`REVIEW_READY` $\rightarrow$ `REVISIONS_UNDERWAY` $\rightarrow$ `PENDING_MANAGER_APPROVAL` $\rightarrow$ `CONFIRMED`), `order_change_logs`, `order_approval_events`, `RowVersion` concurrency. |
| **Modern UI Shell & Admin Panel** | **95%** | Collapsible sidebar, profile dropdown, `/Admin/Users`, `/Admin/Products`, `/Admin/AuditLogs`, search + pagination. |
| **Historical Backfill & Legacy `.xls` Ingestion** | **0%** | 461-week `Market Sheet.xlsx` backfill & `HSL Confirmed Orders...xls` adapter not yet built. |
| **Logistics Controls & Workbook Export** | **0%** | Confirmed Excel workbook export, 3-day sailing cutoff lock, auto-confirm deadline job, and vessel rolling (`vessel_sailings`). |
| **Phase 3: Container Optimization & ERP Sync** | **0%** | CBM/weight container consolidation (`20ft`/`40ft`/`40HC`), Transactional Outbox (`erp_outbox_messages`), Dynamics 365 F&O / AX 2012 adapters, `ShippedQty` sync. |

> **Overall Platform Completion:** **~75%** of the **Core Planning & Confirmation MVP**, and **~55%** of the **Full Enterprise End-to-End Blueprint** (`readme.md` + `ingestionflow.md`).

---

## 2. What Has Been Implemented Till Now (Verified)

### 2.1 Database Tables (`16` Tables in `dbo` Schema)
All tables use `BIGINT IDENTITY(1,1)` primary keys in the default `dbo` schema via `ApplicationDbContext.cs` & `DbInitializer.cs`:
1. `dbo.distributor_stock_reports` (with `reconciliation_status`, `reconciliation_delta`)
2. `dbo.distributor_inventory_snapshots` (with `matched_product_id`, `match_method`, `matched_product_description`)
3. `dbo.distributor_shipment_receipts`
4. `dbo.distributor_historical_sales`
5. `dbo.distributor_stock_variances`
6. `dbo.market_planning_records` (with `confirmed_by`, `confirmed_at_utc`)
7. `dbo.market_planning_lines` (4-Quantity columns + `last_modified_by`, `last_modified_role`, `row_version`)
8. `dbo.rolling_horizon_projections` (Weeks 1–6)
9. `dbo.product_masters` (`company_name`, `product_description`, `brand_name`, `category`)
10. `dbo.product_aliases` (AI-suggested & exact alias mappings)
11. `dbo.product_sales_history` (6-month dated sales history linked to `product_masters`)
12. `dbo.distributor_sales_observations` (append-only weekly sales history with `daily_rate` & `is_censored`)
13. `dbo.distributor_sales_anomalies` (disruption/weather anomaly schema)
14. `dbo.app_users` (5 seeded test role accounts: `Admin`, `Distributor`, `Marketing`, `Coordinator`, `ExportManager`)
15. `dbo.order_change_logs` (immutable per-SKU `OldValue -> NewValue` audit trail)
16. `dbo.order_approval_events` (workflow transition & confirmation log)

### 2.2 Implemented Services & Controllers
- **Ingestion & Parsing**: `ClosedXmlStockParserService`, `LocalBlobStorageService`, `DistributorStockReportRepository`, `UploadController`, `ReportsController`.
- **Product Matching**: `ProductMatchingService` (`MatchAndResolveProductsAsync` + `Reports/Details.cshtml` Non-Exact & LLM Suggestion review panel).
- **AI Forecasting**: `AzureOpenAiForecastService`, `MarketPlanningService`, `MarketPlanningRepository` (including `GetLast6MonthsSalesHistoryAsync`).
- **Auth, Governance & Confirmation**: `AccountController`, `AdminController`, `PasswordHelper`, `MarketPlanningController` (`SaveAgreedQuantities`, `SubmitForApproval`, `ReturnForRevision`, `Confirm`, `LineHistory`).

---

## 3. What Remains & How to Implement It Intuitively

Below are the **12 remaining items**, grouped by priority, with exact technical guidance on **how** to build each one cleanly on top of our existing codebase.

---

### Priority 1 — Historical Data & Ingestion Completeness (`ingestionflow.md`)

#### 1. 461-Week Market Sheet Historical Backfill
* **What is missing**: `ST. VINCENT 15 JUNE 2026- Market Sheet.xlsx` (tabs `BBC Sales`, `HSL Sales`, `WIB Sales`, `SOL Sales`) holds ~9 years (461 weeks) of sales history and Row-1 disruption annotations (e.g., Hurricanes Irma/Maria, stockout notes). Currently `dbo.product_sales_history` is empty unless populated.
* **How to implement**:
  1. Add a one-time backfill service/endpoint (`MarketSheetBackfillService` or an `/Admin/Backfill` upload action in `AdminController`).
  2. Use ClosedXML to probe the date header row (note: `SOL Sales` has a 9-row offset, and `BBC` has an inflated used range so scan Column A for the last non-empty SKU row).
  3. Match each SKU row against `dbo.product_masters` / `dbo.product_aliases` via `IProductMatchingService`.
  4. Insert weekly columns into `dbo.product_sales_history` (`product_id`, `sales_date`, `sales_ctn`, `sell_days`, `comment` from Row 1) and flag disruption weeks in `dbo.distributor_sales_anomalies`.
  5. Reconcile computed 13-week rolling averages against the sheet's `Avg sales` columns (`QU`–`AIF`).

#### 2. Legacy `.xls` Confirmed Orders Adapter
* **What is missing**: `HSL Confirmed Orders and Projections WB 1 JULY 2026.xls` is a legacy `.xls` workbook where each column represents a confirmed container/shipment. `UploadController` currently accepts `.xlsx` only.
* **How to implement**:
  1. Add `NPOI` NuGet package (supports binary `.xls` alongside `.xlsx`).
  2. Create `ConfirmedOrdersParserService : IConfirmedOrdersParserService` to extract order reference, container, sailing date, and shipment status notes (e.g. *"Rolled from sailing 2/7/26"*).
  3. Store extracted container commitments so `InTransitArrivalCartons` in Week 1–6 projections uses **actual confirmed orders** rather than estimates.

#### 3. Analytical SQL Views (`dbo` Schema)
* **What is missing**: The SQL views specified in `ingestionflow.md` §8.6–8.7 are not yet deployed.
* **How to implement**: Add `CREATE OR ALTER VIEW` statements in `DbInitializer.cs` (all in `dbo`):
  * `dbo.vw_sales_weekly_clean`: Joins `product_sales_history` / `distributor_sales_observations`, computes `DailyRate = SalesCartons / SellDays`, excludes `IsAnomaly = 1` / `IsCensored = 1`.
  * `dbo.vw_sales_rolling_average`: SQL window function `AVG(DailyRate) OVER (ROWS BETWEEN 12 PRECEDING AND CURRENT ROW)`.
  * `dbo.vw_sales_history_coverage`: Counts total weeks and non-zero ratio per SKU to guide forecast confidence.

---

### Priority 2 — Confirmed Order Export & Logistics Controls (`readme.md`)

#### 4. Confirmed Order Excel Workbook Export + SHA-256 Archive
* **What is missing**: When `ExportManager` confirms an order (`Status == "CONFIRMED"`), the system should generate an official, controlled-copy Excel workbook (e.g., `BGP-SVG-2026-W24-BBC.xlsx`) for the distributor and warehouse.
* **How to implement**:
  1. Create `IConfirmedOrderExportService` using ClosedXML.
  2. Group `Model.Lines` by `OperatingCompanyCode`, format a clean summary sheet (`Product`, `OrigReq`, `Recommended`, `AgreedQty`, `RevisionReason`, `ConfirmedBy`, `ConfirmedAtUtc`), and stamp a SHA-256 checksum footer.
  3. Save a copy via `IBlobStorageService` and expose `GET /MarketPlanning/ExportConfirmed/{id}` on `MarketPlanningController` (enabled when `Status == "CONFIRMED"`).

#### 5. 3-Day Sailing Cutoff Lockdown & Manager Override (`UC-06`)
* **What is missing**: 72 hours before a vessel sails, orders must automatically lock (`CUTOFF_LOCKED`) so warehouse staging is protected, with an audited `ExportManager`-only override.
* **How to implement**:
  1. Add `SailingDateUtc` and `CutoffDateTimeUtc` (`SailingDateUtc.AddHours(-72)`) to `dbo.market_planning_records`.
  2. Add a lightweight `BackgroundService` (`SailingCutoffWorker`) running every 15 minutes to transition `PENDING_MANAGER_APPROVAL` / `REVISIONS_UNDERWAY` $\rightarrow$ `CUTOFF_LOCKED` when `DateTime.UtcNow >= CutoffDateTimeUtc`.
  3. In `MarketPlanningRepository.SaveRevisionsWithAuditAsync`, block edits when `Status == "CUTOFF_LOCKED"` unless the caller is `ExportManager` and supplies `IsCutoffOverride = true` + mandatory justification (logged as `CUTOFF_OVERRIDE` in `order_change_logs`).

#### 6. "No Response by Deadline" Automated Scheduler (`UC-05`)
* **What is missing**: If a distributor misses the weekly submission deadline, the system should auto-confirm `AgreedQty = RecommendedQty` (if configured) or escalate.
* **How to implement**:
  1. Add `ResponseDeadlineUtc` and `AutoConfirmOnNoResponse` (`BIT`) to `dbo.market_planning_records` (or a `dbo.market_policies` table).
  2. In a `BackgroundService` (`CycleDeadlineWorker`), find overdue cycles in `REVIEW_READY`: if `AutoConfirmOnNoResponse == 1`, log `AUTO_CONFIRMED` in `order_approval_events` and set `Status = "CONFIRMED"`; otherwise flag `ESCALATED_NO_RESPONSE`.

#### 7. Vessel Sailings & "Rolled Sailing" Domino Engine (`UC-04`)
* **What is missing**: No `dbo.vessel_sailings` entity yet to handle carrier delays (e.g., rolling a July 2 vessel to July 9).
* **How to implement**:
  1. Create `dbo.vessel_sailings` (`id`, `carrier_name`, `vessel_name`, `market_name`, `scheduled_departure_date`, `actual_departure_date`, `status`, `rolled_to_sailing_id`, `roll_reason`).
  2. Link `market_planning_records.sailing_id`.
  3. Add a **"Roll Sailing"** action in `MarketPlanningController`: shifts `InTransitArrivalCartons` forward by `(newDate - oldDate).Days / 7` weeks in `rolling_horizon_projections` and highlights newly exposed stockout risks in Week 1–2.

---

### Priority 3 — Phase 3: Container Optimization & Multi-ERP Integration (`readme.md`)

#### 8. Cross-Operating Company Container Consolidation (`UC-08`)
* **What is missing**: Individual brand orders (e.g., `BERMUDEZ` + `HOLIDAY`) must be combined into `20ft`, `40ft`, or `40HC` containers based on cubic feet (`CBM`) and weight (`kg`).
* **How to implement**:
  1. Add `case_volume_cbm` (`DECIMAL(10,6)`), `case_weight_kg` (`DECIMAL(10,4)`), and `units_per_case` (`INT`) to `dbo.product_masters` (or a `dbo.sku_packs` table).
  2. Create a separable class library `Bermudez.ContainerOptimization` with `IContainerPackingService`.
  3. Add `dbo.container_load_plans` (`id`, `market_planning_record_id`, `container_type`, `max_cbm`, `max_weight_kg`, `used_cbm`, `used_weight_kg`, `utilization_pct`).
  4. Display a live **Container Utilization Progress Bar** on `MarketPlanning/Details.cshtml` that recalculates CBM & weight in real time as reviewers adjust `AgreedQty`, suggesting top-up SKUs when utilization is `< 85%`.

#### 9. Transactional Outbox & Multi-ERP Integration (`UC-07`)
* **What is missing**: Confirmed orders currently stop at `Status = "CONFIRMED"` without pushing Sales Orders to **Dynamics 365 F&O** (`HSL`, `KISS`) or **Dynamics AX 2012** (`BBC`, `WIBISCO`), and `ShippedQty` is not yet synced back.
* **How to implement**:
  1. Create `dbo.erp_outbox_messages` (`id`, `market_planning_record_id`, `operating_company_code`, `target_erp`, `payload_json`, `status`, `retry_count`, `erp_sales_order_id`, `last_error`, `created_at_utc`).
  2. Inside `ConfirmPlanAsync`, atomically insert one outbox message per `OperatingCompanyCode` in the same SQL transaction as setting `Status = "CONFIRMED"`.
  3. Implement `ErpOutboxProcessorWorker : BackgroundService` + two adapters:
     - `Dynamics365ODataAdapter` (REST OData v4 to `SalesOrderHeadersV2` / `SalesOrderLinesV2` using Entra Client Credentials).
     - `DynamicsAxAdapter` (AIF SOAP / SQL Staging).
  4. Add `ErpShipmentSyncWorker` (nightly job) to fetch invoiced quantities from the ERPs into `market_planning_lines.shipped_qty` and flag short-ship discrepancies.

---

### Priority 4 — Cloud Production Readiness

#### 10. Real Azure Blob Storage Adapter
* **What is missing**: `IBlobStorageService` is currently backed by `LocalBlobStorageService` (`App_Data/Uploads`).
* **How to implement**: Add `Azure.Storage.Blobs`, create `AzureBlobStorageService : IBlobStorageService` reading `AzureStorage:ConnectionString` from `appsettings.json`, and swap the single DI registration in `Program.cs` (`builder.Services.AddScoped<IBlobStorageService, AzureBlobStorageService>()`).

#### 11. Automated Email / SharePoint Intake (Microsoft Graph API)
* **What is missing**: Weekly Stock & Sales files are uploaded manually via `/Upload/Index`.
* **How to implement**: Add a `GraphMailIngestionWorker : BackgroundService` polling the shared Export mailbox every 15 minutes for `.xlsx` attachments, routing them directly into `ClosedXmlStockParserService` + `ProductMatchingService` + `DistributorStockReportRepository`.

#### 12. Enterprise SSO (Microsoft Entra ID) & Real-Time SignalR
* **What is missing**: Currently using SQL Server Cookie Auth and manual page refresh after saving revisions.
* **How to implement**:
  1. Swap Cookie Auth in `Program.cs` for `Microsoft.Identity.Web` (OIDC), mapping Entra App Roles to `Distributor`, `Marketing`, `Coordinator`, `ExportManager`, and `Admin` claims.
  2. Add a SignalR `PlanningHub` so when one reviewer saves `AgreedQty` customizations, other reviewers viewing the same plan see a live toast notification to refresh.

---

## 4. Recommended Next Implementation Order

```mermaid
flowchart LR
    S1["Sprint 1: Historical Backfill<br/>& Confirmed Excel Export"] --> S2["Sprint 2: Cutoff Lock,<br/>Deadlines & Vessel Rolling"]
    S2 --> S3["Sprint 3: Phase 3 Container<br/>Consolidation (CBM/Weight)"]
    S3 --> S4["Sprint 4: ERP Outbox<br/>(D365 / AX) & Azure Blob"]
```

1. **Sprint 1 (High Immediate Value)**: Implement the **461-Week Market Sheet Backfill** (so `dbo.product_sales_history` is populated with 9 years of real data for Azure OpenAI) + **Confirmed Order Excel Workbook Export**.
2. **Sprint 2 (Operational Controls)**: Implement **3-Day Sailing Cutoff Lock**, **Auto-Confirm Deadline Worker**, and **Vessel Rolling**.
3. **Sprint 3 (Logistics Optimization)**: Add **Pack Dimensions (`CBM`/`kg`)** and the **Container Utilization Engine**.
4. **Sprint 4 (Enterprise Integration)**: Wire **Azure Blob Storage**, **ERP Transactional Outbox** (D365 F&O + AX 2012), and **Microsoft Entra ID**.
