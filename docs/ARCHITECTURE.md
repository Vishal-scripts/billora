# Architecture — Billora (working name)

| | |
|---|---|
| **Status** | Draft |
| **Owner** | Engineering |
| **Audience** | Engineering, QA |
| **Related docs** | [PRD](PRD.md), [Design system](DESIGN_SYSTEM.md), [Database](DATABASE.md), [Roadmap](ROADMAP.md) |

> This document defines the technical architecture for the retail store management application described in [`docs/PRD.md`](PRD.md). It is written against that PRD's modules and requirement IDs (`AUTH-*`, `POS-*`, `INV-*`, `LABEL-*`, `CUST-*`, `RET-*`, `ATT-*`, `PAY-*`, `RPT-*`, `SET-*`, `SYNC-*`, `NFR-*`); where a decision here resolves one of the PRD's open questions (Section 7), that is called out explicitly. The product name is temporary and is written as "Billora (working name)" only here at the top; the rest of this document just says "the app".

---

## 1. Architecture overview

The app is a single Flutter codebase targeting Android and Windows (iOS not precluded later). Every write happens against a local Drift (SQLite) database first — the UI never blocks on the network — and a background **sync engine** reconciles the local database with a Supabase project (Postgres, Auth, Storage) whenever connectivity is available. Hardware (camera, GPS, barcode scanners, receipt/label printers) is accessed through thin platform-abstraction layers in `lib/core/hardware`, so feature code never talks to a plugin directly.

```mermaid
flowchart TB
    subgraph Device["Android / Windows device"]
        UI["Flutter UI\nfeatures/*/presentation"]
        STATE["Riverpod providers & notifiers\n(domain + application state)"]
        DRIFT[("Drift / SQLite\nlocal database")]
        OUTBOX[("outbox\npending mutations")]
        ENGINE["Sync engine\npush worker / pull worker"]
        CAM["Camera\nselfie + barcode scan"]
        GPS["GPS\ngeofence check"]
        RCPT["ESC/POS printer\nBluetooth / USB / network"]
        LBL["ZPL / TSPL label printer\nBluetooth / USB / network"]
        HID["HID barcode scanner\nkeyboard-wedge, USB"]
    end

    subgraph Supabase["Supabase project"]
        SAUTH["Auth\nphone OTP + email"]
        SPG[("Postgres\nRLS-enforced")]
        SSTORE["Storage\nselfies, product images"]
        SEDGE["Edge Functions\ninvites, WhatsApp, payroll run"]
    end

    UI --> STATE
    STATE --> DRIFT
    DRIFT --> OUTBOX
    OUTBOX --> ENGINE
    ENGINE <-- "push mutations\npull changes (seq cursor)" --> SPG
    ENGINE --> SAUTH
    ENGINE --> SSTORE
    SEDGE --> SPG
    STATE --> CAM
    STATE --> GPS
    STATE --> RCPT
    STATE --> LBL
    STATE --> HID
```

Three properties fall out of this diagram and shape everything below:

1. **Local is the source of truth for the UI.** Every screen reads from Drift via Riverpod providers. Supabase is a sync target, not a request/response backend the UI calls directly (`SYNC-01`).
2. **The outbox is the only path to the cloud.** Feature code never calls Supabase to write; it writes to Drift, and the sync engine drains the outbox (`SYNC-02`).
3. **RLS is the real access-control boundary.** The Flutter client also gates UI by role, but Postgres Row Level Security is what actually stops a modified client from reading or writing data it shouldn't (`NFR-SEC-01`, `NFR-SEC-02`).

---

## 2. Tech stack

| Concern | Package(s) | Why |
|---|---|---|
| State management | `flutter_riverpod`, `riverpod_annotation` + `riverpod_generator` | Compile-time-safe DI and reactive state without `BuildContext` plumbing; `AsyncNotifier`/`Notifier` model POS, sync, and catalog loading states as testable classes. |
| Routing | `go_router` | Declarative routing with first-class `redirect` hooks for auth/role guards and `ShellRoute`/`StatefulShellRoute` for the adaptive bottom-nav/rail shell. |
| Local database | `drift`, `sqlite3_flutter_libs`, `sqlite3`, `path_provider` | Typed, compile-time-checked SQL with generated DAOs; `sqlite3_flutter_libs` bundles native SQLite for Android and Windows with no separate runtime install. |
| Cloud backend | `supabase_flutter` | One client for Auth, Postgres (via PostgREST/RPC), Storage, and Realtime — matches the chosen backend directly. |
| Barcode scan (camera) | `mobile_scanner` | ML Kit-based scanner; fast, actively maintained, supports Code128/EAN-13 and other symbologies needed by `LABEL-01`/`POS-01`. |
| Barcode scan (HID) | Flutter's built-in `HardwareKeyboard`/`RawKeyboardListener` (no plugin) | USB/Bluetooth keyboard-wedge scanners present as a very fast keystroke burst terminated by Enter; captured and parsed in `core/hardware/scanner`. |
| GPS geofencing | `geolocator` | Cross-platform one-shot location fix with accuracy/permission handling for point-in-time capture (`NFR-PRIV-05`). |
| Camera / selfie | `camera`, `image_picker` (fallback), `google_mlkit_face_detection` | `camera` gives control over front-lens capture and resolution; ML Kit face detection runs on-device for the "basic face-present check" (`ATT-01`) with no image leaving the device for that check. |
| Receipt / label printing | `flutter_pos_printer_platform`, `esc_pos_utils`, `win32` (Windows raw fallback) | Covers Bluetooth/USB/network ESC/POS from one API on both platforms; `esc_pos_utils` builds ESC/POS byte sequences; `win32` sends raw ZPL/TSPL bytes to a Windows printer queue when a direct passthrough isn't exposed. |
| Barcode rendering (preview) | `barcode` | Renders Code128/EAN-13 previews in the label designer and bill view; actual label barcodes are drawn by the printer firmware from ZPL/TSPL commands, not by this package. |
| PDF / sharing | `pdf`, `printing`, `share_plus`, `url_launcher` | Bill/report PDF generation, native share sheet, and WhatsApp deep-link (`wa.me/...`) sharing (`POS-08`, `CUST-07`, `RPT-07`). |
| Localization | `flutter_localizations`, `intl` | Official Flutter i18n toolchain; ARB-based strings plus locale-aware number/date/currency formatting (`NFR-L10N-*`). |
| Connectivity | `connectivity_plus` | Detects online/offline transitions that drive sync triggers and the sync-status indicator (`SYNC-03`). |
| Secure storage | `flutter_secure_storage` | Keystore-backed on Android, Credential Locker/DPAPI-backed on Windows; stores the cached session (`AUTH-07`, `NFR-SEC-03`). |
| Windows window chrome | `window_manager` | Minimum/initial window size and title bar behavior suited to a counter-mounted billing PC. |
| Background work (Android) | `workmanager` | Best-effort periodic sync while backgrounded, without a Play Services dependency. |
| Packaging | `msix` (Dart) / Inno Setup (external script) | Builds a signed Windows installer for direct `.exe`/`.msix` distribution without a store listing (`NFR-PLAT-02`). |
| Models / identifiers | `freezed`, `json_serializable`, `uuid` | Immutable domain models and Supabase row (de)serialization; `uuid` generates client-side UUIDv7 primary keys so rows can be created fully offline. |
| Crash/diagnostics | `sentry_flutter` | Cross-platform crash and error reporting that **does** support Windows, unlike Firebase Crashlytics — needed to track the crash-free-session metric on both platforms. |
| App versioning | `package_info_plus` | Powers the in-app "update available" check against a published latest-version manifest. |

---

## 3. Flutter project structure

Feature-first, with shared infrastructure under `core/` and cross-feature UI under `shared/`. Each feature owns its own `data/domain/presentation` split so a feature can be read, tested, or removed as a unit.

```text
lib/
  main.dart
  app/
    app.dart                  // MaterialApp.router, theming, locale
    bootstrap.dart            // DB open, Supabase init, sync engine start
    router.dart               // go_router config, guards, adaptive shell
    theme/
      app_colors.dart         // emerald/teal + amber palette, light & dark
      app_typography.dart     // Poppins/Inter + Noto Sans Devanagari fallback
      app_theme.dart
  core/
    env/                      // flavor + --dart-define config loading
    errors/
      failure.dart            // sealed Failure types
      result.dart             // Result<T, Failure>
    network/
      connectivity_provider.dart
      supabase_client_provider.dart
    db/
      app_database.dart       // Drift @DriftDatabase
      tables/                 // one file per table group
        catalog_tables.dart
        billing_tables.dart
        attendance_tables.dart
        payroll_tables.dart
        sync_tables.dart      // outbox, sync_state, sync_conflicts
      daos/
      migrations/
    sync/
      outbox.dart
      sync_engine.dart
      push_worker.dart
      pull_worker.dart
      conflict_resolver.dart
      bill_numbering.dart
      sync_status_provider.dart
    hardware/
      scanner/                // camera_scanner.dart, hid_scanner.dart
      printing/                // printer_transport.dart, receipt_builder.dart, label_builder.dart
      geolocation/             // geofence_service.dart (Haversine)
      camera/                  // selfie_capture_service.dart
    utils/
  features/
    auth/{data,domain,presentation}
    organizations/{data,domain,presentation}      // org/store switcher, invites
    pos/{data,domain,presentation}                // AUTH-0x consumed, POS-*
    inventory/{data,domain,presentation}          // INV-*
    labels/{data,domain,presentation}             // LABEL-*
    customers/{data,domain,presentation}          // CUST-* incl. udhaar ledger
    returns/{data,domain,presentation}            // RET-*
    attendance/{data,domain,presentation}         // ATT-*
    payroll/{data,domain,presentation}            // PAY-*
    reports/{data,domain,presentation}            // RPT-* incl. owner dashboard
    settings/{data,domain,presentation}           // SET-*
  l10n/
    app_en.arb
    app_hi.arb
  shared/
    widgets/
      sync_status_badge.dart
      variant_chip.dart
      size_colour_matrix.dart
      adaptive_scaffold.dart
```

Each feature's `data/` layer talks only to Drift DAOs (never directly to Supabase); `domain/` holds use cases and pure business rules (GST calculation, discount limit checks, geofence evaluation); `presentation/` holds Riverpod providers plus widgets/screens.

---

## 4. State management, routing, and layout

### 4.1 Riverpod

- **Providers** expose read-only derived state (`currentStoreProvider`, `lowStockCountProvider`, `syncStatusProvider`).
- **Notifiers / AsyncNotifiers** own mutable application state and side effects (`PosCartNotifier`, `AttendanceCheckInNotifier`), returning `AsyncValue<T>` so every screen handles loading/error/data uniformly.
- Code generation (`riverpod_generator`) is used for all but the most trivial providers, giving `.autoDispose` and `.family` by default so screen-scoped state (e.g., a specific bill being edited) doesn't leak.
- Cross-cutting state the whole app reacts to — auth session, active organization/store, sync status, connectivity — lives in `core/` as top-level providers that `router.dart` and `shared/widgets/sync_status_badge.dart` both read.
- Widgets use `ref.watch(provider.select((s) => s.field))` on hot paths (POS cart, catalog list) to avoid rebuilding the whole screen on unrelated state changes (`NFR-PERF-01`, `NFR-PERF-02`).

### 4.2 Routing with go_router

```mermaid
flowchart LR
    A["Incoming route"] --> B{"Session valid?"}
    B -- "no" --> C["Redirect to /sign-in"]
    B -- "yes" --> D{"Route requires role X?"}
    D -- "no" --> E["Allow"]
    D -- "yes, user lacks it" --> F["Redirect to /not-authorized"]
    D -- "yes, user has it" --> G{"Route requires a Store?"}
    G -- "yes, none selected" --> H["Redirect to /store-switcher"]
    G -- "no / selected" --> E
```

- A single `GoRouter` with a top-level `redirect` callback implements the flow above, reading the auth/role/store state from Riverpod (via `ref.read`, not `watch`, inside `redirect` to avoid rebuild loops), and `refreshListenable` tied to the auth state so navigation reacts immediately to sign-out or store switch.
- Route-level `role:` metadata (e.g. `{AppRole.owner, AppRole.manager}`) is declared alongside each `GoRoute` and checked against the permissions matrix in `PRD.md` §2.2 — the matrix is the single source of truth; route guards are a direct, literal encoding of it, not a re-derivation.
- **Adaptive shell**: a `StatefulShellRoute` wraps the authenticated app. `shared/widgets/adaptive_scaffold.dart` picks the navigation chrome from the current width:
  - `< 600dp`: `NavigationBar` (bottom nav) — phone/handheld Android.
  - `600–1024dp`: `NavigationRail` (icons only) — tablet or a narrow Windows window.
  - `> 1024dp`: `NavigationRail` (extended, with labels) plus a persistent secondary panel where useful (e.g., cart summary beside the product grid on the POS screen) — desktop billing counter.
- Destinations shown in the shell are filtered by role at build time (a Cashier never sees a "Payroll" destination rather than seeing it and being blocked), matching the permissions matrix.

### 4.3 Responsive layout strategy

- Breakpoints match Section 4.2's shell breakpoints; `LayoutBuilder`/`MediaQuery.sizeOf` decide per-screen whether content is single-column (phone) or multi-pane (desktop) — e.g. POS is cart-only on phone with a modal product search, and product-grid + persistent cart side-by-side on desktop.
- All interactive touch targets meet 44×44dp minimum regardless of breakpoint (`NFR-A11Y-01`), including on desktop where mouse precision would otherwise tempt smaller targets.

---

## 5. Local Drift database design

The local database is a **scoped mirror** of the Postgres rows the signed-in user's organization(s)/store(s) are authorized for, plus a set of tables that never leave the device. Full column-level schema is the responsibility of [`docs/DATABASE.md`](DATABASE.md); this section defines which tables exist locally and why.

### 5.1 Mirrored (synced) tables

| Table group | Example tables | Sync rule (see §6.3) |
|---|---|---|
| Org/store/membership | `organizations`, `stores`, `memberships`, `store_memberships` | Last-write-wins (LWW) |
| Catalog | `categories`, `brands`, `products`, `product_variants`, `label_templates` | LWW |
| Billing (append-only) | `bills`, `bill_items`, `payments` | Append-only |
| Inventory movement | `stock_movements` | Append-only |
| Customers & udhaar | `customers`, `udhaar_entries` | Customers: LWW. `udhaar_entries`: append-only. |
| Returns | `returns`, `return_items` | Append-only (linked to originating bill, never edited) |
| Attendance | `attendance_events` | Append-only; corrections are new audit-logged events, not edits (`ATT-05`) |
| Payroll | `staff_payroll_profiles`, `payroll_runs`, `payroll_lines` | Profiles: LWW. Runs/lines: append-only once finalized, draft rows editable pre-finalization. |
| Settings | `store_settings`, `role_limits` | LWW |
| Printers | `printer_configs` | LWW (device/store scoped, synced so a re-provisioned device can restore known printers) |

Every mirrored table carries the same sync metadata columns in Drift: `id` (UUID, client-generated), `organization_id`, `store_id` (where applicable), `server_seq` (bigint, populated on pull, null until first synced), `updated_at`, `is_dirty` (bool, set on local write, cleared once acknowledged by the server), `deleted_at` (soft delete — the app never hard-deletes rows that have synced).

### 5.2 Local-only tables

| Table | Purpose |
|---|---|
| `outbox` | Pending local mutations awaiting push — see §6.1. |
| `sync_state` | Per-table, per-store pull cursor (`last_server_seq`, `last_pulled_at`) and push cursor bookkeeping. |
| `held_bills`, `held_bill_items` | Parked/held bills (`POS-06`). These are **not** pushed to Supabase and do not consume an invoice number; a held bill only becomes a real `bills`/`bill_items` row (and enters the outbox) when settled. This keeps "hold" instantaneous and cross-device recall out of scope by design — a held bill is local to the device that parked it. |
| `print_queue` | Queued print jobs (receipt or label) with retry state, for when a printer is temporarily unreachable (paper out, Bluetooth dropped). |
| `device_registry` | This device's id, its assigned invoice series code per store (§6.4), and registration timestamp. |
| `sync_conflicts_local` | Local cache of conflict rows pending manual review, mirrored from the server `sync_conflicts` table (which is itself a normal LWW-synced table) so the Owner/Manager can review them even while offline-browsing. |
| `app_local_settings` | Per-device preferences: last active organization/store, local theme/locale override, printer selection shortcuts. |

### 5.3 Schema versioning and migrations

- Drift's `schemaVersion` integer is bumped on every structural change; `MigrationStrategy.onUpgrade` runs ordered, individually-tested step migrations (`stepByStep` helper), never a single "rebuild from scratch" migration, because the device may hold undelivered outbox rows that must survive the upgrade.
- Each schema revision is captured with Drift's schema export tooling into `drift_schemas/` (checked into the repo), and a migration test (§13) opens the N−1 schema fixture, applies migration to N, and asserts both structure and that pre-existing `outbox`/`held_bills` rows are untouched.

---

## 6. Sync engine design

### 6.1 Outbox pattern

Every write to a mirrored table happens inside a single Drift transaction that also inserts/updates a corresponding `outbox` row:

| Column | Purpose |
|---|---|
| `id` | Outbox row id. |
| `table_name`, `row_id` | What changed. `row_id` is the row's own client-generated UUID — so the server already knows the final id before the first sync attempt. |
| `operation` | `insert` \| `update` \| `soft_delete`. |
| `payload` | Full row snapshot (JSON) at the time of the write — simpler and safer than a field-level diff given Postgres upserts. |
| `idempotency_key` | UUID generated once when the outbox row is created; unchanged across retries so a batch that partially succeeded on the server but failed to acknowledge locally is never double-applied. |
| `status` | `pending` \| `in_flight` \| `synced` \| `failed`. |
| `attempt_count`, `last_error`, `created_at`, `last_attempted_at` | Retry bookkeeping. |

Because primary keys are client-generated UUIDs (UUIDv7 — time-ordered, so indexes stay efficient), **two devices can create unrelated rows fully offline with zero collision risk**, which is what makes the rest of this design possible.

### 6.2 Push → pull cycle

```mermaid
sequenceDiagram
    participant UI as POS / Inventory UI
    participant Drift as Local Drift DB
    participant Outbox as outbox table
    participant Engine as Sync engine
    participant PG as Supabase Postgres (RLS)

    UI->>Drift: write (e.g. settle bill)
    Drift->>Outbox: enqueue mutation (idempotency_key)
    Note over Engine: connectivity restored, or timer tick, or manual "force sync"
    Engine->>Outbox: SELECT pending ORDER BY created_at LIMIT 50
    Engine->>PG: upsert batch (on_conflict = id, keyed by idempotency_key)
    PG-->>Engine: ack + server_seq per row
    Engine->>Outbox: mark rows synced; stamp server_seq on local row
    Engine->>PG: SELECT changes WHERE server_seq > cursor ORDER BY server_seq LIMIT 500
    PG-->>Engine: changed rows across mirrored tables
    Engine->>Drift: apply pulled rows per-table rule (append / LWW)
    Engine->>Drift: advance sync_state cursor
    Engine-->>UI: sync status -> synced
```

- **Push** batches are capped (default 50 rows) so one large import doesn't starve the UI or hold a transaction open too long; batches are ordered by `created_at` so causally-related mutations (e.g., a bill then its payment) land in the order they were created.
- **Pull** uses a monotonic `server_seq` (a `bigint` populated by a Postgres trigger from a shared sequence on insert/update), not just `updated_at`. Timestamps alone are not a safe cursor — clock skew and same-millisecond writes can hide rows — so `server_seq` is the authoritative cursor and `updated_at` is used only for conflict-resolution ordering (§6.3), never for pagination.
- Pull is scoped per `sync_state` row (per store, per table), so a device with access to three stores runs three independent cursors per table and a newly-added store starts its own pull from zero without disturbing the others.

### 6.3 Conflict rules

| Category | Tables | Rule |
|---|---|---|
| **Append-only** | `bills`, `bill_items`, `payments`, `stock_movements`, `udhaar_entries`, `returns`, `return_items`, `attendance_events` | Rows are immutable once created. Corrections (voided bill, attendance fix) are new rows linked by a `corrects_id`/`reference_id` foreign key, never an in-place edit (`POS-10`, `ATT-05`). Because no two devices ever update the *same* row, there is structurally no row-level conflict to resolve — pull just unions in whatever the local cursor hasn't seen yet. |
| **Last-write-wins (LWW) with `updated_at`** | `products`, `product_variants`, `categories`, `brands`, `customers`, `label_templates`, `printer_configs`, `store_settings`, `role_limits`, `staff_payroll_profiles` | Each local edit records the `updated_at` it was based on. On push, if the server's current `updated_at` is newer than the edit's base, the server compares the two candidate `updated_at` values (server time, clock-skew-corrected using the offset captured at sign-in) and the later one wins; the losing edit is recorded (not discarded silently) in `sync_conflicts` for visibility, since even "resolved" LWW conflicts on customer/catalog data can matter to an Owner. |
| **Manual review queue** | Anything that doesn't cleanly resolve above — e.g., an LWW conflict explicitly flagged `requires_review` by a Postgres trigger (set when both competing edits touched a sensitive field such as a customer's `credit_limit` or a product's `selling_price`) | Both versions are kept in `sync_conflicts` (`table_name`, `row_id`, `local_payload`, `server_payload`, `local_device_id`, `detected_at`, `resolved_by`, `resolution`, `resolved_at`) and surfaced in a **Conflict Center** screen to Owner/Manager with a diff view and "keep mine / keep theirs / merge manually" actions (`SYNC-05`). No conflict row is ever auto-deleted without an explicit `resolved_by`. |

### 6.4 Offline bill numbering (resolves PRD open question 1)

Each device, on first registration to a store, is assigned a short **invoice series code** (a single letter or short alphanumeric, e.g. `A`, `B`, stored in `device_registry` and mirrored server-side on `stores.active_series[]`). The displayed bill number is:

```
{store_code}-{series}-{sequence}
```

e.g. `STR01-A-000145`. `sequence` is a **local monotonic counter per (store, series)**, so a device can allocate numbers entirely offline for days with zero coordination and zero collision risk, even across multiple devices at the same store. This is not a loophole against GST's sequential-numbering expectation: Indian GST rules permit multiple declared invoice series per registration as long as each series is itself sequential and gap-free — which this scheme guarantees per series. `stores.active_series` is shown on the GST report (`RPT-04`) grouped by series so the accountant can reconcile each series independently; there is no separate cross-device "renumbering on sync" step, and no invoice number is ever reused or skipped within its series (`POS-11`, `SYNC-06`).

### 6.5 Retry and backoff

- Push/pull attempts use exponential backoff with jitter: 2s, 4s, 8s, 16s, 32s, capped at 2 minutes, reset on the next successful cycle.
- Triggers for a sync attempt: `connectivity_plus` reporting a transition to online, a foreground timer (every 15s while the app is active and the outbox is non-empty), app resume, and the manual "force sync now" action (`SYNC-08`).
- On Android, `workmanager` schedules a best-effort background sync (subject to OS battery/Doze constraints — this is explicitly best-effort, not relied upon for correctness, since billing itself is fully offline-capable). Windows has no equivalent background-execution constraint while the app process is running; sync simply continues on the same foreground timer.

### 6.6 Sync status

```mermaid
stateDiagram-v2
    [*] --> Offline
    Offline --> Syncing: connectivity restored
    Syncing --> Synced: outbox empty and pull caught up
    Syncing --> Pending: more local changes queued during this cycle
    Syncing --> Error: push or pull failed after max retries
    Pending --> Syncing: next cycle
    Error --> Syncing: backoff retry or manual force sync
    Synced --> Offline: connectivity lost
    Synced --> Pending: new local write occurs
```

`core/sync/sync_status_provider.dart` derives exactly one of **Synced / Syncing / Pending (n) / Error / Offline** from connectivity state, outbox row count, and last error — never an ambiguous or blank state (`SYNC-03`). `shared/widgets/sync_status_badge.dart` renders each state with both a color and an icon/text label (`NFR-A11Y-04`) and is the single widget every screen that shows shared data embeds in its app bar.

---

## 7. Supabase backend

### 7.1 Auth

- **Phone + OTP** (primary) and **email + password** (fallback) via Supabase Auth (`AUTH-01`), with an SMS provider (e.g. MSG91, which has strong India deliverability) configured in the Supabase project.
- Sessions are cached via `flutter_secure_storage` so a previously authenticated user keeps working offline until the cached session actually expires (`AUTH-07`); the app tracks the server/device clock offset at sign-in to correct for device clock drift, used by LWW conflict resolution (§6.3) and geofence timestamping.

### 7.2 Postgres schema and RLS

Full table definitions, columns, and indexes live in [`docs/DATABASE.md`](DATABASE.md). The access-control model referenced throughout this document is:

- `memberships(user_id, organization_id, role)` — the org-level role for a user.
- `store_memberships(membership_id, store_id)` — scopes a membership to one or more specific stores, matching `AUTH-04`.
- RLS policies on every organization-scoped table call shared `SECURITY DEFINER` SQL functions — `app.user_role(org_id)`, `app.has_store_access(store_id)` — rather than repeating the same `EXISTS (...)` subquery per policy, so the access model is defined once and is auditable in one place.
- A device's local Drift database only ever contains rows the signed-in user is authorized for; RLS is what prevents that from being a client-side-only guarantee (`SYNC-07`, `NFR-SEC-01`).

### 7.3 Storage buckets

| Bucket | Contents | Access |
|---|---|---|
| `attendance-selfies` | Check-in/out photos, path `org/{organization_id}/store/{store_id}/staff/{user_id}/{yyyy}/{mm}/{event_id}.jpg` | Private bucket; signed URLs issued only to Owner, Manager (own store), and the staff member themselves (`NFR-PRIV-01`, `NFR-PRIV-03`); a scheduled Edge Function purges objects past the configured retention window (`NFR-PRIV-04`). |
| `product-images` | Product/variant photos (`INV-11`) | Private bucket, access scoped to organization membership; served via signed URL, not public. |

### 7.4 Edge Functions and RPCs

| Function | Type | Purpose |
|---|---|---|
| `invite-user` | Edge Function (HTTP) | Creates/updates the invited user's `memberships`/`store_memberships` and triggers the OTP invite (`AUTH-04`, `AUTH-05`). |
| `send-whatsapp-message` | Edge Function (HTTP + scheduled via `pg_cron`) | Sends udhaar reminders (`CUST-05`) and bill shares (`CUST-07`) via the WhatsApp Cloud API. |
| `run-payroll` | Edge Function (HTTP) | Performs the full attendance + commission aggregation for a payroll run server-side for auditability, rather than trusting a client-computed total (`PAY-02`, `PAY-04`). |
| `purge-expired-attendance-media` | Edge Function (scheduled via `pg_cron`) | Enforces the selfie retention policy (`NFR-PRIV-04`). |
| `app.next_invoice_number(store_id, series)` | Postgres function (RPC, called inside the push transaction) | Reserves the next number in a `(store_id, series)` sequence atomically, used only to assign the **official sequential invoice number** recorded on the synced `bills` row — the offline-displayed `bill_number` from §6.4 and this server-assigned number are both stored, since the device needs an immediate number before any server round-trip is possible. |

---

## 8. Printing and scanning

### 8.1 Transport abstraction

```dart
abstract class PrinterTransport {
  Future<void> connect(PrinterConfig config);
  Future<void> write(List<int> bytes);
  Future<void> disconnect();
}

class BluetoothTransport implements PrinterTransport { /* Android */ }
class UsbTransport implements PrinterTransport { /* Android + Windows */ }
class NetworkTransport implements PrinterTransport { /* Windows + Android, TCP 9100 */ }
```

`core/hardware/printing` exposes one `PrinterTransport` interface with Bluetooth, USB, and network implementations (backed by `flutter_pos_printer_platform` where it covers the platform/transport combination, falling back to `win32` raw spooler access on Windows for transports it doesn't). Feature code never picks a transport directly — it resolves the saved `printer_configs` row for the current store/device and gets back a connected transport.

### 8.2 Receipts (ESC/POS)

`ReceiptBuilder` turns a settled `bills`/`bill_items`/`payments` row set into ESC/POS byte commands via `esc_pos_utils` (header/footer text, GSTIN, tax-slab summary, QR for UPI where configured), then writes them through whichever `PrinterTransport` the store's receipt printer uses — Bluetooth on Android, USB or network on Windows (`LABEL-06`, `POS-08`).

### 8.3 Labels (ZPL/TSPL)

There is no mature high-level Flutter package for ZPL/TSPL, so `LabelBuilder` is a small internal template engine: a `label_templates` row stores `{width_mm, height_mm, dpi, elements: [{type: text|barcode|price|logo, x, y, font_size, binding}]}`; `LabelBuilder` walks `elements` and emits raw ZPL or TSPL commands (symbology `^BC`/`BARCODE` for Code128/EAN-13 per `LABEL-01`) depending on the target printer's configured language, then sends the bytes through the same `PrinterTransport` abstraction as receipts (`LABEL-02`, `LABEL-04`). The custom label designer (`LABEL-05`, Phase 2) is a visual editor over the same `elements` array — no separate template format to maintain.

### 8.4 Scanning

- **Android camera scanner**: `mobile_scanner` feeds directly into the active screen's provider (POS line-item add, label print SKU lookup, stock-take).
- **HID keyboard-wedge scanners** (USB handheld on Windows, and OTG HID scanners on Android): `core/hardware/scanner/hid_scanner.dart` wraps a `HardwareKeyboard` listener that buffers characters, using inter-keystroke timing (scanners type far faster than a human, typically < 30 ms between characters) to distinguish a scan burst from normal typing, flushing the buffer on an `Enter`/`Tab` terminator or a short idle timeout. This is how `POS-01` is satisfied on Windows without any special scanner driver — the OS already sees it as a keyboard.

---

## 9. Hardware: camera and GPS

- **Selfie capture** (`ATT-01`): `camera` opens the front lens, captures a compressed JPEG (~480p, chosen to keep offline sync payloads small on patchy connections), and runs `google_mlkit_face_detection` entirely on-device to confirm a face is present before accepting the photo — no network call is needed for this check, so it works offline.
- **GPS geofence** (`ATT-02`): `geolocator` takes a single point-in-time fix (never continuous/background tracking — `NFR-PRIV-05`) at the moment of check-in/out. Distance to the store's registered `(lat, lng)` is computed with the **Haversine formula**:

```
a = sin²(Δφ/2) + cos(φ1)·cos(φ2)·sin²(Δλ/2)
distance = 2 · R · atan2(√a, √(1−a))     // R = 6,371,000 m (Earth's mean radius)
```

  The result is compared against the store's configured `geofence_radius_m`; whether an out-of-geofence attempt blocks or merely flags the check-in is a per-store `SET-06` setting, enforced in `features/attendance/domain/geofence_policy.dart`.

---

## 10. Windows specifics

| Concern | Approach |
|---|---|
| Window sizing | `window_manager` sets a sensible minimum size for the POS layout (no useful sub-900px-wide billing screen) and remembers the last window size/position per device. |
| Keyboard shortcuts | POS screen binds F-keys for counter-speed billing without reaching for a mouse: `F1` new bill, `F2` hold bill, `F3` recall held bill, `F4` open customer lookup, `F5` focus product search, `F6` apply bill discount, `F9` settle (Cash), `F10` settle (UPI), `Esc` remove focused line item. Implemented with Flutter's `Shortcuts`/`Actions` widgets scoped to the POS screen so they don't leak into other screens. |
| HID scanners | Same keyboard-wedge handling as §8.4 — no Windows-specific driver needed. |
| USB printers | `PrinterTransport`'s `UsbTransport`/`win32`-backed path writes raw bytes to the Windows printer spooler (`RawPrinter` APIs) for printers exposed as a standard Windows printer queue, bypassing the standard print dialog/driver rendering pipeline since ESC/POS and ZPL/TSPL are raw command streams, not paginated documents. |
| Packaging | `.exe`/`.msix` built via an Inno Setup script (`windows/installer/billora.iss`) for a classic signed installer, with `msix` as an alternative packaging path if store-adjacent distribution is ever wanted. Code-signing the installer is required for Windows SmartScreen reputation even for direct distribution. |
| Updates without a store | An in-app check (`package_info_plus` current version vs. a small "latest version" manifest, served from a public Supabase Storage object or table) notifies the user a new installer is available and links to the download; a differential/background updater is explicitly a Phase 2 improvement (tracked against PRD open question 10), not MVP. |

---

## 11. Security

- **Secure token storage**: cached Supabase session tokens live only in `flutter_secure_storage` (Android Keystore-backed; Windows Credential Locker/DPAPI-backed) — never in `SharedPreferences`, plain files, or the Drift database (`NFR-SEC-03`).
- **RLS everywhere**: every organization-scoped table has an RLS policy; there is no table where the client is trusted to self-restrict (`NFR-SEC-01`, `NFR-SEC-02`).
- **Secrets handling**: the Supabase anon key is the only credential bundled in the client (by Supabase design, safe behind RLS); the `service_role` key never ships in the APK/EXE and is used only inside Edge Functions. Environment-specific config is passed via `--dart-define` at build time and is not committed to the repository (`NFR-SEC-06`).
- **Selfie/GPS privacy**: enforced both at the Storage-bucket/RLS layer (§7.3) and in-app — the attendance feature shows a one-time disclosure before the first capture (`NFR-PRIV-02`), and the attendance list/detail screens never render another staff member's selfie or location to a role that isn't entitled to it per the permissions matrix.
- **Deactivation**: deactivating a user revokes access on next connectivity check without touching their historical `bills`/`attendance_events`/`payroll_lines` rows, which remain correctly attributed (`AUTH-08`, `NFR-SEC-05`).

---

## 12. Localization

- Strings are externalized to `lib/l10n/app_en.arb` and `app_hi.arb`; `flutter_localizations` + `intl` generate the typed `AppLocalizations` accessor (`NFR-L10N-01`, `NFR-L10N-02`). No feature PR is complete with a hardcoded English string in `pos`, `inventory`, `attendance`, or `reports`.
- The active locale is a Riverpod provider backed by `app_local_settings` (per-device, not per-organization, so a shared Windows counter PC can have cashiers switch language without affecting each other's accounts) and applies without requiring an app restart.
- Typography uses Poppins/Inter for Latin text per the design system, with `Noto Sans Devanagari` configured as a `fontFamilyFallback` so Hindi glyphs render correctly without switching the whole theme's font family.
- Number/date/currency formatting goes through `intl`'s `NumberFormat`/`DateFormat` configured for `en_IN`/`hi_IN` so ₹, lakh/crore grouping, and `DD/MM/YYYY` are correct regardless of UI language (`NFR-L10N-03`).

---

## 13. Testing strategy

| Layer | Tooling | Focus |
|---|---|---|
| Unit | `test`, `mocktail` | GST calculation, discount/limit validation, Haversine geofence math, bill-numbering allocator, outbox batching, per-table conflict-resolution rules — pure logic, no widgets. |
| Widget | `flutter_test`, golden tests (`alchemist`) | POS cart and variant picker, size × colour matrix rendering, attendance check-in flow, every `sync_status_badge` state rendered in both light and dark theme. |
| Integration | `integration_test` | Full offline-to-sync journeys on a real Drift file database: create a bill fully offline, kill and relaunch the app, restore connectivity, assert the bill reaches Supabase with the correct invoice number and stock movement. Run on both an Android emulator and a Windows runner. |
| Sync | Custom two-device harness under `test/sync/` | Two independent sync-engine instances, each with its own temp Drift file, pointed at the same isolated test Supabase project/schema. Feeds concurrent mutations per table category and asserts the converged state matches the expected rule — append-only unions correctly, LWW picks the later `updated_at`, flagged fields land in `sync_conflicts` — this suite is the primary regression guard for `SYNC-04`/`SYNC-05`. |

### 13.1 CI outline

A pipeline (GitHub Actions or an equivalent CI runner) runs on every PR:

1. `flutter pub get` (cached) → `flutter analyze` → `dart format --output=none --set-exit-if-changed .`
2. Unit + widget tests with coverage (`flutter test --coverage`), coverage uploaded as an artifact.
3. Sync-harness suite (`test/sync/`) against an ephemeral Supabase/Postgres test schema, torn down after the run.
4. `flutter build apk --release` (Android runner) and `flutter build windows --release` (Windows runner) as build-verification steps; artifacts attached to the PR/run.
5. `integration_test` suite on an Android emulator and on the Windows runner (can be gated to run on `main`/release branches only if full-matrix runtime becomes a bottleneck).

---

## 14. Cross-cutting concerns

### 14.1 Error handling

Data-layer calls return `Result<T, Failure>` (`core/errors`) rather than throwing across layer boundaries; `Failure` is a sealed type (`NetworkFailure`, `ValidationFailure`, `ConflictFailure`, `PermissionFailure`, `HardwareFailure` — printer/scanner/camera/GPS errors, `UnknownFailure`). Presentation code pattern-matches on `Failure` to show a localized, user-appropriate message via a shared `ErrorBanner`/`ErrorSnackbar`, while the full technical detail is always logged (§14.2) regardless of what the user sees.

### 14.2 Logging

A thin wrapper over the `logger` package tags every log line with a feature name and, where relevant, a correlation id (bill id, sync batch id, attendance event id) so a support conversation ("sync says error") can be traced to a specific batch. Logs are written to a local rotating file capped at a few MB, exportable from Settings as a diagnostic bundle — important given the offline-first, low-connectivity context where a remote log aggregator can't be assumed reachable. `sentry_flutter` additionally captures crashes and unhandled errors (with selfie/phone-number fields scrubbed before upload) whenever the device is online, feeding the crash-free-session metric from the PRD.

### 14.3 Performance

- Heavy, non-UI work (CSV import/export parsing — `INV-05`, PDF generation, image compression before selfie upload) runs via `compute()`/`Isolate.run` so it never blocks the UI thread.
- Drift queries on hot paths (barcode lookup, SKU search) are backed by indexes on `barcode` and `sku` columns; the catalog screen paginates rather than materializing all rows, keeping it responsive at the 20,000-SKU scale target (`NFR-PERF-02`).
- Sync work is explicitly throttled while a bill is actively being composed — the push worker checks a "POS busy" flag (set by the POS notifier while a cart is open) and defers non-urgent batches so background sync never competes with the barcode-scan-to-line-item latency budget (`NFR-PERF-01`, `NFR-PERF-04`).
- Widgets on high-frequency rebuild paths (cart line list, catalog grid) use `const` constructors and `ref.watch(...).select(...)` to minimize rebuild scope.
