# Bermudez Group — Data Ingestion Flow & Sales History Architecture

**Companion document to:** [`architecture.md`](./architecture.md)
**Scope:** The ingestion pipeline from raw customer-uploaded Excel → SQL Server → sales history → forecast input
**Status:** Design — verified against actual source files
**Date:** 28 November 2026

---

## Table of Contents

1. [Why this document exists](#1-why-this-document-exists)
2. [The discovery — verified against your files](#2-the-discovery--verified-against-your-files)
3. [Question 1 — Can we maintain sales history from the uploaded file?](#3-question-1--can-we-maintain-sales-history-from-the-uploaded-file)
4. [Question 2 — Company mapping and product redundancy](#4-question-2--company-mapping-and-product-redundancy)
5. [Question 3 — Is the history suitable for 6-week forecasting?](#5-question-3--is-the-history-suitable-for-6-week-forecasting)
6. [The complete ingestion pipeline](#6-the-complete-ingestion-pipeline)
7. [Client → server flow, end to end](#7-client--server-flow-end-to-end)
8. [Updated SQL Server schema](#8-updated-sql-server-schema)
9. [What changed vs `architecture.md`](#9-what-changed-vs-architecturemd)
10. [Implementation notes](#10-implementation-notes)
11. [Open questions](#11-open-questions)

---

## 1. Why this document exists

`architecture.md` describes the whole solution. This document goes **one level deeper on a single
thread**: the path a number takes from a cell in a customer's spreadsheet to a row that a forecast
model can trust.

That thread matters more than it first appears, because of one fact:

> **The sales history does not exist in the source file.**
> `Stock and Sales` contains exactly **one week** of sales. The 461-week history lives only in the
> `Market Sheet`, which is a hand-maintained artifact. If ingestion does not capture the week on
> arrival, the history is lost forever.

Everything else in this document follows from that.

---

## 2. The discovery — verified against your files

### 2.1 The numeric proof

`Stock and Sales 11TH JUNE 2026.xlsx` → tab `BERMUDEZ` → column **J** (header `4-10 JUNE`, sell days = 5):

| SKU (column A) | Stock & Sales `J` | Market Sheet `BBC Sales` col `QS` (2026-06-11) |
|---|---|---|
| `CRIX 48 x 3oz Slugs NEW` | 161.13 | **161** |
| `CRIX 4 x 9oz Slugs NEW` | 172 | 172 |
| `CRIX 16 x 10oz Slugs NEW` | 423.56 | 423.56 |

The `Market Sheet` value is the `Stock and Sales` value, carried forward by hand.

### 2.2 The structural proof

`BBC Sales` is **two stacked time series sharing one date axis**:

```
col B   → 2017-08-24   ┐
   ...                 │  461 raw weekly columns
col QS  → 2026-06-11   ┘  row 3 = "Sell Days", row 4 = 3 / 6 / 5
col QT  → (blank)         ← separator column
col QU  → 2017-10-09   ┐
   ...                 │  454 columns
col AIF → 2026-06-11   ┘  row 3 = "Avg sales"
```

| Region | Columns | Row 3 label | Meaning |
|---|---|---|---|
| Raw actuals | B → QS | `Sell Days` | One column per week, actual cartons sold |
| Separator | QT | — | Visual break |
| Rolling average | QU → AIF | `Avg sales` | Derived rolling average, same date axis |

**The raw series is literally the append target for the `Sales ctn` column of `Stock and Sales`.**
Someone has been doing this by hand for **461 weeks** — roughly nine years.

### 2.3 Sell days is part of the fact

Look at the last three raw columns:

| Column | Date | Sell Days | `CRIX 48 x 3oz` |
|---|---|---|---|
| QQ | 2026-05-28 | **3** | 134 |
| QR | 2026-06-04 | **6** | 209 |
| QS | 2026-06-11 | **5** | 161 |

A 3-day week and a 6-day week are **not comparable**. This is precisely why the `Avg sales` series
exists — it is a hand-built normalization. The system must do this properly:

```
DailyRate = SalesCartons / SellDays
```

### 2.4 The history is annotated with disruptions

Row 1 of `BBC Sales` is a free-text annotation band:

```
A1 = 'LOW SALES DUE TO LOW STOCK QTY'
B1 = '4 days due to Harvey'
D1 = 'IRMA'
F1 = 'hurricane Maria delayed opening'
T1 = 'No Stock & Sales rec.'
V1 = 'OPENED LATE'
Y1 = 'Bequai sales'
```

These mark weeks that **must not be treated as normal demand**. Irma and Maria (Sept 2017) are
visible as a demand collapse in the data. If these weeks are fed to a model unlabelled, the model
learns that hurricanes are normal.

### 2.5 The SKU naming problem is structural, not cosmetic

Between `Stock and Sales` `BERMUDEZ` (58 SKU rows) and `Market Sheet` `BBC Sales` (118 SKU rows):

- **23** match by exact name
- **35** do not match at all

| Stock and Sales | Market Sheet | Nature of difference |
|---|---|---|
| `Crix STEEL PAN TIN 6X8X3oz` | `Crix Steel Pan Tins 6x8x3oz` | plural + spacing |
| `LAVA BITS CHOCOLATE` | `Lava Bits Chocolate 24x150g` | pack size added |
| `Nibbles Chocolate Chip 24x60gms` | `Nibbles Chocolate Chip 24x60gms NEW` | `NEW` suffix |
| `Dixee Crackers 48 x 3oz Slugs` | `Dixee Crackers 48 x 3oz Slugs NEW` | `NEW` suffix |
| `Caribbean Delight Chocolate 20x145g` | `Caribbean Delight Brownie 20x145g` | **different product** |
| `CRIX Bran & Oats 4 x 10oz` | `Crix Bran & Oats 15 x 10 oz` | **different pack** |

The last two rows are the danger. `Caribbean Delight Chocolate` and `Caribbean Delight Brownie` are
**different SKUs** — a fuzzy matcher would merge them and corrupt the history. Meanwhile
`Dixee Crackers 48 x 3oz Slugs` and `...Slugs NEW` are almost certainly the **same** product renamed.

**String matching cannot solve this. It requires a three-layer identity model.** See §4.

### 2.6 Source file inventory (verified)

| File | Tabs | Layout notes |
|---|---|---|
| `Stock and Sales 11TH JUNE 2026.xlsx` | `BERMUDEZ` (65×19), `WIBISCO` (43×18), `HOLIDAY ` (83×20), `SOLDANZA` (18×17), `KISS` (30×20) | 5 different layouts. Note trailing space in `HOLIDAY `. |
| `ST. VINCENT 15 JUNE 2026- Market Sheet.xlsx` | `BBC`, `BBC Sales`, `HSL`, `HSL Sales`, `WIB`, `WIB Sales`, `SOLDANZA`, `SOL Sales`, `LOG` | `BBC` reports inflated range `A1:OX1048551`. `SOL Sales` has a 9-row blank header offset. |
| `HSL Confirmed Orders and Projections WB 1 JULY 2026.xls` | `Sheet0`–`Sheet6` | Legacy `.xls`. One column = one shipment/container. |

**Column layout differences across the 5 Stock and Sales tabs:**

| Tab | Product col | Opening | Order rec. cols | Sales cols | Closing | Physical | Avg Dly | Stockout |
|---|---|---|---|---|---|---|---|---|
| `BERMUDEZ` | A | B | C–F | H–J | K | L | P | Q, R |
| `WIBISCO` | A | B | C–E | G–I | J | K | O | P, Q |
| `HOLIDAY ` | A | B | C–F | I–K | L | M | Q | R, S |
| `SOLDANZA` | A | B | C–D | F–H | I | J | N | O, P |
| `KISS` | A | B | C–E | H–J | K | L | Q | R, S |

**This is why there are five adapters, not one.** The column offsets differ by tab.

---

## 3. Question 1 — Can we maintain sales history from the uploaded file?

### 3.1 Answer

**Yes — and it is the single highest-value thing in the whole system, because it is the only place
the history can come from.**

### 3.2 The core insight

The source file is a **snapshot**, not a delta. It contains one week of sales. The history exists
only in the `Market Sheet`, which is a hand-maintained artifact that will not survive the transition
to a system.

Therefore ingestion must do **two** things, not one:

```mermaid
flowchart LR
    A["Stock and Sales<br/>uploaded weekly"] --> B["Parse<br/>stage.RawRow"]
    B --> C["Resolve SKU<br/>+ company + market"]
    C --> D["fact.SalesObservation<br/>APPEND one week"]
    D --> E["fact.SalesWeekly<br/>materialized view<br/>461+ weeks"]
    E --> F["Forecast input"]
    C --> G["fact.StockSnapshot<br/>opening / closing / physical"]
    C --> H["fact.OrderReceipt<br/>Order rec. columns"]
    C --> I["fact.SalesAnomaly<br/>from row-1 annotations"]
```

### 3.3 The append-only rule

`fact.SalesObservation` is **never updated, only inserted**. Each row is:

```
(CompanyId, MarketId, SkuId, WeekEndingDate, SellDays, SalesCartons,
 SourceFileId, SourceCellRef)
```

`SourceCellRef` = `'BERMUDEZ'!J8`. That is the lineage — you can always prove where a number came
from.

**Idempotency key:** `(CompanyId, MarketId, SkuId, WeekEndingDate, SourceFileId)`.
Re-ingesting the same file is a no-op.

### 3.4 Three things that are easy to miss

#### (a) `SellDays` must be captured

Without it, a 3-day week looks like a demand collapse. Store it, and normalize:

```
DailyRate = SalesCartons / SellDays
```

#### (b) The `Date rec.` columns are a different fact

Row 2/3 of each tab carries `Date rec.` headers with dates (e.g. `2026-06-04`, `2026-06-08`).
These are the **receipt dates of the orders that arrived that week**. They are not sales. They
belong in `fact.OrderReceipt`, keyed to the order reference in row 5 (`BBC 362`, `HS 1003`, `WIB 117`).

#### (c) The `TOTAL` row is a reconciliation check, not a SKU

Row 64 of `BERMUDEZ` is `TOTAL` with `B64 = 4626.41`, `J64 = 2254.13`, `K64 = 3522.28`.

**Do not ingest it as a SKU.** Ingest it as a check:

```sql
-- Reconciliation assertion after parse
SUM(parsed.SalesCartons) = TOTAL.J64
```

If it fails, raise `wf.PlanException` with code `PARSE_TOTAL_MISMATCH`. This catches parse errors
immediately, before bad data reaches the forecast.

### 3.5 The one real hazard — re-upload

The file is a snapshot. If a customer re-uploads a corrected file for the same week, you get a
conflict.

**Rule:**

| Condition | Action |
|---|---|
| Same week, same SHA-256 hash | No-op. Return `200 OK` with the existing `IngestionRunId`. |
| Same week, different hash | **Supersede.** Keep both. New run becomes current. Old run marked `SUPERSEDED`. |
| Different week | Normal append. |

Never silently overwrite. The superseded run stays queryable, and `fact.SalesObservation` carries
`IsCurrent` so the forecast reads only the current version.

### 3.6 What the history looks like once captured

```mermaid
flowchart TD
    subgraph W1["Week 1 ingest"]
        A1["Stock and Sales<br/>4-10 JUNE"] --> B1["fact.SalesObservation<br/>58 rows, WeekEnding=2026-06-11"]
    end
    subgraph W2["Week 2 ingest"]
        A2["Stock and Sales<br/>11-17 JUNE"] --> B2["fact.SalesObservation<br/>58 rows, WeekEnding=2026-06-18"]
    end
    subgraph W3["Week N ingest"]
        A3["Stock and Sales<br/>..."] --> B3["fact.SalesObservation<br/>58 rows"]
    end
    B1 --> C["fact.SalesWeekly<br/>materialized view"]
    B2 --> C
    B3 --> C
    C --> D["461+ weeks<br/>per SKU per market"]
    D --> E["Forecast"]
```

After 52 weeks of operation you have a self-maintained history that no longer depends on anyone
hand-editing a spreadsheet.

---

## 4. Question 2 — Company mapping and product redundancy

### 4.1 Answer

**Yes — and "redundancy" is the right instinct, because the same product genuinely appears under
different names in different files.**

### 4.2 Why string matching fails

Measured against your files:

- 58 SKU rows in `Stock and Sales` `BERMUDEZ`
- 118 SKU rows in `Market Sheet` `BBC Sales`
- **23** exact-name matches
- **35** non-matches

The non-matches fall into four classes, and only two of them are safe to auto-resolve:

| Class | Example | Safe to auto-merge? |
|---|---|---|
| **Cosmetic** | `Crix STEEL PAN TIN 6X8X3oz` ↔ `Crix Steel Pan Tins 6x8x3oz` | Yes — normalization handles it |
| **Pack size added** | `LAVA BITS CHOCOLATE` ↔ `Lava Bits Chocolate 24x150g` | Yes — if pack is a separate dimension |
| **Rename / version** | `Dixee Crackers 48 x 3oz Slugs` ↔ `...Slugs NEW` | Only via explicit successor link |
| **Genuinely different** | `Caribbean Delight Chocolate` ↔ `Caribbean Delight Brownie` | **Never** — must stay separate |

A fuzzy matcher would merge the last class and silently corrupt nine years of history.

### 4.3 The three-layer identity model

```mermaid
erDiagram
    ref_Company ||--o{ ref_Sku : "owns"
    ref_Company ||--o{ ref_ProductAlias : "scopes"
    ref_Sku ||--o{ ref_ProductAlias : "is known as"
    ref_Sku ||--o{ ref_SkuPack : "sold in"
    ref_Sku ||--o{ ref_SkuSuccessor : "superseded by"
    ref_Sku ||--o{ fact_SalesObservation : "measured by"
    ref_SourceSystem ||--o{ ref_ProductAlias : "originates"
```

#### Layer 1 — `ref.Sku` (canonical product identity)

One row per real product. This identity never changes.

#### Layer 2 — `ref.ProductAlias` (the redundancy)

Many names → one SKU, scoped by company and source system.

```sql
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
    ApprovedBy       NVARCHAR(200) NULL,
    ApprovedUtc      DATETIME2(3)  NULL,
    IsActive         BIT           NOT NULL DEFAULT 1,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_ProductAlias UNIQUE (CompanyId, SourceSystemId, AliasNormalized)
);
```

**This is the table that makes redundancy safe.** `Crix STEEL PAN TIN 6X8X3oz` and
`Crix Steel Pan Tins 6x8x3oz` are two alias rows pointing at one `SkuId`.

The unique constraint is on `(CompanyId, SourceSystemId, AliasNormalized)` — so the same alias text
cannot mean two things within one source, but the same product can have many aliases.

#### Layer 3 — `ref.SkuPack` (pack size as a separate dimension)

`CRIX Bran & Oats 4 x 10oz`, `15 x 10 oz`, and `24 x 5 oz` are three packs of one product.

If pack is baked into the SKU name you can never aggregate them. If it is a column you can.

```sql
CREATE TABLE ref.SkuPack (
    SkuPackId        INT IDENTITY PRIMARY KEY,
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    PackCode         VARCHAR(30)   NOT NULL,   -- 4x10OZ, 15x10OZ, 24x5OZ
    PackDescription  NVARCHAR(120) NOT NULL,   -- '4 x 10 oz'
    UnitsPerCase     INT           NULL,
    UnitWeightG      DECIMAL(10,3) NULL,
    CaseWeightKg     DECIMAL(10,4) NULL,
    CaseVolumeCb     DECIMAL(10,6) NULL,       -- cubic feet per carton
    IsDefault        BIT           NOT NULL DEFAULT 0,
    CONSTRAINT UQ_SkuPack UNIQUE (SkuId, PackCode)
);
```

`CaseVolumeCb` and `CaseWeightKg` are needed in Phase 3 for container fill. Storing them here means
the fill engine never has to guess.

#### Layer 4 — `ref.SkuSuccessor` (genuine discontinuations)

```sql
CREATE TABLE ref.SkuSuccessor (
    PredecessorSkuId INT  NOT NULL REFERENCES ref.Sku(SkuId),
    SuccessorSkuId   INT  NOT NULL REFERENCES ref.Sku(SkuId),
    EffectiveFrom    DATE NOT NULL,
    Reason           NVARCHAR(200) NULL,
    CreatedUtc       DATETIME2(3) NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT PK_SkuSuccessor PRIMARY KEY (PredecessorSkuId, SuccessorSkuId, EffectiveFrom),
    CONSTRAINT CK_SkuSuccessor_NoSelf CHECK (PredecessorSkuId <> SuccessorSkuId)
);
```

This lets you say *"`Dixee Crackers 48 x 3oz Slugs` became `...Slugs NEW` on 2024-03-01"* and
**stitch the two histories into one continuous series for forecasting** — without ever merging the
underlying facts. That is the honest way to handle a rename.

### 4.4 The resolution state machine

```mermaid
flowchart TD
    A["Raw product text<br/>'Crix STEEL PAN TIN 6X8X3oz'"] --> B{"Exact alias hit?"}
    B -->|yes| C["SkuId resolved<br/>confidence 1.000"]
    B -->|no| D{"Normalized alias hit?"}
    D -->|yes| C2["SkuId resolved<br/>confidence 0.950"]
    D -->|no| E["AI-2 suggests candidates<br/>+ fuzzy score"]
    E --> F{"Top score > 0.90?"}
    F -->|yes| G["Auto-link<br/>MatchMethod=AI_SUGGESTED<br/>confidence 0.70-0.90<br/>ApprovedBy=NULL"]
    F -->|no| H["wf.PlanException<br/>UNRESOLVED_SKU"]
    H --> I["Planner resolves in UI"]
    I --> J["Write ref.ProductAlias<br/>MatchMethod=MANUAL<br/>ApprovedBy=planner"]
    G --> K["Write ref.ProductAlias"]
    C --> L["fact.SalesObservation"]
    C2 --> L
    K --> L
    J --> L
```

### 4.5 The rules that keep this safe

| Rule | Rationale |
|---|---|
| **An unresolved SKU never silently drops** | It goes to `wf.PlanException` and the week is marked incomplete. |
| **AI-suggested links are not "resolved"** | `ApprovedBy IS NULL` means the link is provisional. It counts as resolved only after human confirmation. |
| **Confidence is stored, not just used** | Every alias carries `Confidence` and `MatchMethod` so you can audit how a link was made. |
| **Aliases are scoped by company + source** | The same text can legitimately mean different things in different companies. |
| **Successor links are explicit and dated** | Renames are never inferred from string similarity. |

### 4.6 The conflict detector

A view that surfaces the dangerous class of error before it corrupts a forecast:

```sql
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
```

Any row returned here is a case where one alias text maps to two SKUs. That is how you catch the
`Caribbean Delight Chocolate` / `Brownie` class of error.

### 4.7 Company mapping

Company is **not** derived from the file name. It is derived from the tab:

| Source | Tab | Company |
|---|---|---|
| Stock and Sales | `BERMUDEZ` | BBC |
| Stock and Sales | `WIBISCO` | WIB |
| Stock and Sales | `HOLIDAY ` | HSL |
| Stock and Sales | `SOLDANZA` | SOLDANZA |
| Stock and Sales | `KISS` | KISS |
| Market Sheet | `BBC`, `BBC Sales` | BBC |
| Market Sheet | `HSL`, `HSL Sales` | HSL |
| Market Sheet | `WIB`, `WIB Sales` | WIB |
| Market Sheet | `SOLDANZA`, `SOL Sales` | SOLDANZA |

Market is derived from cell `A1` (`MARKET:  ST VINCENT`) — with the caveat that this is free text
and must be resolved against `ref.Market` via an alias table, exactly like SKUs.

**Note:** `HOLIDAY ` has a trailing space. Tab matching must be normalized.

---

## 5. Question 3 — Is the history suitable for 6-week forecasting?

### 5.1 Answer

**Yes — but only after handling four things that will otherwise make the forecast worse than a
naive average.**

The history is genuinely good: **461 weeks, ~9 years, weekly granularity, with sell-days already
recorded**. That is a strong base. But raw weekly cartons is not a usable series.

### 5.2 Problem 1 — Sell days vary

| Column | Date | Sell Days | `CRIX 48 x 3oz` |
|---|---|---|---|
| QQ | 2026-05-28 | 3 | 134 |
| QR | 2026-06-04 | 6 | 209 |
| QS | 2026-06-11 | 5 | 161 |

A 3-day week is not a demand signal.

**Fix:** forecast on `DailyRate = SalesCartons / SellDays`, then multiply back by expected sell days
for the target week. This alone removes a large chunk of spurious variance.

### 5.3 Problem 2 — Stockouts censor demand

`Stock and Sales` carries `Qty Ctns Stock out` and `# of Days Stock Out` columns.

When stock is out, sales are **not** demand — they are supply. If you forecast on censored sales you
will systematically under-forecast your best sellers.

**Fix:** flag censored weeks and either exclude them or use a censored-demand estimator.

This is the single most common forecasting mistake in distribution planning, and your data already
tells you which weeks are affected.

### 5.4 Problem 3 — The history is full of annotated disruptions

Row 1 of `BBC Sales`:

```
A1 = 'LOW SALES DUE TO LOW STOCK QTY'
B1 = '4 days due to Harvey'
D1 = 'IRMA'
F1 = 'hurricane Maria delayed opening'
T1 = 'No Stock & Sales rec.'
V1 = 'OPENED LATE'
Y1 = 'Bequai sales'
```

These are **human annotations marking weeks that must not be treated as normal**.

**Fix:** a `fact.SalesAnomaly` table keyed to `(SkuId, WeekEndingDate)` with a type and an
`ExcludeFromTraining` flag. Ingest these annotations from row 1 — they are already there, just
unstructured.

### 5.5 Problem 4 — The `Avg sales` series is not a forecast input

Columns `QU` → `AIF` are a rolling average maintained by hand. It is a **derived** artifact.

**Fix:** recompute it in SQL from `fact.SalesObservation` and treat the sheet's version as a
reconciliation target, not a source. Otherwise you inherit whatever errors accumulated over 454
columns.

### 5.6 The forecasting design

```mermaid
flowchart TD
    A["fact.SalesObservation<br/>461 weeks"] --> B["Clean<br/>÷ sell days, flag censored,<br/>exclude anomalies"]
    B --> C["fact.SalesWeeklyClean<br/>DailyRate series"]
    C --> D["Stitch successors<br/>ref.SkuSuccessor"]
    D --> E["Feature build<br/>lag, rolling mean,<br/>seasonality, holiday, trend"]
    E --> F{"Series length<br/>& stability"}
    F -->|"≥ 104 wks, stable"| G["Statistical baseline<br/>ETS / seasonal naive<br/>+ prediction intervals"]
    F -->|"< 104 wks or erratic"| H["Hierarchical fallback<br/>SKU → pack → brand → company"]
    G --> I["wf.DemandForecast<br/>6 weeks + interval"]
    H --> I
    I --> J["Planner review<br/>override + reason"]
    J --> K["wf.Proposal"]
```

### 5.7 Two design choices that matter more than the algorithm

#### (a) Forecast at the right grain

With 461 weeks you have enough for a statistical model on high-volume SKUs. For slow movers — and
there are many, given the number of `0` rows in your data — do not force a per-SKU model.

Forecast at brand/pack level and disaggregate by recent share. A hierarchical approach with
reconciliation beats 58 independent noisy models.

#### (b) Always produce an interval, not a point

`wf.DemandForecast` carries `P10 / P50 / P90`, not a single number.

The planner's job is to pick a service level; the model's job is to describe the distribution.

This is also what makes the proposal **defensible**:

> "We ordered 400 because P90 is 412 and transit is 6 days."

That is an argument you can have with a customer. *"The model said 400"* is not.

### 5.8 Keep the human in the loop with a reason code

Every override writes to `wf.DecisionLogEntry` — the structured replacement for the `LOG` sheet.

Over time that table becomes the training signal for whether the model is systematically biased, and
it is the institutional memory the SOW does not currently capture.

### 5.9 Forecast readiness checklist

| Check | Threshold | Action if failed |
|---|---|---|
| Weeks of history | ≥ 104 for statistical model | Fall back to hierarchical |
| Non-zero weeks | ≥ 60% | Treat as intermittent; use Croston-class method |
| Censored weeks | Flagged | Exclude from training |
| Anomaly weeks | Flagged | Exclude from training |
| Successor chain | Resolved | Stitch before training |
| Sell days | Present for all weeks | Reject week; raise exception |

---

## 6. The complete ingestion pipeline

### 6.1 Stage overview

```mermaid
flowchart TD
    S1["1. RECEIVE<br/>file lands in SharePoint / upload"] --> S2["2. REGISTER<br/>hash, archive to Blob, stage.IngestionRun"]
    S2 --> S3["3. PARSE<br/>adapter per tab → stage.RawRow"]
    S3 --> S4["4. INTERPRET<br/>typed stage.ParsedLine"]
    S4 --> S5["5. RECONCILE<br/>TOTAL row check"]
    S5 --> S6["6. RESOLVE<br/>SKU + company + market"]
    S6 --> S7["7. PROMOTE<br/>fact.* tables"]
    S7 --> S8["8. ANNOTATE<br/>anomalies from row 1"]
    S8 --> S9["9. REBUILD<br/>forecast"]
    S9 --> S10["10. NOTIFY<br/>planner workbench"]
```

### 6.2 Stage 1 — Receive

Two entry points:

| Channel | Mechanism | Notes |
|---|---|---|
| **SharePoint / OneDrive** | Microsoft Graph change notification (webhook) | Primary channel. Customers already drop files here. |
| **Manual upload** | `POST /api/ingest/upload` (multipart) | Fallback for ad-hoc files. |

Both converge on the same handler.

### 6.3 Stage 2 — Register

```mermaid
sequenceDiagram
    participant C as Channel (Graph / Upload)
    participant H as IngestHandler
    participant B as Azure Blob
    participant DB as SQL Server

    C->>H: File stream + metadata
    H->>H: Compute SHA-256
    H->>DB: SELECT stage.IngestionRun WHERE FileHash = ?
    alt Hash exists
        DB-->>H: Existing run
        H-->>C: 200 OK (idempotent no-op)
    else New file
        H->>B: Upload immutable copy
        B-->>H: BlobPath
        H->>DB: INSERT stage.IngestionRun (Status=RECEIVED)
        H->>DB: INSERT audit.DataLineage
        H-->>C: 202 Accepted { runId, correlationId }
    end
```

**The file is archived before it is parsed.** If parsing fails, the original is still recoverable.

### 6.4 Stage 3 — Parse

The adapter is selected by `(SourceType, SheetName)`:

```csharp
public interface ISheetAdapter
{
    string AdapterKey { get; }              // "STOCK_SALES_BERMUDEZ"
    bool CanHandle(string sheetName, SheetLayoutProbe probe);
    ParseResult Parse(Stream stream, ParseContext ctx, CancellationToken ct);
}
```

**Eleven adapters for Phase 1:**

| # | Adapter key | Source | Tab |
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

**Every cell is written to `stage.RawRow` verbatim before any interpretation.** This is
non-negotiable for a system whose output goes to customers.

**Layout detection must be defensive:**

| Hazard | Handling |
|---|---|
| `BBC` reports `A1:OX1048551` | Never trust `UsedRange`. Scan for the last non-empty row in column A. |
| `SOL Sales` has 9 blank header rows | Probe for the first row containing a date in row 11. |
| `HOLIDAY ` trailing space | Normalize tab names before matching. |
| Merged cells | Read the top-left value; record `IsMerged = 1`. |
| Blank ≠ zero | Record `RawValueType = 'BLANK'` distinctly from `0`. |
| Free text in numeric columns (`opened 29/5`, `DELAYED`) | Quarantine with `TYPE_MISMATCH`, do not coerce. |

### 6.5 Stage 4 — Interpret

`stage.ParsedLine` holds typed values with a pointer back to the raw cell:

```sql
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
    SourceCellRef    VARCHAR(20)   NULL,   -- 'J8'
    IsTotalRow       BIT           NOT NULL DEFAULT 0,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);
```

### 6.6 Stage 5 — Reconcile

```sql
-- Assertion: parsed lines must sum to the TOTAL row
WITH Parsed AS (
    SELECT SUM(SalesCartons) AS SumSales
    FROM stage.ParsedLine
    WHERE IngestionRunId = @runId AND IsTotalRow = 0
),
Stated AS (
    SELECT SalesCartons AS StatedSales
    FROM stage.ParsedLine
    WHERE IngestionRunId = @runId AND IsTotalRow = 1
)
SELECT
    p.SumSales,
    s.StatedSales,
    ABS(p.SumSales - s.StatedSales) AS Delta
FROM Parsed p CROSS JOIN Stated s;
```

| Delta | Action |
|---|---|
| `= 0` | Pass |
| `> 0` and `≤ 0.5` | Pass with warning (rounding) |
| `> 0.5` | `wf.PlanException` code `PARSE_TOTAL_MISMATCH`, run status `QUARANTINED` |

### 6.7 Stage 6 — Resolve

The state machine from §4.4. Outputs:

- `stage.ParsedLine.SkuId` populated where resolved
- `ref.ProductAlias` rows written for new resolutions
- `wf.PlanException` rows for unresolved

### 6.8 Stage 7 — Promote

```mermaid
flowchart LR
    A["stage.ParsedLine"] --> B["fact.SalesObservation"]
    A --> C["fact.StockSnapshot"]
    A --> D["fact.OrderReceipt"]
    A --> E["fact.SalesAnomaly"]
    B --> F["audit.DataLineage"]
    C --> F
    D --> F
    E --> F
```

Promotion is **transactional per ingestion run**. Either the whole week lands or none of it does.

### 6.9 Stage 8 — Annotate

Row 1 of each `* Sales` tab is parsed for disruption annotations:

| Pattern | AnomalyType | ExcludeFromTraining |
|---|---|---|
| `hurricane`, `IRMA`, `MARIA`, `storm` | `WEATHER` | 1 |
| `LOW SALES DUE TO LOW STOCK` | `STOCKOUT` | 1 |
| `No Stock & Sales rec.` | `MISSING_DATA` | 1 |
| `OPENED LATE` | `CALENDAR` | 1 |
| `Bequai sales` | `MARKET_SHIFT` | 0 (informational) |

Unrecognized text goes to `ai.Interaction` with `Purpose = 'ANOMALY_DETECT'` for classification,
with the result written back as `MatchMethod = 'AI_SUGGESTED'` pending human confirmation.

### 6.10 Stage 9 — Rebuild forecast

Triggered by promotion completion, not by a timer. The forecast is a function of the observation
set; when the set changes, the forecast is stale.

### 6.11 Stage 10 — Notify

SignalR push to the planner workbench, plus an entry in the cycle's activity feed.

---

## 7. Client → server flow, end to end

```mermaid
sequenceDiagram
    autonumber
    participant U as Planner (Browser)
    participant MVC as ASP.NET Core MVC
    participant API as Ingest API
    participant Q as Job Queue
    participant P as Parser (Adapter)
    participant R as SKU Resolver
    participant DB as SQL Server
    participant AI as Azure OpenAI
    participant F as Forecast Engine

    U->>MVC: Upload Stock and Sales .xlsx
    MVC->>API: POST /api/ingest/stock-sales (multipart)
    API->>DB: stage.IngestionRun (hash, uploader, period)
    Note over API,DB: Idempotency check on SHA-256.<br/>Duplicate hash → 200, no reprocess.
    API->>DB: audit.DataLineage (file → cells)
    API-->>MVC: 202 Accepted { runId, correlationId }
    API->>Q: Enqueue ParseFile(runId)

    Q->>P: ParseFile
    P->>DB: stage.RawRow (cell-level, verbatim)
    P->>P: Detect tab layout (5 variants)
    P->>DB: stage.ParsedLine (typed, per tab)
    P->>DB: Reconciliation check vs TOTAL row
    alt TOTAL mismatch
        P->>DB: wf.PlanException (PARSE_TOTAL_MISMATCH)
    end

    Q->>R: ResolveSkus(runId)
    R->>DB: Lookup ref.ProductAlias (exact → normalized)
    alt Unresolved
        R->>AI: AI-2 suggest candidates
        AI-->>R: ranked candidates + confidence
        R->>DB: wf.PlanException (UNRESOLVED_SKU)
    end
    R->>DB: fact.SalesObservation (APPEND)
    R->>DB: fact.StockSnapshot
    R->>DB: fact.OrderReceipt
    R->>DB: fact.SalesAnomaly (from row-1 annotations)

    Q->>F: RebuildForecast(companyId, marketId)
    F->>DB: Read fact.SalesWeeklyClean
    F->>F: Clean → stitch → feature → model
    F->>DB: wf.DemandForecast (P10/P50/P90, 6 weeks)

    U->>MVC: Open planning workbench
    MVC->>DB: Read forecast + stock + policy
    MVC-->>U: Proposal grid (editable)
    U->>MVC: Override qty + reason
    MVC->>DB: wf.DecisionLogEntry
    MVC->>DB: wf.ApprovalEvent
    MVC->>DB: wf.Proposal (status = APPROVED)
```

### 7.1 The five things that make this flow correct

| # | Rule | Why |
|---|---|---|
| 1 | **Upload returns `202`, not `200`** | Parsing 5 tabs with 5 layouts is not a request-scoped operation. Queue it, return a `correlationId`, let the UI poll or use SignalR. |
| 2 | **`stage.RawRow` stores every cell verbatim before interpretation** | When a number looks wrong in three months, you can prove what the file actually said. |
| 3 | **Idempotency on file hash** | Customers will re-upload. Same hash → no-op. Different hash, same week → supersede with audit trail. |
| 4 | **SKU resolution is a separate, retryable step** | It is the step most likely to need human input, so it must not block the parse or lose the raw data. |
| 5 | **Forecast rebuild is triggered by ingest completion** | The forecast is a function of the observation set. When the set changes, the forecast is stale. |

### 7.2 API surface

| Method | Route | Purpose | Returns |
|---|---|---|---|
| `POST` | `/api/ingest/upload` | Manual file upload | `202` + `runId` |
| `GET` | `/api/ingest/runs/{runId}` | Run status | `IngestionRunDto` |
| `GET` | `/api/ingest/runs/{runId}/exceptions` | Unresolved items | `PlanExceptionDto[]` |
| `POST` | `/api/ingest/runs/{runId}/resolve-sku` | Planner resolves a SKU | `204` |
| `POST` | `/api/ingest/runs/{runId}/promote` | Force promotion after resolution | `202` |
| `GET` | `/api/sales/history/{companyId}/{marketId}/{skuId}` | History series | `SalesPointDto[]` |
| `GET` | `/api/forecast/{companyId}/{marketId}` | 6-week forecast | `ForecastDto[]` |

### 7.3 Background jobs

| Job | Trigger | Idempotent | Retry |
|---|---|---|---|
| `ParseFileJob` | Queue message | Yes (run status guard) | 3× exponential |
| `ResolveSkusJob` | After parse | Yes | 3× |
| `PromoteFactsJob` | After resolve | Yes (transactional) | 3× |
| `RebuildForecastJob` | After promote | Yes | 2× |
| `ReconcileOrphansJob` | Nightly timer | Yes | 1× |
| `GraphSubscriptionRenewJob` | Every 48h | Yes | 3× |

---

## 8. Updated SQL Server schema

This section contains the **complete, updated DDL** for the ingestion and sales-history domain.
It supersedes the corresponding parts of `architecture.md` §6.

### 8.1 Schema organisation (updated)

| Schema | Purpose | Change |
|---|---|---|
| `ref` | Reference/master data | **+ `SourceSystem`, `ProductAlias`, `SkuPack`, `SkuSuccessor`, `MarketAlias`** |
| `rule` | Business rules | unchanged |
| `stage` | Raw ingested rows | **+ `ParsedLine`, `FileVersion`** |
| `fact` | Normalised business facts | **+ `SalesObservation`, `SalesAnomaly`, `OrderReceipt`; `StockPosition` → `StockSnapshot`** |
| `wf` | Workflow | **+ `DemandForecast`** |
| `ai` | AI interaction records | unchanged |
| `audit` | Lineage, change history | unchanged |
| `int` | Integration | unchanged |

### 8.2 `ref` schema — additions

```sql
-- ============================================================
-- ref schema — additions for ingestion & sales history
-- ============================================================

CREATE TABLE ref.SourceSystem (
    SourceSystemId   INT IDENTITY PRIMARY KEY,
    SourceCode       VARCHAR(30)   NOT NULL UNIQUE,  -- STOCK_SALES, MARKET_SHEET,
                                                     -- CONFIRMED_ORDERS, CIS, D365
    SourceName       NVARCHAR(120) NOT NULL,
    IsActive         BIT           NOT NULL DEFAULT 1
);

-- ------------------------------------------------------------
-- Product identity: one row per real product. Never changes.
-- ------------------------------------------------------------
CREATE TABLE ref.Sku (
    SkuId            INT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    SkuCode          VARCHAR(30)   NOT NULL,          -- FG10101
    SkuName          NVARCHAR(200) NOT NULL,          -- canonical name
    BrandCode        VARCHAR(30)   NULL,              -- CRIX, DIXEE, LAVA, NIBBLES
    CategoryCode     VARCHAR(30)   NULL,              -- CRACKERS, SNACKS, BISCUITS
    ShelfLifeDays    INT           NULL,
    IsCrix           BIT           NOT NULL DEFAULT 0,
    IsActive         BIT           NOT NULL DEFAULT 1,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_Sku_Company_Code UNIQUE (CompanyId, SkuCode)
);

-- ------------------------------------------------------------
-- Pack size as a separate dimension.
-- Enables aggregation across packs AND container fill in Phase 3.
-- ------------------------------------------------------------
CREATE TABLE ref.SkuPack (
    SkuPackId        INT IDENTITY PRIMARY KEY,
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    PackCode         VARCHAR(30)   NOT NULL,          -- 4x10OZ, 15x10OZ, 24x5OZ
    PackDescription  NVARCHAR(120) NOT NULL,          -- '4 x 10 oz'
    UnitsPerCase     INT           NULL,
    UnitWeightG      DECIMAL(10,3) NULL,
    CaseWeightKg     DECIMAL(10,4) NULL,
    CaseVolumeCb     DECIMAL(10,6) NULL,              -- cubic feet per carton
    IsDefault        BIT           NOT NULL DEFAULT 0,
    IsActive         BIT           NOT NULL DEFAULT 1,
    CONSTRAINT UQ_SkuPack UNIQUE (SkuId, PackCode)
);

-- ------------------------------------------------------------
-- The redundancy table. Many names -> one SKU, scoped by
-- company + source system.
-- ------------------------------------------------------------
CREATE TABLE ref.ProductAlias (
    AliasId          INT IDENTITY PRIMARY KEY,
    SkuId            INT           NOT NULL REFERENCES ref.Sku(SkuId),
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    SourceSystemId   INT           NOT NULL REFERENCES ref.SourceSystem(SourceSystemId),
    AliasText        NVARCHAR(200) NOT NULL,
    AliasNormalized  AS (LOWER(REPLACE(REPLACE(REPLACE(
                         AliasText,' ',''),'-',''),'.',''))) PERSISTED,
    MatchMethod      VARCHAR(20)   NOT NULL,          -- EXACT | NORMALIZED |
                                                      -- AI_SUGGESTED | MANUAL
    Confidence       DECIMAL(5,4)  NOT NULL,
    ApprovedBy       NVARCHAR(200) NULL,              -- NULL = provisional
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

-- ------------------------------------------------------------
-- Explicit, dated renames. Never inferred from string similarity.
-- ------------------------------------------------------------
CREATE TABLE ref.SkuSuccessor (
    PredecessorSkuId INT  NOT NULL REFERENCES ref.Sku(SkuId),
    SuccessorSkuId   INT  NOT NULL REFERENCES ref.Sku(SkuId),
    EffectiveFrom    DATE NOT NULL,
    Reason           NVARCHAR(200) NULL,
    CreatedUtc       DATETIME2(3) NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT PK_SkuSuccessor PRIMARY KEY (PredecessorSkuId, SuccessorSkuId, EffectiveFrom),
    CONSTRAINT CK_SkuSuccessor_NoSelf CHECK (PredecessorSkuId <> SuccessorSkuId)
);

-- ------------------------------------------------------------
-- Market names are free text in cell A1 ('MARKET:  ST VINCENT').
-- Resolve them the same way as SKUs.
-- ------------------------------------------------------------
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

-- ------------------------------------------------------------
-- Conflict detector: one alias text mapping to two SKUs.
-- Any row here is a potential history-corruption bug.
-- ------------------------------------------------------------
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
```

### 8.3 `stage` schema — additions

```sql
-- ============================================================
-- stage schema — additions
-- ============================================================

-- ------------------------------------------------------------
-- File versioning: handles re-upload of the same week.
-- ------------------------------------------------------------
CREATE TABLE stage.FileVersion (
    FileVersionId    BIGINT IDENTITY PRIMARY KEY,
    IngestionRunId   BIGINT        NOT NULL REFERENCES stage.IngestionRun(IngestionRunId),
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    SourceType       VARCHAR(30)   NOT NULL,
    PeriodStart      DATE          NOT NULL,
    PeriodEnd        DATE          NOT NULL,
    FileHash         CHAR(64)      NOT NULL,
    VersionNumber    INT           NOT NULL,          -- 1, 2, 3...
    IsCurrent        BIT           NOT NULL DEFAULT 1,
    SupersededByRunId BIGINT       NULL REFERENCES stage.IngestionRun(IngestionRunId),
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_FileVersion UNIQUE (CompanyId, MarketId, SourceType, PeriodEnd, VersionNumber)
);

CREATE UNIQUE INDEX UX_FileVersion_Current
    ON stage.FileVersion (CompanyId, MarketId, SourceType, PeriodEnd)
    WHERE IsCurrent = 1;

-- ------------------------------------------------------------
-- Typed interpretation of a raw row, with a pointer back to
-- the source cell.
-- ------------------------------------------------------------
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
```

### 8.4 `fact` schema — additions

```sql
-- ============================================================
-- fact schema — additions for sales history
-- ============================================================

-- ------------------------------------------------------------
-- THE APPEND-ONLY SALES HISTORY.
-- One row per company / market / SKU / week.
-- Never updated. Only inserted.
-- ------------------------------------------------------------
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
    SourceCellRef    VARCHAR(20)   NOT NULL,             -- 'J8'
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

-- ------------------------------------------------------------
-- Weekly stock position (renamed from StockPosition for clarity).
-- ------------------------------------------------------------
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

-- ------------------------------------------------------------
-- Order receipts. The 'Order rec.' columns are a DIFFERENT fact
-- from sales: they record when an order arrived, not what sold.
-- ------------------------------------------------------------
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

-- ------------------------------------------------------------
-- Disruption annotations harvested from row 1 of the * Sales tabs.
-- Without this, the forecast trains on hurricane weeks as normal.
-- ------------------------------------------------------------
CREATE TABLE fact.SalesAnomaly (
    SalesAnomalyId   BIGINT IDENTITY PRIMARY KEY,
    CompanyId        INT           NOT NULL REFERENCES ref.Company(CompanyId),
    MarketId         INT           NOT NULL REFERENCES ref.Market(MarketId),
    SkuId            INT           NULL REFERENCES ref.Sku(SkuId),  -- NULL = market-wide
    WeekEndingDate   DATE          NOT NULL,
    AnomalyType      VARCHAR(30)   NOT NULL,          -- WEATHER | STOCKOUT | MISSING_DATA |
                                                      -- CALENDAR | MARKET_SHIFT | PROMO | OTHER
    AnomalyText      NVARCHAR(400) NOT NULL,          -- verbatim from row 1
    ExcludeFromTraining BIT        NOT NULL DEFAULT 1,
    MatchMethod      VARCHAR(20)   NOT NULL,          -- RULE | AI_SUGGESTED | MANUAL
    ApprovedBy       NVARCHAR(200) NULL,
    IngestionRunId   BIGINT        NULL REFERENCES stage.IngestionRun(IngestionRunId),
    SourceSheet      NVARCHAR(120) NULL,
    SourceCellRef    VARCHAR(20)   NULL,
    CreatedUtc       DATETIME2(3)  NOT NULL DEFAULT SYSUTCDATETIME()
);

CREATE INDEX IX_SalesAnomaly_Week
    ON fact.SalesAnomaly (CompanyId, MarketId, WeekEndingDate, AnomalyType);
```

### 8.5 `wf` schema — addition

```sql
-- ============================================================
-- wf schema — forecast output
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

### 8.6 Materialized views

```sql
-- ============================================================
-- Clean weekly series — the forecast input.
-- Applies sell-day normalization, censoring flags, anomaly
-- exclusion, and successor stitching.
-- ============================================================

CREATE VIEW fact.SalesWeeklyClean
AS
WITH Stitched AS (
    -- Map predecessor SKUs onto their successor for continuity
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
    CompanyId,
    MarketId,
    EffectiveSkuId AS SkuId,
    WeekEndingDate,
    SellDays,
    SalesCartons,
    DailyRate,
    IsCensored,
    IsAnomaly,
    CASE WHEN IsCensored = 0 AND IsAnomaly = 0 THEN 1 ELSE 0 END AS IsTrainable
FROM Stitched;

-- ============================================================
-- Rolling average — recomputed, replacing the hand-maintained
-- 'Avg sales' columns in the Market Sheet.
-- ============================================================

CREATE VIEW fact.SalesRollingAverage
AS
SELECT
    CompanyId,
    MarketId,
    SkuId,
    WeekEndingDate,
    AVG(DailyRate) OVER (
        PARTITION BY CompanyId, MarketId, SkuId
        ORDER BY WeekEndingDate
        ROWS BETWEEN 12 PRECEDING AND CURRENT ROW
    ) AS AvgDailyRate13W,
    AVG(DailyRate) OVER (
        PARTITION BY CompanyId, MarketId, SkuId
        ORDER BY WeekEndingDate
        ROWS BETWEEN 51 PRECEDING AND CURRENT ROW
    ) AS AvgDailyRate52W,
    COUNT(*) OVER (
        PARTITION BY CompanyId, MarketId, SkuId
        ORDER BY WeekEndingDate
        ROWS BETWEEN 12 PRECEDING AND CURRENT ROW
    ) AS WeeksInWindow
FROM fact.SalesWeeklyClean
WHERE IsTrainable = 1;
```

### 8.7 Reconciliation queries

```sql
-- ------------------------------------------------------------
-- Q1. Parse reconciliation: parsed lines vs TOTAL row.
-- ------------------------------------------------------------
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

-- ------------------------------------------------------------
-- Q2. History completeness per SKU.
-- ------------------------------------------------------------
CREATE VIEW fact.vw_SalesHistoryCoverage
AS
SELECT
    CompanyId,
    MarketId,
    SkuId,
    COUNT(*)                                        AS TotalWeeks,
    SUM(CASE WHEN SalesCartons > 0 THEN 1 ELSE 0 END) AS NonZeroWeeks,
    SUM(CASE WHEN IsCensored = 1 THEN 1 ELSE 0 END)   AS CensoredWeeks,
    SUM(CASE WHEN IsAnomaly = 1 THEN 1 ELSE 0 END)    AS AnomalyWeeks,
    MIN(WeekEndingDate)                             AS FirstWeek,
    MAX(WeekEndingDate)                             AS LastWeek,
    CAST(SUM(CASE WHEN SalesCartons > 0 THEN 1 ELSE 0 END) AS DECIMAL(6,3))
        / NULLIF(COUNT(*), 0)                       AS NonZeroRatio
FROM fact.SalesWeeklyClean
GROUP BY CompanyId, MarketId, SkuId;

-- ------------------------------------------------------------
-- Q3. Forecast readiness gate.
-- ------------------------------------------------------------
CREATE VIEW wf.vw_ForecastReadiness
AS
SELECT
    c.CompanyId,
    c.MarketId,
    c.SkuId,
    c.TotalWeeks,
    c.NonZeroRatio,
    CASE
        WHEN c.TotalWeeks >= 104 AND c.NonZeroRatio >= 0.60 THEN 'STATISTICAL'
        WHEN c.TotalWeeks >= 52  AND c.NonZeroRatio >= 0.30 THEN 'HIERARCHICAL'
        WHEN c.TotalWeeks >= 26                            THEN 'INTERMITTENT'
        ELSE 'INSUFFICIENT'
    END AS RecommendedMethod
FROM fact.vw_SalesHistoryCoverage c;
```

### 8.8 Entity relationship overview (updated)

```mermaid
erDiagram
    Company ||--o{ Sku : "owns"
    Company ||--o{ ProductAlias : "scopes"
    SourceSystem ||--o{ ProductAlias : "originates"
    Sku ||--o{ ProductAlias : "is known as"
    Sku ||--o{ SkuPack : "sold in"
    Sku ||--o{ SkuSuccessor : "superseded by"
    Sku ||--o{ SalesObservation : "measured by"
    Sku ||--o{ StockSnapshot : "held as"
    Sku ||--o{ OrderReceipt : "received as"
    Sku ||--o{ SalesAnomaly : "flagged by"
    Sku ||--o{ DemandForecast : "forecast as"
    Market ||--o{ MarketAlias : "is known as"
    IngestionRun ||--o{ RawRow : "stages"
    IngestionRun ||--o{ ParsedLine : "interprets"
    IngestionRun ||--o{ FileVersion : "versions"
    IngestionRun ||--o{ SalesObservation : "produces"
    IngestionRun ||--o{ QuarantineRow : "quarantines"
    FileVersion ||--o{ SalesObservation : "scopes"
```

---

## 9. What changed vs `architecture.md`

| Item | `architecture.md` | This document | Reason |
|---|---|---|---|
| `ref.SkuAlias` | Flat: `(CompanyId, AliasText, SkuId)` | **`ref.ProductAlias`** with `SourceSystemId`, `AliasNormalized`, `MatchMethod`, `Confidence`, `ApprovedBy` | Redundancy must be scoped by source and auditable |
| Pack size | Column on `ref.Sku` (`PackDescription`) | **`ref.SkuPack`** table | Enables aggregation across packs and Phase 3 fill |
| Renames | Not modelled | **`ref.SkuSuccessor`** | Required to stitch history across a rename |
| Market resolution | Assumed from cell A1 | **`ref.MarketAlias`** | A1 is free text |
| Sales history | `fact.StockPosition.SalesCartons` (one week, overwritten) | **`fact.SalesObservation`** (append-only, 461+ weeks) | The history is the asset |
| Sell days | Not stored | **`SalesObservation.SellDays`** + persisted `DailyRate` | A 3-day week ≠ a 6-day week |
| Censoring | Not modelled | **`SalesObservation.IsCensored`** | Stockout weeks are not demand |
| Anomalies | Not modelled | **`fact.SalesAnomaly`** | Row-1 annotations must not train the model |
| Order receipts | Folded into `StockPosition.ReceiptsCartons` | **`fact.OrderReceipt`** with `OrderRef` | Receipt date ≠ sales week |
| Re-upload | Not handled | **`stage.FileVersion`** + `IsCurrent` | Customers will re-upload |
| Typed staging | `stage.RawRow` only | **`stage.ParsedLine`** added | Separates verbatim from interpreted |
| Forecast output | Not modelled | **`wf.DemandForecast`** with P10/P50/P90 | Intervals, not points |
| Rolling average | Hand-maintained in sheet | **`fact.SalesRollingAverage`** view | Recompute, don't inherit |
| Reconciliation | Not modelled | **`stage.vw_ParseReconciliation`** | Catch parse errors at ingest |

---

## 10. Implementation notes

### 10.1 Adapter contract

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

### 10.2 Layout probe

Because `BBC` reports an inflated used range, the probe must not trust `UsedRange`:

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

### 10.3 SKU resolution service

```csharp
public interface ISkuResolver
{
    Task<ResolutionResult> ResolveAsync(
        string rawProductText,
        int companyId,
        int sourceSystemId,
        CancellationToken ct);
}

public sealed record ResolutionResult(
    int? SkuId,
    string MatchMethod,      // EXACT | NORMALIZED | AI_SUGGESTED | UNRESOLVED
    decimal Confidence,
    IReadOnlyList<SkuCandidate> Candidates);
```

**Resolution order:** exact alias → normalized alias → AI suggestion → exception.

### 10.4 Promotion transaction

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

Either the whole week lands or none of it does.

### 10.5 Golden-file tests

Each adapter gets a golden-file test using the real sample files:

| Test | Input | Assertion |
|---|---|---|
| `BermudezAdapter_GoldenFile` | `Stock and Sales 11TH JUNE 2026.xlsx` tab `BERMUDEZ` | 58 lines, `J8 = 161.13`, TOTAL `J64 = 2254.13` |
| `HolidayAdapter_GoldenFile` | same file, tab `HOLIDAY ` | 77 lines, trailing-space tab matched |
| `SoldanzaAdapter_GoldenFile` | same file, tab `SOLDANZA` | 12 lines, column offsets correct |
| `KissAdapter_GoldenFile` | same file, tab `KISS` | 24 lines |
| `WibiscoAdapter_GoldenFile` | same file, tab `WIBISCO` | 37 lines |
| `BbcSalesHistoryAdapter_GoldenFile` | `Market Sheet.xlsx` tab `BBC Sales` | 461 raw weeks, `QS12 = 161` |
| `SolSalesOffsetAdapter_GoldenFile` | `Market Sheet.xlsx` tab `SOL Sales` | header found at row 11, not row 1 |
| `InflatedRangeGuard` | `Market Sheet.xlsx` tab `BBC` | last data row < 200, not 1,048,551 |

### 10.6 Backfill plan

The 461 weeks of history in `Market Sheet` must be loaded once:

| Step | Action |
|---|---|
| 1 | Parse `* Sales` tabs with `MARKET_SHEET_SALES_HISTORY` adapter |
| 2 | Create `ref.Sku` rows for every distinct product name found |
| 3 | Seed `ref.ProductAlias` with `MatchMethod = 'EXACT'` for each |
| 4 | Load `fact.SalesObservation` with `IngestionRunId` = a synthetic `BACKFILL` run |
| 5 | Load `fact.SalesAnomaly` from row-1 annotations |
| 6 | Run `ref.SkuAliasConflict` and resolve every row manually |
| 7 | Run `fact.vw_SalesHistoryCoverage` and confirm 461 weeks per SKU |
| 8 | Reconcile `fact.SalesRollingAverage` against the sheet's `Avg sales` columns |

Step 8 is the acceptance test for the backfill: if the recomputed rolling average matches the
hand-maintained one within tolerance, the history was loaded correctly.

---

## 11. Open questions

| # | Question | Impact if unresolved |
|---|---|---|
| Q1 | Does the customer re-upload the same week, or always a new week? | Determines whether `FileVersion` supersede logic is exercised often |
| Q2 | Who owns `ref.ProductAlias` curation — planner or master data team? | Determines the UI and approval workflow |
| Q3 | Is `SellDays` always present, or sometimes blank? | If blank, need a fallback (calendar-derived) |
| Q4 | Are the row-1 annotations maintained going forward, or did they stop? | Determines whether `fact.SalesAnomaly` stays current |
| Q5 | Should the backfill include the `Avg sales` columns as a reconciliation target only, or also as a seed? | Affects backfill acceptance criteria |
| Q6 | What is the tolerance for `PARSE_TOTAL_MISMATCH`? | Currently 0.5 cartons; may need to be 0 |
| Q7 | Do slow movers need forecasting at all, or is a fixed reorder rule acceptable? | Could simplify the forecast engine significantly |
| Q8 | Is there a master SKU list in D365 that should seed `ref.Sku`? | Would avoid manual SKU creation |
| Q9 | How far back should the backfill go — all 461 weeks, or a shorter window? | Affects load time and storage |
| Q10 | Who approves an `AI_SUGGESTED` alias link, and within what SLA? | Determines whether unresolved SKUs block the cycle |

---

## Document Control

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-11-28 | Solution Architecture | Initial ingestion flow & sales history design |

**Companion documents:**
- [`architecture.md`](./architecture.md) — full solution architecture
- [`Bermudez_End_to_End_AI_Scope_of_Work.docx`](./Bermudez_End_to_End_AI_Scope_of_Work.docx) — formal SOW