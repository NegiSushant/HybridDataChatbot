# Coding Agent Prompt — Data Ingestion Flow & Sales History

> Copy everything between `=== BEGIN PROMPT ===` and `=== END PROMPT ===` and paste it into your
> coding agent. Self-contained — no other file needs to be present.

---

=== BEGIN PROMPT ===

## Objective

Extend the existing Excel extraction flow in this ASP.NET Core MVC application so it captures and
maintains a durable sales history, resolves product identity safely, and produces forecast-ready
data.

**This is an incremental change, not a rewrite.** The existing extraction flow works. Understand it
first, then apply only the deltas below.

---

## Phase 0 — Reconnaissance (do this first, then stop)

**Do not write, modify, or delete any file until Phase 0 is complete and I have confirmed your
findings.**

Search the codebase for the existing implementation — Excel reading (`EPPlus`, `ClosedXML`, `NPOI`,
`OpenXml`, `Workbook`, `ISheet`, `GetCell`), upload entry points (`IFormFile`, `[HttpPost]`,
`Upload`, `Import`), persistence (`DbContext`, `DbSet`, `Migration`), and existing entities
(`Sku`, `Product`, `Stock`, `Sales`, `Company`, `Market`).

Report these two tables, then **stop and wait for my reply**:

**Table 1 — What exists today**

| Item | Finding |
|---|---|
| Solution / project layout | project names, target framework, responsibilities |
| Excel library | package + version |
| Upload entry point(s) | controller, action, route, sync or queued |
| Parse implementation | class names, per-tab or generic |
| Persistence path | entities, `DbContext`, how rows are written |
| Existing schema | every table and column in the ingestion domain |
| Migrations | names, and whether the DB is current |
| Tests | project, framework, coverage of extraction |
| DI registrations | how the parser/resolver is wired |

**Table 2 — Gap analysis**

| Spec item | Exists? | Action |
|---|---|---|
| `ref.SourceSystem` | yes/no/partial | create/alter/reuse/skip |
| `ref.Sku` | | |
| `ref.SkuPack` | | |
| `ref.ProductAlias` | | |
| `ref.SkuSuccessor` | | |
| `ref.MarketAlias` | | |
| `ref.SkuAliasConflict` view | | |
| `stage.FileVersion` | | |
| `stage.ParsedLine` | | |
| `fact.SalesObservation` | | |
| `fact.StockSnapshot` | | |
| `fact.OrderReceipt` | | |
| `fact.SalesAnomaly` | | |
| `wf.DemandForecast` | | |
| `fact.SalesWeeklyClean` view | | |
| `fact.SalesRollingAverage` view | | |
| `stage.vw_ParseReconciliation` view | | |
| `fact.vw_SalesHistoryCoverage` view | | |
| `wf.vw_ForecastReadiness` view | | |
| `ISheetAdapter` abstraction | | |
| `ISkuResolver` abstraction | | |
| Idempotency on file hash | | |
| Append-only sales history | | |

Also state explicitly if: the existing flow overwrites sales instead of appending; a table conflicts
with the spec; or extraction has no test coverage.

---

## Domain facts you must design around

These are verified against the real source files. They are the reason the schema looks the way it
does.

**The sales history does not exist in the source file.** `Stock and Sales` contains exactly one week
of sales. The 461-week history lives only in the Market Sheet, hand-maintained. If ingestion does not
capture each week on arrival, it is lost forever. Therefore sales must be **appended**, never
overwritten.

**Sell days vary.** The last three weeks in the history have 3, 6, and 5 sell days. A 3-day week is
not a demand collapse. Store `SellDays` and normalize: `DailyRate = SalesCartons / SellDays`.

**Stockouts censor demand.** The source carries `Qty Ctns Stock out` and `# of Days Stock Out`. When
stock is out, sales measure supply, not demand. Flag those weeks.

**The history is annotated with disruptions.** Row 1 of each `* Sales` tab is free text:
`LOW SALES DUE TO LOW STOCK QTY`, `4 days due to Harvey`, `IRMA`, `hurricane Maria delayed opening`,
`No Stock & Sales rec.`, `OPENED LATE`, `Bequai sales`. These weeks must not train the model.

**The `Avg sales` columns are derived.** They are a hand-built rolling average. Recompute them in
SQL; treat the sheet's version as a reconciliation target, not a source.

**SKU names differ between files.** 58 SKU rows in `Stock and Sales` vs 118 in the Market Sheet;
only 23 match exactly. Four classes:

| Class | Example | Auto-merge? |
|---|---|---|
| Cosmetic | `Crix STEEL PAN TIN 6X8X3oz` ↔ `Crix Steel Pan Tins 6x8x3oz` | Yes — normalization |
| Pack size added | `LAVA BITS CHOCOLATE` ↔ `Lava Bits Chocolate 24x150g` | Yes — pack is a dimension |
| Rename / version | `Dixee Crackers 48 x 3oz Slugs` ↔ `...Slugs NEW` | Only via explicit successor link |
| Genuinely different | `Caribbean Delight Chocolate` ↔ `Caribbean Delight Brownie` | **Never** |

A fuzzy matcher would merge the last class and corrupt nine years of history.

**Company comes from the tab, not the file name.** `BERMUDEZ`→BBC, `WIBISCO`→WIB, `HOLIDAY `→HSL,
`SOLDANZA`→SOLDANZA, `KISS`→KISS. Note the trailing space in `HOLIDAY ` — normalize tab names.
Market comes from cell `A1` (`MARKET:  ST VINCENT`), which is free text and must be resolved through
an alias table.

**The five Stock and Sales tabs have five different column layouts:**

| Tab | Product | Opening | Order rec. | Sales | Closing | Physical | Avg Dly | Stockout |
|---|---|---|---|---|---|---|---|---|
| `BERMUDEZ` | A | B | C–F | H–J | K | L | P | Q, R |
| `WIBISCO` | A | B | C–E | G–I | J | K | O | P, Q |
| `HOLIDAY ` | A | B | C–F | I–K | L | M | Q | R, S |
| `SOLDANZA` | A | B | C–D | F–H | I | J | N | O, P |
| `KISS` | A | B | C–E | H–J | K | L | Q | R, S |

**Layout hazards:**

| Hazard | Handling |
|---|---|
| `BBC` tab reports `A1:OX1048551` | Never trust `UsedRange`. Scan backwards for the last non-blank cell in the key column. |
| `SOL Sales` has 9 blank header rows | Probe for the first row containing a date (row 11). |
| `HOLIDAY ` trailing space | Normalize tab names before matching. |
| Merged cells | Read top-left value; record `IsMerged = 1`. |
| Blank ≠ zero | Record `RawValueType = 'BLANK'` distinctly from `0`. |
| Free text in numeric columns (`opened 29/5`, `DELAYED`) | Quarantine with `TYPE_MISMATCH`; do not coerce. |
| `TOTAL` row (e.g. `BERMUDEZ` row 64) | Ingest as a reconciliation check, **not** as a SKU. |

**The `Order rec.` columns are a different fact from sales.** They record when an order arrived
(`BBC 362`, `HS 1003`, `WIB 117`), not what sold. Separate table.

---

## Phase 1 — Schema

Additive only. Use EF Core migrations if the project uses EF Core; do not hand-edit the database.
Every migration must be reversible and must not lose rows. Reuse an existing table if it already
covers the spec — add only the missing columns, and report each such decision.

```sql
-- ============================================================
-- ref schema
-- ============================================================

CREATE TABLE ref.SourceSystem (
    SourceSystemId   INT IDENTITY PRIMARY KEY,
    SourceCode       VARCHAR(30)   NOT NULL UNIQUE,  -- STOCK_SALES, MARKET_SHEET,
                                                     -- CONFIRMED_ORDERS, CIS, D365
    SourceName       NVARCHAR(120) NOT NULL,
    IsActive         BIT           NOT NULL DEFAULT 1
);

CREATE TABLE ref.Sku (
    SkuId            INT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    SkuCode          VARCHAR(30)   NOT NULL,
    SkuName          NVARCHAR(200) NOT NULL,
    BrandCode        VARCHAR(30)   NULL,
    CategoryCode     VARCHAR(30)   NULL,
    ShelfLifeDays    INT           NULL,
    IsCrix           BIT           NOT NULL DEFAULT 0,
    IsActive         BIT           NOT NULL DEFAULT 1,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_Sku_Company_Code UNIQUE (CompanyId, SkuCode)
);

-- Pack size as a separate dimension: enables aggregation across packs
-- and container fill in Phase 3.
CREATE TABLE ref.SkuPack (
    SkuPackId        INT IDENTITY PRIMARY KEY,
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    PackCode         VARCHAR(30)   NOT NULL,          -- 4x10OZ, 15x10OZ, 24x5OZ
    PackDescription  NVARCHAR(120) NOT NULL,
    UnitsPerCase     INT           NULL,
    UnitWeightG      DECIMAL(10,3) NULL,
    CaseWeightKg     DECIMAL(10,4) NULL,
    CaseVolumeCb     DECIMAL(10,6) NULL,
    IsDefault        BIT           NOT NULL DEFAULT 0,
    IsActive         BIT           NOT NULL DEFAULT 1,
    CONSTRAINT UQ_SkuPack UNIQUE (SkuId, PackCode)
);

-- The redundancy table: many names -> one SKU, scoped by company + source.
CREATE TABLE ref.ProductAlias (
    AliasId          INT IDENTITY PRIMARY KEY,
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    SourceSystemId   INT           NOT NULL REFERENCES ref.SourceSystem(SourceSystemId),
    AliasText        NVARCHAR(200) NOT NULL,
    AliasNormalized  AS (LOWER(REPLACE(REPLACE(REPLACE(
                         AliasText,' ',''),'-',''),'.',''))) PERSISTED,
    MatchMethod      VARCHAR(20)   NOT NULL,   -- EXACT | NORMALIZED | AI_SUGGESTED | MANUAL
    Confidence       DECIMAL(5,4)  NOT NULL,
    ApprovedBy       NVARCHAR(200) NULL,       -- NULL = provisional
    ApprovedUtc      DATETIME2(3)  NULL,
    IsActive         BIT           NOT NULL DEFAULT 1,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_ProductAlias UNIQUE (CompanyId, SourceSystemId, AliasNormalized),
    CONSTRAINT CK_ProductAlias_Confidence CHECK (Confidence BETWEEN 0 AND 1)
);

CREATE INDEX IX_ProductAlias_Lookup
    ON ref.ProductAlias (CompanyId, SourceSystemId, AliasNormalized)
    INCLUDE (SkuId, MatchMethod, Confidence)
    WHERE IsActive = 1;

-- Explicit, dated renames. Never inferred from string similarity.
CREATE TABLE ref.SkuSuccessor (
    PredecessorSkuId INT  NOT NULL REFERENCES ref.Sku(SkuId),
    SuccessorSkuId   INT  NOT NULL REFERENCES ref.Sku(SkuId),
    EffectiveFrom    DATE NOT NULL,
    Reason           NVARCHAR(200) NULL,
    CreatedUtc       DATETIME2(3) NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT PK_SkuSuccessor PRIMARY KEY (PredecessorSkuId, SuccessorSkuId, EffectiveFrom),
    CONSTRAINT CK_SkuSuccessor_NoSelf CHECK (PredecessorSkuId <> SuccessorSkuId)
);

CREATE TABLE ref.MarketAlias (
    MarketAliasId    INT IDENTITY PRIMARY KEY,
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    SourceSystemId   INT           NOT NULL REFERENCES ref.SourceSystem(SourceSystemId),
    AliasText        NVARCHAR(200) NOT NULL,
    AliasNormalized  AS (LOWER(REPLACE(REPLACE(REPLACE(
                         AliasText,' ',''),'-',''),'.',''))) PERSISTED,
    IsActive         BIT           NOT NULL DEFAULT 1,
    CONSTRAINT UQ_MarketAlias UNIQUE (SourceSystemId, AliasNormalized)
);

-- Conflict detector: one alias text mapping to two SKUs.
-- Any row here is a potential history-corruption bug.
CREATE VIEW ref.SkuAliasConflict AS
SELECT
    pa.AliasNormalized,
    COUNT(DISTINCT pa.SkuId) AS DistinctSkuCount,
    STRING_AGG(CAST(pa.SkuId AS VARCHAR(10)) + ':' + s.SkuName, ' | ') AS Candidates
FROM ref.ProductAlias pa
JOIN ref.Sku s ON s.SkuId = pa.SkuId
WHERE pa.IsActive = 1
GROUP BY pa.AliasNormalized
HAVING COUNT(DISTINCT pa.SkuId) > 1;

-- ============================================================
-- stage schema
-- ============================================================

-- Handles re-upload of the same week.
CREATE TABLE stage.FileVersion (
    FileVersionId     BIGINT IDENTITY PRIMARY KEY,
    IngestionRunId    BIGINT        NOT NULL REFERENCES stage.IngestionRun(IngestionRunId),
    CompanyId         INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId          INT           NOT NULL REFERENCES ref.Market(MarketId),
    SourceType        VARCHAR(30)   NOT NULL,
    PeriodStart       DATE          NOT NULL,
    PeriodEnd         DATE          NOT NULL,
    FileHash          CHAR(64)      NOT NULL,
    VersionNumber     INT           NOT NULL,
    IsCurrent         BIT           NOT NULL DEFAULT 1,
    SupersededByRunId BIGINT        NULL REFERENCES stage.IngestionRun(IngestionRunId),
    CreatedUtc        DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_FileVersion UNIQUE (CompanyId, MarketId, SourceType, PeriodEnd, VersionNumber)
);

CREATE UNIQUE INDEX UX_FileVersion_Current
    ON stage.FileVersion (CompanyId, MarketId, SourceType, PeriodEnd)
    WHERE IsCurrent = 1;

-- Typed interpretation of a raw row, with a pointer back to the source cell.
CREATE TABLE stage.ParsedLine (
    ParsedLineId     BIGINT IDENTITY PRIMARY KEY,
    IngestionRunId   BIGINT        NOT NULL REFERENCES stage.IngestionRun(IngestionRunId),
    AdapterKey       VARCHAR(60)   NOT NULL,
    SheetName        NVARCHAR(120) NOT NULL,
    RowNumber        INT           NOT NULL,
    CompanyId        INT           NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NULL REFERENCES ref.Market(MarketId),
    RawProductText   NVARCHAR(200) NULL,
    SkuId            INT           NULL REFERENCES ref.Sku(SkuId),
    SkuPackId        INT           NULL REFERENCES ref.SkuPack(SkuPackId),
    WeekEndingDate   DATE          NULL,
    SellDays         DECIMAL(6,2)  NULL,
    OpeningCartons   DECIMAL(14,3) NULL,
    ReceiptsCartons  DECIMAL(14,3) NULL,
    SalesCartons     DECIMAL(14,3) NULL,
    ClosingCartons   DECIMAL(14,3) NULL,
    PhysicalCartons  DECIMAL(14,3) NULL,
    VarianceCartons  DECIMAL(14,3) NULL,
    DamageCartons    DECIMAL(14,3) NULL,
    ExpiryCartons    DECIMAL(14,3) NULL,
    AvgDailySales    DECIMAL(14,4) NULL,
    StockoutCartons  DECIMAL(14,3) NULL,
    StockoutDays     DECIMAL(6,2)  NULL,
    SourceCellRef    VARCHAR(20)   NULL,              -- 'J8'
    IsTotalRow       BIT           NOT NULL DEFAULT 0,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

CREATE INDEX IX_ParsedLine_Run
    ON stage.ParsedLine (IngestionRunId, SheetName, RowNumber);

CREATE INDEX IX_ParsedLine_Unresolved
    ON stage.ParsedLine (IngestionRunId)
    WHERE SkuId IS NULL AND IsTotalRow = 0;

-- ============================================================
-- fact schema
-- ============================================================

-- THE APPEND-ONLY SALES HISTORY. Never updated. Only inserted.
CREATE TABLE fact.SalesObservation (
    SalesObservationId BIGINT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    SkuPackId        INT           NULL REFERENCES ref.SkuPack(SkuPackId),
    WeekEndingDate   DATE          NOT NULL,
    SellDays         DECIMAL(6,2)  NOT NULL,
    SalesCartons     DECIMAL(14,3) NOT NULL,
    DailyRate        AS (CASE WHEN SellDays > 0
                              THEN SalesCartons / SellDays END) PERSISTED,
    IsCensored       BIT           NOT NULL DEFAULT 0,   -- stockout week
    IsAnomaly        BIT           NOT NULL DEFAULT 0,   -- disruption week
    IsCurrent        BIT           NOT NULL DEFAULT 1,   -- superseded = 0
    IngestionRunId   BIGINT        NOT NULL REFERENCES stage.IngestionRun(IngestionRunId),
    SourceSheet      NVARCHAR(120) NOT NULL,
    SourceCellRef    VARCHAR(20)   NOT NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_SalesObservation
        UNIQUE (CompanyId, MarketId, SkuId, WeekEndingDate, IngestionRunId),
    CONSTRAINT CK_SalesObservation_SellDays CHECK (SellDays >= 0)
);

CREATE INDEX IX_SalesObservation_Series
    ON fact.SalesObservation (CompanyId, MarketId, SkuId, WeekEndingDate DESC)
    INCLUDE (SalesCartons, SellDays, DailyRate, IsCensored, IsAnomaly)
    WHERE IsCurrent = 1;

CREATE INDEX IX_SalesObservation_Week
    ON fact.SalesObservation (WeekEndingDate, CompanyId, MarketId)
    WHERE IsCurrent = 1;

CREATE TABLE fact.StockSnapshot (
    StockSnapshotId  BIGINT IDENTITY PRIMARY KEY,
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
    StockoutCartons  DECIMAL(14,3) NULL,
    StockoutDays     DECIMAL(6,2)  NULL,
    IsBlankNotZero   BIT           NOT NULL DEFAULT 0,
    IsCurrent        BIT           NOT NULL DEFAULT 1,
    IngestionRunId   BIGINT        NULL REFERENCES stage.IngestionRun(IngestionRunId),
    SourceSheet      NVARCHAR(120) NULL,
    SourceRow        INT           NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_StockSnapshot
        UNIQUE (CompanyId, MarketId, SkuId, WeekEndingDate, IngestionRunId)
);

CREATE INDEX IX_StockSnapshot_Lookup
    ON fact.StockSnapshot (CompanyId, MarketId, SkuId, WeekEndingDate DESC)
    INCLUDE (ClosingCartons, SalesCartons, AvgDailySales)
    WHERE IsCurrent = 1;

-- The 'Order rec.' columns: when an order arrived, not what sold.
CREATE TABLE fact.OrderReceipt (
    OrderReceiptId   BIGINT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    OrderRef         VARCHAR(40)   NULL,              -- 'BBC 362', 'HS 1003', 'WIB 117'
    ReceivedDate     DATE          NOT NULL,
    ReceivedCartons  DECIMAL(14,3) NULL,
    WeekEndingDate   DATE          NOT NULL,
    IsCurrent        BIT           NOT NULL DEFAULT 1,
    IngestionRunId   BIGINT        NOT NULL REFERENCES stage.IngestionRun(IngestionRunId),
    SourceSheet      NVARCHAR(120) NOT NULL,
    SourceCellRef    VARCHAR(20)   NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_OrderReceipt
        UNIQUE (CompanyId, MarketId, SkuId, OrderRef, ReceivedDate, IngestionRunId)
);

-- Disruption annotations from row 1 of the * Sales tabs.
CREATE TABLE fact.SalesAnomaly (
    SalesAnomalyId   BIGINT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    SkuId            INT           NULL REFERENCES ref.Sku(SkuId),  -- NULL = market-wide
    WeekEndingDate   DATE          NOT NULL,
    AnomalyType      VARCHAR(30)   NOT NULL,   -- WEATHER | STOCKOUT | MISSING_DATA |
                                               -- CALENDAR | MARKET_SHIFT | PROMO | OTHER
    AnomalyText      NVARCHAR(400) NOT NULL,   -- verbatim from row 1
    ExcludeFromTraining BIT        NOT NULL DEFAULT 1,
    MatchMethod      VARCHAR(20)   NOT NULL,   -- RULE | AI_SUGGESTED | MANUAL
    ApprovedBy       NVARCHAR(200) NULL,
    IngestionRunId   BIGINT        NULL REFERENCES stage.IngestionRun(IngestionRunId),
    SourceSheet      NVARCHAR(120) NULL,
    SourceCellRef    VARCHAR(20)   NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

CREATE INDEX IX_SalesAnomaly_Week
    ON fact.SalesAnomaly (CompanyId, MarketId, WeekEndingDate, AnomalyType);

-- ============================================================
-- wf schema
-- ============================================================

CREATE TABLE wf.DemandForecast (
    DemandForecastId BIGINT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    ForecastWeekEnding DATE        NOT NULL,
    HorizonWeek      TINYINT       NOT NULL,          -- 1..6
    P10Cartons       DECIMAL(14,3) NULL,
    P50Cartons       DECIMAL(14,3) NULL,
    P90Cartons       DECIMAL(14,3) NULL,
    ExpectedSellDays DECIMAL(6,2)  NULL,
    Method           VARCHAR(40)   NOT NULL,          -- ETS | SEASONAL_NAIVE |
                                                      -- CROSTON | HIERARCHICAL
    TrainingWeeks    INT           NULL,
    ExcludedWeeks    INT           NULL,
    ModelVersion     VARCHAR(30)   NULL,
    GeneratedUtc     DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_DemandForecast
        UNIQUE (CompanyId, MarketId, SkuId, ForecastWeekEnding, ModelVersion)
);

CREATE INDEX IX_DemandForecast_Lookup
    ON wf.DemandForecast (CompanyId, MarketId, ForecastWeekEnding, HorizonWeek)
    INCLUDE (SkuId, P10Cartons, P50Cartons, P90Cartons);
```

**Views** — create via migration, not as EF query objects, unless the project already maps views:

```sql
-- Clean weekly series: the forecast input. Applies sell-day normalization,
-- censoring flags, anomaly exclusion, and successor stitching.
CREATE VIEW fact.SalesWeeklyClean
AS
WITH Stitched AS (
    SELECT
        so.CompanyId,
        so.MarketId,
        COALESCE(succ.SuccessorSkuId, so.SkuId) AS EffectiveSkuId,
        so.WeekEndingDate,
        so.SellDays,
        so.SalesCartons,
        so.DailyRate,
        so.IsCensored,
        so.IsAnomaly
    FROM fact.SalesObservation so
    LEFT JOIN ref.SkuSuccessor succ
           ON succ.PredecessorSkuId = so.SkuId
          AND so.WeekEndingDate >= succ.EffectiveFrom
    WHERE so.IsCurrent = 1
)
SELECT
    CompanyId, MarketId, EffectiveSkuId AS SkuId, WeekEndingDate,
    SellDays, SalesCartons, DailyRate, IsCensored, IsAnomaly,
    CASE WHEN IsCensored = 0 AND IsAnomaly = 0 THEN 1 ELSE 0 END AS IsTrainable
FROM Stitched;

-- Replaces the hand-maintained 'Avg sales' columns.
CREATE VIEW fact.SalesRollingAverage
AS
SELECT
    CompanyId, MarketId, SkuId, WeekEndingDate,
    AVG(DailyRate) OVER (
        PARTITION BY CompanyId, MarketId, SkuId
        ORDER BY WeekEndingDate
        ROWS BETWEEN 12 PRECEDING AND CURRENT ROW) AS AvgDailyRate13W,
    AVG(DailyRate) OVER (
        PARTITION BY CompanyId, MarketId, SkuId
        ORDER BY WeekEndingDate
        ROWS BETWEEN 51 PRECEDING AND CURRENT ROW) AS AvgDailyRate52W,
    COUNT(*) OVER (
        PARTITION BY CompanyId, MarketId, SkuId
        ORDER BY WeekEndingDate
        ROWS BETWEEN 12 PRECEDING AND CURRENT ROW) AS WeeksInWindow
FROM fact.SalesWeeklyClean
WHERE IsTrainable = 1;

-- Parse reconciliation: parsed lines vs the TOTAL row.
CREATE VIEW stage.vw_ParseReconciliation
AS
SELECT
    pl.IngestionRunId,
    pl.SheetName,
    SUM(CASE WHEN pl.IsTotalRow = 0 THEN pl.SalesCartons ELSE 0 END) AS SumParsed,
    SUM(CASE WHEN pl.IsTotalRow = 1 THEN pl.SalesCartons ELSE 0 END) AS StatedTotal,
    ABS(SUM(CASE WHEN pl.IsTotalRow = 0 THEN pl.SalesCartons ELSE 0 END)
      - SUM(CASE WHEN pl.IsTotalRow = 1 THEN pl.SalesCartons ELSE 0 END)) AS Delta
FROM stage.ParsedLine pl
GROUP BY pl.IngestionRunId, pl.SheetName;

-- History completeness per SKU.
CREATE VIEW fact.vw_SalesHistoryCoverage
AS
SELECT
    CompanyId, MarketId, SkuId,
    COUNT(*)                                          AS TotalWeeks,
    SUM(CASE WHEN SalesCartons > 0 THEN 1 ELSE 0 END) AS NonZeroWeeks,
    SUM(CASE WHEN IsCensored = 1 THEN 1 ELSE 0 END)   AS CensoredWeeks,
    SUM(CASE WHEN IsAnomaly = 1 THEN 1 ELSE 0 END)    AS AnomalyWeeks,
    MIN(WeekEndingDate)                               AS FirstWeek,
    MAX(WeekEndingDate)                               AS LastWeek,
    CAST(SUM(CASE WHEN SalesCartons > 0 THEN 1 ELSE 0 END) AS DECIMAL(6,3))
        / NULLIF(COUNT(*), 0)                         AS NonZeroRatio
FROM fact.SalesWeeklyClean
GROUP BY CompanyId, MarketId, SkuId;

-- Forecast readiness gate.
CREATE VIEW wf.vw_ForecastReadiness
AS
SELECT
    c.CompanyId, c.MarketId, c.SkuId, c.TotalWeeks, c.NonZeroRatio,
    CASE
        WHEN c.TotalWeeks >= 104 AND c.NonZeroRatio >= 0.60 THEN 'STATISTICAL'
        WHEN c.TotalWeeks >= 52  AND c.NonZeroRatio >= 0.30 THEN 'HIERARCHICAL'
        WHEN c.TotalWeeks >= 26                             THEN 'INTERMITTENT'
        ELSE 'INSUFFICIENT'
    END AS RecommendedMethod
FROM fact.vw_SalesHistoryCoverage c;
```

Seed `ref.SourceSystem` with: `STOCK_SALES`, `MARKET_SHEET`, `CONFIRMED_ORDERS`, `CIS`, `D365`.

---

## Phase 2 — Adapter abstraction

```csharp
public interface ISheetAdapter
{
    string AdapterKey { get; }
    bool CanHandle(string sheetName, SheetLayoutProbe probe);
    ParseResult Parse(Stream stream, ParseContext ctx, CancellationToken ct);
}

public sealed record ParseContext(
    long IngestionRunId,
    int CompanyId,
    int MarketId,
    DateOnly PeriodEnd,
    IReadOnlyDictionary<string, int> ColumnMap);

public sealed record ParseResult(
    IReadOnlyList<ParsedLineDto> Lines,
    IReadOnlyList<QuarantineDto> Quarantined,
    decimal? StatedTotal,
    IReadOnlyList<AnomalyDto> Anomalies);
```

**If the existing code already parses these sheets, do not throw it away.** Wrap the existing logic
in an adapter. Keep existing method signatures where possible. If the existing parser is one generic
method, split it into the eleven adapters below by **extracting** the existing per-tab logic, not by
writing new parsing code. If an adapter's tab already parses correctly, delegate to the existing code.

| # | AdapterKey | Source | Tab |
|---|---|---|---|
| 1 | `STOCK_SALES_BERMUDEZ` | Stock and Sales | `BERMUDEZ` |
| 2 | `STOCK_SALES_WIBISCO` | Stock and Sales | `WIBISCO` |
| 3 | `STOCK_SALES_HOLIDAY` | Stock and Sales | `HOLIDAY ` |
| 4 | `STOCK_SALES_SOLDANZA` | Stock and Sales | `SOLDANZA` |
| 5 | `STOCK_SALES_KISS` | Stock and Sales | `KISS` |
| 6 | `MARKET_SHEET_BBC` | Market Sheet | `BBC` |
| 7 | `MARKET_SHEET_HSL` | Market Sheet | `HSL` |
| 8 | `MARKET_SHEET_WIB` | Market Sheet | `WIB` |
| 9 | `MARKET_SHEET_SOLDANZA` | Market Sheet | `SOLDANZA` |
| 10 | `MARKET_SHEET_SALES_HISTORY` | Market Sheet | `* Sales` (4 tabs, one adapter) |
| 11 | `CONFIRMED_ORDERS` | Confirmed Orders | `Sheet0`–`Sheet6` |

Register in DI; select by `(SourceType, SheetName)` with normalized tab names.

**Layout probe** — never trust `UsedRange`:

```csharp
public static int FindLastDataRow(ISheet sheet, int keyColumn)
{
    for (int r = sheet.LastRowNum; r >= 1; r--)
    {
        var cell = sheet.GetRow(r)?.GetCell(keyColumn);
        if (cell is not null && cell.CellType != CellType.Blank)
            return r;
    }
    return 0;
}
```

---

## Phase 3 — Staging

1. Write every cell verbatim to `stage.RawRow` **before** any interpretation. Non-negotiable.
2. Write typed values to `stage.ParsedLine`.
3. Populate `SourceCellRef` (e.g. `'J8'`) on every parsed line — this is the lineage.
4. Apply the layout-hazard handling from the table above.
5. Mark the `TOTAL` row with `IsTotalRow = 1`. Do not ingest it as a SKU.

---

## Phase 4 — Reconciliation

| Delta (parsed sum vs stated TOTAL) | Action |
|---|---|
| `= 0` | Pass |
| `> 0` and `<= 0.5` | Pass with warning (rounding) |
| `> 0.5` | `wf.PlanException` code `PARSE_TOTAL_MISMATCH`; run status `QUARANTINED` |

A quarantined run must **not** promote to `fact.*`.

---

## Phase 5 — SKU resolution

```csharp
public interface ISkuResolver
{
    Task<ResolutionResult> ResolveAsync(
        string rawProductText, int companyId, int sourceSystemId, CancellationToken ct);
}

public sealed record ResolutionResult(
    int? SkuId,
    string MatchMethod,      // EXACT | NORMALIZED | AI_SUGGESTED | UNRESOLVED
    decimal Confidence,
    IReadOnlyList<SkuCandidate> Candidates);
```

Resolution order:

1. **Exact alias hit** on `ref.ProductAlias` → confidence `1.000`
2. **Normalized alias hit** (persisted `AliasNormalized`) → confidence `0.950`
3. **AI suggestion** (only if an AI client already exists in the project) → confidence `0.70–0.90`,
   `MatchMethod = 'AI_SUGGESTED'`, `ApprovedBy = NULL`
4. **Unresolved** → `wf.PlanException` code `UNRESOLVED_SKU`

Rules that must hold:

- An unresolved SKU **never silently drops**. The week is marked incomplete.
- An `AI_SUGGESTED` link is **provisional** — resolved only after human confirmation.
- Aliases are scoped by `(CompanyId, SourceSystemId, AliasNormalized)`.
- Renames are **never** inferred from string similarity; they require an explicit `ref.SkuSuccessor` row.
- Company comes from the tab; market from `A1` resolved through `ref.MarketAlias`.

If the project has no AI client, implement steps 1, 2, and 4 only, and leave a marked extension point
for step 3. Do not add an AI dependency that is not already present.

---

## Phase 6 — Promotion

Promote `stage.ParsedLine` → `fact.*` in a **single transaction per ingestion run**. Either the whole
week lands or none of it does.

```csharp
await using var tx = await _db.Database.BeginTransactionAsync(ct);

await _db.BulkInsertAsync(salesObservations, ct);
await _db.BulkInsertAsync(stockSnapshots, ct);
await _db.BulkInsertAsync(orderReceipts, ct);
await _db.BulkInsertAsync(salesAnomalies, ct);

await _db.Database.ExecuteSqlRawAsync(
    "UPDATE stage.IngestionRun SET Status = 'PROMOTED', CompletedUtc = SYSUTCDATETIME() " +
    "WHERE IngestionRunId = @p0", new object[] { runId }, ct);

await tx.CommitAsync(ct);
```

Targets: `fact.SalesObservation` (**append only** — never update `SalesCartons` in place),
`fact.StockSnapshot`, `fact.OrderReceipt`, `fact.SalesAnomaly`.

**Anomaly classification** from row 1 of each `* Sales` tab:

| Pattern | AnomalyType | ExcludeFromTraining |
|---|---|---|
| `hurricane`, `IRMA`, `MARIA`, `storm` | `WEATHER` | 1 |
| `LOW SALES DUE TO LOW STOCK` | `STOCKOUT` | 1 |
| `No Stock & Sales rec.` | `MISSING_DATA` | 1 |
| `OPENED LATE` | `CALENDAR` | 1 |
| `Bequai sales` | `MARKET_SHIFT` | 0 (informational) |

Unrecognized text goes to `ai.Interaction` with `Purpose = 'ANOMALY_DETECT'` if an AI client exists;
otherwise store it with `MatchMethod = 'RULE'` and `AnomalyType = 'OTHER'`.

**Re-upload handling:**

| Condition | Action |
|---|---|
| Same week, same SHA-256 | No-op. Return `200 OK` with the existing run id. |
| Same week, different hash | Supersede. Keep both. New run becomes current; old run marked `SUPERSEDED` and its `fact.SalesObservation` rows get `IsCurrent = 0`. |
| Different week | Normal append. |

Never silently overwrite.

---

## Phase 7 — Client → server flow

1. Upload returns **`202 Accepted`** with `{ runId, correlationId }` — not `200`. Parsing five tabs
   with five layouts is not a request-scoped operation.
2. Queue the parse using whatever background mechanism already exists (Hangfire, hosted service,
   Azure Queue, channel). **Do not introduce a new background framework.**
3. API surface — match the project's existing routing and response conventions:

| Method | Route | Purpose | Returns |
|---|---|---|---|
| `POST` | `/api/ingest/upload` | Manual file upload | `202` + `runId` |
| `GET` | `/api/ingest/runs/{runId}` | Run status | `IngestionRunDto` |
| `GET` | `/api/ingest/runs/{runId}/exceptions` | Unresolved items | `PlanExceptionDto[]` |
| `POST` | `/api/ingest/runs/{runId}/resolve-sku` | Planner resolves a SKU | `204` |
| `POST` | `/api/ingest/runs/{runId}/promote` | Force promotion after resolution | `202` |
| `GET` | `/api/sales/history/{companyId}/{marketId}/{skuId}` | History series | `SalesPointDto[]` |
| `GET` | `/api/forecast/{companyId}/{marketId}` | 6-week forecast | `ForecastDto[]` |

4. Background jobs — each idempotent and retryable:

| Job | Trigger | Retry |
|---|---|---|
| `ParseFileJob` | Queue message | 3× exponential |
| `ResolveSkusJob` | After parse | 3× |
| `PromoteFactsJob` | After resolve | 3× |
| `RebuildForecastJob` | After promote | 2× |
| `ReconcileOrphansJob` | Nightly timer | 1× |
| `GraphSubscriptionRenewJob` | Every 48h | 3× |

5. Trigger the forecast rebuild on **promotion completion**, not on a timer.

---

## Phase 8 — Tests

Golden-file tests using the real sample files in the repository:

| Test | Input | Assertion |
|---|---|---|
| `BermudezAdapter_GoldenFile` | `Stock and Sales 11TH JUNE 2026.xlsx` tab `BERMUDEZ` | 58 lines, `J8 = 161.13`, TOTAL `J64 = 2254.13` |
| `HolidayAdapter_GoldenFile` | same file, tab `HOLIDAY ` | 77 lines, trailing-space tab matched |
| `SoldanzaAdapter_GoldenFile` | same file, tab `SOLDANZA` | 12 lines, column offsets correct |
| `KissAdapter_GoldenFile` | same file, tab `KISS` | 24 lines |
| `WibiscoAdapter_GoldenFile` | same file, tab `WIBISCO` | 37 lines |
| `BbcSalesHistoryAdapter_GoldenFile` | `ST. VINCENT 15 JUNE 2026- Market Sheet.xlsx` tab `BBC Sales` | 461 raw weeks, `QS12 = 161` |
| `SolSalesOffsetAdapter_GoldenFile` | same file, tab `SOL Sales` | header found at row 11, not row 1 |
| `InflatedRangeGuard` | same file, tab `BBC` | last data row < 200, not 1,048,551 |

Plus three behavioural tests:

- Re-ingesting the same file twice produces no duplicate `fact.SalesObservation` rows.
- A `TOTAL` mismatch quarantines the run and promotes nothing.
- An unresolved SKU produces a `wf.PlanException` and does not drop the row.

Use the project's existing test framework. Do not add a new one.

---

## Phase 9 — Backfill

Implement as a **separate, explicitly invoked command** — never part of the normal ingestion path.

| Step | Action |
|---|---|
| 1 | Parse `* Sales` tabs with `MARKET_SHEET_SALES_HISTORY` |
| 2 | Create `ref.Sku` rows for every distinct product name found |
| 3 | Seed `ref.ProductAlias` with `MatchMethod = 'EXACT'` |
| 4 | Load `fact.SalesObservation` under a synthetic `BACKFILL` run |
| 5 | Load `fact.SalesAnomaly` from row-1 annotations |
| 6 | Run `ref.SkuAliasConflict` and resolve every row manually |
| 7 | Run `fact.vw_SalesHistoryCoverage`; confirm 461 weeks per SKU |
| 8 | Reconcile `fact.SalesRollingAverage` against the sheet's `Avg sales` columns |

**Step 8 is the acceptance test.** If the recomputed rolling average matches the hand-maintained one
within tolerance, the history loaded correctly. Report the comparison.

Do not run the backfill automatically. Provide the command; I will invoke it.

---

## Constraints

**Do not:**

- Rewrite the existing extraction flow. Extend it.
- Change unrelated code, formatting, or naming.
- Drop or rename existing tables or columns without explicit confirmation.
- Introduce a new Excel library, ORM, background framework, or test framework if one exists.
- Add an AI dependency that is not already in the project.
- Coerce free text to numbers, or treat blank as zero.
- Ingest the `TOTAL` row as a SKU.
- Update `fact.SalesObservation` rows in place.
- Infer a rename from string similarity.
- Run the backfill automatically.

**Do:**

- Complete Phase 0 and wait for confirmation before changing anything.
- Follow the project's existing conventions for naming, DI, logging, error handling, and tests.
- Report every place the existing code differs from this spec, and how you reconciled it.

---

## Deliverables

1. **Phase 0 report** — the two tables. *Stop and wait.*
2. **Migrations** — additive, reversible.
3. **Adapter layer** — `ISheetAdapter` + eleven adapters, wrapping existing logic where it exists.
4. **Staging** — `stage.RawRow` and `stage.ParsedLine` with `SourceCellRef` lineage.
5. **Reconciliation** — TOTAL check with quarantine on mismatch.
6. **Resolution** — `ISkuResolver` with the four-step order and safety rules.
7. **Promotion** — transactional, append-only, with re-upload supersede logic.
8. **API + jobs** — the surface and jobs above.
9. **Tests** — golden-file suite plus the three behavioural tests.
10. **Backfill command** — separate, manual, with the rolling-average acceptance check.
11. **Change log** — each change mapped to the phase that required it, plus anything not implemented
    and why.

---

## Definition of done

- [ ] Phase 0 report delivered and confirmed.
- [ ] Migrations apply cleanly to a database with existing data, and roll back cleanly.
- [ ] All eleven adapters parse their target tab and pass their golden-file test.
- [ ] `stage.RawRow` contains every cell verbatim before interpretation.
- [ ] `stage.ParsedLine.SourceCellRef` is populated on every non-header line.
- [ ] A `TOTAL` mismatch quarantines the run and promotes nothing.
- [ ] Re-ingesting the same file is a no-op; a corrected file supersedes with audit trail.
- [ ] `fact.SalesObservation` is append-only; no row is ever updated in place.
- [ ] An unresolved SKU raises `wf.PlanException` and does not drop the row.
- [ ] `ref.SkuAliasConflict` returns zero rows after the backfill.
- [ ] The backfill loads 461 weeks and the recomputed rolling average matches the sheet within tolerance.
- [ ] The full test suite passes.
- [ ] The change log is complete and every deviation is explained.

=== END PROMPT ===
