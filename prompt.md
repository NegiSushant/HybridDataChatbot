# Coding Agent Prompt — Implement the Data Ingestion Flow & Sales History

> **How to use this file:** copy everything between the `=== BEGIN PROMPT ===` and `=== END PROMPT ===`
> markers and paste it into your coding agent. The prompt is self-contained; the agent will read
> `ingestionflow.md` from the repository for the full specification.

---

=== BEGIN PROMPT ===

## Role and objective

You are working in an existing ASP.NET Core MVC application that already has a working Excel data
extraction flow. Your job is to **extend that flow** so it captures and maintains a durable sales
history, resolves product identity safely, and produces forecast-ready data.

The full specification is in **`ingestionflow.md`** at the repository root. Read it completely
before writing any code. It is the authoritative source for the schema, the pipeline stages, the
resolution rules, and the reconciliation logic. Where this prompt and `ingestionflow.md` disagree,
`ingestionflow.md` wins.

**This is an incremental change, not a rewrite.** The existing extraction flow works. Your task is
to understand it, then apply only the deltas described in `ingestionflow.md` §9 ("What changed vs
`architecture.md`") and §8 ("Updated SQL Server schema").

---

## Phase 0 — Reconnaissance (do this first, do not skip)

**Do not write, modify, or delete any file until Phase 0 is complete and you have reported your
findings.**

### 0.1 Map the existing flow

Locate and read the existing extraction implementation. Find it by searching for the concepts, not
by guessing paths:

- Excel reading: search for `EPPlus`, `ClosedXML`, `NPOI`, `OpenXml`, `IExcelDataReader`,
  `Workbook`, `Worksheet`, `ISheet`, `GetRow`, `GetCell`
- Upload entry points: search for `IFormFile`, `[HttpPost]`, `Upload`, `Import`, `Ingest`
- Persistence: search for `DbContext`, `DbSet`, `Migration`, `SaveChanges`, `BulkInsert`
- Existing entities: search for `Sku`, `Product`, `Stock`, `Sales`, `Company`, `Market`

### 0.2 Produce a written inventory

Report the following as a table in your response **before** proposing any change:

| Item | Finding |
|---|---|
| Solution / project layout | project names, target framework, and which project holds what |
| Excel library in use | package name + version |
| Existing upload entry point(s) | controller, action, route, and whether it is sync or queued |
| Existing parse implementation | class names, and whether parsing is per-tab or generic |
| Existing persistence path | entity classes, `DbContext`, and how rows are written |
| Existing schema | list every table and column that already exists in the ingestion domain |
| Existing migrations | migration names and whether the DB is currently up to date |
| Existing tests | test project, framework, and any tests covering extraction |
| Existing DI registrations | how the current parser/resolver is wired |

### 0.3 Gap analysis

Compare what exists against `ingestionflow.md` §8 and §9. Produce a second table:

| Spec item (`ingestionflow.md`) | Exists today? | Action |
|---|---|---|
| `ref.SourceSystem` | yes / no / partial | create / alter / reuse / skip |
| `ref.Sku` | ... | ... |
| `ref.SkuPack` | ... | ... |
| `ref.ProductAlias` | ... | ... |
| `ref.SkuSuccessor` | ... | ... |
| `ref.MarketAlias` | ... | ... |
| `ref.SkuAliasConflict` view | ... | ... |
| `stage.FileVersion` | ... | ... |
| `stage.ParsedLine` | ... | ... |
| `fact.SalesObservation` | ... | ... |
| `fact.StockSnapshot` | ... | ... |
| `fact.OrderReceipt` | ... | ... |
| `fact.SalesAnomaly` | ... | ... |
| `wf.DemandForecast` | ... | ... |
| `fact.SalesWeeklyClean` view | ... | ... |
| `fact.SalesRollingAverage` view | ... | ... |
| `stage.vw_ParseReconciliation` view | ... | ... |
| `fact.vw_SalesHistoryCoverage` view | ... | ... |
| `wf.vw_ForecastReadiness` view | ... | ... |
| `ISheetAdapter` abstraction | ... | ... |
| `ISkuResolver` abstraction | ... | ... |
| Idempotency on file hash | ... | ... |
| Append-only sales history | ... | ... |

### 0.4 Stop and confirm

**Present the two tables and your proposed change plan, then stop and wait for my confirmation.**
Do not proceed to Phase 1 until I reply. If any of the following is true, say so explicitly in your
report:

- The existing flow already implements part of the spec differently (e.g. it overwrites sales
  instead of appending). Describe the difference and the migration risk.
- The existing schema has a table that conflicts with the spec (e.g. a `Sales` table that is
  updated in place). Do not drop it; propose a migration path.
- The existing code has no test coverage for extraction. Say so; you will add golden-file tests.

---

## Phase 1 — Schema

Apply the DDL from `ingestionflow.md` §8. Rules:

1. **Use EF Core migrations** if the project uses EF Core. Do not hand-edit the database.
2. **Additive only.** Do not drop or rename an existing column unless `ingestionflow.md` explicitly
   requires it. Where the spec renames a table (`fact.StockPosition` → `fact.StockSnapshot`), prefer
   creating the new table and migrating data, then leaving the old one in place until I confirm.
3. **Preserve existing data.** Every migration must be reversible and must not lose rows.
4. **Match the spec exactly** for: column names, types, nullability, computed columns, unique
   constraints, filtered indexes, and check constraints. These are load-bearing — the reconciliation
   and readiness views depend on them.
5. **Create the views** (`ref.SkuAliasConflict`, `fact.SalesWeeklyClean`, `fact.SalesRollingAverage`,
   `stage.vw_ParseReconciliation`, `fact.vw_SalesHistoryCoverage`, `wf.vw_ForecastReadiness`) as
   database views via migration, not as EF query objects, unless the project already has a
   convention for view mapping — in which case follow the existing convention.
6. **Seed `ref.SourceSystem`** with the codes used by the adapters: `STOCK_SALES`, `MARKET_SHEET`,
   `CONFIRMED_ORDERS`, `CIS`, `D365`.

If the existing schema already has an equivalent table, **reuse it** and add only the missing
columns. Report every such decision.

---

## Phase 2 — Adapter abstraction

Introduce the adapter contract from `ingestionflow.md` §10.1:

```csharp
public interface ISheetAdapter
{
    string AdapterKey { get; }
    bool CanHandle(string sheetName, SheetLayoutProbe probe);
    ParseResult Parse(Stream stream, ParseContext ctx, CancellationToken ct);
}
```

**Critical instruction:** if the existing code already parses these sheets, **do not throw it away**.
Instead:

1. Wrap the existing parsing logic in an adapter that implements `ISheetAdapter`.
2. Keep the existing method signatures where possible; adapt rather than rewrite.
3. If the existing parser is a single generic method that handles all tabs, split it into the
   eleven adapters listed in `ingestionflow.md` §6.4 — but do so by extracting the existing
   per-tab logic, not by writing new parsing code from scratch.
4. If the existing parser already handles a tab correctly, the adapter for that tab should delegate
   to it.

Register all adapters in DI and select by `(SourceType, SheetName)` with tab-name normalization
(the `HOLIDAY ` tab has a trailing space — trim and case-fold before matching).

**Implement the layout probe** from `ingestionflow.md` §10.2. Never trust `UsedRange`; the `BBC` tab
reports `A1:OX1048551`. Scan backwards from `LastRowNum` for the last non-blank cell in the key
column.

---

## Phase 3 — Staging

1. Write every cell verbatim to `stage.RawRow` **before** any interpretation. This is non-negotiable.
2. Write typed values to `stage.ParsedLine` per `ingestionflow.md` §8.3.
3. Populate `SourceCellRef` (e.g. `'J8'`) on every parsed line. This is the lineage.
4. Handle the layout hazards from `ingestionflow.md` §6.4:
   - `SOL Sales` has 9 blank header rows — probe for the first row containing a date.
   - Blank ≠ zero — record `RawValueType = 'BLANK'` distinctly from `0`.
   - Free text in numeric columns (`opened 29/5`, `DELAYED`) — quarantine with `TYPE_MISMATCH`,
     do not coerce to a number.
   - Merged cells — read the top-left value and record `IsMerged = 1`.
5. Mark the `TOTAL` row with `IsTotalRow = 1`. **Do not ingest it as a SKU.**

---

## Phase 4 — Reconciliation

Implement the check from `ingestionflow.md` §6.6:

| Delta (parsed sum vs stated TOTAL) | Action |
|---|---|
| `= 0` | Pass |
| `> 0` and `<= 0.5` | Pass with warning (rounding) |
| `> 0.5` | Raise `wf.PlanException` with code `PARSE_TOTAL_MISMATCH`; set run status `QUARANTINED` |

Expose the result through `stage.vw_ParseReconciliation`. A quarantined run must **not** promote to
`fact.*`.

---

## Phase 5 — SKU resolution

Implement `ISkuResolver` per `ingestionflow.md` §10.3 with this resolution order:

1. **Exact alias hit** on `ref.ProductAlias` → confidence `1.000`
2. **Normalized alias hit** (using the persisted `AliasNormalized` computed column) → confidence `0.950`
3. **AI suggestion** (only if an AI client is already wired in the project) → confidence `0.70–0.90`,
   `MatchMethod = 'AI_SUGGESTED'`, `ApprovedBy = NULL`
4. **Unresolved** → write `wf.PlanException` with code `UNRESOLVED_SKU`

Rules that must hold:

- An unresolved SKU **never silently drops**. The week is marked incomplete.
- An `AI_SUGGESTED` link is **provisional**. It counts as resolved only after human confirmation.
- Aliases are scoped by `(CompanyId, SourceSystemId, AliasNormalized)`.
- Renames are **never** inferred from string similarity. They require an explicit `ref.SkuSuccessor`
  row.
- Company is derived from the **tab name**, not the file name. Market is derived from cell `A1`
  resolved through `ref.MarketAlias`.

If the project has no AI client yet, implement steps 1, 2, and 4 only, and leave a clearly marked
extension point for step 3. Do not add an AI dependency that is not already present.

---

## Phase 6 — Promotion

Promote `stage.ParsedLine` → `fact.*` inside a **single transaction per ingestion run**, per
`ingestionflow.md` §10.4. Either the whole week lands or none of it does.

Targets:

- `fact.SalesObservation` — **append only**. Never update an existing row's `SalesCartons`.
- `fact.StockSnapshot`
- `fact.OrderReceipt` — the `Order rec.` columns are a different fact from sales; key them to
  `OrderRef` (`BBC 362`, `HS 1003`, `WIB 117`).
- `fact.SalesAnomaly` — parsed from row 1 of the `* Sales` tabs using the pattern table in
  `ingestionflow.md` §6.9.

**Re-upload handling** per `ingestionflow.md` §3.5:

| Condition | Action |
|---|---|
| Same week, same SHA-256 | No-op. Return `200 OK` with the existing run id. |
| Same week, different hash | Supersede. Keep both. New run becomes current; old run marked `SUPERSEDED` and its `fact.SalesObservation` rows get `IsCurrent = 0`. |
| Different week | Normal append. |

Never silently overwrite.

---

## Phase 7 — Client → server flow

Implement the flow in `ingestionflow.md` §7:

1. Upload returns **`202 Accepted`** with `{ runId, correlationId }` — not `200`. Parsing five tabs
   with five layouts is not a request-scoped operation.
2. Queue the parse. Use whatever background mechanism the project already has (Hangfire, a hosted
   service, Azure Queue, or a channel). **Do not introduce a new background framework** if one
   already exists.
3. Implement the API surface from `ingestionflow.md` §7.2, matching the project's existing routing
   and response conventions.
4. Implement the background jobs from `ingestionflow.md` §7.3. Each must be idempotent and
   retryable.
5. Trigger the forecast rebuild on **promotion completion**, not on a timer.

---

## Phase 8 — Tests

Add golden-file tests using the real sample files in the repository, per `ingestionflow.md` §10.5:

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

Also add:

- A test that re-ingesting the same file twice produces no duplicate `fact.SalesObservation` rows.
- A test that a `TOTAL` mismatch quarantines the run and promotes nothing.
- A test that an unresolved SKU produces a `wf.PlanException` and does not drop the row.

Use the project's existing test framework and conventions. Do not add a new test framework.

---

## Phase 9 — Backfill

Implement the one-time backfill from `ingestionflow.md` §10.6 as a **separate, explicitly invoked
command** — not as part of the normal ingestion path. Steps 1–8 of that section.

**Step 8 is the acceptance test:** recompute `fact.SalesRollingAverage` and compare it against the
hand-maintained `Avg sales` columns in the Market Sheet. If they match within tolerance, the
461-week history was loaded correctly. Report the comparison result.

Do not run the backfill automatically. Provide the command and let me invoke it.

---

## Constraints

**Do not:**

- Rewrite the existing extraction flow. Extend it.
- Change unrelated code, formatting, or naming.
- Drop or rename existing tables or columns without explicit confirmation.
- Introduce a new Excel library, ORM, background framework, or test framework if one already exists.
- Add an AI dependency that is not already in the project.
- Coerce free text to numbers, or treat blank as zero.
- Ingest the `TOTAL` row as a SKU.
- Update `fact.SalesObservation` rows in place.
- Infer a rename from string similarity.
- Run the backfill automatically.

**Do:**

- Read `ingestionflow.md` fully before starting.
- Complete Phase 0 and wait for confirmation before changing anything.
- Follow the project's existing conventions for naming, DI, logging, error handling, and tests.
- Keep every change traceable to a section of `ingestionflow.md`.
- Report every place where the existing code differs from the spec, and how you reconciled it.

---

## Deliverables

1. **Phase 0 report** — the two inventory tables and the proposed change plan. *Stop here and wait.*
2. **Migrations** — additive, reversible, matching `ingestionflow.md` §8.
3. **Adapter layer** — `ISheetAdapter` + eleven adapters, wrapping existing logic where it exists.
4. **Staging** — `stage.RawRow` and `stage.ParsedLine` population with `SourceCellRef` lineage.
5. **Reconciliation** — TOTAL check with quarantine on mismatch.
6. **Resolution** — `ISkuResolver` with the four-step order and the safety rules.
7. **Promotion** — transactional, append-only, with re-upload supersede logic.
8. **API + jobs** — the surface from §7.2 and the jobs from §7.3.
9. **Tests** — the golden-file suite plus the three behavioural tests.
10. **Backfill command** — separate, manual, with the rolling-average acceptance check.
11. **Change log** — a table mapping each change to the `ingestionflow.md` section that required it,
    plus a list of anything in the spec you did **not** implement and why.

---

## Definition of done

- [ ] Phase 0 report delivered and confirmed by me.
- [ ] All migrations apply cleanly to a database with existing data, and roll back cleanly.
- [ ] All eleven adapters parse their target tab and pass their golden-file test.
- [ ] `stage.RawRow` contains every cell verbatim before interpretation.
- [ ] `stage.ParsedLine.SourceCellRef` is populated on every non-header line.
- [ ] A `TOTAL` mismatch quarantines the run and promotes nothing.
- [ ] Re-ingesting the same file is a no-op; re-ingesting a corrected file supersedes with audit trail.
- [ ] `fact.SalesObservation` is append-only; no row is ever updated in place.
- [ ] An unresolved SKU raises `wf.PlanException` and does not drop the row.
- [ ] `ref.SkuAliasConflict` returns zero rows after the backfill.
- [ ] The backfill loads 461 weeks and the recomputed rolling average matches the sheet within tolerance.
- [ ] The full test suite passes.
- [ ] The change log is complete and every deviation from the spec is explained.

=== END PROMPT ===

---

## Notes for you (not part of the prompt)

**Why Phase 0 stops and waits.** The single biggest risk in this task is an agent that reads the
spec, decides the existing code is wrong, and rewrites it. The stop-and-confirm gate forces it to
show you what it found before it touches anything. If its inventory is wrong, you catch it in
minutes instead of after a rewrite.

**Why "wrap, don't replace" appears three times.** Agents default to greenfield. The existing
extraction flow is an asset — it already knows things about these files that the spec describes but
does not encode. The prompt tells the agent to delegate to existing logic wherever it works.

**Why the backfill is a separate command.** Loading 461 weeks is a one-time, high-consequence
operation. It should never be a side effect of a normal upload. Making it explicit means you decide
when it runs and you see the acceptance check.

**If your agent supports a plan mode**, run Phase 0 in plan mode and review the plan before letting
it write code. That is the same gate, enforced by the tool instead of by instruction.

**If the existing flow turns out to be very different from the spec** — for example, if it writes
directly to a `Sales` table that it updates in place — the Phase 0 report will surface that, and you
can decide whether to migrate or to run the new path alongside the old one. Do not let the agent
make that call alone.