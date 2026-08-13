# Food & Balance — Cost Control Dashboard: Development Prompt

Use this as the master brief when building the dashboard yourself, handing it to a developer/agency, or feeding it into an AI coding assistant (e.g. Claude Code) to scaffold the software.

---

## 1. Purpose & Context

Build a web-based dashboard for **Food & Balance**, an F&B consultancy whose core service is **cost control** for restaurant, hotel, and catering clients. The dashboard must:

- Ingest data from multiple sources per client: POS/inventory software (via API/connector), and manually uploaded **Excel or Google Sheets**.
- Automatically calculate the core F&B cost-control KPIs.
- Generate ready-to-share reports (in-app view + exportable PDF/Excel) for internal use and for client delivery.
- Support **multiple clients/properties** under one consultant login, since Food & Balance manages several accounts simultaneously.

---

## 2. Core Users & Roles

| Role | Access |
|---|---|
| **Admin (Food & Balance partner)** | Full access to all clients, users, billing, settings |
| **Consultant / Analyst** | Access to assigned client accounts only; can upload data, edit reports, add notes |
| **Client (restricted view)** | Read-only access to their own property's dashboards and reports |

Design for **multi-tenancy**: each client's data must be logically isolated, but the platform should allow a consultant to switch between client workspaces from one login, and (later) benchmark anonymized data across clients.

---

## 3. Data Ingestion Layer

The dashboard must support three ingestion modes, since not all clients use the same systems:

1. **Direct software integrations** — connectors/APIs to common F&B systems clients may already use (e.g. POS: Micros/Oracle Simphony, Toast, Square; inventory/procurement: MarketMan, Apicbase, Yellow Dog, Adaco/Birchstreet; accounting: QuickBooks/Xero). Build this as a **modular connector architecture** so new integrations can be added later without rebuilding the core.
2. **Excel upload** — drag-and-drop `.xlsx`/`.csv` upload with a mapping step (map client's column names to the platform's standard fields: item, category, unit cost, quantity, date, outlet, etc.).
3. **Google Sheets sync** — connect via Google account, either a one-time import or a live sync (polling/webhook) so clients who keep running sheets don't have to re-upload manually.

**Required for all three:** a data validation/cleaning step before data enters the reporting engine (catch missing units, duplicate SKUs, currency mismatches, blank dates) and a log of what was imported, when, and by whom.

---

## 4. Core Reports & KPIs (Cost Control Focus)

These are the reports the dashboard should generate automatically once data is connected. Build each as its own module, but allow cross-linking (e.g. click a high-variance item in the variance report to jump to its purchase history).

### A. Food & Beverage Cost Reports
- **Food Cost % / Beverage Cost %** — actual cost of goods sold vs. revenue, daily/weekly/monthly, with target vs. actual comparison
- **Theoretical vs. Actual Cost Variance** — expected cost (based on recipe/POS sales mix) vs. actual cost from inventory depletion, flagged by variance %
- **Cost of Goods Sold (COGS) Trend** — over time, by outlet, by category (food/beverage/liquor)

### B. Purchasing & Vendor Reports
- **Purchase Price Variance (PPV)** — price paid vs. agreed/contract price or historical average, by item and vendor
- **Vendor Performance** — price trends, delivery consistency, price comparison across vendors for the same item
- **Spend by Category/Vendor** — breakdown for negotiation leverage

### C. Inventory Reports
- **Stock Variance Report** — book stock vs. physical count, valued in currency and %
- **Par Level / Reorder Report** — items below/above par
- **Slow-moving / Dead Stock Report**
- **Waste & Spoilage Report** — logged waste by reason (spoilage, over-production, comps, staff meals) valued in cost

### D. Menu & Recipe Reports
- **Recipe Costing Sheet** — cost per plate based on current ingredient prices, auto-updates when purchase prices change
- **Menu Engineering Matrix** — profitability (contribution margin) vs. popularity (sales mix), classic Stars/Plowhorses/Puzzles/Dogs quadrant
- **Menu Price Sensitivity** — impact simulation of price/ingredient cost changes on margin

### E. Labor (if in scope)
- **Labor Cost % of Revenue**
- **Prime Cost Report** (COGS + Labor as % of Revenue) — a standard blended cost-control KPI

### F. Executive / Consultant Summary
- **Client Scorecard** — one-page snapshot of all key ratios vs. targets, color-coded (red/amber/green), suitable to export and send directly to the client
- **Multi-property Comparison** — for clients or Food & Balance's own use, comparing outlets side by side
- **Period-over-Period Trend Summary** — auto-generated narrative highlights (e.g. "Food cost % rose 1.8 points, driven by beef price increases")

---

## 5. Dashboard & UX Requirements

- **Client switcher** at the top level; everything below scopes to the selected client/property.
- **Filters** on every report: date range, outlet/location, category, vendor.
- **Drill-down** from summary KPIs into line-item detail.
- **Target-setting**: ability to set/edit target % for food cost, beverage cost, labor cost, etc. per client, with automatic variance flagging.
- **Alerts/notifications**: configurable thresholds (e.g. notify when food cost % exceeds target by >X%, or an item's price rises >Y% week-over-week).
- **Report scheduling**: auto-generate and email/export weekly or monthly reports without manual action.
- **Export**: PDF (client-ready, branded with Food & Balance and/or client logo) and Excel (raw data for further analysis).
- **Notes/annotations**: consultants can add commentary to any report before sharing with a client.
- Clean, presentation-ready visual style — this will be client-facing, not just internal.

---

## 6. Technical & Non-Functional Requirements

- **Architecture**: modular connector layer (Section 3) feeding a normalized data model, decoupled from the reporting/visualization layer, so new report types or integrations can be added independently.
- **Security**: per-client data isolation, role-based access control, encrypted storage of any connected API credentials (never store client software passwords in plaintext).
- **Audit trail**: log all data imports, edits, and report exports (who/when).
- **Scalability**: should comfortably support dozens of client accounts, each with multiple outlets and years of historical data.
- **Currency/locale support**: multi-currency, since clients may operate in different countries (relevant given UAE-based operations).
- **API-first**: even internal features should be built on an API so a future mobile app or client portal can reuse the same backend.

---

## 7. Suggested Build Phasing

1. **Phase 1 — MVP**: Excel/Google Sheets ingestion + core cost reports (A, B, C above) + client scorecard export. This alone would already replace a lot of manual spreadsheet work.
2. **Phase 2**: Menu engineering & recipe costing module, alerts, report scheduling.
3. **Phase 3**: Direct POS/inventory software integrations (start with whichever system your top 2–3 clients already use).
4. **Phase 4**: Labor/prime cost module, multi-property benchmarking, client-facing portal.

---

## 8. Open Questions to Fill In Before Development Starts

- Which specific POS/inventory/accounting systems do your current clients use most? (prioritizes which connectors to build first)
- Do you want live/synced integrations, or is periodic data upload (daily/weekly export) acceptable initially?
- Should clients get direct login access to their own dashboard, or does Food & Balance always deliver reports manually/via PDF?
- Any existing report templates/branding you want the exports to match?
- Rough number of active clients and outlets, to size the system correctly?


