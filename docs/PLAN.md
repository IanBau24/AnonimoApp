# AnonimoApp — Project Plan

> **Status:** Planning. **No code written yet.** Do not start building until the owner says so.
> **Last updated:** 2026-12-01
>
> **For the next session:** read this whole file, then continue from
> [§14 Open questions](#14-open-questions). Fold the answers into the relevant
> sections, mark questions as resolved in [§15 Decision log](#15-decision-log),
> and keep asking design-changing questions before writing any code.

---

## 1. Goal and scope

A coffee shop management app, hosted on the shop's local network, for:

- **Inventory:** items, units, suppliers, prices with history, stock levels, weekly counts, waste
- **Menu and recipes:** drinks, food and retail items, sizes, modifiers, **sub-recipes** (house-made items), automatic cost and margin
- **Sales:** captured **two ways**: staff log each sale live in the app on their phone, and Square CSV exports are imported later. The two are **reconciled daily** (§8). **Live app entry is primary.** The Square API is added later as an automatic fallback, with CSV upload as the manual fallback.
- **Finance:** a simple ledger for income and expenses with receipt attachments. **Out of scope: payroll, rent and other operating costs.**
- **Documentation:** an extensive reference library for baristas and admin (SOPs, recipes, menus, training materials) in Markdown, with PDF and image uploads
- **Login** with roles and per-user permissions
- **Dashboards** with charts generated from the data

Requirements that cut across everything: **scalable, easy to modify, multi-location ready, English and Spanish.**

## 2. Constraints and environment

| Item | Value |
|---|---|
| Server | Intel **Mac mini 2011**, 8 GB RAM, Ubuntu Server (already installed) |
| CPU caveat | Sandy Bridge: no AVX2 (supports x86-64-v2 only). **Pin Docker image versions** so an update can't break on this CPU. |
| Disk | System drive: a Samsung laptop HDD (HM321I). Backups: an **NVMe drive in a USB enclosure** (the spare HDD is kept as a replacement system drive). The system HDD is as old as the drive it replaces, so add **SMART disk-health monitoring**. Offsite copy planned later. |
| Usage | Shop open **Sundays only** for now (main use). Server and app stay **on all week**; weekdays are light personal use and safe maintenance time. |
| Future | Shop open daily (~7 am–5 pm), always-on app, likely **moved to AWS or Azure**. Design must stay cloud-portable (§12). |
| Network | Shop network only. Use Ethernet, not Wi-Fi (the Broadcom Wi-Fi chip is unreliable on Linux). |
| Users | 1 admin, 6 employees (manager role available) |
| Locations | 1 now, more possible later. **`location_id` on every table where data differs per shop.** |
| POS | Square Free takes payments. Sales are logged live in the app (primary), and Square data arrives via API (fallback, later) or CSV upload (manual fallback), then reconciled (§8). |
| Currency / timezone | USD / Mountain time with daylight saving (`America/Denver`) |
| Network | Shop Wi-Fi is reliable. The app works online; the sale logger can queue entries and resend if needed. |
| Languages | English + Spanish |
| Devices | Employee screens: **phone-first**. Admin/manager screens (dashboards, ledgers, editors, reconciliation): **laptop-first**, still usable on a phone. Staff use **their own phones** on shop Wi-Fi, reaching the app by IP or a local hostname (§12). |

## 3. Stack

| Layer | Choice | Notes |
|---|---|---|
| API | **FastAPI** + **Pydantic v2** | JSON API under `/api/v1`, with OpenAPI docs |
| Database access | **SQLAlchemy 2.0** + **Alembic** | Every schema change goes through a migration |
| Database | **PostgreSQL 16+** | Money as `NUMERIC(12,4)` (never float); text search configured for English and Spanish |
| Frontend | Plain **HTML + vanilla JS (ES modules)**, **Chart.js** | No build step. One `api.js` fetch wrapper. |
| CSS | Pico.css or a small hand-written CSS file | Responsive; mobile-first for employee screens |
| Auth | Server-side sessions in an httpOnly secure cookie, passwords hashed with **argon2**, PIN quick-login | See §7 |
| Reverse proxy | **Caddy** | For now: HTTPS on the server's IP with Caddy's internal certificate; staff accept the browser warning (§12) |
| App server | Uvicorn | |
| Deploy | **Docker Compose** (app, db, caddy), `restart: unless-stopped` | Image versions pinned. The same app image moves to AWS/Azure later. |
| Tests | pytest against a throwaway Postgres container | Priority: costing, unit conversion, Square import |
| Remote access | Tailscale (proposed, Q-B2) | No router ports opened |

**API-first** means the HTML/JS pages call the same JSON endpoints that any future client (tablet app, other integrations) would use.

## 4. Repository layout

```
AnonimoApp/
├── backend/
│   ├── app/
│   │   ├── main.py              # app factory, routers, static files
│   │   ├── core/                # config (env vars), security, db session, deps, permissions
│   │   ├── models/              # SQLAlchemy tables
│   │   ├── schemas/             # Pydantic request/response models
│   │   ├── repositories/        # DB queries only
│   │   ├── services/            # business logic: costing, units, imports, stats, stock
│   │   ├── importers/           # square_csv.py (+ future sources)
│   │   └── api/v1/              # routers: auth, users, inventory, suppliers, recipes,
│   │                            #          menu, sales, finance, docs, stats, admin
│   ├── alembic/
│   ├── tests/
│   └── pyproject.toml
├── frontend/
│   ├── index.html               # login
│   ├── pages/                   # admin (laptop) + employee (mobile) pages
│   ├── js/
│   │   ├── api.js
│   │   ├── i18n.js
│   │   ├── components/          # table, inline editor, modal, chart widget, md viewer
│   │   └── pages/
│   ├── locales/                 # en.json, es.json
│   └── css/
├── deploy/
│   ├── docker-compose.yml
│   ├── Caddyfile
│   └── backup.sh
├── docs/
│   └── PLAN.md                  # this file
├── .env.example
└── README.md
```

**Layering rule:** routers stay thin, business logic goes in `services/`, SQL goes in `repositories/`. Calculations such as costing and unit conversion live in exactly one place.

## 5. Data model

Conventions:
- `id` is a bigint or UUID (decide at build time).
- `created_at`, `updated_at` and `created_by` on all mutable tables.
- Soft delete via an `active` flag for catalog data.
- `*_i18n` columns are JSONB `{"en": "...", "es": "..."}`; if Spanish is missing, English is shown.
- Money is `NUMERIC(12,4)`; quantities are `NUMERIC(14,4)`.

### 5.1 Locations, users, permissions
```
locations                 id, name, timezone, active
users                     id, username, display_name, password_hash (admin/manager),
                          pin_hash (everyone), role, language (en|es),
                          failed_attempts, locked_until, active
user_locations            user_id, location_id
sessions                  token_hash, user_id, device_id, auth_method (password|pin), expires_at
trusted_devices           id, name, location_id, token_hash, approved_by   (not needed now: staff use own phones; kept for a possible counter tablet)
permissions               code  (e.g. cost.view, price.edit, inventory.edit, recipes.edit,
                                 docs.edit, docs.publish, sales.enter, sales.import,
                                 finance.view, finance.edit, users.manage, stats.view)
role_permissions          role, permission_code
user_permission_overrides user_id, permission_code, effect (grant|revoke)
audit_log                 id, user_id, location_id, entity, entity_id, action, before, after, at
```

### 5.2 Units and inventory
```
units                     code, dimension (volume|mass|count), to_base_factor
                          (base units: ml, g, each)
inventory_categories      id, name_i18n (dairy, beans, syrups, packaging, food, retail, ...)
storage_areas             id, location_id, name_i18n, sort_order   (count-sheet walk order)
inventory_items           id, name_i18n, category_id, kind (purchased|prepared),
                          base_unit, count_unit (e.g. "bag"), count_unit_size, active
item_location_settings    item_id, location_id, par_level, storage_area_id
stock_movements           id, location_id, item_id, type (purchase|usage|waste|prep_in|
                          prep_out|count_adjust|reconcile_adjust|reversal), qty_base,
                          unit_cost_at_time, ref_type, ref_id, note, user_id, at
```
- **Current stock = sum of `stock_movements`.** The log is append-only and nothing is overwritten. A cached snapshot table can be added if this becomes slow.
- Counts accept fractional count units ("2.5 bags") or any unit with the same dimension. The app records the difference from expected stock as a `count_adjust` movement.

### 5.3 Suppliers and purchasing
```
suppliers                 id, name, contact, phone, email, notes, active
supplier_items            id, supplier_id, item_id, supplier_sku, pack_size, pack_unit,
                          current_price, preferred
supplier_price_history    supplier_item_id, price, effective_at, changed_by
purchases                 id, location_id, supplier_id, date, invoice_no, total,
                          finance_entry_id, attachment_id
purchase_lines            purchase_id, supplier_item_id, packs, price_per_pack
```
Receiving a purchase creates `purchase` stock movements and can create a matching expense entry.

### 5.4 Recipes (menu recipes and sub-recipes share one model)
```
recipes                   id, kind (menu|prep), name_i18n, yield_qty, yield_unit,
                          produces_item_id (prep only → inventory_items.kind = prepared),
                          shelf_life_hours, storage_notes_i18n, steps_md_i18n,
                          document_id (link to full doc page), active
recipe_lines              recipe_id, item_id, qty, unit, sort_order, note_i18n
prep_logs                 id, location_id, recipe_id, batches, user_id, at
```
- Prepared item cost = sum of ingredient costs ÷ yield. This works **recursively**, and cycles are rejected when a recipe is saved.
- A prep log creates `prep_out` movements for the inputs and a `prep_in` movement for the output.
- Packaging (cups, lids, sleeves) is ordinary recipe lines.
- Barista view: steps, photos, yield, shelf life, storage, linked SOPs.

### 5.5 Menu and modifiers
```
menu_categories           id, name_i18n, sort_order
menu_items                id, type (drink|food|retail), category_id, name_i18n,
                          description_i18n, image_attachment_id, active
menu_variants             id, menu_item_id, name_i18n (size: 12oz/16oz/iced/single),
                          price, recipe_id, external_sku, active
location_prices           variant_id, location_id, price          (future override)
modifier_groups           id, name_i18n, min_select, max_select, required
modifiers                 id, group_id, name_i18n, price_delta, active
modifier_effects          modifier_id, action (add|remove|replace), item_id,
                          replaces_item_id, qty, unit, variant_id (nullable = all sizes)
menu_item_modifier_groups menu_item_id, group_id
```
- Ready-made pastry: its variant's recipe is "1 × croissant (each)".
- "Oat" **replaces** the dairy milk in the recipe, using the variant's own milk quantity, so the cost difference depends on size.
- "Extra shot" **adds** 18 g of beans. "No whip" **removes** whipped cream.

### 5.6 Sales (two sources, reconciled daily; see §8)
```
sale_tickets              id, client_uuid (generated on the phone; makes resends safe),
                          location_id, business_date, occurred_at,
                          source (app|square_csv|square_api),
                          external_id (Square transaction ID; present in exports and API),
                          import_batch_id, recorded_by,
                          payment_method (cash|card|other|null),
                          is_comp, comp_reason_id, comp_note, voided_at, voided_by
comp_reasons              id, code, name_i18n, requires_note, active
                          (seed: remake, customer_service, promo, staff_drink, other[note required])
sale_lines                id, ticket_id, variant_id, qty, gross, discount, net, tax,
                          unit_price_snapshot, unit_cost_snapshot, is_comp
sale_line_modifiers       sale_line_id, modifier_id, price_delta_snapshot, cost_delta_snapshot
payments                  id, location_id, business_date, occurred_at, source, external_id,
                          method (cash|card|other), gross, discounts, tips, tax, net,
                          fees (Q-F2), import_batch_id
import_batches            id, location_id, source, report_type, date_from, date_to,
                          file_hash, attachment_id, row_count,
                          status (preview|committed|reverted), created_by, created_at
external_item_map         source, external_sku, external_name, external_variation,
                          variant_id | modifier_id
daily_reconciliations     location_id, business_date,
                          status (open|needs_review|reconciled|locked),
                          app_qty, square_qty, app_net, square_net,
                          cash_total, card_total, tips_total, discounts_total, comps_total,
                          money_source (square|app), resolved_by, resolved_at, notes
reconciliation_diffs      reconciliation_id, variant_id, modifier_id, app_qty, square_qty,
                          resolution (accept_square|keep_app|ignore), note
```
- Price and cost are **snapshotted at the time of sale**, so historical reports stay correct after prices change.
- **App tickets deduct inventory immediately** (recipe plus modifier effects). Square imports never deduct directly. Differences accepted during reconciliation create `reconcile_adjust` movements. This prevents the same sale from being deducted twice.
- Voiding a ticket or reverting an import batch creates `reversal` movements.
- **One ticket per customer order.**
- **Any user can comp**, choosing from the fixed reason list; "other" requires a note. **Staff drinks** use their own reason so they can be reported separately.
- A **comp** uses up inventory, records $0 revenue, and records its menu value as a comp. **Comps are tracked only in the app** (they are not rung in Square), so comp tickets are left out of the app-vs-Square comparison.
- Business day: **ends at 4 am local time** (proposed, Q-B3).

### 5.7 Finance
```
finance_categories        id, type (income|expense), name_i18n
                          (supplies, equipment, repairs, cleaning, smallwares, misc, ...)
finance_entries           id, location_id, date, type, category_id, amount, payment_method,
                          note, purchase_id, created_by
finance_attachments       finance_entry_id, attachment_id
```
Calculated, not stored: revenue, cost of goods sold, gross margin, inventory value.

### 5.8 Documentation
```
doc_categories            id, name_i18n, sort_order (SOPs, recipes, menus, training,
                          equipment, materials, ...)
documents                 id, category_id, slug, visibility_permission, pinned,
                          status (draft|published), location_id (nullable = all)
document_versions         id, document_id, lang (en|es), title, body_md, author_id,
                          created_at, published
document_links            document_id, entity_type (recipe|menu_item|inventory_item), entity_id
attachments               id, owner_type, owner_id, file_path, original_name, mime, size,
                          sha256, uploaded_by, at
```
- Markdown with images embedded inline. PDFs display in the browser.
- **Full-text search** in English and Spanish (Postgres `tsvector` with `english` / `spanish` configurations).
- Files are stored under `/data/uploads/<yyyy>/<mm>/<sha256>`. They are type-checked on upload, size-limited, and included in backups.
- File access goes through a small **storage interface** (local disk now; S3 or Azure Blob later), so moving to the cloud is a config change.
- Photos are resized on upload (e.g. max 2000 px) to keep the small disk and backups manageable.
- Full version history; any earlier version can be restored.
- **Only admin publishes** for now. Managers can write and edit drafts; admin reviews and publishes. Publishing can be granted to a manager later through `docs.publish`.
- No read-and-sign acknowledgements (not wanted).
- **Menus are uploaded as files** (PDF or image) for now. Generating a printable menu from menu data is a later feature.

### 5.9 Dashboards
```
dashboard_widgets         id, user_id (nullable = default layout), metric, chart_type,
                          params (date range, location, filters), position
```
Phase 1 uses a fixed layout. The table makes layouts configurable per user later.

## 6. Business logic

1. **Unit conversion:** every quantity is converted to its item's base unit (ml, g or each). Converting between dimensions (e.g. volume to weight) needs a density set on the item; this is not planned initially.
2. **Item cost basis:** the **preferred supplier's current price** (converted to cost per base unit). If an item has no preferred supplier, use its last purchase price. Prepared items are costed from their sub-recipe. Each item shows when its price was last updated, so stale prices are visible.
3. **Variant cost** = recipe cost (recursive through sub-recipes) plus packaging. **Modifier cost** = cost change from its effects for that specific variant.
4. **Margin** = price − cost, shown live in the recipe and menu editors (only to users with `cost.view`).
5. **Sale commit** → snapshot prices and costs → usage movements.
6. **Price edit** → new history row → every dependent cost is recalculated on the next read.

## 7. Roles and permissions

The backend checks **permissions**, never role names. Roles are just default permission sets, and admin can grant or revoke individual permissions per user.

| Capability | Employee | Manager | Admin |
|---|---|---|---|
| View recipes and docs | ✅ | ✅ | ✅ |
| Live sale logging, waste log, prep log, counts | ✅ | ✅ | ✅ |
| Menu prices (what customers pay) | ✅ | ✅ | ✅ |
| Cost to make, ingredient prices, margins, profit | ❌ (grantable per user) | ✅ | ✅ |
| Edit inventory, recipes, menu, prices | ❌ | ✅ | ✅ |
| Write and edit doc drafts | ❌ | ✅ | ✅ |
| Publish docs | ❌ | ❌ (grantable) | ✅ |
| Square CSV import and daily reconciliation | ❌ | ✅ | ✅ |
| Finance | ❌ | view (configurable) | ✅ |
| Dashboards | ❌ | ✅ | ✅ |
| Users and permissions | ❌ | ❌ | ✅ |

- Each person has their own login: **username + PIN**.
- PINs are 6 digits (proposed, Q-H1), hashed with argon2 and rate-limited. The account locks for 15 minutes after 5 failed attempts.
- Admin and managers also have a full password, required for sensitive actions (users, permissions, finance edits, reverting imports, unlocking days).
- Employee sessions last one shift (~12 h, proposed). Logging someone out deletes their session row.

## 8. Sales capture and reconciliation

Square may not be reliable enough to be the only source, so sales are captured **twice, independently**, and compared every day.

| Source | How | Good at | Weak at |
|---|---|---|---|
| **In-app live logging** | Baristas tap each sale on their phone as they ring it in Square | Exact items, sizes, modifiers, comps. Works without Square. Deducts inventory in real time. | Missed taps during rushes. No reliable payment data. |
| **Square API** (automatic fallback, phase 10) | App receives Square's orders and payments automatically (see below) | Automatic money data: charged amounts, discounts, tax, tips, cash vs card | Depends on internet, Square and a developer setup |
| **Square CSV exports** (the 3 reports Square Free offers; manual fallback) | Manager/admin uploads them | Same money data as the API; fills gaps when the API is down or not set up | Manual step |

Live app entry is **primary**. Square data, from whichever channel, is what the app compares against.

### Square API: webhooks + catch-up sync
Chosen: **webhooks** (Square sends each sale to the app as it happens), backed by a **catch-up sync**.
- Square only delivers webhooks to a **public HTTPS address with a valid certificate**. A local IP, or a certificate the phones had to be told to trust, will not work for Square. This needs a tunnel that exposes **only** `/api/v1/webhooks/square`. **For now: Tailscale Funnel**, since there's no domain yet. After a cloud move the app has a public address and no tunnel is needed.
  - **Tailscale Funnel:** free, gives a public `*.ts.net` address, no domain needed.
  - **Cloudflare Tunnel:** free, but needs a domain managed by Cloudflare.

  The endpoint checks Square's signature on every request. The rest of the app stays local-only.
- Square retries failed deliveries only for a limited time, and the server or tunnel may be down at times. So on every startup, and every few minutes while running, the app also **pulls** anything it missed from Square's API since the last sync. If the tunnel isn't set up yet, this sync alone still gets the data, just not instantly.
- Sales are de-duplicated by Square's order/payment ID, so repeated or late deliveries are harmless.

### Rules
- **Inventory comes from the app. Money comes from Square** whenever Square data (API or CSV) covers that day. Otherwise the app's menu-price snapshots are used and the day is marked *unverified*.
- Comp tickets are excluded from the comparison because comps exist only in the app.
- Every source goes through one **importer interface** (`importers/`) that outputs normalized tickets and payments. Adding the API later means writing one adapter, with no schema change.

### Daily reconciliation (manager/admin screen)
1. Square data for the day arrives: automatically via the API, or by CSV upload.
2. The app compares app vs Square: counts per item, size and modifier, plus money totals.
3. Days that match are marked **reconciled** automatically.
4. Differences are listed, e.g. "Cold Brew: app 41, Square 43". For each one: **accept Square** (adds the 2 missing sales and deducts their inventory), **keep app**, or **ignore** with a note.
5. A reconciled day can be **locked** against accidental changes. Admin can unlock it.

The day's cash, card, tips, discounts and comps totals come from the reconciled data and feed finance and dashboards.

### Square CSV details
Sample (item report, tab-separated when pasted):
`Date, Item, Qty, SKU, Modifiers Applied, Gross Sales, Discounts, Net Sales, Tax, Count`
- The pasted sample didn't show them, but the full exports **include time and transaction ID** (confirmed). Rows are de-duplicated by transaction ID, so re-importing overlapping dates, or importing a day the API already covered, is safe. A file hash blocks uploading the identical file twice.
- Items are matched by **SKU first**, then by name. Each mapping is stored once in `external_item_map`.
- The parser accepts tab or comma, strips `$`, reads `M/D/YYYY` dates as local shop time, and uses `Qty` cross-checked against `Count`.
- Still unknown until samples arrive: how sizes appear (Q-A2), the modifier format (Q-A3), and the exact columns of all 3 reports (Q-A5). Each report type gets its own column mapping in the importer, so these slot in without design changes.

Import flow: **upload → preview** (grouped by date and item, unmatched SKUs highlighted) → **map unknowns** → **commit** (one batch, can be undone). The original file is kept as an attachment.

## 9. Screens

### Admin / manager (laptop-first)
- Dashboard (charts)
- Inventory table with inline-editable prices, plus item detail (suppliers, price history, stock history)
- Suppliers and supplier items; purchases / receiving
- Recipes and sub-recipes editor with live cost and margin
- Menu items, variants and modifier groups
- Sales: ticket browser and edits, Square CSV import wizard (3 reports), import batch list (undo), **daily reconciliation**
- Finance ledger with attachments (receipts, photos, PDFs); daily cash / card / tips / comps view
- Documentation editor (Markdown with preview, uploads, versions, links)
- Count variance report, waste report
- Users, permissions, trusted devices, locations
- System: backup status, audit log

### Employee (phone-first) — confirmed
- **Live sale logger** (main screen): tap item → size → modifiers → add; comp toggle with reason; one-tap repeat of the last order; today's own tickets list for fixing mistakes. If a send fails, the ticket waits on the phone and resends automatically.
- Recipe and doc search/lookup (one-handed); menu with menu prices
- Weekly count sheet (by storage area)
- Waste log (one tap per item)
- Prep log
- Low-stock list
- Later (not in first version): opening/closing checklist, shift notes

## 10. Dashboards and stats

`/api/v1/stats/<metric>` returns `{labels, series}` for Chart.js. Initial metrics:
- Revenue, cost of goods sold and gross margin over time (day, week, month)
- Top items by volume and by profit; margin per variant (flags cost creep)
- Modifier attach rate (e.g. % of lattes with oat milk)
- Low stock and inventory value
- Waste and count variance over time
- Ingredient price trends (from supplier price history)
- App vs Square agreement per day (how accurate live logging is)
- Cash vs card, tips, discounts and comps over time

## 11. Internationalization

- Interface text in `frontend/locales/en.json` and `es.json`. Each user has a language preference.
- Short catalog text uses `*_i18n` JSONB. Documents have a separate version per language.
- Numbers, currency and dates are formatted with `Intl` in the browser.

## 12. Deployment and operations

- Docker Compose on the Mac mini: `app`, `db` (Postgres), `caddy`. Data in named volumes plus `/data/uploads`.
- Postgres tuning for 8 GB RAM: `shared_buffers≈1GB`, `effective_cache_size≈4GB`.
- **Fixed address:** reserve the Mac mini's IP in the router (DHCP reservation).
- **HTTPS for staff phones.** **Chosen for now: (b)**, HTTPS on the IP with Caddy's internal certificate. Staff accept the "not secure" warning once per browser. Move to (a) when a domain is bought, or get it automatically when moving to the cloud.
  - Because of (b), the sale logger's resend queue uses plain browser storage, **not a service worker**: browsers refuse service workers on untrusted certificates. The app can't be "installed" to the home screen as a full app yet; a bookmark works.
  - The admin laptop can install Caddy's root certificate to remove its own warning.
  - Options considered:
  - **(a) Own a domain** (~$10–15/year) and point e.g. `cafe.<yourdomain>` at the Mac mini's **local** IP. Caddy gets a real Let's Encrypt certificate through a DNS challenge, so **phones need no setup and no ports are opened**. Some routers block public DNS names that point to local IPs ("DNS rebinding protection"); that needs a quick check. The same domain can also carry a Cloudflare Tunnel for the Square webhook. **[recommended]**
  - **(b) HTTPS on the bare IP** with Caddy's internal certificate: every phone must install and trust a certificate profile, and browsers show warnings until they do. Workable for 7 people but awkward on personal phones.
  - **(c) Plain HTTP:** simplest, but logins travel unencrypted over the shop Wi-Fi and the resend queue may not work. Not recommended.
- **Backups:** nightly `pg_dump` plus an `rsync` of uploads to the NVMe backup drive, from a systemd timer with `Persistent=true` (a run missed during a reboot happens at the next boot). Also an extra backup right after each Sunday's close. Keep 14 daily and 8 weekly copies. Plus an **offsite copy** later (planned, not set up yet), because both drives sit in the same box. The backup script gets a hook for an encrypted upload so it can be switched on without changes.
- **Disk health:** `smartmontools` checks both drives; warnings show on the admin system page.
- Size estimate: the database stays well under 1 GB for years; uploads (PDFs, photos) are the bulk. A "last backup" indicator on the admin dashboard; **test restores regularly.**
- Logs go to journald / Docker logs.
- Configuration via `.env`; secrets are never committed.

### Path to always-on / cloud (AWS or Azure)
Keep these true from day one so the move is a redeploy, not a rewrite:
- Everything host-specific comes from environment variables (DB URL, storage backend, base URL, Square keys).
- The app runs as a stateless container: no local files except through the storage interface (§5.8).
- Postgres can move to a managed service (AWS RDS, Azure Database for PostgreSQL) with `pg_dump`/restore.
- Times are stored in UTC and shown in `America/Denver`.
- **Security changes once the app is on the internet:** username + PIN alone becomes too weak. Before the move, either keep the app private behind a VPN (e.g. Tailscale), or require password + 2FA for admin/manager and add stricter rate limits for PIN logins.

## 13. Build phases

1. **Foundation:** repo skeleton, Compose, config, DB and Alembic, users/sessions/permissions, PIN and trusted devices, admin seed, i18n scaffold, audit log
2. **Inventory:** units, categories, storage areas, items, suppliers, supplier price history, purchases, stock movements, inventory table with inline editing
3. **Recipes and menu:** recipes and sub-recipes, recursive costing, prep log, menu items and variants, modifiers, barista recipe view
4. **Sales:** live sale logger (phone), Square CSV importers (3 reports), import batches and undo, automatic deduction, daily reconciliation
5. **Counts and waste:** mobile count sheet, waste log, variance report
6. **Documentation:** docs, versions, uploads, links, search, Spanish content, admin-only publishing
7. **Finance:** ledger, categories, attachments, link to purchases
8. **Dashboards:** stats endpoints, Chart.js widgets, then configurable layouts
9. **Hardening and deploy:** tests, backups, restore drill, deploy to the Mac mini, Tailscale
10. **Square API sync (fallback):** receive Square orders and payments automatically (webhooks via Tailscale Funnel + catch-up sync), using the same importer interface and reconciliation

## 14. Open questions

*My proposed default is in [brackets].*

**Parked until Square samples are available** (the app is the main data source; Square is only backup/check, so these don't block building)
- **Q-A2** Multiple sizes in Square? Can the **Price Point Name** column be added to the export, or are sizes separate items with their own SKUs?
- **Q-A3** Sample rows **with modifiers** and **with a discount**.
- **Q-A4** Is tax $0 because it's included in the price, or because the shop doesn't charge it? [included]
- **Q-A5** Header row + 1–2 anonymized rows of each of the 3 Square reports. (Confirmed: they include time and transaction ID.) Do they also show payment method, tips and processing fees?
- **Q-F2** Track Square processing fees as an expense (from the export, if present)? [yes]

**Have a default: confirm or change**
- **Q-A1** Will baristas log every sale as it happens, even in rushes? Or may they catch up a few minutes later with a quick-add? [log as it happens; quick-add allowed]
- **Q-A8** Do baristas record cash/card and tips in the app, or is money left entirely to Square? [left to Square; app records comps only]
- **Q-A10** Square import cadence: daily at close, or weekly? [daily]
- **Q-A11** Should any reconciliation differences resolve automatically, or always need a person? [always a person]
- **Q-A13** Keep CSV upload after the API is working? [yes, as manual fallback for gaps]
- **Q-B2** Remote access for admin and managers from home via Tailscale? [yes]
- **Q-B3** Business day cutoff at 4 am? [yes]
- **Q-H1** PIN of 6 digits, account locks for 15 minutes after 5 wrong tries? [yes]
- **Q-H2** Managers and admin also log in with username + PIN day to day, with their password required only for sensitive actions? [yes]
- **Q-D2** Track batches and expiry for prepped items ("use by" warnings), or keep shelf life in docs only? [docs only for now]
- **Q-F3** Cash drawer: count the drawer at close (starting float, expected vs counted cash)? [not for now]
- **Q-G1** Primary key style: bigint or UUID? [UUID, safer for multi-location sync later]

## 15. Decision log

| Date | Decision |
|---|---|
| 2026-11-22 | Stack: FastAPI + SQLAlchemy 2 + Alembic + Postgres; vanilla HTML/JS + Chart.js; Caddy; Docker Compose; API-first |
| 2026-11-22 | Host: Intel Mac mini 2011, 8 GB RAM, Ubuntu Server; backups to external disk |
| 2026-11-22 | No POS: manual entry + Square CSV import |
| 2026-11-22 | Single location now; `location_id` throughout |
| 2026-11-22 | Users: 1 admin + 6 employees; roles admin > manager > employee; individual login + PIN; per-user permission overrides |
| 2026-11-22 | Modifiers in scope (add/remove/replace effects, size-aware) |
| 2026-11-22 | Sub-recipes in scope, for both costing and barista documentation |
| 2026-11-22 | Generic menu items (drink/food/retail); packaging counted in cost |
| 2026-11-22 | Multiple suppliers per item with price history |
| 2026-11-22 | Weekly counts with fractional count units (e.g. half bag) |
| 2026-11-22 | Track tax/tips/discounts (UI detail TBD); finance attachments; general expense categories |
| 2026-11-22 | Admin UI laptop-first; employee UI mobile-first |
| 2026-11-22 | English + Spanish; USD; MST (zone TBD) |
| 2026-11-22 | Extensive docs: Markdown + PDF/image uploads, versioned |
| 2026-11-25 | Sales captured two ways: live in-app logging by baristas + Square CSV exports (all 3 Square Free reports), reconciled daily. Square API optional later. |
| 2026-11-25 | Inventory is deducted by app tickets; Square differences only via reconciliation. Money totals come from Square when available. |
| 2026-11-25 | Money tracked: sales, tips, discounts, comps, cash vs card |
| 2026-11-25 | Finance attachments: receipts, photos, PDFs |
| 2026-11-25 | Every user logs in with username + PIN |
| 2026-11-25 | Employee screens phone-first; everything admin/manager (dashboards, ledgers, editors) laptop-first |
| 2026-11-25 | Employees see recipes, docs, stock entry, live sale logging, and drink-level cost only: no ingredient prices, no profit |
| 2026-11-25 | Confirmed: English + Spanish; USD; MST; docs in Markdown + PDF + images |
| 2026-11-25 | Live app entry is the primary sales source. Square API = automatic fallback (phase 10); CSV = manual fallback. |
| 2026-11-25 | Square exports include time + transaction ID → de-duplicate by transaction ID. Exact columns pending samples. |
| 2026-11-25 | Employees see **menu prices** only: no cost to make, no ingredient prices, no profit |
| 2026-11-25 | Wi-Fi reliable: online-first; sale logger queues and resends failed sends (client-generated ticket IDs) |
| 2026-11-25 | Comps tracked only in the app; excluded from app-vs-Square comparison |
| 2026-11-25 | Timezone: `America/Denver` (Mountain, observes daylight saving) |
| 2026-11-25 | Square API via **webhooks** (needs a public tunnel for one endpoint) + catch-up sync on startup and while running |
| 2026-11-25 | Any user can comp; fixed reason list, "other" requires a note; staff drinks are their own reason |
| 2026-11-25 | One ticket per customer order in the sale logger |
| 2026-11-25 | Ingredient cost = preferred supplier's current price (fallback: last purchase price) |
| 2026-11-25 | Staff use their own phones on shop Wi-Fi, via IP or local DNS name |
| 2026-11-25 | Old drive replaced; second HDD for backups; backups catch up at boot and run at shutdown |
| 2026-11-25 | Initial usage: a couple of hours on Sundays, very light load |
| 2026-11-26 | Shop open Sundays only for now; server and app stay on all week (weekdays = light personal use, maintenance window) |
| 2026-11-26 | Future: daily hours (~7–5), always-on, likely AWS or Azure → keep the app cloud-portable (env config, storage interface, stateless container) |
| 2026-11-26 | No domain yet: HTTPS on the server IP with Caddy's internal certificate; staff accept the warning. Domain (~$15–20/yr) later. |
| 2026-11-26 | Webhook tunnel for now: Tailscale Funnel (no domain needed) |
| 2026-11-26 | System drive: Samsung laptop HDD (HM321I). Add SMART monitoring. Backup target pending Q-G4. |
| 2026-12-01 | Backups go to an NVMe drive in a USB enclosure; spare HDD kept as replacement system drive |
| 2026-12-01 | Offsite backup planned but not set up yet; backup script gets a hook for it |
| 2026-12-01 | Mac mini gets a fixed IP via router DHCP reservation |
| 2026-12-01 | Square details parked; the app is the main data source, Square only backup/check |
| 2026-12-01 | Employee screen list confirmed; checklist and shift notes deferred |
| 2026-12-01 | Only admin publishes docs for now; managers write drafts |
| 2026-12-01 | No read-and-sign acknowledgements |
| 2026-12-01 | Menus uploaded as files now; generated menus later |
