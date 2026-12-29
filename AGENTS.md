# ATL ERP — Engineering & Backend Architecture README

> **Handoff Guide for Antigravity**
> This repository contains the complete, verified UI/UX prototype for **ATL ERP**—a multi-vertical operational and financial ERP for brick manufacturing, construction projects, transport fleet settlements, and dealer/affiliate wholesale operations across **Desktop** and **Mobile PWA**.

---

## Locked Tech Stack

- **Framework:** Next.js (App Router) + TypeScript
    
- **PWA Support:** Web App Manifest + Service Worker (installable on desktop & mobile, fast repeat loads, offline-ready app shell)
    
- **UI & Styling:** `shadcn/ui` (collapsible left sidebar for desktop + bottom nav for mobile field users)
    
- **Charts:** Apache ECharts (`echarts` + `echarts-for-react`, wrapped in a `ResizeObserver` base component)
    
- **Database & ORM:** Turso (libSQL) + Drizzle ORM (single database with indexes on filter/date/foreign-key columns)
    
- **Auth & RBAC:** Better Auth (Drizzle SQLite adapter, self-hosted in Turso)
    
- **Backups / Files:** Backblaze B2 (S3-compatible API for CSV/XLSX/PDF exports before clearing raw rows)
    
- **Exports:** CSV, Excel (`.xlsx` with calculated totals), and final Project PDF reports
    
- **Hosting:** Cloudflare Workers via OpenNext (`@opennextjs/cloudflare`)
    

## 1. System Overview & Verticals

ATL ERP unifies four operational verticals under a single Super Admin P&L ledger, with strict **Role-Based Access Control (RBAC)** and **scoped external/field portals**:

1. **Manufacturing** — Brick production tokens, brick deliveries, day-wage labour attendance & settlements, and monthly close. *(Note: Production is tracked by press/yard/batch—no kiln units.)*
2. **Construction** — Active project sites, mason floor-work tokens, approval queues, and client billing/progress tracking.
3. **Transport** — Tipper Truck, Tractor, and JCB driver tokens, load-count tracking (slurry & material), dual-pay (shift + load/truck) calculation, and driver settlements.
4. **Dealers & Affiliates** — Wholesale brick orders, tiered rate slabs, and 5% affiliate referral commission tracking & payouts.
5. **System & Governance** — Profiles & Access (RBAC), Site & Yard Settings, System Rate Settings, Month-Close & Backblaze B2 immutable snapshots, and Close History.

---

## 2. Frontend & Design System Structure

| Path | Contents | Notes |
| :--- | :--- | :--- |
| `DESIGN.md` | Design tokens, typography, color roles, layout rules | Light-mode Corporate/Modern ERP (`#F7F8FC` ground, `#FFFFFF` cards, `#003BC3` / `#2454E8` primary, `#14161D` active ink) |
| `tailwind.config.js` | Shared Tailwind CSS theme config | Referenced by all screens and modals |
| `components/` | Reusable HTML sticker sheets (`badge`, `button`, `card`, `table`, `tabs`) | Canonical UI primitives |
| `screens/*-desktop/` | **19 Desktop screens** (`1280px`+) | 13 Admin/Operations + 6 Scoped Role Portals |
| `screens/*-mobile/` | **19 Mobile PWA screens** (`390px`) | 1:1 mobile counterparts for every desktop screen |
| `html/` | **10 Modal Pop-ups** (`540px` max width) | Entry, detail, approval, settlement, and month-close confirmation modals |

---

## 3. Core Business Rules & Pay Calculations

Implement these exact rules in backend validation, rate-card tables, and settlement calculators:

### 3.1 Driver Dual-Pay Rules (No Distance / No Tonnage)
- **Never bill or calculate driver pay by km/distance or tonnage** (including Granite Factory slurry loads).
- All driver earnings are strictly **Shift Wage + Load/Truck Count**:

| Driver / Vehicle Type | Full-Day Shift | Half-Day Shift | Per-Load / Per-Truck Rate |
| :--- | :---: | :---: | :--- |
| **Tipper Truck (`TIPPER`)** | `₹600` | `₹350` | `₹250` per load |
| **Tractor (`TRACTOR`)** | `₹600` | `₹350` | `₹150` per load |
| **JCB Operator (`JCB`)** | `₹1,200` | `₹600` | `₹500` per truck loaded |

- **Formula**:
  `driver_payout = shift_rate(vehicle_type, shift_type) + (load_or_truck_count * load_rate(vehicle_type))`
- **Granite Factory Slurry**: Tracked purely by **number of loads** (e.g., `6 loads`), never tons.
- **Separate Modals**: Manufacturing/Labour tokens use `TokenEntryPopup.html`; Driver tokens use `DriverTokenPopup.html`.
- **Configurable Rates**: Default rates live in `SystemSettings` (`settings-desktop` / `settings-mobile`) and can be overridden per driver profile in `ProfileEntryPopup.html`.

### 3.2 Manufacturing & Day-Wage Labour
- **Brick Production**: Logged by brick type (e.g., `6 inch Wire-Cut`, `8 inch Solid`), quantity (`pcs`), yard/site, and date. **No kiln terminology anywhere.**
- **Brick Deliveries**: Tracks outgoing brick dispatches from Yard to Site or Dealer.
- **Day-Wage Labours**: Attendance logged as `FULL_DAY`, `HALF_DAY`, or `ABSENT`, with pending/settled wage ledger (`LabourSettlementPopup.html`).

### 3.3 Construction & Floor Approvals
- Masons log floor/site work tokens (`MasonPortal`).
- Tokens enter `PENDING_APPROVAL` state until reviewed by Admin/Site Manager (`ConstructionApprovalPopup.html`).
- Approved tokens post to site cost & Client Portal progress/billing (`ClientPortal`).

### 3.4 Dealers & Affiliates
- Wholesale orders specify brick type, quantity (`pcs`, e.g., min 5,000 pcs), and dealer tier rate slab (e.g., Tier A: `₹7.50/pc` for 6" Wire-Cut, `₹8.00/pc` for 8" Solid).
- Affiliate referrals earn **5% commission** on referred order value (`DealerOrderPopup.html`), tracked as `PENDING_PAYOUT` or `SETTLED`.

### 3.5 Month-Close & Backblaze B2 Snapshots
- **Pre-close check**: Verify pending approvals/unsettled tokens before locking a billing month (`MonthCloseConfirmPopup.html`).
- **Snapshot**: Serialize monthly P&L, token summaries, and settlement ledgers to JSON/CSV/PDF bundle, upload to **Backblaze B2**, and store the immutable checksum/URL in `month_closes`.
- **Close History**: Read-only audit trail (`CloseHistoryDesktop.html`) of all closed months and B2 archive status.

---

## 4. RBAC & Scoped Portal Access Matrix

Every user belongs to a role with strict row-level data isolation:

| Role | Access Scope | Desktop & Mobile Portal |
| :--- | :--- | :--- |
| `SUPER_ADMIN` | Full access to all verticals, P&L, RBAC, Settings, B2 Backups, Month-Close | Admin Shell (`AdminPnlOverview` + all modules) |
| `SITE_MANAGER` | Assigned sites, approvals, token entry | Admin Shell (scoped permissions) |
| `CLIENT` | Read-only own construction sites, stage progress, invoices/payments | `ClientPortalDesktop` / `ClientPortalMobile` |
| `GRANITE_FACTORY` | Own factory slurry load-count logs & B2B billing | `GraniteFactoryPortalDesktop` / `GraniteFactoryPortalMobile` |
| `MASON` | Own floor-work tokens, approval status, wage ledger | `MasonPortalDesktop` / `MasonPortalMobile` |
| `DRIVER` | Own vehicle type (`TIPPER` / `TRACTOR` / `JCB`), shift + load tokens, settlement ledger | `DriverPortalDesktop` / `DriverPortalMobile` |
| `LABOUR` | Own daily attendance, shift wages, settlement history | `LabourPortalDesktop` / `LabourPortalMobile` |
| `DEALER` | Own wholesale brick orders, tier rate slabs, 5% affiliate referral commissions | `DealerPortalDesktop` / `DealerPortalMobile` |

---

## 5. Recommended Database Schema (PostgreSQL)

```sql
-- Core Identity & RBAC
users (id, name, phone, email, password_hash, role, status, created_at)
driver_profiles (user_id PK/FK, vehicle_type ['TIPPER'|'TRACTOR'|'JCB'], vehicle_plate, full_day_rate, half_day_rate, load_rate)
dealer_profiles (user_id PK/FK, company_name, tier_slab, commission_pct DEFAULT 5.00)

-- Master Configuration
sites_yards (id, name, type ['BRICK_YARD'|'CONSTRUCTION_SITE'|'GRANITE_FACTORY'|'CRUSHER_HUB'], address, manager_id, status)
system_settings (key PK, value_json, updated_by, updated_at) -- stores default TT/Tractor/JCB shift & load rates, brick prices

-- Operational Tokens & Orders
manufacturing_tokens (id, date, site_id, brick_type, quantity_pcs, batch_ref, created_by, status)
brick_deliveries (id, date, from_yard_id, to_site_or_dealer, brick_type, quantity_pcs, driver_token_id, status)
labour_tokens (id, date, worker_id, site_id, shift_type ['FULL'|'HALF'], wage_amount, settlement_id, status ['PENDING'|'SETTLED'])
driver_tokens (id, date, driver_id, vehicle_type, route_label, shift_type ['FULL'|'HALF'|'NONE'], shift_amount, load_count, load_rate, total_amount, is_slurry BOOLEAN, settlement_id, status ['PENDING'|'SETTLED'])
construction_tokens (id, date, site_id, mason_id, floor_or_stage, work_summary, amount, approved_by, approved_at, status ['PENDING'|'APPROVED'|'REJECTED'])
dealer_orders (id, order_code, dealer_id, order_type ['WHOLESALE'|'REFERRAL'], brick_type, quantity_pcs, unit_rate, total_amount, commission_amount, status ['DISPATCHED'|'DELIVERED'|'PENDING_PAYOUT'|'SETTLED'], created_at)

-- Financial Settlements & Month-Close
settlements (id, recipient_id, category ['DRIVER'|'LABOUR'|'DEALER'], period_start, period_end, total_amount, payment_mode, reference_no, settled_by, settled_at)
month_closes (id, billing_month UNIQUE, total_revenue, total_expense, net_pnl, b2_bucket, b2_object_key, sha256_checksum, closed_by, closed_at)
```

---

## 6. Core API Endpoints (REST / tRPC)

- **Auth & RBAC**:
  - `POST /api/auth/login` (returns JWT + `role` + `portal_route`)
  - `GET /api/profiles` | `POST /api/profiles` | `PATCH /api/profiles/:id` (includes driver vehicle type & dual-pay overrides)
- **Settings & Sites**:
  - `GET /api/settings` | `PUT /api/settings` (shift rates, load rates, wholesale brick slabs)
  - `GET /api/sites` | `POST /api/sites` | `PATCH /api/sites/:id`
- **Manufacturing & Labour**:
  - `GET /api/manufacturing/tokens` | `POST /api/manufacturing/tokens`
  - `GET /api/manufacturing/deliveries` | `POST /api/manufacturing/deliveries`
  - `GET /api/labour/tokens` | `POST /api/labour/tokens` | `POST /api/labour/settle`
- **Transport & Drivers**:
  - `GET /api/driver-tokens` | `POST /api/driver-tokens` (auto-computes `shift_amount + load_count * load_rate`; rejects km/tonnage)
  - `POST /api/driver-tokens/settle`
- **Construction**:
  - `GET /api/construction/tokens` | `POST /api/construction/tokens` | `POST /api/construction/tokens/:id/approve`
- **Dealers & Affiliates**:
  - `GET /api/dealers/orders` | `POST /api/dealers/orders` | `POST /api/dealers/commissions/settle`
- **P&L, Month-Close & Backblaze B2**:
  - `GET /api/pnl/overview?month=YYYY-MM`
  - `POST /api/month-close/preview` | `POST /api/month-close/execute` (locks month & uploads snapshot to Backblaze B2)
  - `GET /api/month-close/history` | `GET /api/b2-backups`

---

## 7. Screen-to-Route Inventory

### Admin & Operations (Desktop + Mobile PWA)
- **P&L Overview**: `screens/admin-pnl-desktop/AdminPnlOverview.html` | `screens/admin-pnl-mobile/AdminPnlOverviewMobile.html`
- **Manufacturing (4 Sub-views)**:
  - Tokens: `manufacturing-desktop/ManufacturingTokensMonthClose.html` | `manufacturing-mobile/ManufacturingTokensMobile.html`
  - Brick Deliveries: `manufacturing-deliveries-desktop/ManufacturingBrickDeliveries.html` | `manufacturing-deliveries-mobile/ManufacturingBrickDeliveriesMobile.html`
  - Day-Wage Labours: `manufacturing-labour-desktop/ManufacturingDayWageLabour.html` | `manufacturing-labour-mobile/ManufacturingDayWageLabourMobile.html`
  - Month-Close: `manufacturing-month-close-desktop/ManufacturingMonthClose.html` | `manufacturing-month-close-mobile/ManufacturingMonthCloseMobile.html`
- **Construction**: `construction-desktop/ConstructionProjectsApprovals.html` | `construction-mobile/ConstructionApprovalsMobile.html`
- **Transport**: `transport-desktop/TransportLoadsSettlements.html` | `transport-mobile/TransportLoadsMobile.html`
- **Dealers & Affiliates**: `dealers-affiliates-desktop/DealersAffiliatesDesktop.html` | `dealers-affiliates-mobile/DealersAffiliatesMobile.html`
- **Close History**: `close-history-desktop/CloseHistoryDesktop.html` | `close-history-mobile/CloseHistoryMobile.html`
- **B2 Backups**: `b2-backups-desktop/B2BackupsDesktop.html` | `b2-backups-mobile/B2BackupsMobile.html`
- **Profiles & Access (RBAC)**: `profile-management-desktop/ProfileManagementDesktop.html` | `profile-management-mobile/ProfileManagementMobile.html`
- **Site & Yard Settings**: `site-yard-settings-desktop/SiteYardSettingsDesktop.html` | `site-yard-settings-mobile/SiteYardSettingsMobile.html`
- **System Settings**: `settings-desktop/SystemSettingsDesktop.html` | `settings-mobile/SystemSettingsMobile.html`

### Scoped Role Portals (Desktop + Mobile PWA)
- **Client Portal**: `client-portal-desktop/ClientPortalDesktop.html` | `client-portal-mobile/ClientPortalMobile.html`
- **Granite Factory Portal**: `granite-factory-desktop/GraniteFactoryPortalDesktop.html` | `granite-factory-mobile/GraniteFactoryPortalMobile.html`
- **Mason Portal**: `mason-portal-desktop/MasonPortalDesktop.html` | `mason-portal-mobile/MasonPortalMobile.html`
- **Driver Portal**: `driver-portal-desktop/DriverPortalDesktop.html` | `driver-portal-mobile/DriverPortalMobile.html`
- **Labour Portal**: `labour-portal-desktop/LabourPortalDesktop.html` | `labour-portal-mobile/LabourPortalMobile.html`
- **Dealer Portal**: `dealer-portal-desktop/DealerPortalDesktop.html` | `dealer-portal-mobile/DealerPortalMobile.html`

### Pop-up Modals (`html/`)
`TokenEntryPopup.html`, `DriverTokenPopup.html`, `ProfileEntryPopup.html`, `ProfileDetailPopup.html`, `SiteEntryPopup.html`, `DealerOrderPopup.html`, `ConstructionApprovalPopup.html`, `TransportSettlementPopup.html`, `LabourSettlementPopup.html`, `MonthCloseConfirmPopup.html`.
