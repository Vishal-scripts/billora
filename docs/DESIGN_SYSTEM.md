# Design System — Billora (working name)

| | |
|---|---|
| **Status** | Draft |
| **Owner** | Design |
| **Audience** | Design, Engineering, QA |
| **Related docs** | [PRD](PRD.md), [Architecture](ARCHITECTURE.md), [Database](DATABASE.md), [Roadmap](ROADMAP.md) |

> The product name is temporary and is written as "Billora (working name)" only here at the top; the rest of this document just says "the app", matching the convention used in `PRD.md` and `ARCHITECTURE.md`.

This document defines the visual language, tokens, and component/screen specifications for the app described in [`docs/PRD.md`](PRD.md) and built per [`docs/ARCHITECTURE.md`](ARCHITECTURE.md). Every colour, type scale, and component here is original — it is not copied from, and is not intended to resemble, any specific existing billing/POS product's name, logo, palette, or screen layout. Requirement IDs (`POS-*`, `INV-*`, `ATT-*`, `SYNC-*`, `NFR-A11Y-*`, `NFR-L10N-*`, etc.) are cited throughout so design decisions trace back to the PRD.

---

## 1. Design principles

| # | Principle | What it means in practice |
|---|---|---|
| 1 | **Fast at the counter, first** | The busiest screen (POS billing) is optimized for muscle memory, not discovery: large tap targets, a persistent barcode-focused search field, keyboard shortcuts on Windows (`F1`–`F10`, see `ARCHITECTURE.md` §10), and zero confirmation dialogs on the happy path (scan → line item → pay). Every other screen may be a little slower; POS may not. |
| 2 | **Variants must be readable, not coded** | Size/colour/age are shown as short, legible chips ("M", "Red", "Kids 6–7Y") and a size × colour matrix with stock counts at a glance (`INV-03`) — never a raw SKU string as the primary label. A barcode is metadata, not UI. |
| 3 | **Status is never colour-only** | Sync state, stock health, geofence validity, and attendance status are always colour **+ icon + short label**, because a cashier glancing at a screen mid-rush, or a colour-blind user, must get the same information (`NFR-A11Y-04`). |
| 4 | **One layout, two shapes** | Every screen is designed once, then expressed as a single-column, bottom-nav mobile shape and a multi-pane, sidebar/table desktop shape (§6). No screen is "mobile-only" or "desktop-only" by design — hardware availability (camera, GPS) may limit *where* a flow starts, not how it's styled. |
| 5 | **Money is always legible** | Prices, totals, and stock counts use tabular (fixed-width) numerals so columns of numbers align and don't jitter as digits change (§3.4). ₹ formatting follows Indian grouping (`NFR-L10N-03`). |
| 6 | **Hindi and English are equal citizens** | No layout assumes Latin-only text. Hindi strings (typically 15–35% longer than English and taller due to Devanagari ascenders/descenders) must not clip, truncate silently, or break a button row — components are tested in both languages before sign-off (`NFR-L10N-*`). |
| 7 | **Dark mode is a real theme, not an inverted filter** | Every token below has a deliberately authored dark value — tone-shifted for contrast and eye comfort, not a CSS `invert()` of the light value (`SET-05`). |
| 8 | **Calm by default, loud only when it matters** | Neutral surfaces dominate; strong colour (amber accent, semantic reds/greens) is reserved for actions, status, and things that need attention — so when something *is* coloured strongly, it's meaningful. |

---

## 2. Colour system

### 2.1 Palette concept

The palette is built from two original hues chosen for this app and never derived from a competitor's brand:

- **Primary — deep emerald/teal.** Conveys trust, money, and "settled" state; used for primary actions, active navigation, and the brand mark.
- **Accent — warm amber.** Used sparingly for highlights, the accent/tertiary action, and anything that should feel warm and human against the cooler primary (e.g. loyalty, promotions, the "pending" sync state).

A neutral scale with a faint cool-teal undertone (rather than pure grey) ties surfaces back to the primary hue without competing with it. Semantic, payment-method, attendance, and sync-status colours are separate, deliberately-chosen hues so they never get confused with the primary/accent brand colours.

All token names below follow the naming the Flutter theme files use (`app/theme/app_colors.dart` per `ARCHITECTURE.md` §3): `primary`, `onPrimary` (content drawn *on* that colour), `primaryContainer`/`onPrimaryContainer` (a softer tint used for large fills, chips, and cards), `surface`, `surfaceVariant`, `background`, `outline`.

### 2.2 Contrast methodology

Every text/icon-on-fill pairing below is authored, not guessed, against the WCAG 2.1 relative-luminance formula:

```
for each channel c in [0,1]:
  c_lin = c/12.92                       if c <= 0.03928
        = ((c+0.055)/1.055)^2.4         otherwise
L = 0.2126·R_lin + 0.7152·G_lin + 0.0722·B_lin
contrast(A,B) = (L_lighter + 0.05) / (L_darker + 0.05)
```

Target: **≥ 4.5:1** for body text and numerals, **≥ 3:1** for large text (≥ 24px / ≥ 19px bold), icons, and graphical UI components (WCAG AA — `NFR-A11Y-02`). Worked examples (computed, not approximate):

| Pair | Light hex A | Light hex B | Ratio | Result |
|---|---|---|---|---|
| `primary` on `onPrimary` | `#0E6B5C` | `#FFFFFF` | **6.4:1** | Pass (body) |
| `textSecondary` on `background` | `#5B615E` | `#FBFCF9` | **6.2:1** | Pass (body) |
| `tertiary` (amber) on white | `#C97E0A` | `#FFFFFF` | **3.2:1** | Fails body — amber is paired with **dark** ink (`onTertiary`), not white, see row below |
| `tertiary` on `onTertiary` | `#C97E0A` | `#231300` | **5.99:1** | Pass (body) — amber always carries dark text |
| `danger` on `onDanger` | `#B3261E` | `#FFFFFF` | **6.5:1** | Pass (body) |
| `success` on `onSuccess` | `#2F7A42` | `#FFFFFF` | **5.3:1** | Pass (body) |
| `info` on `onInfo` | `#0B5FA3` | `#FFFFFF` | **6.6:1** | Pass (body) |
| `cash` on white | `#4C7A2A` | `#FFFFFF` | **5.1:1** | Pass (body) |
| `upi` on white | `#5B4FC9` | `#FFFFFF` | **6.2:1** | Pass (body) |
| `card` on white | `#0B6E8F` | `#FFFFFF` | **5.8:1** | Pass (body) |
| `primary` (dark theme) on `onPrimary` (dark theme) | `#7FD9C4` | `#00382E` | **7.9:1** | Pass (body, AAA) |
| `tertiary` (dark theme) on `onTertiary` (dark theme) | `#FFB95C` | `#432B00` | **7.8:1** | Pass (body, AAA) |

**Rule of thumb baked into every token pair below:** light-theme "strong" colours (primary, danger, info, success, payment colours) are tuned dark enough to carry white text; the one deliberate exception is amber (`tertiary`/`warning`/`half-day`/`pending`), which is a *bright, warm* hue by design and therefore always pairs with dark ink, never white, in both themes. Any new colour added later must be checked against this same formula before shipping.

### 2.3 Neutral scale

| Token | Hex | Used for |
|---|---|---|
| `neutral-0` | `#000000` | Scrims, pure-black icons on very light surfaces (rare) |
| `neutral-10` | `#1A1C1B` | `onBackground` / `onSurface` (light theme text) |
| `neutral-20` | `#2E312F` | Headlines on light surfaces needing slightly softer black |
| `neutral-30` | `#454847` | Dark-theme `surfaceVariant` border detail |
| `neutral-40` | `#5D605E` | Disabled text (light theme) |
| `neutral-50` | `#757874` | Placeholder text, dividers on dark surfaces |
| `neutral-60` | `#8F918D` | Dark-theme `outline` |
| `neutral-70` | `#AAACA8` | Dark-theme secondary text |
| `neutral-80` | `#C6C8C3` | Dark-theme disabled content |
| `neutral-90` | `#E3E4DF` | Dark-theme `onBackground` / `onSurface` |
| `neutral-95` | `#F1F2ED` | Light-theme subtle surface tint (cards on background) |
| `neutral-99` | `#FBFCF9` | Light-theme `background` / `surface` |
| `neutral-100` | `#FFFFFF` | `onPrimary`, `onDanger`, etc. (light theme) |

### 2.4 Core theme tokens — Light

| Token | Hex | Role |
|---|---|---|
| `primary` | `#0E6B5C` | Primary buttons, active nav item, brand mark |
| `onPrimary` | `#FFFFFF` | Text/icons on `primary` |
| `primaryContainer` | `#BFEFE4` | Selected chip fill, soft primary highlight |
| `onPrimaryContainer` | `#003D32` | Text/icons on `primaryContainer` |
| `secondary` | `#4C6B64` | Secondary buttons, less prominent actions |
| `onSecondary` | `#FFFFFF` | Text/icons on `secondary` |
| `secondaryContainer` | `#CDE8E0` | Secondary chip fill |
| `onSecondaryContainer` | `#082019` | Text/icons on `secondaryContainer` |
| `tertiary` (accent) | `#C97E0A` | Accent highlights, promotions, loyalty, "pending" emphasis |
| `onTertiary` | `#231300` | Text/icons on `tertiary` (dark ink — see §2.2) |
| `tertiaryContainer` | `#FFE1B3` | Accent chip/badge fill |
| `onTertiaryContainer` | `#4A2E00` | Text/icons on `tertiaryContainer` |
| `background` | `#FBFCF9` | App background |
| `onBackground` | `#1A1C1B` | Default text/icons on background |
| `surface` | `#FBFCF9` | Cards, sheets, app bars |
| `onSurface` | `#1A1C1B` | Default text/icons on surface |
| `surfaceVariant` | `#DEE5E1` | Input fields, table row stripe, inactive chip fill |
| `onSurfaceVariant` | `#3F4946` | Text/icons on `surfaceVariant` |
| `outline` | `#6F7976` | Borders, dividers that must be visible |
| `outlineVariant` | `#BFC9C5` | Faint dividers, table grid lines |
| `textPrimary` | `#1A1C1B` | Body/heading text (alias of `onSurface`) |
| `textSecondary` | `#5B615E` | Secondary/caption text, timestamps, helper text |
| `inverseSurface` | `#2E312F` | Snackbar background (light theme) |
| `inverseOnSurface` | `#F1F2ED` | Snackbar text (light theme) |
| `scrim` | `#000000` @ 40% | Modal/bottom-sheet backdrop |

### 2.5 Core theme tokens — Dark

| Token | Hex | Role |
|---|---|---|
| `primary` | `#7FD9C4` | Primary buttons, active nav item |
| `onPrimary` | `#00382E` | Text/icons on `primary` |
| `primaryContainer` | `#0A4B3D` | Selected chip fill |
| `onPrimaryContainer` | `#BFEFE4` | Text/icons on `primaryContainer` |
| `secondary` | `#B2CCC3` | Secondary buttons |
| `onSecondary` | `#1C352F` | Text/icons on `secondary` |
| `secondaryContainer` | `#334B44` | Secondary chip fill |
| `onSecondaryContainer` | `#CDE8E0` | Text/icons on `secondaryContainer` |
| `tertiary` (accent) | `#FFB95C` | Accent highlights |
| `onTertiary` | `#432B00` | Text/icons on `tertiary` |
| `tertiaryContainer` | `#5F3D00` | Accent chip/badge fill |
| `onTertiaryContainer` | `#FFDDAE` | Text/icons on `tertiaryContainer` |
| `background` | `#0F1413` | App background |
| `onBackground` | `#E1E3DE` | Default text/icons on background |
| `surface` | `#0F1413` | Cards, sheets, app bars |
| `onSurface` | `#E1E3DE` | Default text/icons on surface |
| `surfaceVariant` | `#3F4946` | Input fields, table row stripe |
| `onSurfaceVariant` | `#BFC9C5` | Text/icons on `surfaceVariant` |
| `outline` | `#899490` | Borders, dividers |
| `outlineVariant` | `#3F4946` | Faint dividers, table grid lines |
| `textPrimary` | `#E1E3DE` | Body/heading text |
| `textSecondary` | `#AAACA8` | Secondary/caption text |
| `inverseSurface` | `#E3E4DF` | Snackbar background (dark theme) |
| `inverseOnSurface` | `#2E312F` | Snackbar text (dark theme) |
| `scrim` | `#000000` @ 60% | Modal/bottom-sheet backdrop |

> Elevated surfaces in dark theme do **not** use drop shadows for depth (shadows barely read on dark backgrounds) — they use a subtle **surface tint overlay**: each elevation level mixes a small percentage of `primary` into `surface` (see §4.3). This is why dark-theme surfaces get very slightly "greener" the higher their elevation, instead of darker.

### 2.6 Semantic colours (success / warning / danger / info)

| Token | Light | Light on-colour | Dark | Dark on-colour | Meaning |
|---|---|---|---|---|---|
| `success` | `#2F7A42` | `#FFFFFF` | `#8FD99F` | `#0A3818` | Settled bill, stock healthy, sync complete, check-in accepted |
| `successContainer` | `#CFEFD6` | `#0D3818` | `#1C4D2A` | `#CFEFD6` | Soft success chip/banner fill |
| `warning` | `#8A5A00` | `#FFFFFF` | `#FFBB5E` | `#452D00` | Low stock, udhaar approaching limit, approaching geofence edge |
| `warningContainer` | `#FFE1A3` | `#3A2500` | `#5F3E00` | `#FFDFB0` | Soft warning chip/banner fill |
| `danger` | `#B3261E` | `#FFFFFF` | `#FFB4AB` | `#690005` | Error, void, over credit limit, out of geofence (blocked), sync failed |
| `dangerContainer` | `#F9DEDC` | `#410E0B` | `#93000A` | `#FFDAD6` | Soft danger chip/banner fill |
| `info` | `#0B5FA3` | `#FFFFFF` | `#9FC9FF` | `#00325A` | Informational banners, "syncing", first-run hints |
| `infoContainer` | `#D3E4FF` | `#001C38` | `#00497D` | `#D3E4FF` | Soft info chip/banner fill |

### 2.7 Payment-method colours

Distinct from semantic colours so "Cash settled successfully" (green `success` banner) is never visually confused with "this line is a Cash payment" (olive `cash` chip). Always rendered with the method's icon (₹ note, UPI arrows, card) — never colour alone (`POS-05`).

| Token | Light | Light on-colour | Dark | Dark on-colour | Used for |
|---|---|---|---|---|---|
| `cash` | `#4C7A2A` | `#FFFFFF` | `#B1D18A` | `#243500` | Cash payment chip/tab, cash reconciliation report |
| `cashContainer` | `#DCEBC3` | `#1C2E0C` | `#344D11` | `#DCEBC3` | Cash soft fill |
| `upi` | `#5B4FC9` | `#FFFFFF` | `#C9BFFF` | `#2E1F78` | UPI payment chip/tab, UPI QR panel |
| `upiContainer` | `#E4E0FF` | `#1C1250` | `#4234A0` | `#E4E0FF` | UPI soft fill |
| `card` | `#0B6E8F` | `#FFFFFF` | `#8ED4F0` | `#003647` | Card payment chip/tab |
| `cardContainer` | `#D2EEF7` | `#00323F` | `#004E64` | `#D2EEF7` | Card soft fill |

### 2.8 Attendance status colours

Rendered as soft container + dark/light text pills (not solid high-contrast badges) because up to six can appear in one monthly grid cell row — a wall of saturated colour would be harder to scan, not easier. Half-day and Late intentionally use *different* hues (amber vs. burnt-orange) even though both are "partial" states, so colour-blind users relying on the accompanying label still get a distinct shape/position cue in the legend (`ATT-05`, `NFR-A11Y-04`).

| Status | Light container | Light text | Dark container | Dark text |
|---|---|---|---|---|
| Present | `#CFEFD6` | `#0D3818` | `#1C4D2A` | `#CFEFD6` |
| Absent | `#F9DEDC` | `#410E0B` | `#93000A` | `#FFDAD6` |
| Half-day | `#FFE1A3` | `#3A2500` | `#5F3E00` | `#FFDFB0` |
| Late | `#FFDDC2` | `#4A1E00` | `#5A2600` | `#FFDBC2` |
| On leave | `#E4E0FF` | `#1C1250` | `#4234A0` | `#E4E0FF` |
| Holiday / store closed | `#DEE5E1` | `#3F4946` | `#3F4946` | `#BFC9C5` |

### 2.9 Sync status colours

Maps directly to the five states produced by `core/sync/sync_status_provider.dart` (`ARCHITECTURE.md` §6.6) and rendered by `shared/widgets/sync_status_badge.dart` — always icon + short label + colour (`SYNC-03`, `NFR-A11Y-04`).

| State | Icon | Light | Dark | Label (EN) | Label (HI) |
|---|---|---|---|---|---|
| Synced | check-circle | `success` / `successContainer` | `success` / `successContainer` | "Synced" | "सिंक हो गया" |
| Syncing | rotating arrows | `info` / `infoContainer` | `info` / `infoContainer` | "Syncing…" | "सिंक हो रहा है…" |
| Pending (n) | clock | `tertiary` / `tertiaryContainer` | `tertiary` / `tertiaryContainer` | "Pending (n)" | "लंबित (n)" |
| Error | alert-triangle | `danger` / `dangerContainer` | `danger` / `dangerContainer` | "Sync error" | "सिंक में त्रुटि" |
| Offline | cloud-off | `onSurfaceVariant` / `surfaceVariant` | `onSurfaceVariant` / `surfaceVariant` | "Offline" | "ऑफ़लाइन" |

---

## 3. Typography

### 3.1 Font families

| Role | Family | Fallback | Notes |
|---|---|---|---|
| Latin UI text | **Inter** | — | Default; excellent at small sizes and in tabular-figure variants needed for POS/report numerals. |
| Latin display/brand moments | **Poppins** (optional, display-weight only) | Inter | May be used for the sign-in screen wordmark and empty-state headlines only — never for body text or numerals, to avoid two "voices" competing on data-dense screens. |
| Hindi (Devanagari) | **Noto Sans Devanagari** | — | Configured as a `fontFamilyFallback` on the Inter text theme (`ARCHITECTURE.md` §12) so a string mixing Latin and Devanagari (e.g. "₹1,250 बकाया") renders both scripts correctly from a single `Text` widget, with matched weights (400/500/600/700 both families support) so neither script looks visually heavier. |

### 3.2 Type scale

Line-heights are expressed as a multiplier of font size. All sizes in `sp`/`dp` (logical pixels).

| Style | Size | Line height | Weight | Example use |
|---|---|---|---|---|
| Display | 32 | 1.25 (40) | 600 | Onboarding headline, empty-state hero text |
| Headline | 24 | 1.3 (31) | 600 | Screen titles ("Point of Sale", "Attendance — December") |
| Title Large | 20 | 1.3 (26) | 600 | Dialog titles, card section headers |
| Title | 17 | 1.35 (23) | 600 | List section headers, KPI card title |
| Body Large | 16 | 1.5 (24) | 400 | Primary reading text, form field values |
| Body | 14 | 1.45 (20) | 400 | Default body text, table cell text |
| Label Large | 14 | 1.3 (18) | 600 | Button text, tab labels |
| Label | 12 | 1.3 (16) | 600 | Chip text, status pill text, nav bar labels |
| Caption | 11 | 1.3 (14) | 500 | Timestamps, helper text, bill item SKU line |
| Numeric / Tabular (large) | 24 | 1.2 (29) | 600, tabular | Bill grand total, KPI card stat value |
| Numeric / Tabular (body) | 14–16 | 1.3 | 500–600, tabular | Line-item prices, stock counts, report table figures |

### 3.3 Hindi rendering notes

- Devanagari ascenders/descenders (matras, conjuncts) run visually taller than Latin at the same nominal size; line-heights above are generous (≥ 1.25×) specifically to avoid clipping in Hindi, verified in both languages before a component ships (§1, principle 6).
- Buttons and chips size to content with a minimum width, not a fixed width, so a longer Hindi label ("भुगतान सफल रहा" vs. "Payment successful") never truncates; where space is truly fixed (nav bar labels, status pills) Hindi strings are kept short by design in `app_hi.arb`, not by shrinking the font.

### 3.4 Numeric / tabular figures

All money, quantity, percentage, and date-number text (bill totals, cart line prices, KPI cards, report tables, the monthly attendance grid's day numbers) uses **tabular (fixed-width) lining figures** — Inter's `tnum` OpenType feature — so digit columns align vertically and a changing total doesn't visually "jump" as digits change width. Rule: any `Text` widget bound to a `num`/currency value uses the `AppTypography.numeric*` styles, never a generic body style, even when it displays only a single digit (e.g. a cart quantity stepper).

---

## 4. Spacing, radius, elevation, iconography, motion

### 4.1 Spacing scale (4 pt base)

| Token | Value | Typical use |
|---|---|---|
| `space-1` | 4 | Icon-to-label gap inside a chip |
| `space-2` | 8 | Compact stack gap, chip internal padding |
| `space-3` | 12 | Form field internal padding, list item inner gap |
| `space-4` | 16 | Default screen margin (mobile), card padding |
| `space-5` | 20 | Section gap inside a card |
| `space-6` | 24 | Default screen margin (desktop content column), gap between cards |
| `space-8` | 32 | Gap between major page sections |
| `space-10` | 40 | Gap above a page headline |
| `space-12` | 48 | Desktop sidebar internal top padding |
| `space-16` | 64 | Large empty-state vertical rhythm |

### 4.2 Radius

| Token | Value | Use |
|---|---|---|
| `radius-sm` | 4 | Input fields, table cells (when rounded) |
| `radius-md` | 8 | Buttons, cards, dialogs |
| `radius-lg` | 12 | Bottom sheets (top corners), KPI cards |
| `radius-xl` | 16 | Large hero cards (onboarding) |
| `radius-full` | 999 | Chips, pills, status badges, FAB |

### 4.3 Elevation

| Level | Light (shadow) | Dark (surface tint over `surface`) | Use |
|---|---|---|---|
| 0 | none | none (0% primary tint) | Background, flat list rows |
| 1 | `0 1px 2px rgba(0,0,0,0.08)` | +5% primary tint | Resting card, table |
| 2 | `0 2px 6px rgba(0,0,0,0.10)` | +8% primary tint | App bar, raised card, KPI card |
| 3 | `0 4px 10px rgba(0,0,0,0.12)` | +11% primary tint | Dialog, bottom sheet, menu |
| 4 | `0 8px 16px rgba(0,0,0,0.14)` | +14% primary tint | FAB (pressed/hover), snackbar |
| 5 | `0 12px 24px rgba(0,0,0,0.16)` | +16% primary tint | Full-screen modal overlay content |

### 4.4 Iconography

- 24×24 dp grid, **rounded-stroke outline** style at rest, switching to the **filled** variant for the selected/active state (selected nav item, active filter) — never relying on colour change alone to show selection (`NFR-A11Y-04`).
- Stroke weight 1.5–2 dp, consistent across the set; no mixing of icon styles from different sources on the same screen.
- Status-bearing icons (sync, attendance, stock) always travel with their colour token from §2.6–2.9, never recoloured ad hoc per screen.

### 4.5 Motion

| Token | Duration | Easing | Use |
|---|---|---|---|
| `motion-instant` | 0 ms | — | Barcode scan → line item appears (no animation on the hot path, per `NFR-PERF-01`) |
| `motion-short` | 120 ms | standard (`0.2, 0, 0, 1`) | Chip select, button press feedback, checkbox toggle |
| `motion-medium` | 220 ms | standard | Sheet/dialog open-close, tab switch, expand/collapse row |
| `motion-long` | 320 ms | emphasized (`0.3, 0, 0.1, 1`) | Screen transition, onboarding step |

- The POS cart list, barcode-add, and payment confirmation are explicitly exempted from entrance animation — speed beats polish on that one screen (principle 1).
- Respects the OS "reduce motion" accessibility setting where the platform exposes it: medium/long transitions degrade to a simple cross-fade at `motion-short` duration.

---

## 5. Components

### 5.1 Buttons

| Variant | Fill | Text | Use |
|---|---|---|---|
| Primary (filled) | `primary` | `onPrimary` | Settle bill, Save product, Confirm check-in |
| Secondary (tonal) | `primaryContainer` | `onPrimaryContainer` | Hold bill, secondary confirm in a dialog |
| Outlined | transparent, `outline` border | `primary` | Cancel, Add another item |
| Text | transparent | `primary` | Low-emphasis inline actions ("View all", "Edit") |
| Danger (filled) | `danger` | `onDanger` | Void bill, Delete product, Write off udhaar |
| Icon button | transparent / `surfaceVariant` on hover-press | `onSurface` | App bar actions, cart line remove |

All buttons: 48 dp min height on mobile touch targets (exceeds the 44×44 dp floor in `NFR-A11Y-01`), 40 dp min height acceptable on desktop where mouse precision is assumed but keyboard/Tab focus ring is always visible at 2 dp `primary`-coloured outline.

### 5.2 Inputs & barcode search field

Standard text field: `surfaceVariant` fill, `radius-sm`, label floats above on focus, helper/error text in `textSecondary`/`danger` below.

**Barcode search field** (the single most-used input in the app — POS, label printing, stock-take):

```
┌──────────────────────────────────────────────────┐
│ 🔍  Scan or search product / barcode          [📷]│
└──────────────────────────────────────────────────┘
```

- Leading search icon always present; trailing camera icon opens `mobile_scanner` on Android (hidden on Windows, where a HID scanner or typed barcode both land in the same field — `ARCHITECTURE.md` §8.4).
- Auto-focused on screen entry on POS (no tap required to start scanning).
- A HID scan burst (fast keystrokes + terminator) bypasses the debounce and commits immediately; manual typing debounces at 180 ms before searching, so a cashier typing a product name doesn't trigger a search per keystroke.
- On exact barcode match for a single-variant SKU: field clears and the item is added with zero extra taps. On a style-level barcode or ambiguous text match: opens the variant picker (§5.3) or a results list.

### 5.3 Variant chips & size × colour matrix

**Variant chip** — rounded-full, `surfaceVariant` fill / `primaryContainer` fill when selected:

```
( M )  ( L )  ( XL )      ( Red )  ( Navy )  ( Black )
```

**Size × colour matrix** (product detail, `INV-03`) — rows = size, columns = colour, cell = on-hand stock count, colour-coded by stock health using `successContainer`/`warningContainer`/`dangerContainer` tints (healthy / low / out):

```
                Red     Navy    Black
        S        12       4       0
        M        18      11       2
        L         9       6       5
       XL         3       0       8
```

- Tapping a populated cell adds that exact variant to the active bill/label job; an out-of-stock cell (`0`, `dangerContainer` tint) is tappable but shows a confirmation that it will take stock negative (`POS-12`) rather than being hard-disabled, consistent with the configurable "warn, don't block" default.
- A third variant axis (Age, for kidswear) renders as a filter/tab strip above the matrix ("All ages / 2–3Y / 4–5Y / 6–7Y") rather than a third grid dimension, keeping the matrix itself always 2-D and scannable at a glance.

### 5.4 Product card / row

- **Mobile (card, grid or list toggle):** thumbnail (or initials placeholder), product name (Title style), price range if multiple variants (numeric tabular), stock chip (`successContainer`/`warningContainer`/`dangerContainer`), category label (`textSecondary`, Caption).
- **Desktop (table row):** thumbnail thumbnail (32dp), name, category, brand, variant count, total stock, price range, low-stock flag icon — columns sortable, row hover uses `surfaceVariant`.

### 5.5 Cart line item (POS)

```
┌────────────────────────────────────────────────────┐
│ Men's Casual Shirt — M / Navy                       │
│ ₹799.00 × 2                      [-] 2 [+]   ₹1,598 │
│ GST 5% incl.                          [Discount] [🗑]│
└────────────────────────────────────────────────────┘
```

- Name + variant chips on line 1; stepper and tabular-numeral line total on line 2; GST slab note + per-line discount entry + remove icon on line 3.
- Swipe-to-remove on mobile; remove icon always visible on desktop (no hover-only affordance, since touch-screen Windows counters exist too).

### 5.6 Bill summary panel

```
┌ Bill Summary ───────────────────────────┐
│ Subtotal                      ₹2,450.00 │
│ Discount (BILL10)              -₹245.00 │
│ GST (5% / 12% / 18% — breakdown ⌄)       │
│                                 ₹178.50 │
│ ───────────────────────────────────────  │
│ Total                        ₹2,383.50 │
│ Customer: Rahul Mehta (98xxxxxx21)       │
└───────────────────────────────────────────┘
```

Always right-aligned tabular numerals; GST breakdown collapses by default (tap to expand per-slab lines) to keep the summary short during a fast sale.

### 5.7 Payment method selector

Segmented control using the payment-method colours (§2.7), each segment carrying its icon:

```
[ 💵 Cash ]  [ 📱 UPI ]  [ 💳 Card ]      Split payment ⌄
```

Selecting a method opens an amount field pre-filled with the remaining due; "Split payment" expands all three fields simultaneously and validates the sum equals the bill total before enabling Settle (`POS-05`).

### 5.8 Discount chips

Quick-apply chips for common configured discounts, `secondaryContainer` fill, plus a trailing "Custom %" / "Custom ₹" chip that opens a numeric entry:

```
( 5% )  ( 10% )  ( ₹50 off )  ( Custom… )
```

### 5.9 Sync status badge

Pill-shaped, fixed in the app bar on every screen that shows shared data (`SYNC-03`):

```
[ ⟳  Pending (3) ]
```

Tapping it opens a small popover: last synced time, pending item count by type, and a "Force sync now" action (`SYNC-08`).

### 5.10 KPI / stat cards (owner dashboard)

```
┌ Today's Sales ───────┐   ┌ Cash / UPI split ─────┐   ┌ Low stock ───────────┐
│ ₹48,250               │   │ ██████░░░░ 62 / 38%  │   │  ⚠  14 items          │
│ ▲ 12% vs. yesterday   │   │ Cash ₹29,915 · UPI ₹18,335│  View list →          │
└────────────────────────┘   └────────────────────────┘   └───────────────────────┘
```

- `radius-lg`, elevation 2, numeric value in Numeric/Tabular (large) style, trend arrow coloured `success`/`danger` + an up/down icon (never arrow-colour alone).
- Grid of 2 columns on mobile, 3–4 on desktop (§6).

### 5.11 Tables (desktop) vs. cards (mobile)

- **Desktop:** dense data (bill history, products, stock movements, payroll runs, staff list) renders as a sortable, filterable table — sticky header row, `outlineVariant` row dividers, right-aligned numeric columns in tabular figures, row click opens detail.
- **Mobile:** the same data renders as a scrollable list of cards, each card surfacing the 2–3 fields that matter most at a glance (e.g. bill history card: bill number, total, payment method icon, time) with a tap target for the full detail — never a horizontally-scrolling table squeezed onto a phone.

### 5.12 Attendance calendar / grid

**Desktop (monthly grid, `ATT-05`):** staff as rows, days 1–31 as columns, each cell a 24×24 status-coloured square (§2.8) with a letter glyph (P/A/H/L/O) inside — colour + letter together, never colour alone.

```
Staff        1  2  3  4  5  6  7  8  9 10 11 12 …
Priya S.     P  P  P  H  A  P  P  O  P  P  L  P
Amit K.      P  P  L  L  P  P  P  O  P  P  P  P
```

**Mobile:** one staff member at a time (switcher at top), days render as a 7-column week grid (calendar-style), tap a day to see check-in/out time, selfie thumbnail (role-gated, `NFR-PRIV-01`), and GPS-validity icon; correction entry is a bottom sheet with a mandatory reason field (`ATT-05`).

### 5.13 Status pills

Generic small pill combining an icon + Label-style text + the relevant container colour from §2.6–2.9 — the single visual pattern reused for stock health, bill status (Draft/Held/Settled/Voided), return status, and payroll run status, so the eye learns one shape for "status" everywhere in the app.

### 5.14 Empty states

Centered icon (outline style, `onSurfaceVariant`), Title-style headline, one line of Body helper text, and — where actionable — a single primary button. Never just a bare "No data" string. Example (held bills, none yet): icon of a parked cart, "No held bills", "Bills you hold during a sale will appear here.", no button.

### 5.15 Dialogs

`radius-md`, elevation 3, max width 480dp on desktop (centered), full-width bottom-anchored on mobile where the content is short, or promoted to a full-screen route where the content is a form (e.g. add/edit product) rather than a cramped dialog.

### 5.16 Snackbars

`inverseSurface`/`inverseOnSurface`, bottom-anchored, max 2 lines, optional single text action ("Undo"), auto-dismiss 4s (8s if it contains an action), never stacks more than one at a time (queued).

### 5.17 Bottom sheets

`radius-lg` top corners only, drag handle, used for: variant picker on mobile, attendance correction entry, filter panels, and the payment method selector when space is tight on small phones. Desktop equivalents use a side panel or dialog instead of a sheet (sheets are a mobile-gesture pattern).

---

## 6. Layout system

### 6.1 Breakpoints (matches `ARCHITECTURE.md` §4.2)

| Breakpoint | Width | Navigation chrome | Typical device |
|---|---|---|---|
| Compact | < 600 dp | Bottom `NavigationBar`, single-column content | Phone |
| Medium | 600–1024 dp | `NavigationRail` (icons only) | Tablet, narrow Windows window |
| Expanded | > 1024 dp | `NavigationRail` (extended, with labels) + persistent secondary pane where useful | Desktop billing counter |

### 6.2 Dashboard-first home

The app's landing screen after sign-in/store-switch is always the **Home dashboard** (owner-level KPIs for Owner/Manager/Accountant, a simplified "today" view — own attendance status, own commission running total — for Cashier/Sales Staff), not the POS screen, so every role lands somewhere relevant to them before choosing to go bill. A persistent "New bill" action is always one tap away from the dashboard regardless of role.

### 6.3 Mobile vs. desktop navigation

```
Mobile (compact)                     Desktop (expanded)
┌─────────────────────┐              ┌───┬───────────────────────────────┐
│      content          │              │ ▣ │                               │
│                       │              │ H │        content                │
│                       │              │ O │   (table / multi-pane)        │
│                       │              │ M │                               │
│                       │              │ E │                               │
├─────────────────────┤              │ … │                               │
│ 🏠  🛒  👥  📊  ⋯    │              └───┴───────────────────────────────┘
└─────────────────────┘              extended rail, icon + label, always visible
  bottom nav, 5 destinations
```

- Bottom nav shows at most 5 destinations (role-filtered, per `ARCHITECTURE.md` §4.2); anything else lives behind a "More" destination.
- Desktop rail shows all role-permitted top-level destinations with labels since there's no 5-item ceiling; a secondary pane appears only where it earns its space (POS cart beside product grid, bill detail beside bill list on wide screens).

---

## 7. Screens

For each screen: purpose, and layout notes for mobile (compact) and desktop (expanded). Role gating follows the matrix in `PRD.md` §2.2; a screen a role cannot reach is never shown and then blocked — its nav entry simply doesn't exist for that role (`ARCHITECTURE.md` §4.2).

| Screen | Mobile layout | Desktop layout |
|---|---|---|
| **Sign in** (`AUTH-01`) | Single column, phone/OTP primary, "use email instead" text link below | Centered card (max 420dp) on a `primaryContainer`-tinted background panel; same field order |
| **Onboarding / org setup** (`AUTH-02`) | Linear step wizard (org name → first store → GSTIN/address) with progress dots | Same steps, wider card, side illustration panel (brand colour, no competitor imagery) |
| **Home dashboard** (`RPT-03`) | Vertical stack: sync badge → KPI cards (2-col grid) → low-stock list → attendance summary | 3–4 col KPI grid at top, two-pane below: trends/report shortcuts (left, wider), alerts feed (right) |
| **POS billing** (`POS-01`…`POS-15`) | Full-screen cart; barcode field pinned at top; "Browse products" opens search/grid as a sheet; bill summary + Settle button pinned at bottom | Persistent 2-pane: product search/grid (left, ~60%), cart + bill summary + payment (right, ~40%, scroll-independent) |
| **Variant picker** (`POS-02`) | Bottom sheet: chips for size/colour, stock count per combo, Add button | Popover anchored to the clicked product, same chip layout, slightly wider |
| **Held bills** (`POS-06`) | List of cards: customer/time/item count/total, tap to recall | Table: columns for held time, customer, items, total; row click recalls into the POS right pane |
| **Bill history / detail** (`POS-08`, `POS-13`) | List → tap opens full-screen detail (items, payments, print/share actions) | Table (list) + detail as a side panel or dialog; print/share actions as a toolbar |
| **Products list** (`INV-07`) | Card list/grid toggle, search + filter chips pinned at top | Sortable table with filter sidebar on the left |
| **Product detail with matrix** (`INV-03`) | Scroll: image → name/category → size×colour matrix → price/GST defaults → stock movement history | Two columns: image + core fields (left), matrix + movement history (right) |
| **Add / edit product** (`INV-01`, `INV-02`) | Multi-section scrolling form; variant axis builder (Size/Colour/Age toggles) generates the matrix live | Same form in a wider single column (not multi-column — long forms stay linear for scanability) with a sticky Save bar |
| **Stock report / movements** (`INV-04`, `RPT-05`) | Filter sheet (date range, movement type) + card list of movements | Filter sidebar + dense table, exportable toolbar (CSV/PDF — `RPT-07`) |
| **CSV import** (`INV-05`) | Step wizard: pick file → map columns → validation report (errors per row, scrollable) → confirm | Same steps, validation report as a wide table instead of stacked cards |
| **Label printing wizard** (`LABEL-01`…`LABEL-04`) | Steps: select product/variants → set copy counts (defaults to stock count) → choose printer → print | Single screen, 3-pane: SKU picker (left), copy-count table (center), printer/preview (right) |
| **Customers list** (`CUST-01`) | Search + card list (name, phone, udhaar balance pill) | Table with sortable udhaar-balance column, balance pill colour-coded (`warningContainer` near limit, `dangerContainer` over) |
| **Customer profile + udhaar ledger** (`CUST-02`…`CUST-07`) | Tabs: Profile / Ledger / History; ledger as a running-balance list with entry type icons | Two-pane: profile + actions (left), ledger/history tabs (right, wider) |
| **Returns / exchange** (`RET-01`…`RET-06`) | Step flow: find original bill → select items/qty → choose refund/exchange method → confirm | Same steps, original bill line items and new exchange selection shown side by side |
| **Attendance check-in** (`ATT-01`…`ATT-03`) | Full-screen camera viewfinder, GPS status chip (in/out of geofence) overlaid, large capture button | Same flow (desktop webcam where available); otherwise this screen is primarily an Android flow given GPS/selfie hardware assumptions |
| **Monthly attendance** (`ATT-05`) | Staff switcher + week-grid calendar (§5.12) | Full staff × day grid table (§5.12), horizontal scroll for the month, sticky staff-name column |
| **Staff list / detail** (`AUTH-04`, `PAY-01`) | Card list → detail tabs: Profile / Attendance / Payroll / Commission | Table (list) + detail as a side panel with the same tabs |
| **Payroll** (`PAY-02`…`PAY-05`) | Per-staff card list for the selected month, tap to see/adjust breakdown, finalize action pinned at bottom | Table: one row per staff with salary/commission/deductions/net columns editable inline before finalizing |
| **Reports** (`RPT-01`…`RPT-07`) | Report picker list → full-screen report with date-range chips at top, chart/summary, export action | Sidebar of report types (left) + report canvas (right) with chart + underlying table beneath it |
| **Settings** (`SET-01`…`SET-09`) | Grouped list (Store profile, Roles & limits, Printers, Language, Theme, Attendance, Tax/GST, Backup, Notifications), tap into each | Two-pane: settings category nav (left rail), selected category's form (right) |
| **Conflict center** (`SYNC-05`) | List of conflicts (table, row, who/when) → tap opens a stacked diff (local vs. server values) with keep-mine/keep-theirs/merge actions | Table of conflicts (left) + side-by-side diff panel (right) so multiple conflicts can be triaged quickly |

**Conflict center diff panel (desktop), illustrative:**

```
┌ Conflict: Product "Men's Casual Shirt" — selling price ───────────────┐
│                  Local (this device)        Server (synced)           │
│ Selling price    ₹799.00                    ₹749.00                   │
│ Edited by        Amit K. · 14:02             Sunita R. · 14:05         │
│                                                                          │
│   [ Keep mine ]      [ Keep theirs ]      [ Merge manually → ]         │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 8. Localization notes

- UI language (Hindi/English) is a per-user, per-device setting (`SET-04`, `ARCHITECTURE.md` §12) — switching it never requires a restart beyond a normal app resume, and never affects another signed-in user on a shared Windows counter PC.
- All strings live in `lib/l10n/app_en.arb` / `app_hi.arb`; no feature screen ships with a hardcoded English string, including error messages and WhatsApp share templates (`NFR-L10N-02`).
- Dates render `DD/MM/YYYY`; currency always `₹` with Indian lakh/crore digit grouping (`₹1,25,000`, not `₹125,000`) regardless of UI language (`NFR-L10N-03`) — this is a numeral-formatting rule, not a translation, so it applies even when the rest of the UI is in English.
- Components are designed content-first with flexible widths (§3.3) specifically because Hindi strings run longer; design review for any new component includes a Hindi-string pass before sign-off, not after.

## 9. Accessibility notes

- Minimum touch target 44×44 dp everywhere, 48 dp on POS/attendance check-in specifically since those are used fastest and under the most time pressure (`NFR-A11Y-01`).
- Every status surface (sync badge, stock health, attendance status, geofence validity, payment method) pairs colour with an icon and a text label — confirmed by this document's component specs in §5, never colour alone (`NFR-A11Y-04`).
- Text contrast meets WCAG AA in both themes per the computed ratios in §2.2; any new token must be checked against the same formula before shipping.
- Android system font-scale accessibility setting is respected app-wide except where it would break the POS layout at extreme scale factors (≥ 1.3×), where POS specifically caps scaling on numeral-heavy rows (cart totals, bill summary) to keep the counter screen usable, while still scaling body text elsewhere on that screen (`NFR-A11Y-03`).
- All interactive elements expose a semantic label for screen readers (TalkBack) even where the visual label is an icon only (e.g. remove-line-item icon reads as "Remove [product name] from cart", not "button").
- Focus order on desktop (keyboard/Tab navigation) follows visual reading order, and the POS keyboard shortcuts (`ARCHITECTURE.md` §10) are documented in-app via a `?` shortcut-help overlay so they're discoverable, not just known to power users.

---

## 10. Implementation notes

- Tokens in §2 map 1:1 to `ColorScheme` fields consumed by `app/theme/app_colors.dart` and `app_theme.dart`; payment/attendance/sync colours that have no `ColorScheme` equivalent are exposed via a small `AppExtraColors` `ThemeExtension` so they still theme-switch automatically with light/dark (`ARCHITECTURE.md` §3).
- The type scale in §3.2 maps to a custom `AppTypography` `TextTheme` extension (not Flutter's default `TextTheme` names) so "Numeric/Tabular" styles are first-class and can't be accidentally used as generic body text.
- Components in §5 are implemented once under `shared/widgets/` (e.g. `sync_status_badge.dart`, `variant_chip.dart`, `size_colour_matrix.dart`, `adaptive_scaffold.dart` already named in `ARCHITECTURE.md` §3) and consumed by every feature — no feature re-implements its own cart line item or status pill.

---

## 11. Open questions

1. Should the size × colour matrix support a dense/compact density toggle for shops with very large colour counts (20+), or is horizontal scroll within the matrix sufficient (`INV-03`)?
2. For the attendance monthly grid on narrow Windows windows (just above 600dp), does the staff × day table degrade to the mobile week-grid pattern, or does it stay a horizontally-scrolling table — needs a usability check once the medium breakpoint's real estate is prototyped.
3. Does the accent amber need a second, cooler "promotions" tint distinct from the "pending sync" use of the same `tertiary` token, to avoid a discount banner and a sync nudge looking too similar when both appear on the dashboard at once?
