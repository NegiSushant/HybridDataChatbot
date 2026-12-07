# Bermudez Platform — Test Plan & Test Case Catalogue (xUnit)

> **Status:** DRAFT for review. No production code has been modified.
> **Purpose:** Define the complete testing strategy, project scaffolding, and every unit/module test case for the Bermudez Platform, so it can be reviewed and approved before implementation.
> **Framework:** xUnit + Moq + FluentAssertions + EF Core InMemory/SQLite (see §2).

---

## Table of Contents

1. [Scope & Goals](#1-scope--goals)
2. [Tooling & Technology Decisions](#2-tooling--technology-decisions)
3. [Test Project Scaffolding](#3-test-project-scaffolding)
4. [Test Project Structure & Naming Conventions](#4-test-project-structure--naming-conventions)
5. [Test Strategy by Layer (Test Pyramid)](#5-test-strategy-by-layer-test-pyramid)
6. [Shared Test Infrastructure (Fixtures, Builders, Fakes)](#6-shared-test-infrastructure-fixtures-builders-fakes)
7. [Module-by-Module Test Cases](#7-module-by-module-test-cases)
   - 7.1 Domain Entities
   - 7.2 Application — PasswordHelper
   - 7.3 Application — JSON Converters
   - 7.4 Application — DTOs
   - 7.5 Infrastructure — ClosedXmlStockParserService
   - 7.6 Infrastructure — AzureOpenAiForecastService (fallback algorithm)
   - 7.7 Infrastructure — MarketPlanningService
   - 7.8 Infrastructure — ProductMatchingService
   - 7.9 Infrastructure — LocalBlobStorageService
   - 7.10 Infrastructure — DistributorStockReportRepository
   - 7.11 Infrastructure — MarketPlanningRepository
   - 7.12 Infrastructure — ApplicationDbContext (model config)
   - 7.13 Web — Controllers
8. [Integration / End-to-End Tests](#8-integration--end-to-end-tests)
9. [What We Will NOT Unit Test (and why)](#9-what-we-will-not-unit-test-and-why)
10. [Test Data & Fixtures Inventory](#10-test-data--fixtures-inventory)
11. [Coverage Targets & CI Integration](#11-coverage-targets--ci-integration)
12. [Implementation Order (Phased Plan)](#12-implementation-order-phased-plan)
13. [Open Questions for Review](#13-open-questions-for-review)

---

## 1. Scope & Goals

### 1.1 What this document covers
Every testable unit in the solution:

| Project | Testable surface |
|---|---|
| `Bermudez.Domain` | 16 entity classes (defaults, navigation collections) |
| `Bermudez.Application` | `PasswordHelper`, `FlexibleIntJsonConverter`, `FlexibleDecimalJsonConverter`, DTO defaults |
| `Bermudez.Infrastructure` | 4 services, 2 repositories, `ApplicationDbContext` model config, `LocalBlobStorageService` |
| `Bermudez.Web` | 6 MVC controllers (action logic, auth, model-state, redirects) |
| `Bermudez.TestRunner` | **Not unit tested** — it is a manual E2E smoke test (see §9) |

### 1.2 Goals
- **G1** — Fast, deterministic, isolated unit tests (no SQL Server, no Azure OpenAI, no real files).
- **G2** — Cover all pure/business logic: password hashing, JSON flexibility, forecast fallback math, planning authorization rules, revision/audit rules, product matching precedence.
- **G3** — Cover repository behavior against an in-memory database provider.
- **G4** — Cover controller action outcomes (redirects, status codes, model state) with mocked services.
- **G5** — Provide a repeatable `dotnet test` gate for CI.

### 1.3 Non-goals
- Load/performance testing.
- Testing the live Azure OpenAI HTTP contract (mocked instead).
- Testing Razor views (`.cshtml`) rendering.
- Replacing the existing `Bermudez.TestRunner` manual smoke test.

---

## 2. Tooling & Technology Decisions

| Concern | Choice | Rationale |
|---|---|---|
| Test framework | **xUnit** | Modern, parallel by default, first-class `dotnet test` support, matches .NET 10. |
| Mocking | **Moq** | Mature, widely used, supports `ILogger<T>`, `IConfiguration`, interfaces. |
| Assertions | **FluentAssertions** | Readable assertions; better failure messages. *(Optional — can use built-in `Assert`.)* |
| In-memory DB | **Microsoft.EntityFrameworkCore.InMemory** | Fast repository tests. |
| Relational DB tests | **Microsoft.EntityFrameworkCore.Sqlite** (in-memory connection) | Needed where SQL-specific behavior matters (e.g. `AsSplitQuery`, cascade delete). |
| Excel fixtures | **ClosedXML** (already a dependency) | Build `.xlsx` in-memory for parser tests. |
| Coverage | **coverlet.collector** | Standard coverage collector for `dotnet test --collect:"XPlat Code Coverage"`. |
| Test runner | `dotnet test` | Built-in. |

> **Note on EF Core version:** `Bermudez.Infrastructure` references `Microsoft.EntityFrameworkCore.SqlServer` **9.0.2** while targeting `net10.0`. The test project must reference the **same EF Core major version (9.x)** for the InMemory/Sqlite providers to avoid assembly conflicts. This will be verified during scaffolding.

---

## 3. Test Project Scaffolding

### 3.1 Decision: separate test project(s), NOT inside `Bermudez.TestRunner`

`Bermudez.TestRunner` is an `<OutputType>Exe</OutputType>` console app that performs a **live, stateful E2E smoke test** (real SQL Server `DESKTOP-LLTAB4J\SQLEXPRESS`, a real `.xlsx` on disk, live Azure OpenAI). It must remain untouched.

Unit tests go into a **new library test project** so that:
- `dotnet test` discovers them (a console app is not a test project).
- They run fast and isolated with no external dependencies.
- CI can run them without a database or network.

### 3.2 Recommended layout — one test project (start simple)

```
BermudezPlatform.slnx
├── Bermudez.Domain
├── Bermudez.Application
├── Bermudez.Infrastructure
├── Bermudez.Web
├── Bermudez.TestRunner            (unchanged — manual E2E smoke test)
└── Bermudez.Tests                 (NEW — xUnit)
```

**Why one project, not four?** The layers are small and tightly related; a single test project keeps scaffolding and CI simple. If the suite grows large, it can later be split into `Bermudez.Domain.Tests`, `Bermudez.Application.Tests`, `Bermudez.Infrastructure.Tests`, `Bermudez.Web.Tests` without changing test code (only namespaces/folders).

### 3.3 Scaffolding commands (to run at implementation time)

```powershell
# 1. Create the xUnit test project
dotnet new xunit -n Bermudez.Tests -o Bermudez.Tests

# 2. Reference the production projects under test
dotnet add Bermudez.Tests\Bermudez.Tests.csproj reference Bermudez.Domain\Bermudez.Domain.csproj
dotnet add Bermudez.Tests\Bermudez.Tests.csproj reference Bermudez.Application\Bermudez.Application.csproj
dotnet add Bermudez.Tests\Bermudez.Tests.csproj reference Bermudez.Infrastructure\Bermudez.Infrastructure.csproj
dotnet add Bermudez.Tests\Bermudez.Tests.csproj reference Bermudez.Web\Bermudez.Web.csproj

# 3. Test packages
dotnet add Bermudez.Tests\Bermudez.Tests.csproj package Moq
dotnet add Bermudez.Tests\Bermudez.Tests.csproj package FluentAssertions
dotnet add Bermudez.Tests\Bermudez.Tests.csproj package Microsoft.EntityFrameworkCore.InMemory --version 9.0.2
dotnet add Bermudez.Tests\Bermudez.Tests.csproj package Microsoft.EntityFrameworkCore.Sqlite --version 9.0.2
dotnet add Bermudez.Tests\Bermudez.Tests.csproj package coverlet.collector

# 4. Add to the solution
dotnet sln BermudezPlatform.slnx add Bermudez.Tests\Bermudez.Tests.csproj

# 5. Verify
dotnet test
```

### 3.4 Resulting `Bermudez.Tests.csproj` (target shape)

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
	<TargetFramework>net10.0</TargetFramework>
	<ImplicitUsings>enable</ImplicitUsings>
	<Nullable>enable</Nullable>
	<IsPackable>false</IsPackable>
	<IsTestProject>true</IsTestProject>
  </PropertyGroup>

  <ItemGroup>
	<PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.*" />
	<PackageReference Include="xunit" Version="2.*" />
	<PackageReference Include="xunit.runner.visualstudio" Version="2.*" />
	<PackageReference Include="Moq" Version="4.*" />
	<PackageReference Include="FluentAssertions" Version="6.*" />
	<PackageReference Include="Microsoft.EntityFrameworkCore.InMemory" Version="9.0.2" />
	<PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="9.0.2" />
	<PackageReference Include="coverlet.collector" Version="6.*" />
  </ItemGroup>

  <ItemGroup>
	<ProjectReference Include="..\Bermudez.Domain\Bermudez.Domain.csproj" />
	<ProjectReference Include="..\Bermudez.Application\Bermudez.Application.csproj" />
	<ProjectReference Include="..\Bermudez.Infrastructure\Bermudez.Infrastructure.csproj" />
	<ProjectReference Include="..\Bermudez.Web\Bermudez.Web.csproj" />
  </ItemGroup>
</Project>
```

> **Web project reference caveat:** `Bermudez.Web` is `Microsoft.NET.Sdk.Web`. Referencing it from a test project works, but if it causes issues, the alternative is to add `<FrameworkReference Include="Microsoft.AspNetCore.App" />` to the test project and reference only the controllers' dependencies. This will be validated during scaffolding.

---

## 4. Test Project Structure & Naming Conventions

### 4.1 Folder structure (mirrors production)

```
Bermudez.Tests/
├── Domain/
│   └── Entities/
│       ├── DistributorStockReportTests.cs
│       ├── DistributorInventorySnapshotTests.cs
│       └── ... (one file per entity)
├── Application/
│   ├── Common/
│   │   ├── PasswordHelperTests.cs
│   │   └── JsonConvertersTests.cs
│   └── DTOs/
│       └── DtoDefaultsTests.cs
├── Infrastructure/
│   ├── Services/
│   │   ├── ClosedXmlStockParserServiceTests.cs
│   │   ├── AzureOpenAiForecastServiceTests.cs
│   │   ├── MarketPlanningServiceTests.cs
│   │   └── ProductMatchingServiceTests.cs
│   ├── Repositories/
│   │   ├── DistributorStockReportRepositoryTests.cs
│   │   └── MarketPlanningRepositoryTests.cs
│   ├── Storage/
│   │   └── LocalBlobStorageServiceTests.cs
│   └── Data/
│       └── ApplicationDbContextModelTests.cs
├── Web/
│   └── Controllers/
│       ├── AccountControllerTests.cs
│       ├── AdminControllerTests.cs
│       ├── HomeControllerTests.cs
│       ├── MarketPlanningControllerTests.cs
│       ├── ReportsControllerTests.cs
│       └── UploadControllerTests.cs
├── TestSupport/
│   ├── Builders/            (fluent entity builders)
│   ├── Fixtures/            (DB context factory, temp-dir fixture)
│   ├── Fakes/               (in-memory IConfiguration, fake HttpMessageHandler)
│   └── Excel/               (in-memory .xlsx builders)
└── Bermudez.Tests.csproj
```

### 4.2 Naming conventions

- **Test class:** `<TypeUnderTest>Tests` (e.g. `PasswordHelperTests`).
- **Test method:** `MethodName_Scenario_ExpectedOutcome`
  - e.g. `VerifyPassword_CorrectPassword_ReturnsTrue`
  - e.g. `GenerateAiMarketPlanAsync_ReportNotFound_ThrowsKeyNotFoundException`
- **Arrange/Act/Assert** sections separated by blank lines (no comment headers required).
- **One logical assertion group per test** (multiple `Assert` calls allowed when verifying one behavior).
- **Theory data** via `[Theory]` + `[InlineData]` / `[MemberData]` for parameterized cases.

---

## 5. Test Strategy by Layer (Test Pyramid)

```
		▲  Few, slow
		│  ┌───────────────────────────────┐
		│  │  E2E / Integration (SQLite)   │  §8
		│  ├───────────────────────────────┤
		│  │  Repository + Controller      │  §7.10–7.13
		│  ├───────────────────────────────┤
		│  │  Service unit tests (mocked)  │  §7.5–7.9
		│  ├───────────────────────────────┤
		│  │  Pure logic (no mocks)        │  §7.1–7.4
		│  └───────────────────────────────┘
		▼  Many, fast
```

| Layer | Isolation technique | Speed |
|---|---|---|
| Domain / pure logic | Direct instantiation | Instant |
| Services | Moq for all dependencies | Fast |
| Repositories | EF Core InMemory / SQLite | Fast |
| Controllers | Moq services + `ControllerContext` | Fast |
| E2E | SQLite + real services (no network) | Slower |

---

## 6. Shared Test Infrastructure (Fixtures, Builders, Fakes)

These helpers are built **once** and reused across many tests.

### 6.1 `InMemoryDbContextFactory`
Creates a fresh `ApplicationDbContext` backed by a unique in-memory database per test.
- `Create()` → new context with `Guid`-named InMemory DB.
- `CreateSqlite()` → SQLite in-memory connection kept open for the test lifetime.

### 6.2 `TestConfiguration` (fake `IConfiguration`)
An in-memory `IConfiguration` built from a `Dictionary<string,string?>` so tests can set `AzureOpenAI:Endpoint`, `AzureOpenAI:ApiKey`, `FileStorage:LocalUploadPath`, etc.
- Helper `WithValidAzureCreds()` and `WithInvalidAzureCreds()` presets.

### 6.3 `FakeHttpMessageHandler`
A `DelegatingHandler`/`HttpMessageHandler` that returns canned `HttpResponseMessage`s, so `AzureOpenAiForecastService` and `ProductMatchingService` can be tested without network.
- `RespondWith(statusCode, jsonBody)`.
- `RespondWithSequence(...)` for retry scenarios.

### 6.4 Entity Builders (fluent)
- `DistributorStockReportBuilder`, `DistributorInventorySnapshotBuilder`, `MarketPlanningRecordBuilder`, `MarketPlanningLineBuilder`, `ProductMasterBuilder`, `AppUserBuilder`.
- Each provides sensible defaults + `.With...()` overrides to keep tests terse.

### 6.5 Excel Builders
- `ExcelWorkbookBuilder` — builds an in-memory `XLWorkbook`/`MemoryStream` with configurable header rows (rows 1–5), product rows (row 6+), order/sales/variance columns, and a `TOTAL` row, to drive parser tests.

### 6.6 `TempDirectoryFixture`
- Creates a unique temp directory, exposes it as `FileStorage:LocalUploadPath`, and deletes it on dispose (for `LocalBlobStorageService` tests).

---

## 7. Module-by-Module Test Cases

> Legend: **ID** = stable test identifier. **Type** = Unit / Theory / Integration. **Priority** = P0 (must), P1 (should), P2 (nice).

---

### 7.1 Domain Entities

**File(s):** `Domain/Entities/*Tests.cs`
**Why:** Entities carry default values and navigation-collection initialization that the rest of the app relies on. Cheap, high-value regression protection.

| ID | Test | Type | Priority |
|---|---|---|---|
| D-001 | `DistributorStockReport` defaults: `UploadStatus == "PROCESSED"`, `ReconciliationStatus == "VERIFIED"`, `ReconciliationDelta == 0`, `Snapshots` is empty non-null list, `CreatedAt` ≈ now (UTC). | Unit | P0 |
| D-002 | `DistributorInventorySnapshot` defaults: all decimals `0`, nullable fields `null`, `Receipts`/`HistoricalSales`/`Variances` non-null empty lists. | Unit | P0 |
| D-003 | `DistributorHistoricalSales.SellingDays` defaults to `5.0m`. | Unit | P1 |
| D-004 | `MarketPlanningRecord` defaults: `Status == "REVIEW_READY"`, `Lines`/`ChangeLogs`/`ApprovalEvents` non-null empty lists. | Unit | P0 |
| D-005 | `MarketPlanningLine` defaults: `TargetCoverDays == 28`, `DemandSignal == "STABLE"`, `RevisionReason == "NONE"`, `RowVersion` is empty array, `Projections` non-null empty list. | Unit | P0 |
| D-006 | `RollingHorizonProjection` defaults: numeric fields `0`, `WeekStartDate` null. | Unit | P1 |
| D-007 | `AppUser` defaults: `Role == "Distributor"`, `IsActive == true`. | Unit | P1 |
| D-008 | `ProductAlias` defaults: `MatchMethod == "EXACT"`, `Confidence == 1.0000m`, `IsActive == true`. | Unit | P1 |
| D-009 | `DistributorSalesObservation` defaults: `SellingDays == 5.0m`, `IsCurrent == true`, `IsCensored == false`, `IsAnomaly == false`. | Unit | P1 |
| D-010 | `DistributorSalesAnomaly` defaults: `AnomalyType == "WEATHER"`, `ExcludeFromTraining == true`. | Unit | P2 |
| D-011 | `OrderChangeLog` defaults: `FieldChanged == "AgreedQty"`. | Unit | P2 |
| D-012 | `ProductMaster` defaults: `Aliases`/`SalesHistory` non-null empty lists. | Unit | P2 |

---

### 7.2 Application — `PasswordHelper`

**File:** `Application/Common/PasswordHelperTests.cs`
**Why:** Security-critical. Pure functions, no mocks. Highest ROI.

| ID | Test | Type | Priority |
|---|---|---|---|
| P-001 | `HashPassword` returns non-empty string in `salt.hash` format (exactly one `.`). | Unit | P0 |
| P-002 | `HashPassword` produces different hashes for the same password (random salt). | Unit | P0 |
| P-003 | `VerifyPassword` returns `true` for correct password against its own hash. | Unit | P0 |
| P-004 | `VerifyPassword` returns `false` for wrong password. | Unit | P0 |
| P-005 | `VerifyPassword` returns `false` for empty/whitespace stored hash. | Unit | P0 |
| P-006 | `VerifyPassword` returns `false` for malformed hash (no `.`, or >2 parts). | Unit | P0 |
| P-007 | `VerifyPassword` returns `false` for non-base64 parts (throws internally → returns false). *(Verify current behavior: `Convert.FromBase64String` throws — decide whether to assert throw or false.)* | Unit | P1 |
| P-008 | `[Theory]` round-trip for several passwords incl. unicode, spaces, long strings. | Theory | P1 |
| P-009 | Hash is case-sensitive (password `"Abc"` ≠ `"abc"`). | Unit | P1 |

> **⚠ Review note (P-007):** `VerifyPassword` calls `Convert.FromBase64String` without try/catch, so a malformed-but-splittable hash throws `FormatException` rather than returning `false`. Decide: (a) test documents current throw behavior, or (b) flag as a bug to harden. **Recommend (b)** — but that is a code change, out of scope for this doc.

---

### 7.3 Application — JSON Converters

**File:** `Application/Common/JsonConvertersTests.cs`
**Why:** These converters make the app tolerant of AI responses that return numbers as strings. Critical for forecast parsing robustness.

**`FlexibleIntJsonConverter`**

| ID | Test | Type | Priority |
|---|---|---|---|
| J-001 | Reads JSON number `5` → `5`. | Unit | P0 |
| J-002 | Reads JSON number `5.6` → `6` (rounded). | Unit | P0 |
| J-003 | Reads JSON string `"5"` → `5`. | Unit | P0 |
| J-004 | Reads JSON string `"5.6"` → `6`. | Unit | P0 |
| J-005 | Reads JSON string `" 7 "` (whitespace) → `7`. | Unit | P1 |
| J-006 | Reads JSON `null` → `0`. | Unit | P0 |
| J-007 | Reads empty string `""` → `0`. | Unit | P1 |
| J-008 | Reads non-numeric string `"abc"` → `0`. | Unit | P1 |
| J-009 | Writes int → JSON number. | Unit | P1 |
| J-010 | Round-trips via a DTO with `[JsonConverter]` attribute. | Unit | P1 |

**`FlexibleDecimalJsonConverter`**

| ID | Test | Type | Priority |
|---|---|---|---|
| J-011 | Reads JSON number `12.34` → `12.34m`. | Unit | P0 |
| J-012 | Reads JSON string `"12.34"` → `12.34m`. | Unit | P0 |
| J-013 | Reads JSON `null` → `0m`. | Unit | P0 |
| J-014 | Reads empty/whitespace string → `0m`. | Unit | P1 |
| J-015 | Reads non-numeric string → `0m`. | Unit | P1 |
| J-016 | Reads integer JSON `10` → `10m`. | Unit | P1 |
| J-017 | Writes decimal → JSON number. | Unit | P1 |
| J-018 | Deserializes a full `AiForecastSkuResult` JSON where all numerics are strings (realistic AI output). | Unit | P0 |

---

### 7.4 Application — DTOs

**File:** `Application/DTOs/DtoDefaultsTests.cs`
**Why:** DTO defaults are relied upon by services (e.g. `UploadStatus`, `ReconciliationStatus`, `DemandSignal`, `TargetCoverDays`).

| ID | Test | Type | Priority |
|---|---|---|---|
| DT-001 | `DistributorStockReportDto` defaults: `UploadStatus == "PROCESSED"`, `ReconciliationStatus == "VERIFIED"`, `Snapshots` empty list. | Unit | P1 |
| DT-002 | `MarketPlanningRecordDto` default `Status == "REVIEW_READY"`; lists non-null. | Unit | P1 |
| DT-003 | `MarketPlanningLineDto` defaults: `TargetCoverDays == 28`, `DemandSignal == "STABLE"`, `RevisionReason == "NONE"`. | Unit | P1 |
| DT-004 | `ReviewerContext` defaults: `FullName == "System"`, `Role == "Coordinator"`, `MarketScope == "*"`. | Unit | P1 |
| DT-005 | `AzureOpenAiOptions` defaults: `DeploymentName == "gpt-5.6-terra"`, `ApiVersion == "2024-06-01"`, `MaxTokens == 16000`, `ReasoningEffort == "low"`. | Unit | P2 |
| DT-006 | `AiForecastSkuResult` default `DemandSignal == "STABLE"`; `Projections` non-null. | Unit | P2 |

---

### 7.5 Infrastructure — `ClosedXmlStockParserService`

**File:** `Infrastructure/Services/ClosedXmlStockParserServiceTests.cs`
**Why:** Core ingestion logic. Parses arbitrary distributor Excel layouts dynamically. High business value.
**Technique:** Build `.xlsx` in memory with ClosedXML; pass a `MemoryStream`; assert the returned `DistributorStockReportDto`. Use `NullLogger<ClosedXmlStockParserService>.Instance`.

| ID | Test | Type | Priority |
|---|---|---|---|
| X-001 | Parses a minimal valid inventory sheet → one snapshot with correct `OperatingCompanyCode` (from sheet name, uppercased). | Unit | P0 |
| X-002 | `FileSha256` is a 64-char lowercase hex string and matches an independently computed SHA-256 of the same bytes. | Unit | P0 |
| X-003 | `RawFileName` equals the passed `fileName`. | Unit | P0 |
| X-004 | `UploadStatus == "PROCESSED"`. | Unit | P1 |
| X-005 | Header metadata: `MARKET:` cell populates `MarketName`. | Unit | P0 |
| X-006 | Header metadata: `DISTRIBUTOR:` / `CUSTOMER:` populates `DistributorName`. | Unit | P0 |
| X-007 | Header metadata: `TO:` populates `SubmittedToCoordinator`. | Unit | P1 |
| X-008 | Header metadata: `STOCK AS AT <date>` populates `ReportAsOfDate`. | Unit | P0 |
| X-009 | Missing market metadata → `MarketName == "General Market"`. | Unit | P1 |
| X-010 | Explicit `reportDate` parameter overrides sheet/filename date. | Unit | P0 |
| X-011 | No explicit date + no sheet date → date parsed from filename (e.g. `"Stock and Sales 11TH JUNE 2026.xlsx"` → 2026-06-11). | Unit | P0 |
| X-012 | No date anywhere → falls back to `DateTime.Today`. | Unit | P1 |
| X-013 | Explicit `distributorName` parameter overrides sheet value. | Unit | P0 |
| X-014 | No distributor anywhere → derived as `"{MarketName} Distributor"`. | Unit | P1 |
| X-015 | No market and no distributor → `"Distributor ({fileNameWithoutExt})"`. | Unit | P2 |
| X-016 | Non-inventory worksheet (no stock headers) is skipped. | Unit | P0 |
| X-017 | Worksheet with < 6 rows is skipped. | Unit | P1 |
| X-018 | Worksheet with headers but no product rows is skipped. | Unit | P1 |
| X-019 | `DeriveCompanyCode`: short sheet name (≤20 chars) used verbatim uppercased. | Unit | P0 |
| X-020 | `DeriveCompanyCode`: long sheet name → first word (≤20 chars). | Unit | P1 |
| X-021 | `DeriveCompanyCode`: very long single word → truncated to 20 chars. | Unit | P2 |
| X-022 | Column mapping: `closing stock`, `physical stock`, `var`, `avg dly`, `stock out`, `expiry` headers map to correct fields. | Unit | P0 |
| X-023 | Order receipt columns (`Order rec`) → `Receipts` with `OrderReference`, `DateReceived`, `ReceivedCartons`; `TotalReceivedQty` = sum. | Unit | P0 |
| X-024 | Sales columns (`Sales ctn`) → `HistoricalSales` with `PeriodLabel`, `SellingDays`, `SalesCartons`, `IsMostRecentPeriod` (only the right-most sales column is most recent). | Unit | P0 |
| X-025 | `TotalSalesQty` equals the most-recent sales column value. | Unit | P0 |
| X-026 | `AvgDailySales` computed as `TotalSalesQty / SellingDays` (rounded 4dp) when not present in sheet. | Unit | P0 |
| X-027 | Variance columns (`damage`, `sample`, `expir`, `broken seal`) → `Variances`; zero values excluded. | Unit | P1 |
| X-028 | Product rows starting with `TOTAL` / ending `PRODUCTS` / containing `SUB TOTAL` are excluded from snapshots. | Unit | P0 |
| X-029 | Blank product-name rows are skipped. | Unit | P1 |
| X-030 | `SourceSheet` and `SourceRow` populated correctly. | Unit | P1 |
| X-031 | Reconciliation: matching `TOTAL` row → `ReconciliationStatus == "VERIFIED"`, delta 0. | Unit | P0 |
| X-032 | Reconciliation: `TOTAL` row mismatch > 0.5 → `ReconciliationStatus == "PARSE_TOTAL_MISMATCH"`, delta = max abs diff. | Unit | P0 |
| X-033 | Reconciliation: small mismatch (0 < delta ≤ 0.5) → `ReconciliationStatus == "ROUNDING_PASS"`. | Unit | P1 |
| X-034 | Multiple inventory sheets → snapshots from all, each tagged with its own company code. | Unit | P0 |
| X-035 | Numeric cells stored as text are parsed correctly (`GetDecimal`). | Unit | P1 |
| X-036 | Empty numeric cells → `0` (or `null` for nullable fields). | Unit | P1 |
| X-037 | Date cells (real `XLDataType.DateTime`) parsed for `EarliestExpiryDate` and `DateReceived`. | Unit | P1 |
| X-038 | `cancellationToken` already cancelled → operation observes cancellation. *(Note: parser wraps in `Task.Run(..., ct)`; verify behavior.)* | Unit | P2 |

---

### 7.6 Infrastructure — `AzureOpenAiForecastService`

**File:** `Infrastructure/Services/AzureOpenAiForecastServiceTests.cs`
**Why:** Contains the **deterministic fallback forecast algorithm** (`GenerateDemandUntruncatedForecast`) that runs whenever Azure creds are missing/invalid or the API fails. This is pure, testable business logic and the most important part to lock down.
**Technique:** Inject `HttpClient` with `FakeHttpMessageHandler`, fake `IConfiguration`, `NullLogger`.

**A. Credential gating & fallback routing**

| ID | Test | Type | Priority |
|---|---|---|---|
| A-001 | Empty snapshots → returns empty list (no HTTP call). | Unit | P0 |
| A-002 | Invalid/placeholder creds (`your-resource-name`, short key) → uses fallback algorithm, no HTTP call. | Unit | P0 |
| A-003 | Valid creds + HTTP 200 with valid JSON → returns parsed AI results. | Unit | P0 |
| A-004 | Valid creds + HTTP 500 → catches, logs, falls back to algorithm. | Unit | P0 |
| A-005 | Valid creds + HTTP 200 but empty `content` → falls back for that batch. | Unit | P1 |
| A-006 | Valid creds + `finish_reason == "length"` + empty content → falls back for that batch. | Unit | P1 |
| A-007 | Response wrapped in ```json fences → parsed correctly. | Unit | P0 |
| A-008 | Response with numerics as strings → parsed via flexible converters. | Unit | P0 |
| A-009 | HTTP error mentioning `temperature` → retries without temperature, then succeeds. | Unit | P1 |
| A-010 | Batches > 8 SKUs → multiple HTTP calls (verify batching). | Unit | P1 |

**B. Fallback algorithm — `GenerateDemandUntruncatedForecast` (via invalid creds)**

| ID | Test | Type | Priority |
|---|---|---|---|
| A-011 | Zero demand (no sales, no stock) → `DemandSignal == "NO_DEMAND"`, all 6 projections zero, `TotalRecommendedQty == 0`. | Unit | P0 |
| A-012 | Normal SKU → 6 projections with `WeekIndex` 1..6. | Unit | P0 |
| A-013 | `TotalRecommendedQty` equals Week 1 `RecommendedCartons`. | Unit | P0 |
| A-014 | Week 1 order covers demand + deficit to reach 2-week cover, rounded up to nearest 5. | Unit | P0 |
| A-015 | Weeks 2–6 each have `RecommendedCartons > 0` (rolling weekly sailings), rounded to 5. | Unit | P0 |
| A-016 | `AvgDailySales` derived from `TotalSalesQty / 5` when `AvgDailySales` is null/0. | Unit | P0 |
| A-017 | Stockout un-truncation: `stockoutDays > 0 && stockoutLoss > 0` adds `stockoutLoss * 0.5` to weekly demand. | Unit | P0 |
| A-018 | `DemandSignal == "STOCKOUT_RECOVERY"` when `stockoutDays > 0`. | Unit | P0 |
| A-019 | `DemandSignal == "GROWING"` when `TotalSalesQty > currentStock * 0.8` and stock > 0. | Unit | P0 |
| A-020 | `DemandSignal == "EXCESS_STOCK"` when `currentStock > weeklyDemand * 8`. | Unit | P0 |
| A-021 | `DemandSignal == "NORMAL_DEMAND"` otherwise. | Unit | P1 |
| A-022 | Minimum weekly demand floor of 2 when stock > 0 and computed demand < 2. | Unit | P1 |
| A-023 | `ProjectedEndingStock` never negative (clamped to 0). | Unit | P0 |
| A-024 | `ProjectedDaysOfCover` computed as `endingStock / (weeklyDemand/7)`, rounded; 28 when demand 0. | Unit | P1 |
| A-025 | `InTransitArrivalCartons` only in Week 2 = `TotalReceivedQty * 0.5` when receipts exist. | Unit | P1 |
| A-026 | Weekly demand grows ~1.5% per week (`1 + w*0.015`). | Unit | P2 |
| A-027 | `currentStock` uses `PhysicalStock` when > 0 else `BookClosingStock`. | Unit | P0 |
| A-028 | Rationale text matches the demand signal branch. | Unit | P2 |

---

### 7.7 Infrastructure — `MarketPlanningService`

**File:** `Infrastructure/Services/MarketPlanningServiceTests.cs`
**Why:** Orchestrates the whole Phase-2 planning flow and enforces **authorization rules**. Mock all 4 dependencies (`IDistributorStockReportRepository`, `IMarketPlanningRepository`, `IAzureOpenAiForecastService`, `IConfiguration`) + `NullLogger`.

**A. `GenerateAiMarketPlanAsync`**

| ID | Test | Type | Priority |
|---|---|---|---|
| M-001 | Report not found → throws `KeyNotFoundException`. | Unit | P0 |
| M-002 | Report with zero snapshots → throws `InvalidOperationException`. | Unit | P0 |
| M-003 | `companyFilter` set → only matching `OperatingCompanyCode` snapshots processed. | Unit | P0 |
| M-004 | `companyFilter == "ALL"` (case-insensitive) → no filtering. | Unit | P0 |
| M-005 | Auto `PlanningCycleName` format `"Cycle {yyyy}-W{ww} ({Month})"` when not supplied. | Unit | P0 |
| M-006 | Supplied `PlanningCycleName` is preserved. | Unit | P1 |
| M-007 | `AiModelUsed` = `"{DeploymentName} (Azure OpenAI)"` from config; default `gpt-4o` when config missing. | Unit | P1 |
| M-008 | AI result matched by `ProductDescription` (case-insensitive) → line uses AI `RecommendedQty`, `DemandSignal`, rationale. | Unit | P0 |
| M-009 | AI returns no match for a SKU → fallback 6 projections generated, `RecommendedQty == 0`. | Unit | P0 |
| M-010 | AI projections mapped to `RollingHorizonProjection` with `WeekStartDate = baseDate + 7*weekIndex`. | Unit | P0 |
| M-011 | `CurrentStock` = `PhysicalStock` when > 0 else `BookClosingStock`. | Unit | P0 |
| M-012 | `AgreedQty` initialized to `RecommendedQty`; `OriginalRequestedQty == 0`; `ShippedQty == 0`. | Unit | P0 |
| M-013 | `TargetCoverDays == 28`; `RevisionReason == "INITIAL_AI_RECOMMENDATION"`. | Unit | P1 |
| M-014 | `MatchedProductId` values passed to `GetLast6MonthsSalesHistoryAsync` (distinct). | Unit | P1 |
| M-015 | `Status == "REVIEW_READY"`; `AiGenerationSummary` mentions SKU count and company count. | Unit | P1 |
| M-016 | Saved record returned as DTO with lines/projections mapped. | Unit | P0 |
| M-017 | Fallback projections: 6 weeks, `ForecastSalesCartons = round(avgDailySales*7)`, `RecommendedCartons` only week 1. | Unit | P1 |

**B. `GetPlanDetailsAsync`**

| ID | Test | Type | Priority |
|---|---|---|---|
| M-018 | Record not found → returns `null`. | Unit | P0 |
| M-019 | Distributor reviewer with mismatched `MarketScope` → throws `UnauthorizedAccessException`. | Unit | P0 |
| M-020 | Distributor reviewer with `MarketScope == "*"` → allowed. | Unit | P0 |
| M-021 | Distributor reviewer with matching market → allowed. | Unit | P0 |
| M-022 | Non-distributor reviewer → allowed regardless of market. | Unit | P1 |
| M-023 | `companyFilter` forwarded to repository. | Unit | P1 |

**C. `GetAllPlansAsync`**

| ID | Test | Type | Priority |
|---|---|---|---|
| M-024 | Distributor with specific market → only that market's plans returned. | Unit | P0 |
| M-025 | Distributor with `"*"` → all plans. | Unit | P1 |
| M-026 | Non-distributor → all plans. | Unit | P1 |

**D. `SaveRevisionsAsync`**

| ID | Test | Type | Priority |
|---|---|---|---|
| M-027 | Delegates to `SaveRevisionsWithAuditAsync` and returns changed count. | Unit | P0 |

**E. `SubmitForApprovalAsync`**

| ID | Test | Type | Priority |
|---|---|---|---|
| M-028 | Coordinator → allowed, calls `TransitionStatusAsync(..., "SUBMITTED_FOR_APPROVAL", "PENDING_MANAGER_APPROVAL", ...)`. | Unit | P0 |
| M-029 | ExportManager → allowed. | Unit | P0 |
| M-030 | Distributor/Marketing → throws `UnauthorizedAccessException`. | Unit | P0 |

**F. `ReturnForRevisionAsync`**

| ID | Test | Type | Priority |
|---|---|---|---|
| M-031 | ExportManager → allowed, transitions to `"REVISIONS_UNDERWAY"`. | Unit | P0 |
| M-032 | Non-ExportManager → throws `UnauthorizedAccessException`. | Unit | P0 |

**G. `ConfirmPlanAsync`**

| ID | Test | Type | Priority |
|---|---|---|---|
| M-033 | ExportManager → allowed, transitions to `"CONFIRMED"`. | Unit | P0 |
| M-034 | `actor == null` → defaults to system ExportManager and succeeds. | Unit | P0 |
| M-035 | Non-ExportManager actor → throws `UnauthorizedAccessException`. | Unit | P0 |

**H. `GetLineHistoryAsync`**

| ID | Test | Type | Priority |
|---|---|---|---|
| M-036 | Maps `OrderChangeLog` entities → DTOs with all fields. | Unit | P1 |
| M-037 | Empty history → empty list. | Unit | P2 |

---

### 7.8 Infrastructure — `ProductMatchingService`

**File:** `Infrastructure/Services/ProductMatchingServiceTests.cs`
**Why:** Master-data matching precedence (exact → alias → AI) drives forecast accuracy. Uses `ApplicationDbContext` (InMemory) + fake `HttpClient` + fake `IConfiguration`.

| ID | Test | Type | Priority |
|---|---|---|---|
| PM-001 | Empty snapshots → no-op, no DB writes. | Unit | P0 |
| PM-002 | Empty `product_masters` → all snapshots marked `UNMATCHED`, `MatchedProductId == null`. | Unit | P0 |
| PM-003 | Exact master match by company + description → `MatchMethod == "EXACT_MASTER"`. | Unit | P0 |
| PM-004 | Exact master match by brand name + description → `EXACT_MASTER`. | Unit | P0 |
| PM-005 | Normalized (case/punctuation-insensitive) master match → `EXACT_MASTER`. | Unit | P0 |
| PM-006 | Alias match by company + normalized text → `MatchMethod == "ALIAS_MATCH"`. | Unit | P0 |
| PM-007 | Alias with `MatchMethod == "AI_SUGGESTED"` → snapshot `MatchMethod == "AI_SUGGESTED"`. | Unit | P0 |
| PM-008 | Inactive alias (`IsActive == false`) is ignored. | Unit | P0 |
| PM-009 | Unmatched + invalid AI creds → marked `UNMATCHED`. | Unit | P0 |
| PM-010 | Unmatched + valid creds + AI returns match → `AI_SUGGESTED`, alias persisted. | Unit | P0 |
| PM-011 | AI returns `MatchedProductId == null` → `UNMATCHED`. | Unit | P0 |
| PM-012 | AI returns id not in catalog → `UNMATCHED`. | Unit | P1 |
| PM-013 | AI alias not duplicated if already exists (normalized). | Unit | P1 |
| PM-014 | AI confidence clamped to ≤ 1.0; default 0.85 when ≤ 0. | Unit | P1 |
| PM-015 | AI HTTP failure → batch marked `UNMATCHED`, no crash. | Unit | P0 |
| PM-016 | AI response wrapped in markdown fences → parsed. | Unit | P1 |
| PM-017 | Batches of > 20 unmatched → multiple AI calls. | Unit | P2 |
| PM-018 | `MatchedProductDescription` populated from matched master. | Unit | P1 |

---

### 7.9 Infrastructure — `LocalBlobStorageService`

**File:** `Infrastructure/Storage/LocalBlobStorageServiceTests.cs`
**Why:** File persistence + path handling. Use `TempDirectoryFixture`.

| ID | Test | Type | Priority |
|---|---|---|---|
| B-001 | Constructor creates the storage directory if missing. | Unit | P0 |
| B-002 | `SaveFileAsync` writes file to `{base}/{yyyy-MM}/{guid}_{name}` and returns `/uploads/{yyyy-MM}/{guid}_{name}`. | Unit | P0 |
| B-003 | `SaveFileAsync` sanitizes path traversal in `fileName` (`Path.GetFileName`). | Unit | P0 |
| B-004 | `SaveFileAsync` resets stream position when seekable. | Unit | P1 |
| B-005 | `GetFileAsync` returns stream with identical content for a saved file. | Unit | P0 |
| B-006 | `GetFileAsync` returns `null` for a non-existent file. | Unit | P0 |
| B-007 | `GetFileAsync` handles leading `/` and `\` and the `uploads/` prefix. | Unit | P1 |
| B-008 | Configured `FileStorage:LocalUploadPath` is honored. | Unit | P1 |
| B-009 | Default path used when config missing. | Unit | P2 |

---

### 7.10 Infrastructure — `DistributorStockReportRepository`

**File:** `Infrastructure/Repositories/DistributorStockReportRepositoryTests.cs`
**Why:** Persistence + the sales-observation append side-effect. Use EF Core InMemory (or SQLite for cascade tests).

| ID | Test | Type | Priority |
|---|---|---|---|
| R-001 | `AddAsync` persists report + snapshots + receipts + sales + variances; returns entity with `Id > 0`. | Integration | P0 |
| R-002 | `AddAsync` appends `DistributorSalesObservation` rows (one per historical sales line). | Integration | P0 |
| R-003 | Observation `DailyRate = SalesCartons / SellingDays` (4dp); `SellingDays` defaults to 5 when ≤ 0. | Integration | P0 |
| R-004 | Observation `IsCensored == true` when `StockoutDays > 0` or `StockoutLossCartons > 0`. | Integration | P0 |
| R-005 | Observation `WeekEndingDate`: most-recent period = report date; others = report date − 7 days. | Integration | P0 |
| R-006 | Observation `ProductMasterId` copied from snapshot `MatchedProductId`. | Integration | P1 |
| R-007 | `AddReportAsync` delegates to `AddAsync`. | Integration | P1 |
| R-008 | `GetByIdAsync` returns report with all nested collections eagerly loaded. | Integration | P0 |
| R-009 | `GetByIdAsync` returns `null` for unknown id. | Integration | P0 |
| R-010 | `GetWithDetailsAsync` behaves like `GetByIdAsync`. | Integration | P1 |
| R-011 | `GetAllReportsAsync` ordered by `ReportAsOfDate` desc then `Id` desc. | Integration | P0 |
| R-012 | `DeleteReportAsync` removes report and cascades to children; returns `true`. | Integration | P0 |
| R-013 | `DeleteReportAsync` returns `false` for unknown id. | Integration | P0 |
| R-014 | `AddAsync` still succeeds if observation append throws (logged, swallowed). | Integration | P1 |

---

### 7.11 Infrastructure — `MarketPlanningRepository`

**File:** `Infrastructure/Repositories/MarketPlanningRepositoryTests.cs`
**Why:** Revision/audit/concurrency rules and status transitions are business-critical and complex.

**A. Reads**

| ID | Test | Type | Priority |
|---|---|---|---|
| MR-001 | `GetByIdAsync` includes `StockReport`. | Integration | P1 |
| MR-002 | `GetWithDetailsAsync` includes lines+projections, change logs, approval events. | Integration | P0 |
| MR-003 | `GetWithDetailsAsync` with `companyFilter` filters lines (case-insensitive); `"ALL"` = no filter. | Integration | P0 |
| MR-004 | `GetAllAsync` ordered by `CreatedAt` desc. | Integration | P1 |
| MR-005 | `GetLineChangeLogsAsync` filtered by line, ordered by `ChangedAtUtc` desc. | Integration | P1 |
| MR-006 | `GetLast6MonthsSalesHistoryAsync` filters by product ids and `SalesDate >= asOfDate-6mo`, grouped by product. | Integration | P0 |
| MR-007 | `GetLast6MonthsSalesHistoryAsync` with empty ids → empty dictionary. | Integration | P1 |

**B. Writes / revisions**

| ID | Test | Type | Priority |
|---|---|---|---|
| MR-008 | `AddAsync` persists record + lines + projections. | Integration | P0 |
| MR-009 | `UpdateAsync` sets `UpdatedAt` and persists. | Integration | P1 |
| MR-010 | `SaveRevisionsWithAuditAsync` unknown record → `KeyNotFoundException`. | Integration | P0 |
| MR-011 | `SaveRevisionsWithAuditAsync` on `CONFIRMED` record → `InvalidOperationException`. | Integration | P0 |
| MR-012 | Distributor with mismatched market → `UnauthorizedAccessException`. | Integration | P0 |
| MR-013 | Negative `AgreedQty` or `OriginalRequestedQty` → `InvalidOperationException`. | Integration | P0 |
| MR-014 | RowVersion mismatch → `InvalidOperationException` (concurrency). | Integration | P0 |
| MR-015 | Changing `AgreedQty` without a revision reason → `InvalidOperationException`. | Integration | P0 |
| MR-016 | Changing `AgreedQty` with reason → change log created, line updated, `LastModifiedBy/Role` set. | Integration | P0 |
| MR-017 | Changing `OriginalRequestedQty` → change log with default reason `DEMAND_ADJUSTMENT`. | Integration | P0 |
| MR-018 | No changes → returns 0, no change logs, status unchanged. | Integration | P0 |
| MR-019 | First revision on `REVIEW_READY` → status becomes `REVISIONS_UNDERWAY`; approval event `REVISION_SAVED` added. | Integration | P0 |
| MR-020 | Revision on already-`REVISIONS_UNDERWAY` → status unchanged, event still added. | Integration | P1 |
| MR-021 | Unknown `LineId` in updates → silently skipped. | Integration | P1 |

**C. Status transitions**

| ID | Test | Type | Priority |
|---|---|---|---|
| MR-022 | `TransitionStatusAsync` unknown record → returns `false`. | Integration | P0 |
| MR-023 | `TransitionStatusAsync` on `CONFIRMED` → `InvalidOperationException`. | Integration | P0 |
| MR-024 | Transition to `CONFIRMED` sets `ConfirmedBy` + `ConfirmedAtUtc`. | Integration | P0 |
| MR-025 | Every transition adds an `OrderApprovalEvent` with from/to status. | Integration | P0 |
| MR-026 | `UpdateAgreedQuantitiesAsync` updates matching lines, sets reason `COMMERCIAL_AGREEMENT`, record status `AGREED`. | Integration | P1 |
| MR-027 | `DeleteAsync` removes record; no-op for unknown id. | Integration | P1 |

---

### 7.12 Infrastructure — `ApplicationDbContext` (model configuration)

**File:** `Infrastructure/Data/ApplicationDbContextModelTests.cs`
**Why:** Verify table/column mappings and relationships so schema drift is caught early. Use `context.Model`.

| ID | Test | Type | Priority |
|---|---|---|---|
| C-001 | All 16 entities are mapped to the expected table names (`distributor_stock_reports`, etc.). | Unit | P1 |
| C-002 | `DistributorStockReport` → `Snapshots` cascade delete configured. | Unit | P1 |
| C-003 | `DistributorInventorySnapshot` → `Receipts`/`HistoricalSales`/`Variances` cascade delete. | Unit | P1 |
| C-004 | Key column names (`id`, `report_id`, ...) match snake_case mapping. | Unit | P2 |
| C-005 | Decimal precision configured (e.g. `decimal(12,2)`, `decimal(12,4)`). | Unit | P2 |
| C-006 | `MarketPlanningRecord` → `Lines`/`ChangeLogs`/`ApprovalEvents` relationships. | Unit | P2 |

> **Note:** `DbInitializer` executes raw DDL against SQL Server and is **not** unit-testable without a real DB. It is covered only by the manual `TestRunner` smoke test. (See §9.)

---

### 7.13 Web — Controllers

**File:** `Web/Controllers/*Tests.cs`
**Why:** Verify action outcomes (redirects, status codes, model state, auth) with mocked services. Set up `ControllerContext` with a `ClaimsPrincipal` to simulate roles/market scope.

**A. `AccountController`** (uses `ApplicationDbContext` → InMemory)

| ID | Test | Type | Priority |
|---|---|---|---|
| W-001 | `Login` GET when authenticated → redirects to Home/Index. | Unit | P1 |
| W-002 | `Login` POST with empty email/password → returns View with error. | Unit | P0 |
| W-003 | `Login` POST unknown user → View with error. | Unit | P0 |
| W-004 | `Login` POST inactive user → View with error. | Unit | P0 |
| W-005 | `Login` POST wrong password → View with error. | Unit | P0 |
| W-006 | `Login` POST valid → signs in, redirects to Home/Index. | Unit | P0 |
| W-007 | `Login` POST valid + local `returnUrl` → redirects to `returnUrl`. | Unit | P1 |
| W-008 | `Login` POST valid + external `returnUrl` → redirects to Home (open-redirect guard). | Unit | P0 |
| W-009 | Email lookup is case-insensitive and trimmed. | Unit | P1 |
| W-010 | `Logout` POST → signs out, redirects to Login. | Unit | P1 |
| W-011 | `AccessDenied` GET → returns View. | Unit | P2 |

**B. `HomeController`**

| ID | Test | Type | Priority |
|---|---|---|---|
| W-012 | `Index` sets `ViewBag.TotalReports`, `TotalSnapshots`, `LatestReport`; returns top 5. | Unit | P1 |
| W-013 | `Index` with no reports → counts 0, `LatestReport` null. | Unit | P1 |
| W-014 | `Error` → returns View. | Unit | P2 |

**C. `ReportsController`**

| ID | Test | Type | Priority |
|---|---|---|---|
| W-015 | `Index` returns all reports. | Unit | P1 |
| W-016 | `Details` unknown id → `NotFound`. | Unit | P0 |
| W-017 | `Details` known id → View with `ViewBag.SelectedCompany` uppercased. | Unit | P1 |
| W-018 | `Delete` success → success TempData + redirect to Index. | Unit | P0 |
| W-019 | `Delete` failure → error TempData + redirect to Index. | Unit | P1 |

**D. `UploadController`**

| ID | Test | Type | Priority |
|---|---|---|---|
| W-020 | `ProcessUpload` null/empty file → ModelState error, View "Index". | Unit | P0 |
| W-021 | `ProcessUpload` non-`.xlsx` extension → ModelState error, View "Index". | Unit | P0 |
| W-022 | `ProcessUpload` valid file → saves blob, parses, matches, saves report, redirects to Reports/Details. | Unit | P0 |
| W-023 | `ProcessUpload` sets `BlobStorageUrl` from blob service onto DTO/report. | Unit | P1 |
| W-024 | `ProcessUpload` maps all nested collections (receipts/sales/variances) to entities. | Unit | P0 |
| W-025 | `ProcessUpload` calls `MatchAndResolveProductsAsync` before saving. | Unit | P1 |
| W-026 | `ProcessUpload` exception → ModelState error, View "Index". | Unit | P0 |
| W-027 | `ProcessUpload` success TempData message contains distributor/market/SKU count. | Unit | P2 |

**E. `MarketPlanningController`**

| ID | Test | Type | Priority |
|---|---|---|---|
| W-028 | `Index` passes reviewer context (from claims) to service. | Unit | P1 |
| W-029 | `Generate` unknown report → `NotFound`. | Unit | P0 |
| W-030 | `Generate` known report → View with `ViewBag.Companies` distinct/sorted. | Unit | P1 |
| W-031 | `GenerateForecast` success → success TempData + redirect to Details. | Unit | P0 |
| W-032 | `GenerateForecast` exception → error TempData + redirect to Reports/Details. | Unit | P0 |
| W-033 | `Details` unknown plan → `NotFound`. | Unit | P0 |
| W-034 | `Details` `UnauthorizedAccessException` → `Forbid`. | Unit | P0 |
| W-035 | `Details` success → View with `ViewBag.CurrentCompany` and `ViewBag.Companies`. | Unit | P1 |
| W-036 | `SaveAgreedQuantities` null/empty updates → `BadRequest`. | Unit | P0 |
| W-037 | `SaveAgreedQuantities` success → JSON `{ success = true, changedCount }`. | Unit | P0 |
| W-038 | `SaveAgreedQuantities` `UnauthorizedAccessException` → 403 JSON. | Unit | P0 |
| W-039 | `SaveAgreedQuantities` `InvalidOperationException` → 400 JSON. | Unit | P0 |
| W-040 | `SaveAgreedQuantities` other exception → 500 JSON. | Unit | P1 |
| W-041 | `SubmitForApproval` success → success TempData + redirect to Details. | Unit | P1 |
| W-042 | `SubmitForApproval` exception → error TempData + redirect. | Unit | P1 |
| W-043 | `ReturnForRevision` success/exception → correct TempData + redirect. | Unit | P1 |
| W-044 | `Confirm` success/exception → correct TempData + redirect. | Unit | P1 |
| W-045 | `LineHistory` → returns JSON of history. | Unit | P2 |
| W-046 | `GetCurrentReviewer` maps claims (id, name, role, market scope) correctly. | Unit | P1 |

**F. `AdminController`** (uses `ApplicationDbContext` → InMemory)

| ID | Test | Type | Priority |
|---|---|---|---|
| W-047 | `Users` returns users ordered by role then name. | Unit | P1 |
| W-048 | `CreateUser` missing required fields → error TempData + redirect. | Unit | P0 |
| W-049 | `CreateUser` duplicate email (case-insensitive) → error TempData. | Unit | P0 |
| W-050 | `CreateUser` success → user persisted with hashed password; `AssignedMarket` only for Distributor role. | Unit | P0 |
| W-051 | `UpdateUser` unknown id → error TempData. | Unit | P0 |
| W-052 | `UpdateUser` success → role/market/active updated; market cleared for non-Distributor. | Unit | P0 |
| W-053 | `ResetPassword` short password (<6) → error TempData. | Unit | P0 |
| W-054 | `ResetPassword` success → new hash verifies against new password. | Unit | P0 |
| W-055 | `Products` returns masters + aliases in ViewBag. | Unit | P1 |
| W-056 | `AddProductMaster` missing fields → error TempData. | Unit | P0 |
| W-057 | `AddProductMaster` success → company uppercased, brand defaults to company. | Unit | P1 |
| W-058 | `AuditLogs` filters change logs by role; returns latest 250; approval events latest 100. | Unit | P1 |

---

## 8. Integration / End-to-End Tests

**File:** `Integration/IngestionPipelineTests.cs`, `Integration/PlanningPipelineTests.cs`
**Why:** Verify the full flow with real services wired together against SQLite in-memory (no network, no SQL Server).

| ID | Test | Type | Priority |
|---|---|---|---|
| E-001 | Upload → parse (real `ClosedXmlStockParserService`) → match (real `ProductMatchingService`, no AI) → save (real repo) → read back: all 5 tables populated. | Integration | P0 |
| E-002 | Generate plan (real `MarketPlanningService` + real repos + **stubbed** `IAzureOpenAiForecastService`) → plan persisted with 6 projections per line. | Integration | P0 |
| E-003 | Full revision → submit → return → confirm lifecycle against SQLite, verifying status + audit trail. | Integration | P1 |
| E-004 | Cascade delete: deleting a report removes snapshots/receipts/sales/variances. | Integration | P1 |

> **Note:** These use SQLite (not InMemory) where relational behavior (cascade, `AsSplitQuery`) matters. `IAzureOpenAiForecastService` is always stubbed — never call the live API in tests.

---

## 9. What We Will NOT Unit Test (and why)

| Item | Reason | Covered by |
|---|---|---|
| `Bermudez.TestRunner/Program.cs` | Console E2E smoke test; requires live SQL Server, real `.xlsx`, live Azure OpenAI. | Manual run |
| `DbInitializer.InitializeAsync` | Executes raw SQL Server DDL; not portable to in-memory providers. | Manual `TestRunner` |
| Live Azure OpenAI HTTP contract | External, non-deterministic, costs money. | Mocked in §7.6/7.8 |
| Razor views (`.cshtml`) | UI rendering; out of scope. | Manual / UI tests |
| `Program.cs` DI wiring (Web) | Composition root; verified by app startup. | Manual smoke |
| `appsettings.json` secrets | Configuration, not logic. | N/A |

---

## 10. Test Data & Fixtures Inventory

| Fixture | Purpose | Location |
|---|---|---|
| `InMemoryDbContextFactory` | Fresh DB per test | `TestSupport/Fixtures` |
| `SqliteDbContextFactory` | Relational behavior tests | `TestSupport/Fixtures` |
| `TestConfiguration` | Fake `IConfiguration` (valid/invalid Azure creds) | `TestSupport/Fakes` |
| `FakeHttpMessageHandler` | Canned HTTP responses | `TestSupport/Fakes` |
| `ExcelWorkbookBuilder` | In-memory `.xlsx` for parser | `TestSupport/Excel` |
| `TempDirectoryFixture` | Isolated file storage | `TestSupport/Fixtures` |
| Entity builders | Terse entity creation | `TestSupport/Builders` |
| `StubForecastService` | Deterministic `IAzureOpenAiForecastService` | `TestSupport/Fakes` |

---

## 11. Coverage Targets & CI Integration

### 11.1 Coverage targets (initial, pragmatic)

| Layer | Target line coverage |
|---|---|
| `Bermudez.Application` (Common, DTOs) | ≥ 90% |
| `Bermudez.Infrastructure` (Services) | ≥ 80% |
| `Bermudez.Infrastructure` (Repositories) | ≥ 75% |
| `Bermudez.Web` (Controllers) | ≥ 70% |
| `Bermudez.Domain` | ≥ 60% (mostly defaults) |
| **Overall** | **≥ 75%** |

### 11.2 Commands

```powershell
# Run all tests
dotnet test

# Run with coverage
dotnet test --collect:"XPlat Code Coverage"

# Run a single class
dotnet test --filter "FullyQualifiedName~PasswordHelperTests"

# Run by trait/category (if [Trait("Category","...")] used)
dotnet test --filter "Category=Integration"
```

### 11.3 CI (example GitHub Actions step)

```yaml
- name: Test
  run: dotnet test Bermudez.Tests/Bermudez.Tests.csproj --configuration Release --collect:"XPlat Code Coverage"
```

---

## 12. Implementation Order (Phased Plan)

| Phase | Scope | Tests | Rationale |
|---|---|---|---|
| **Phase 0** | Scaffold `Bermudez.Tests`, add packages, add to solution, verify `dotnet test` runs (0 tests). | — | Prove the harness works. |
| **Phase 1** | Pure logic: `PasswordHelper`, JSON converters, DTO/entity defaults. | P-*, J-*, DT-*, D-* | No mocks; fastest wins; highest ROI. |
| **Phase 2** | `AzureOpenAiForecastService` fallback algorithm + credential gating. | A-* | Pure business logic; critical. |
| **Phase 3** | `MarketPlanningService` (mocked deps). | M-* | Authorization + orchestration. |
| **Phase 4** | `ClosedXmlStockParserService` (Excel builders). | X-* | Core ingestion. |
| **Phase 5** | Repositories (InMemory/SQLite). | R-*, MR-* | Persistence + audit rules. |
| **Phase 6** | `ProductMatchingService`, `LocalBlobStorageService`. | PM-*, B-* | Matching + storage. |
| **Phase 7** | Controllers (mocked services). | W-* | Action outcomes. |
| **Phase 8** | Integration/E2E (SQLite). | E-* | Full-flow confidence. |
| **Phase 9** | `ApplicationDbContext` model config. | C-* | Schema drift guard. |

---

## 13. Open Questions for Review

Please confirm/adjust before implementation:

1. **Assertion library:** Use **FluentAssertions** (readable) or stick to built-in xUnit `Assert` (zero extra dependency)?
2. **Test project count:** One `Bermudez.Tests` project (recommended) or split per layer?
3. **EF provider for repository tests:** **InMemory** (fast, but no relational semantics) or **SQLite in-memory** (closer to production, slightly slower)? Recommendation: SQLite for repositories, InMemory for controller/DB-context tests.
4. **`PasswordHelper.VerifyPassword` malformed-hash behavior (P-007):** Document the current `FormatException` throw, or treat as a bug to harden (would require a small production change)?
5. **Controller tests:** Include `Bermudez.Web` project reference (may need `<FrameworkReference Include="Microsoft.AspNetCore.App" />`), or test controllers via a separate approach?
6. **Coverage gate:** Enforce a minimum coverage threshold in CI (e.g. fail under 75%), or report-only initially?
7. **Naming:** Confirm the `MethodName_Scenario_ExpectedOutcome` convention.
8. **Scope confirmation:** Is the `Bermudez.TestRunner` to remain a manual smoke test (not converted to xUnit)?

---

*End of TestCases.md — awaiting review before implementation.*
