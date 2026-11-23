# Bermudez Export Planning Platform: Team & TL Architecture Walkthrough
> **Document Purpose**: A plain-English, intuitive explanation of the system architecture, business flowcharts, and technical decisions. Use this guide to walk your Team Lead (TL) and engineering teammates through the project in 15 minutes.

---

## 1. The 30-Second Elevator Pitch

> *"Today, Bermudez Group's export team manually manages millions of dollars in Caribbean food exports using massive, fragile Excel spreadsheets (some over 10MB with 1,500 columns). When distributors email orders, coordinators spend days recalculating stock run-rates and re-typing orders into Dynamics ERPs. When items are out of stock, orders are changed or rolled, but nobody tracks the original demand or why changes happened.*
>
> *We are building a unified, automated cloud platform in **.NET Core MVC 10**, **SQL Server / Azure SQL**, and **Azure OpenAI**. It ingests messy distributor spreadsheets, runs mathematical inventory forecasting across a rolling 6-week horizon, enables collaborative reviews, enforces strict shipping deadlines and 3-day cutoffs, and automatically pushes confirmed orders into the correct company ERP (Dynamics 365 and Dynamics AX) via a resilient Outbox pattern."*

---

## 2. Before vs. After: The Problem We Are Solving

| Pain Point in Current Excel Process | How Our Platform Solves It |
| :--- | :--- |
| **Messy Distributor Spreadsheets**: Every Caribbean distributor submits a different Excel layout every Friday. | **Azure OpenAI Schema Extractor**: Automatically normalizes any Excel format into a clean, canonical JSON structure. |
| **Calculation Errors & Hours of Math**: Coordinators manually calculate run-rates, transit times, and days of stock cover. | **Deterministic C# Replenishment Engine**: Instantly computes run-rates, seasonal buffers (e.g. hurricane rules), and recommended order quantities. |
| **Lost Demand Signals**: If a customer orders 1,000 cases of Crix but only 600 ship due to stock shortages, the ERP only records 600. | **The 4-Quantity Model**: Always preserves `OriginalRequestedQty`, `RecommendedQty`, `AgreedQty`, and `ShippedQty` separately. |
| **Manual ERP Typing & Desync**: Coordinators re-key orders into Dynamics 365 or AX 2012 by hand. Late changes desynchronize plans. | **Transactional Outbox & Two-Way Sync**: Automatically creates orders via OData/AIF and listens for ERP fulfillment updates. |
| **Late Scrambles & Missed Ships**: Orders change hours before a vessel sails, disrupting container stuffing at the port. | **Automated 3-Day Cutoff Engine**: Locks orders 72 hours before sailing; changes require an authenticated Manager Override. |

---

## 3. High-Level Flowchart: The 6 Stages Explained Simply

Here is the complete journey of an export order from raw file upload to ERP creation:

```mermaid
flowchart TD
    classDef step fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef actor fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
    classDef system fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;

    Distr["1. Overseas Distributor\n(Emails or Uploads Excel)"]:::actor --> Ingestion["Stage 1: Ingestion & Archival\n- Store raw file in Azure Blob Storage\n- Azure OpenAI parses messy columns"]:::step
    
    Ingestion --> Calc["Stage 2: Deterministic 6-Week Planning\n- C# Engine calculates daily sales run-rate\n- Computes days of stock & hurricane buffers\n- Generates rolling 6-week recommended quantities"]:::step

    Calc --> Review["Stage 3: Multi-Party Collaborative Review\n- Coordinator reviews in reactive web grid (HTMX)\n- Distributor & Marketing review & propose revisions\n- Export Manager approves final agreed quantities"]:::step

    Review --> Cutoff{"Stage 4: Deadline & Cutoff Rules\n- No response by deadline? Auto-confirm or escalate\n- 3 days before sailing? HARD LOCKDOWN\n(Override requires Manager approval)"}:::step

    Cutoff --> Outbox["Stage 5: Transactional Outbox\n- Atomically save confirmed order to SQL Server\n- Generate tamper-evident Excel workbook (SHA-256)\n- Enqueue message to erp_outbox_messages"]:::step

    Outbox --> ERP["Stage 6: Automated ERP Posting\n- Background Worker polls outbox\n- Dynamics 365 (OData v4 REST)\n- Dynamics AX 2012 (AIF SOAP / Staging DB)\n- Order ID returned (e.g. HS1335)"]:::system

    ERP -.-> Sync["Post-Shipment Feedback Loop\n- Nightly job syncs actual invoiced quantities\n- Discrepancies & substitutions logged to audit table"]:::system
```

---

## 4. Deep-Dive: Walking Through the 6 Stages

### Stage 1: File Ingestion (Azure Blob Storage + Azure OpenAI)
- **What happens**: The overseas distributor (e.g. St. Vincent) emails or uploads their weekly Stock & Sales Excel file on Friday afternoon.
- **Under the hood**:
  1. The raw `.xlsx` file is immediately streamed into **Azure Blob Storage** for permanent compliance archival.
  2. The file is parsed by a C# extraction service (`ClosedXML`).
  3. If the distributor used a messy or new format, sample rows are sent to **Azure OpenAI (`gpt-4o-mini`)** with a strict JSON schema prompt. AI identifies which column is "Closing Stock", which is "Recent Sales", and which are "In-Transit Orders".
- **Why TL will love this**: Zero manual copy-pasting of distributor files; complete audit trail of the original file.

### Stage 2: The Replenishment Engine (Pure C# Math — No AI Hallucinations!)
- **What happens**: The system generates product and quantity recommendations for the current week and across a rolling 6-week horizon.
- **Under the hood**:
  1. **Average Daily Sales (ADS)** = $\text{Total Sales Ctns} \div \text{Active Selling Days}$. Periods with historical notes like *"Low stock"* or *"Hurricane"* are ignored so they don't distort true demand.
  2. **Days of Stock** = $\text{Physical Stock} \div \text{ADS}$.
  3. **Target Coverage Buffer**: Normal Caribbean target is 7–8 days. During Hurricane Season (June–Nov), Crix crackers automatically get a 12-day buffer; sweet biscuits get 9–10 days. Carnival weeks add extra buffer.
  4. **Net Recommended Qty**: Computes replenishment needed to cover lead times and target stock, then rounds up to the nearest full case pack.
- **Why TL will love this**: Deterministic math. Fast, testable with unit tests, 100% predictable, zero AI hallucinations.

### Stage 3: Collaborative Review (HTMX Reactive Grid)
- **What happens**: Coordinators, Export Managers, Marketing, and Distributors review the recommendation and make revisions.
- **Under the hood**:
  - Instead of a slow, clunky React SPA or full-page MVC reloads, we use **HTMX**.
  - When a user changes a cell (e.g. changing Agreed Qty from 600 to 800), HTMX sends an AJAX request to the server, runs validation, updates SQL Server, logs the reason in `order_change_logs`, and swaps only the affected row and summary footer totals.
  - **SignalR** broadcasts the change to other users viewing the same sheet in real time.

### Stage 4: Deadlines & The 3-Day Sailing Cutoff
- **The "No Response by Deadline" Rule**:
  - If a distributor fails to respond before their deadline (e.g., Friday 8:00 PM):
    - If `AutoConfirmOnNoResponse = 1`: System auto-promotes the `RecommendedQty` to `AgreedQty` and notifies the manager.
    - If `AutoConfirmOnNoResponse = 0`: Flags the order as escalated for manual coordinator intervention.
- **The 3-Day Sailing Cutoff Rule**:
  - Exactly 72 hours before a vessel sails, the order is locked (`CUTOFF_LOCKED`).
  - Staging and container stuffing at the port cannot be disrupted.
  - If a sales director demands an emergency change, only an authenticated Export Manager can trigger an override, requiring a mandatory justification reason.

### Stage 5 & 6: Automated ERP Order Creation (Transactional Outbox)
- **What happens**: Confirmed orders are created in Dynamics ERP without humans re-typing them.
- **Under the hood (The Outbox Pattern)**:
  - We do **not** call the ERP API directly inside the web button click. If the ERP is slow or offline, the web request would hang or fail.
  - Instead, the web controller saves the order and writes a record to `erp_outbox_messages` in a **single atomic SQL Server transaction**.
  - A background worker (`OutboxProcessorJob`) polls the outbox table and calls the target ERP:
    - **Dynamics 365 F&O**: OData v4 REST API (`SalesOrderHeadersV2`, `SalesOrderLinesV2`).
    - **Dynamics AX 2012**: SOAP AIF Web Services or Direct SQL Staging tables.
  - Once the ERP returns the confirmed order number (e.g., `HS1335`), the outbox record is marked `SUCCEEDED`.

---

## 5. The 4 Golden Quantities (How to Explain Them to Your TL)

This is the most critical commercial requirement in the entire project. In traditional ERPs, when an item is out of stock, it gets substituted or cut, and the ERP only records what shipped. **True customer demand is lost forever.**

Our system permanently tracks **four separate quantities** for every single product line:

```
+---------------------------------------------------------------------------------------+
| 1. OriginalRequestedQty | What the distributor or direct customer asked for on day 1. |
|                         | (READ-ONLY. Never modified. Represents true market demand.) |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
| 2. RecommendedQty       | What our deterministic C# replenishment algorithm proposed  |
|                         | based on run-rates, cover targets, and shipping schedules.  |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
| 3. AgreedQty            | What commercial teams (Coordinator + Mgr + Distr) agreed to |
|                         | after reviewing production constraints and promos.          |
|                         | (This is what gets sent to Dynamics ERP to build the order.)|
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
| 4. ShippedQty           | What actually left the factory and was invoiced in ERP.     |
|                         | (Fed back from Dynamics 365/AX to flag shortages/cuts.)     |
+---------------------------------------------------------------------------------------+
```

---

## 6. Why This Tech Stack? (TL Justification Cheatsheet)

When your TL or architect asks *"Why did you make these technical choices?"*, here are your exact answers:

### 1. Why .NET Core MVC Version 10?
- **Unified C# Ecosystem**: The entire domain model, validation rules, replenishment engine, and background workers are written in pure C# .NET 10.
- **Blazing Performance**: .NET 10 provides state-of-the-art runtime optimizations, minimal memory allocations, and native JSON parsing.
- **No SPA Complexity**: We avoid heavyweight React/Angular client-side state synchronization, npm vulnerabilities, and complex Webpack/Vite pipelines. Combined with **HTMX**, MVC gives us sub-50ms reactive spreadsheet grid updates with server-side validation.

### 2. Why SQL Server / Azure SQL Database?
- **Enterprise Alignment**: Bermudez Group already runs on Microsoft infrastructure (Azure AD, Dynamics 365, Azure Blob Storage). SQL Server / Azure SQL integrates natively with Azure Managed Identities (zero stored database passwords).
- **Temporal Tables & Audit History**: SQL Server natively supports system-versioned temporal tables, making it trivial to audit who changed what quantity and when.
- **JSON Query Support**: SQL Server's `ISJSON`, `JSON_VALUE`, and `JSON_QUERY` allow us to store flexible ERP payload schemas in the `erp_outbox_messages` table while maintaining strict relational schemas for orders and products.

### 3. Why Azure OpenAI (and Why NOT for Math)?
- **Bounded Intelligence**: AI is brilliant at messy text (parsing email threads like *"remove Dixee until 6/June, add Caribbean Delight"* and mapping weird Excel column headers).
- **Zero Math in AI**: Large Language Models are probabilistic and prone to hallucination. They must **never** calculate inventory safety stock or order quantities. All math is 100% deterministic in C#.

### 4. Why the Transactional Outbox Pattern?
- If we posted directly to Dynamics 365 on the "Confirm Order" button click, a 5-second ERP slowdown or network blip would fail the coordinator's workflow.
- The Outbox pattern guarantees **at-least-once delivery** with automatic Polly retries, exponential backoff, and dead-letter queues.

### 5. Why is the Container Module Separable?
- Bermudez wants order forecasting and ERP sync live in Phase 1 (POC/MVP).
- 3D container packing (fitting heavy BBC biscuits and light HSL snacks into a 40HC container) is an operational optimization for Phase 3.
- Making it an independent class library (`Bermudez.ExportPlanning.ContainerModule`) means we can deploy and test Phase 1 without container dependencies.

---

## 7. Operational Edge Cases Handled by the Design

| Edge Case from Real Bermudez Data | How the Architecture Handles It |
| :--- | :--- |
| **"Vessel delayed / unable to dock"** *(Real note: "Rolled from sailing 2/7/26")* | The coordinator clicks **"Roll Sailing"**. All attached orders transition to `ROLLED`, downstream 6-week stock projections recalculate arrival dates, and ERP delivery dates are updated via Outbox. |
| **"Stock rationed / substituted"** *(Real note: "Substitute Dixee for Caribbean Delight")* | System marks Dixee with `AgreedQty = 0` (reason: `SUBSTITUTED`) and adds a linked line for Caribbean Delight. Original request for Dixee is preserved so demand isn't lost. |
| **"Container shortage"** *(Real note: "CANCELLED DUE TO ROLLED CONTAINERS")* | Specific orders are flagged `CANCELLED`, freeing up warehouse allocation and generating an instant change notification to the distributor. |
| **"Distributor ignores Friday email"** | Quartz.NET scheduler triggers Friday at 8:00 PM UTC. Evaluates distributor's auto-confirm rule; auto-confirms recommended order or alerts manager. |
| **"Emergency order change 12 hours before vessel departure"** | Intercepted by the 3-day cutoff state machine. Coordinator is blocked; only Export Manager can input credentials and an override reason. |

---

## 8. Suggested 15-Minute Meeting Agenda for Your TL & Team

If you have a 15-minute sync with your team and TL, follow this flow:

```
[00:00 - 03:00]  The Problem: Show the 9.7MB St. Vincent Excel sheet & explain spreadsheet pain.
[03:00 - 06:00]  The 6-Stage Flowchart: Walk through Stage 1 (Upload) to Stage 6 (ERP Sync).
[06:00 - 09:00]  The 4 Golden Quantities: Explain why we never overwrite customer demand.
[09:00 - 12:00]  Tech Stack & Outbox: Explain .NET 10 + SQL Server + Transactional Outbox.
[12:00 - 15:00]  Q&A and Next Steps: Review the database schema and project structure in readme.md.
```

---

## 9. Top 5 Questions Your TL Will Ask (And Your Answers)

### Q1: "Why don't we use Azure OpenAI to calculate the recommended order quantities?"
> **Answer**: *"Because LLMs are non-deterministic and can hallucinate numbers. In export logistics, an incorrect quantity could mean shipping an extra $50,000 of biscuits or causing a stockout in Guyana. We use C# for 100% deterministic math (run-rates, cover days, rounding), and use Azure OpenAI strictly for unstructured tasks like reading messy distributor Excel headers and parsing email threads."*

### Q2: "What happens if Dynamics 365 or AX 2012 is offline when a coordinator confirms an order?"
> **Answer**: *"The user experience is unaffected. Because we use the Transactional Outbox pattern, the order is confirmed and saved locally in SQL Server, and an outbox event is created in the same database transaction. A background worker polls the outbox table and retries delivery with exponential backoff until the ERP is back online."*

### Q3: "Why choose .NET Core MVC with HTMX instead of building a React or Angular frontend?"
> **Answer**: *"The users are export coordinators who need an Excel-like, highly responsive table with inline editing. Building a separate React SPA adds massive overhead: dual DTO maintenance, npm dependencies, client state bugs, and slower initial page loads. With .NET 10 MVC + HTMX, we get sub-50ms partial page updates with zero JavaScript build pipelines and full C# validation reuse."*

### Q4: "How does the system support multiple operating companies like BBC, HSL, and WIBISCO in one platform?"
> **Answer**: *"Every table in SQL Server is multi-company aware (`operating_company_id`, `dataAreaId`). The application resolves the active company context per request. In Phase 3, the Container Module can even combine orders from two different companies (like heavy BBC biscuits and light HSL snacks) into a single 40ft High Cube container to optimize shipping costs."*

### Q5: "How do we prove that no one tampered with the agreed quantities after confirmation?"
> **Answer**: *"When an order is confirmed, the system generates an official Excel confirmation sheet, computes its cryptographic SHA-256 hash, stores the hash in SQL Server, and saves the file in Azure Blob Storage. Additionally, every modification pre-cutoff and post-cutoff is written to `order_change_logs` with the user ID, timestamp, old value, new value, and mandatory reason."*

---

### Reference Links
- Full Architecture & Technical Specification: [readme.md](file:///d:/DotNet/07_Nov/Bermudez/readme.md)
- Complete SQL Server DDL Schema: [readme.md#4-sql-server--azure-sql-database-schema](file:///d:/DotNet/07_Nov/Bermudez/readme.md#4-sql-server--azure-sql-database-schema)
- Solution Folder Structure: [readme.md#9-suggested-project-structure](file:///d:/DotNet/07_Nov/Bermudez/readme.md#9-suggested-project-structure)
