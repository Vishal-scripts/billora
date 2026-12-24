# Product Requirements Document — Billora (working name)

| | |
|---|---|
| **Status** | Draft |
| **Owner** | Product |
| **Audience** | Engineering, Design, QA |
| **Related docs** | [Architecture](ARCHITECTURE.md), [Design system](DESIGN_SYSTEM.md), [Database](DATABASE.md), [Roadmap](ROADMAP.md) |

> The product name **Billora** is a working name only and is expected to change before public launch. Wherever the name is introduced in this document it is written as "Billora (working name)"; it is not repeated on every subsequent line.

---

## 1. Overview

Billora (working name) is an all-in-one retail store management application for small and mid-sized Indian retail shops, with an initial focus on garments and general retail (apparel, footwear, accessories, and similar variant-heavy inventory). It combines point-of-sale (POS) billing, GST-compliant invoicing, inventory with size/colour/age variants, barcode label printing, customer and udhaar (credit) ledger management, returns/exchange, staff attendance with selfie and GPS geofence verification, payroll/commission, and owner-facing reports and dashboards — in a single offline-first application that runs on Android and Windows, with cloud sync and multi-store/multi-organization support.

### 1.1 Problem statement

Indian retail shop owners, particularly in garments and general retail, run their businesses under conditions that most billing software does not design for:

1. **Unreliable connectivity.** Many shops are in markets, basements, or tier-2/tier-3 towns with patchy internet. Existing billing apps either require a constant connection or offer only a thin, unreliable offline mode (desktop-only, with mobile relegated to "view only").
2. **Variant-heavy inventory.** A single garment style can have many size × colour (and sometimes age, for kidswear) combinations. Staff need to find and bill the right variant in seconds during a billing rush, but most apps show flat SKU lists or cryptic codes instead of readable variant chips or a size × colour matrix.
3. **Informal credit culture (udhaar).** A large share of transactions, especially with regular/local customers, are on credit. Shop owners track this in notebooks or basic ledger apps; dedicated billing software often treats credit as an afterthought rather than a first-class ledger with reminders.
4. **Manual, trust-based attendance and payroll.** Staff attendance is frequently tracked on paper or verbally, leading to disputes over hours, commission, and salary. Owners have no reliable, low-effort way to confirm a staff member was physically present at the shop when they clocked in.
5. **Fragmented hardware needs.** Shops need barcode label printing (ZPL/TSPL thermal printers) for products and ESC/POS receipt printing for bills, on both Android handheld devices and Windows desktop billing counters — most apps support only one platform or one printer class well.
6. **No single view for the owner.** Owners running one or more stores (and sometimes one or more legal entities/organizations) lack a consolidated, mobile-friendly dashboard showing sales, cash vs UPI split, stock health, and staff attendance without visiting each store or calling each manager.
7. **GST and compliance overhead.** Shops need GST-inclusive/exclusive billing and basic GST reports without hiring an accountant just to stay compliant, and ideally without a second piece of software.

Billora (working name) addresses these gaps by combining fast, readable, offline-capable billing; a true variant model; a first-class udhaar ledger; verifiable attendance; and an owner dashboard that works across stores — all from one Flutter codebase on Android and Windows, backed by Supabase with a local-first Drift (SQLite) sync engine.

### 1.2 Scope of this document

This PRD defines **what** the product must do (functional and non-functional requirements), **who** it is for, and **how success is measured**. It does not define UI pixel specifications, database schema, or sync protocol internals — those live in design specs and technical design docs referenced from `docs/phase-0-foundation`.

---

## 2. Target users and personas

### 2.1 Persona summary

| Persona | Role | Primary device | Primary goals |
|---|---|---|---|
| **Rajesh — Shop Owner** | Owner | Android (on the move) + Windows (at shop) | See sales and cash position across all stores daily; control who can do what; trust staff attendance and payroll numbers; grow repeat business via udhaar and loyalty. |
| **Sunita — Store Manager** | Manager | Windows (billing counter) + Android | Run day-to-day store operations: stock, staff, approve returns/discounts, reconcile daily cash/UPI. |
| **Amit — Cashier** | Cashier | Windows (billing counter), occasionally Android | Bill customers fast and accurately; handle Cash/UPI/Card payments; look up stock without leaving the counter. |
| **Priya — Sales Staff** | Sales Staff | Android | Help customers find the right size/colour on the floor; check in/out for the day; earn commission on sales. |
| **Deepak — Accountant** | Accountant | Windows, remote/part-time | Review GST reports, reconcile sales and payments, export data for the shop's tax filing, without touching day-to-day billing. |

### 2.2 Roles & permissions matrix

Permissions are enforced both in the Flutter application (UI gating) and at the data layer via Supabase Row Level Security (RLS) policies keyed on organization, store, and role. "View own" means the user can see only records they created or are assigned to (e.g., their own attendance, their own commission).

Legend: **F** = Full (create/edit/delete), **E** = Edit/act (create/update, limited delete), **V** = View only, **VO** = View own records only, **—** = No access.

| Module | Owner | Manager | Cashier | Sales Staff | Accountant |
|---|---|---|---|---|---|
| Organization & store setup | F | V | — | — | — |
| User & role management | F | E (store-level, cannot create Owners/Managers) | — | — | — |
| POS billing (create/hold/recall bills) | F | F | F | E (assist, no payment settlement unless permitted) | — |
| Bill void / price override beyond limit | F | E | — | — | — |
| Products & inventory (create/edit) | F | F | V | V | V |
| Stock adjustments / stock take | F | F | E (request only, needs approval) | — | V |
| CSV import/export (products, customers) | F | E | — | — | E (export only) |
| Barcode label printing | F | F | E | — | — |
| Customers & udhaar ledger | F | F | E | V | V |
| Udhaar payment collection & write-off | F | E | E (collect only, no write-off) | — | V |
| Returns / exchange approval | F | F | E (within policy limit) | — | — |
| Staff attendance (own check-in/out) | VO | VO | VO | VO | — |
| Staff attendance (view/edit all, monthly grid) | F | F (own store) | — | — | V |
| Payroll & commission setup | F | — | — | — | V |
| Payroll & commission run / view | F | V (own store) | VO | VO | V |
| Reports — store-level (sales, cash vs UPI) | F | V (own store) | — | — | F (export) |
| Reports — owner dashboard (multi-store) | F | — | — | — | V |
| GST reports / tax export | F | — | — | — | F |
| App & printer settings | F | E (own store) | — | — | — |
| Sync / offline status & conflict resolution | F | V | V | V | V |

Notes:
- "Organization" is the top-level legal/business entity; a single owner account can own multiple organizations, each with one or more stores. Roles are assigned per organization and, where relevant, scoped to specific stores.
- Price overrides, discount limits, and return policy limits are configurable per role in Settings (see `SET` module); the matrix above reflects default behavior.
- Accountant is a read-mostly role focused on financial reporting and export; it does not participate in day-to-day billing or stock operations.

---

## 3. Goals and success metrics

### 3.1 Product goals

1. Let a cashier complete a typical bill (scan 3–5 items, apply a discount, split payment) in under 30 seconds, online or offline.
2. Make variant selection (size × colour) faster and less error-prone than competing apps, measured by reduction in "wrong variant billed" returns.
3. Give every owner a same-day, accurate picture of sales, cash vs UPI, stock health, and staff attendance across all their stores from a phone.
4. Make udhaar a trustworthy, auditable ledger that reduces disputes and improves collection via reminders.
5. Make staff attendance verifiable (selfie + geofence) without becoming a daily friction point for staff.
6. Ship a product that works fully offline on both Android and Windows and syncs reliably when connectivity returns, with zero silent data loss.

### 3.2 Success metrics (first 2 quarters post-MVP launch)

| Metric | Target |
|---|---|
| Median time to complete a bill (scan to payment confirmation) | ≤ 30 seconds |
| % of bills created while offline that sync without manual conflict resolution | ≥ 99% |
| % of stores with at least one low-stock alert acted on within 48 hours | ≥ 70% |
| Owner dashboard opened at least once per day (active stores) | ≥ 60% of owners |
| Udhaar collection rate within 30 days of a reminder sent | +15% vs. baseline (pre-reminder) |
| Attendance disputes (owner-reported) per store per month | ≤ 1 |
| Crash-free sessions (Android + Windows combined) | ≥ 99.5% |
| Net Promoter Score (owners, post-30-day usage) | ≥ 40 |

---

## 4. Module-wise functional requirements

Each requirement has a stable ID in the form `MODULE-NN` for traceability into design, engineering tickets, and test cases. Priority: **P0** = required for MVP, **P1** = Phase 2, **P2** = later/opportunistic.

### 4.1 Auth & organizations/stores (`AUTH`)

| ID | Requirement | Priority |
|---|---|---|
| AUTH-01 | Users sign up / sign in via Supabase Auth using phone number + OTP (primary) and email + password (fallback), on both Android and Windows. | P0 |
| AUTH-02 | First-time sign-up creates an Organization and its first Store, with the creating user assigned the Owner role. | P0 |
| AUTH-03 | An Owner can create additional Organizations (e.g., separate legal entities) and additional Stores within an Organization. | P0 |
| AUTH-04 | An Owner or Manager can invite users by phone number and assign them a role (Manager, Cashier, Sales Staff, Accountant) scoped to one or more Stores. | P0 |
| AUTH-05 | Invited users accept the invite via OTP and are bound to the Organization/Store(s) and role set by the inviter; they cannot self-escalate role or Store access. | P0 |
| AUTH-06 | A device can be signed in to exactly one user session at a time; a user can be signed in on multiple devices (e.g., Windows counter + personal Android). | P0 |
| AUTH-07 | Session tokens are cached locally so a previously authenticated user can continue using the app (subject to module-level offline rules) without network access; re-authentication is required only when the cached session expires. | P0 |
| AUTH-08 | Owner can deactivate a user (revokes access on next sync/connectivity) without deleting their historical records (bills, attendance, commission remain attributed). | P0 |
| AUTH-09 | Owner can switch between Organizations and Stores they have access to from a single account via a store switcher. | P0 |
| AUTH-10 | Password/OTP reset flow is available for both phone and email sign-in methods. | P1 |

### 4.2 POS billing (`POS`)

| ID | Requirement | Priority |
|---|---|---|
| POS-01 | Cashier can add a line item to a bill by scanning a barcode (camera scanner on Android, USB/Bluetooth HID scanner on Windows) or by manual product/variant search. | P0 |
| POS-02 | Scanning a barcode that maps to a specific variant (size/colour/age) adds that exact variant; scanning a style-level barcode (if configured) opens the variant picker (readable chips, not just codes). | P0 |
| POS-03 | Bill totals support both GST-inclusive and GST-exclusive pricing per product, with GST rate (0%, 5%, 12%, 18%, 28%, or custom) applied per line item and summarized by tax slab on the bill. | P0 |
| POS-04 | Cashier can apply a line-item discount (flat ₹ or %) and a bill-level discount (flat ₹ or %), subject to role-based discount limits configured in Settings. | P0 |
| POS-05 | Payment can be split across Cash, UPI, and Card in any combination for a single bill, with the system validating that the sum equals the bill total (or capturing change due for cash overpayment). | P0 |
| POS-06 | Cashier can hold (park) an in-progress bill and recall it later from a list of held bills, without losing line items, discounts, or attached customer. | P0 |
| POS-07 | Cashier can attach an existing customer to a bill (by phone number lookup or search) or create a new customer inline during billing. | P0 |
| POS-08 | A completed bill can be reprinted (ESC/POS thermal receipt) or shared digitally (WhatsApp, PDF, SMS) directly from the bill history. | P0 |
| POS-09 | Cashier can apply a quantity change, remove a line item, or void an entire unpaid bill before payment is settled. | P0 |
| POS-10 | Voiding or editing a **settled** bill requires Manager/Owner permission and is recorded as an auditable correction (original bill retained, correction linked to it), not a silent overwrite. | P0 |
| POS-11 | Bill numbering is sequential per Store, gap-free for settled bills, and continues correctly across offline/online transitions (no duplicate or skipped bill numbers after sync). | P0 |
| POS-12 | POS screen shows live stock availability for the item/variant being added, including a warning (not a hard block, configurable) when billing would take stock negative. | P0 |
| POS-13 | Cashier can look up and reprint/share any historical bill by bill number, customer, or date range. | P0 |
| POS-14 | A bill can be partially or fully settled against udhaar (customer credit) instead of immediate payment; see `CUST` module for ledger behavior. | P0 |
| POS-15 | Billing works fully offline on both Android and Windows, including barcode scan, variant lookup, discount, payment capture, hold/recall, and receipt printing; sync to cloud happens automatically when connectivity returns. | P0 |
| POS-16 | Loyalty points accrual and redemption can be applied at the point of billing. | P1 |
| POS-17 | Quick-add "custom item" (not in catalog) can be billed with manual price and GST rate, for one-off sales. | P1 |

### 4.3 Products & inventory (`INV`)

| ID | Requirement | Priority |
|---|---|---|
| INV-01 | A Product (style) can define one or more variant axes (Size, Colour, Age) and the system generates the full combination (SKU) matrix automatically. | P0 |
| INV-02 | Each variant (SKU) has its own barcode, stock quantity, cost price, selling price, and GST rate, which can be overridden from the style-level default. | P0 |
| INV-03 | Variants are displayed as readable chips (e.g., "M", "Red") in product views and billing, and as a size × colour matrix on the product detail screen for fast stock scanning at a glance. | P0 |
| INV-04 | Every change to stock quantity (sale, return, manual adjustment, stock take, transfer between stores) is recorded as a Stock Movement with type, quantity delta, reference (bill/return/adjustment ID), user, and timestamp. | P0 |
| INV-05 | Products and their variants can be bulk-imported and exported via CSV, with a mapped-column preview and validation report (errors shown per row) before committing. | P0 |
| INV-06 | Each product/variant has a configurable low-stock threshold; the system raises a low-stock alert (visible in app and in owner dashboard) when on-hand quantity falls at or below it. | P0 |
| INV-07 | Products can be organized by Category and (optionally) Brand, with filtering and search by name, category, brand, or barcode across the catalog. | P0 |
| INV-08 | Stock can be adjusted manually (count correction) with a required reason code and optional note; adjustments by Cashier role require Manager/Owner approval before they take effect. | P0 |
| INV-09 | Stock transfer between Stores within the same Organization is supported, recorded as paired outgoing/incoming Stock Movements. | P1 |
| INV-10 | A full stock-take (physical count) mode lets staff scan every item in a store and reconciles counted vs. system quantity, generating adjustment movements for discrepancies. | P1 |
| INV-11 | Product images can be attached per style (and optionally per colour variant) and are shown in billing search results and the variant picker. | P1 |

### 4.4 Barcode labels & printing (`LABEL`)

| ID | Requirement | Priority |
|---|---|---|
| LABEL-01 | Barcode labels can be generated and printed per variant (SKU), including barcode symbology (Code128/EAN-13, configurable), product name, variant (size/colour), and price. | P0 |
| LABEL-02 | Labels print to thermal label printers over ZPL and TSPL command languages, selectable per printer in Settings. | P0 |
| LABEL-03 | Labels can be printed in bulk for a product (one per variant, respecting per-variant stock count as default copy count, with manual override) or for a custom list of SKUs/quantities. | P0 |
| LABEL-04 | Printing works from both Android (Bluetooth/USB thermal printers) and Windows (USB/network thermal printers). | P0 |
| LABEL-05 | A custom label designer lets the owner adjust label size, field layout, and included fields (e.g., add MRP, hide SKU) and save it as a reusable label template. | P1 |
| LABEL-06 | ESC/POS receipt printing (separate from label printing) is configured per Store with printer selection, paper width, and header/footer text (shop name, GSTIN, address, custom message). | P0 |

### 4.5 Customers & udhaar ledger (`CUST`)

| ID | Requirement | Priority |
|---|---|---|
| CUST-01 | Customer records store name, phone number, optional email/address, GSTIN (for B2B), and tags/notes; phone number is the primary de-duplication key. | P0 |
| CUST-02 | Each customer has an udhaar (credit) ledger showing running balance, with entries for bill-on-credit, partial/full payment, and manual adjustments (with reason). | P0 |
| CUST-03 | An optional credit limit can be set per customer; billing on credit beyond the limit requires Manager/Owner override. | P0 |
| CUST-04 | Udhaar payments can be recorded against a specific bill or against the customer's overall balance (oldest-first or manual allocation), with payment method (Cash/UPI/Card) captured. | P0 |
| CUST-05 | Customers with an outstanding udhaar balance above a configurable age (e.g., 15/30 days) can be sent a reminder via WhatsApp with the current balance and a payment nudge, triggered manually or on a schedule. | P0 |
| CUST-06 | Customer purchase history (all bills, returns, and udhaar entries) is viewable from the customer profile. | P0 |
| CUST-07 | Bills can be shared with the customer directly via WhatsApp (PDF or formatted message) from the bill or customer screen. | P0 |
| CUST-08 | Loyalty points balance and history are tracked per customer and can be redeemed at billing. | P1 |
| CUST-09 | Udhaar balances can be written off (bad debt) by Owner/Manager with a mandatory reason, retained as an auditable ledger entry rather than a deletion. | P1 |

### 4.6 Returns / exchange (`RET`)

| ID | Requirement | Priority |
|---|---|---|
| RET-01 | A return or exchange can be initiated against a historical bill, pre-filling the original line items and quantities for selection. | P0 |
| RET-02 | A return can be full or partial (select specific line items/quantities); an exchange combines a return with a new sale in the same flow, netting the payment difference. | P0 |
| RET-03 | Returned stock is automatically credited back to inventory via a Stock Movement, unless marked as damaged/non-restockable. | P0 |
| RET-04 | Refunds can be issued as Cash, UPI, Card reversal, store credit (added to the customer's udhaar/loyalty balance), or a combination. | P0 |
| RET-05 | Returns/exchanges outside a configurable policy window (e.g., 7/15/30 days) or exceeding a Cashier's authority require Manager/Owner approval before completing. | P0 |
| RET-06 | Every return/exchange is linked to its originating bill for audit and is itself printable/shareable as a credit note. | P0 |
| RET-07 | Return and exchange activity (counts, value, reasons) appears in store and owner-level reports. | P1 |

### 4.7 Staff attendance (`ATT`)

| ID | Requirement | Priority |
|---|---|---|
| ATT-01 | A staff member checks in/out by taking a selfie (liveness not required for MVP, basic face-present check) which is timestamped and stored. | P0 |
| ATT-02 | Check-in/out captures device GPS location and validates it against a configurable geofence radius around the Store's registered address; out-of-geofence attempts are flagged (not necessarily blocked, configurable per Store). | P0 |
| ATT-03 | Alternatively, a staff member can check in/out by scanning a personal staff barcode (badge or printed card) at a shop terminal, combined with GPS geofence validation. | P0 |
| ATT-04 | Attendance check-in/out works offline on Android and syncs (including the selfie image and GPS coordinates) once connectivity returns. | P0 |
| ATT-05 | Owner/Manager can view a monthly attendance grid per Store showing each staff member's daily status (present, absent, half-day, late, on leave) with the ability to manually correct an entry (with mandatory reason, audit-logged). | P0 |
| ATT-06 | Multiple check-in/out events in a day are supported (e.g., lunch break) and aggregated into total hours worked per day. | P1 |
| ATT-07 | Staff can view their own attendance history and monthly summary from their own device. | P0 |
| ATT-08 | Leave requests (planned absence) can be submitted by staff and approved/rejected by Manager/Owner, reflected on the monthly grid. | P1 |
| ATT-09 | Geofence radius, required check-in method (selfie, barcode, or either), and strictness (block vs. flag) are configurable per Store in Settings. | P0 |

### 4.8 Payroll & commission (`PAY`)

| ID | Requirement | Priority |
|---|---|---|
| PAY-01 | Each staff member has a payroll profile: fixed salary (monthly/daily-rate), and optional commission structure (flat % of own sales, slab-based %, or per-category %). | P0 |
| PAY-02 | Monthly payroll calculation combines attendance (present days, half-days, approved leave, deductions for unapproved absence per Store policy) with commission earned from attributed sales to produce a payable amount per staff member. | P0 |
| PAY-03 | Sales are attributed to a staff member either automatically (the signed-in cashier/sales staff on the bill) or manually reassigned by Manager/Owner (e.g., floor sales staff who assisted but didn't bill). | P0 |
| PAY-04 | Owner/Accountant can review a payroll run per Store/Organization for a given month before finalizing, with the ability to adjust (advance deduction, bonus, penalty) line by line. | P0 |
| PAY-05 | Finalized payroll runs produce a per-staff payslip (viewable/printable/shareable) and a payroll summary report for the Owner. | P0 |
| PAY-06 | Staff can view their own commission accrual in near real time (which bills contributed, running total for the month) from their own device. | P1 |
| PAY-07 | Salary advances/loans can be recorded against a staff member and automatically deducted in a future payroll run. | P1 |

### 4.9 Reports & owner dashboard (`RPT`)

| ID | Requirement | Priority |
|---|---|---|
| RPT-01 | Daily sales report per Store shows total sales, number of bills, average bill value, returns value, and net sales, filterable by date range. | P0 |
| RPT-02 | Cash vs. UPI vs. Card report shows payment method split by value and count, for end-of-day cash reconciliation. | P0 |
| RPT-03 | Owner dashboard aggregates sales, cash vs. UPI split, low-stock alert count, and staff attendance summary across all Stores (and across Organizations, with a switcher) in a single mobile-friendly screen. | P0 |
| RPT-04 | GST report summarizes taxable sales and tax collected by rate slab (0/5/12/18/28%) for a selected period, exportable for tax filing. | P0 |
| RPT-05 | Inventory reports show current stock valuation, slow-moving/dead stock, and best/worst-selling products and variants. | P0 |
| RPT-06 | Staff performance report ranks sales staff/cashiers by sales value and bill count attributed to them, for a selected period. | P1 |
| RPT-07 | Reports can be exported as CSV/PDF and shared via WhatsApp/email directly from the report screen. | P0 |
| RPT-08 | Owner dashboard and store-level reports are usable fully offline against locally synced data, with a clear indicator when data shown may be stale pending sync. | P0 |
| RPT-09 | Dashboard and reports are available in both Hindi and English per the app's active language setting. | P1 |
| RPT-10 | Early-stage, rule-based insights (e.g., "Store B's cash sales dropped 20% vs. last week") surface on the owner dashboard. | P2 |

### 4.10 Settings (`SET`)

| ID | Requirement | Priority |
|---|---|---|
| SET-01 | Store profile settings: name, address (used for geofence center), GSTIN, contact info, receipt header/footer text. | P0 |
| SET-02 | Role-based limits configuration: maximum discount %, price override allowance, return/exchange authority window, and udhaar credit-limit override authority, settable per role per Store (or Organization default). | P0 |
| SET-03 | Printer configuration: register and test ESC/POS receipt printers and ZPL/TSPL label printers, per Store, per device. | P0 |
| SET-04 | Language setting (Hindi / English) applied app-wide, switchable per user without affecting other users on shared devices. | P0 |
| SET-05 | Theme setting (light / dark) applied app-wide; dark mode is a complete, first-class theme, not an inverted afterthought. | P0 |
| SET-06 | Attendance settings: geofence radius, required check-in method, strictness, per Store (as in `ATT-09`). | P0 |
| SET-07 | Tax/GST default rates and HSN code mapping defaults for new products. | P0 |
| SET-08 | Backup/export of Organization data (bills, products, customers) on demand, independent of the regular cloud sync, for owner peace of mind. | P1 |
| SET-09 | Notification preferences (low-stock alerts, udhaar reminders, payroll run reminders) per user. | P1 |

### 4.11 Sync / offline (`SYNC`)

| ID | Requirement | Priority |
|---|---|---|
| SYNC-01 | All core write operations (bills, stock movements, customers, udhaar entries, returns, attendance, payroll drafts) are written first to the local Drift (SQLite) database and function fully without network connectivity, on both Android and Windows. | P0 |
| SYNC-02 | A background sync engine pushes local changes to Supabase and pulls remote changes down whenever connectivity is available, without blocking the UI. | P0 |
| SYNC-03 | Every screen that displays shared data (stock levels, udhaar balances, bill numbers) shows a clear, unobtrusive sync status indicator: synced, syncing, pending changes (count), or sync error — never a silent/ambiguous state. | P0 |
| SYNC-04 | Conflicting concurrent edits (e.g., two devices adjusting the same stock quantity offline) are resolved deterministically (e.g., movement-based reconciliation rather than last-write-wins on raw quantities) so stock and ledger totals never silently drift. | P0 |
| SYNC-05 | Sync conflicts that cannot be auto-resolved are surfaced to the Owner/Manager with enough context (what changed, on which device, by whom) to make a manual decision; no conflict is silently dropped. | P0 |
| SYNC-06 | Sequential identifiers that must not collide across devices (bill numbers, receipt numbers) are allocated in a way that remains correct after offline bills from multiple devices/Stores sync to the cloud. | P0 |
| SYNC-07 | Row Level Security in Supabase enforces that a device/user can only read and write data for Organizations/Stores they are authorized for, even though the local database may cache data for sync efficiency. | P0 |
| SYNC-08 | A manual "force sync now" action is available, with a visible result (success / partial / failed with reason). | P1 |
| SYNC-09 | Initial device setup performs a scoped full sync (current Organization's Stores) before allowing billing to start, with a visible progress indicator; subsequent syncs are incremental. | P0 |

---

## 5. Non-functional requirements

### 5.1 Offline capability

- NFR-OFF-01: POS billing, barcode label printing (for cached label templates), returns/exchange, customer and udhaar lookups/edits, and staff attendance check-in/out must all function with zero network connectivity on both Android and Windows, limited only by data already synced to the device.
- NFR-OFF-02: No user-facing operation may block indefinitely waiting on network I/O; network calls must have timeouts and fall back to local-first behavior.
- NFR-OFF-03: The app must be fully usable for at least one full business day (realistic bill/attendance volume for a single store) with no connectivity at all, with no data loss on eventual sync.

### 5.2 Performance

- NFR-PERF-01: Barcode scan to line-item-added must complete in under 300 ms on mid-range Android hardware (e.g., a device launched in the last 3–4 years) and on a typical Windows billing PC.
- NFR-PERF-02: The product/variant catalog screen must remain responsive (list scroll, search-as-you-type) for catalogs up to at least 20,000 SKUs on-device.
- NFR-PERF-03: App cold start to a billable POS screen must be under 3 seconds on supported hardware.
- NFR-PERF-04: Background sync must not visibly degrade POS responsiveness; sync work is throttled/batched when a bill is actively in progress.

### 5.3 Security and data access (RLS)

- NFR-SEC-01: All data access is scoped by Organization and Store via Supabase Row Level Security; no client-side-only access control is treated as sufficient.
- NFR-SEC-02: Role permissions (Section 2.2) are enforced server-side via RLS policies and/or Postgres functions, not only in the Flutter client, so a modified client cannot bypass them.
- NFR-SEC-03: Authentication tokens and any cached credentials are stored using platform-secure storage (Android Keystore-backed secure storage; Windows DPAPI-backed storage), never in plaintext files.
- NFR-SEC-04: All network traffic to Supabase uses TLS; no sensitive data is transmitted or stored unencrypted at rest in Supabase Storage.
- NFR-SEC-05: Deactivating a user revokes their access (session invalidation taking effect on next connectivity check) without deleting the historical records they created.
- NFR-SEC-06: Sensitive configuration (API keys, service credentials) is never bundled in a way that is trivially extractable from the distributed APK/EXE; environment-specific secrets are managed outside the client binary where feasible.

### 5.4 Data privacy — selfies and GPS

- NFR-PRIV-01: Attendance selfies and GPS coordinates are collected only for the purpose of attendance verification and are accessible only to Owner, Manager (own Store), and the staff member themselves (their own records); no other role can view another staff member's selfie/location data.
- NFR-PRIV-02: Staff must be informed (in-app, at first check-in) what is being captured (photo + location) and why, before the first selfie/GPS capture occurs.
- NFR-PRIV-03: Selfie images are stored in Supabase Storage with access controlled by the same RLS-equivalent policy boundaries as attendance records (signed URLs / policy-gated access), not public buckets.
- NFR-PRIV-04: A configurable retention period for attendance selfies is supported (e.g., auto-purge after N months) to limit long-term accumulation of biometric-adjacent imagery, defaulting to a conservative retention window.
- NFR-PRIV-05: GPS location is captured only at the moment of check-in/out (point-in-time), never as continuous/background location tracking.
- NFR-PRIV-06: Owners/Managers exporting attendance data are shown a notice that exports may contain personal data (photo, location) and should be handled accordingly.

### 5.5 Localization

- NFR-L10N-01: The application UI supports Hindi and English, switchable per user at runtime without requiring a reinstall or restart beyond a normal app resume.
- NFR-L10N-02: All user-facing strings (including error messages, report labels, and WhatsApp-shared message templates) are externalized for translation; no hardcoded English strings in core flows (POS, inventory, attendance, reports).
- NFR-L10N-03: Numeric, date, and currency formatting respect Indian conventions (₹ symbol, lakh/crore grouping where appropriate, DD/MM/YYYY dates) regardless of selected UI language.

### 5.6 Accessibility

- NFR-A11Y-01: Minimum touch target size of 44×44 dp for interactive elements on the POS and attendance check-in screens, which are used quickly and often under time pressure.
- NFR-A11Y-02: Text contrast meets at least WCAG AA in both light and dark themes.
- NFR-A11Y-03: Font sizes respect system-level accessibility scaling on Android where feasible without breaking the POS layout.
- NFR-A11Y-04: Critical status indicators (sync status, low stock, out-of-geofence warning) are conveyed with both color and an icon/text label, not color alone.

### 5.7 Platform and distribution

- NFR-PLAT-01: A single Flutter codebase targets Android and Windows for MVP; iOS is a planned future target and should not be architecturally precluded.
- NFR-PLAT-02: Initial distribution is direct: signed Android APK and signed Windows EXE/MSI, without requiring Google Play or Microsoft Store listing; an in-app update-check mechanism notifies users of new versions.
- NFR-PLAT-03: The application must support common ESC/POS receipt printers and ZPL/TSPL label printers available in the Indian market over USB, Bluetooth, and local network, without requiring printer-specific app forks.

---

## 6. MVP scope vs. Phase 2 scope

Scope below is a roll-up of the Priority column in Section 4; individual requirement IDs are the source of truth.

### 6.1 MVP (P0)

- Auth with phone+OTP, Organization/Store creation, role invites and role-based access (`AUTH`).
- Full POS billing flow: barcode scan, GST inclusive/exclusive, discounts, split payments, hold/recall, customer attach, reprint/share, full offline capability (`POS`).
- Variant-based product catalog with readable chips, size × colour matrix, stock movements, CSV import/export, low-stock alerts (`INV`).
- Barcode label printing (ZPL/TSPL) and ESC/POS receipt printing on Android and Windows (`LABEL`).
- Customer records and a working udhaar ledger with credit limits, payments, and WhatsApp reminders (`CUST`).
- Returns/exchange against historical bills with approval limits and inventory credit-back (`RET`).
- Staff attendance via selfie + GPS geofence and/or staff barcode scan, with a monthly attendance grid (`ATT`).
- Payroll with fixed salary + commission, attendance-linked monthly runs and payslips (`PAY`).
- Core reports (daily sales, cash vs UPI, GST report, inventory valuation) and a multi-store owner dashboard, usable offline (`RPT`).
- Store/role/printer/attendance Settings (`SET`).
- Offline-first local storage (Drift/SQLite) with background sync to Supabase, visible sync status, and RLS-enforced access (`SYNC`).

### 6.2 Phase 2 (P1)

- Password/OTP account recovery polish; multi-check-in/out per day with break tracking; leave request workflow.
- Stock transfer between Stores, full stock-take mode, product images.
- Custom label designer (template editor).
- Udhaar write-off flow; loyalty points accrual/redemption at billing and on the customer profile.
- Staff performance reports; real-time commission view for staff; salary advances/loans in payroll.
- On-demand data export/backup; notification preferences; report localization (Hindi) rollout.
- "Quick-add custom item" in billing.

### 6.3 Later / opportunistic (P2)

- Rule-based and, eventually, learned insights on the owner dashboard (e.g., anomaly flags, restock suggestions).
- iOS release.
- Expanded loyalty program mechanics (tiers, referral rewards).

### 6.4 Non-goals

- This product is **not** a general-purpose accounting/bookkeeping system (ledgers beyond sales/udhaar/payroll, balance sheets, P&L) — it is expected to export data for use by an external accountant/CA or dedicated accounting software, not replace it.
- This product is **not** an e-commerce storefront or online ordering system; it manages in-store retail operations.
- This product does **not** target restaurants, QSR, or service-based businesses in its initial design (POS flows, variant model, and attendance are purpose-built for garments/general retail).
- This product does **not** aim to support every country's tax regime; GST handling is specific to India.
- Biometric fingerprint/face-ID *authentication* (as opposed to the attendance selfie capture, which is a photo record, not a biometric auth factor) is out of scope.
- Continuous/background GPS tracking of staff outside the check-in/out moment is explicitly out of scope (see `NFR-PRIV-05`).

---

## 7. Open questions

1. **Multi-device bill numbering during extended offline periods:** if two devices for the same Store are offline simultaneously for several days, what is the acceptable user-facing behavior for bill number continuity on sync — renumber on sync, or accept a documented non-sequential (but unique) numbering scheme? This affects `POS-11` and `SYNC-06`.
2. **Selfie retention default:** what is the default retention period for attendance selfies before auto-purge (`NFR-PRIV-04`) — e.g., 90 days, 6 months, 1 year — and should this be owner-configurable or fixed for compliance reasons?
3. **Geofence strictness default:** should out-of-geofence check-in be blocked or merely flagged by default (`ATT-02`, `SET-06`), given that sales staff may legitimately need to check in while on a delivery/errand?
4. **Credit limit enforcement:** when a customer exceeds their udhaar credit limit, should the system hard-block the credit sale pending override (`CUST-03`), or allow it with a warning and after-the-fact flag for Manager/Owner review?
5. **GST report scope:** does the MVP GST report (`RPT-04`) need to match a specific filing format (e.g., GSTR-1 structure) for direct upload, or is a summary-by-slab export sufficient for the accountant to re-key into filing software?
6. **Commission attribution disputes:** when both a Cashier and a Sales Staff member contributed to a sale, what is the default attribution rule (`PAY-03`) — whoever rang up the bill, or a configurable split?
7. **Loyalty program mechanics:** is loyalty (`CUST-08`, `POS-16`) a simple points-per-rupee accrual, or does it need tiering/expiry rules before Phase 2 scoping is finalized?
8. **Printer compatibility list:** which specific ESC/POS and ZPL/TSPL printer models (by brand) are considered must-support for the Indian market at launch, to scope QA hardware coverage for `LABEL` and `NFR-PLAT-03`?
9. **Multi-organization owner dashboard:** should the owner dashboard (`RPT-03`) default to an aggregated cross-organization view, or always require explicit organization selection, given organizations may represent legally distinct businesses?
10. **Windows offline license/update model:** since distribution is direct EXE without a store (`NFR-PLAT-02`), what is the intended model for Windows update delivery in genuinely low-connectivity shops — periodic manual installer, or a lightweight in-app differential updater?

