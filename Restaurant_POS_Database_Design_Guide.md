# Restaurant Management & POS System — Database Design Guide

A production-ready relational schema blueprint. No SQL is included at this stage — this is architecture and table design only, per your instructions.

---

## A. Requirements Analysis

The system is a multi-role restaurant POS: **Admin/Manager**, **Waiter**, **Cook/Kitchen**, **Cashier**. Core workflow:

```
Waiter seats a customer group at one or more tables
  → creates ONE order for the dining session
  → kitchen prepares items, updates per-item status
  → waiter/cashier requests & generates ONE bill
  → cashier accepts one or more payments
  → tables are released back to AVAILABLE
```

Major entities that emerge from the requirements (not assumed — derived from the actual workflows described):

- **Restaurant** — tenant boundary, needed for future multi-restaurant/SaaS support.
- **User** — staff members with a role.
- **Floor** — physical zone that groups tables (Ground Floor, Outdoor, etc.).
- **RestaurantTable** — a physical table.
- **DiningSession** — a *temporary* grouping of one or more tables for one customer visit (this is the entity that makes "Table 1 + Table 2 = one group" possible without permanently merging tables).
- **MenuCategory** — grouping of menu items.
- **MenuItem** — sellable item with a current price.
- **Order** — one order per dining session.
- **OrderItem** — line items of an order, with price *snapshot* and per-item kitchen status.
- **Bill** — one bill per order.
- **Payment** — one or more payments against a bill.

Things that are **not** separate entities, and are instead columns/enums (justified in Section J): order status, order-item status, table status, payment method, payment status, menu item availability.

Things that are **not needed yet**: a Roles table, a permissions/ACL system, dedicated payment-method or status lookup tables, and dedicated synchronization tables (SyncQueue/SyncLog/etc.) — these are addressed with lightweight columns instead, explained in Sections H and Feature 2.

---

## B. Necessary Tables

| # | Table | Necessary? | Reason |
|---|---|---|---|
| 1 | Restaurants | **Essential** | Tenant root. Cheap to add now, expensive to retrofit later — every other table's tenancy depends on it existing from day one. |
| 2 | Users | **Essential** | Staff accounts, authentication, role. |
| 3 | Floors | **Essential (lightweight)** | Named, admin-managed, reused across many tables — not a fixed small enum (see Section J). |
| 4 | RestaurantTables | **Essential** | The physical table entity. |
| 5 | DiningSessions | **Essential** | Represents "one active customer group," independent of how many physical tables it spans. Required by Section 3A. |
| 6 | DiningSessionTables | **Essential** | Junction table: one session ↔ many tables, with concurrency control. Required by Section 3A. |
| 7 | MenuCategories | **Essential** | Menu grouping, admin CRUD target. |
| 8 | MenuItems | **Essential** | Sellable items, current price, availability. |
| 9 | Orders | **Essential** | One per dining session; carries order-level rollup status. |
| 10 | OrderItems | **Essential** | Line items; preserves historical price; per-item kitchen status. |
| 11 | Bills | **Essential** | One per order; financial snapshot (subtotal/discount/tax/total). |
| 12 | Payments | **Essential** | Supports split/multiple payments per bill. |
| — | Roles | **Not needed now (optional/future)** | Only 4 fixed roles with no per-user multiplicity requirement — a `role` column suffices. Revisit only if you need many-to-many roles or granular permissions. |
| — | PaymentMethods | **Not needed now (optional/future)** | Only 3 fixed methods with no extra attributes today. A lookup table becomes worth it only if you later need per-method configuration (fees, gateway config, enable/disable per restaurant). |
| — | OrderStatusHistory | **Optional/future** | Not required for current workflows; useful later for kitchen-performance analytics or audit trails. |
| — | Discounts/DiscountRules | **Optional/future** | Current requirement is just "apply permitted discounts" — two columns on Bill (`discount_amount`, `discount_reason`) cover it. A rules table is only justified once you need reusable, configurable discount policies. |
| — | Restaurants → Branches (beyond Restaurants itself) | **Not needed** | "Restaurant" already models a branch. A separate Branches table would be redundant. |
| — | OrderStatuses / PaymentStatuses / TableStatuses / PaymentMethodsAsPureLookup / ItemAvailability | **Unnecessary** | Small fixed sets, no independent attributes, no relationships of their own — enum/string columns with CHECK constraints are correct here (Section J has the full reasoning per case). |
| — | SyncQueue / SyncLogs / ConflictRecords | **Unnecessary now** | Addressed with a few columns on transactional tables instead; see Feature 2. Build dedicated sync tables only when you actually implement the sync engine. |
| — | Permissions / RolePermissions | **Unnecessary** | No requirement describes granular, configurable permissions — only fixed role-based capabilities, which the application layer can enforce from `Users.role`. |

---

## C. Entity Relationship Overview

```
Restaurant
 |
 +--- Floors
 |     |
 |     +--- RestaurantTables
 |
 +--- Users
 |
 +--- MenuCategories
 |     |
 |     +--- MenuItems
 |
 +--- DiningSessions
 |     |
 |     +--- DiningSessionTables ---> RestaurantTables (many-to-many, session-scoped)
 |     |
 |     +--- Orders (1:1 with an active session)
 |           |
 |           +--- OrderItems ---> MenuItems (price snapshot at order time)
 |           |
 |           +--- Bill (1:1)
 |                |
 |                +--- Payments (1:N — supports split payment)
 |
 +--- Orders (denormalized restaurant_id for query performance — see Section E)
```

Key relationship not obvious from a tree diagram: **DiningSessionTables is the many-to-many bridge** between one `DiningSession` and multiple `RestaurantTables`, and it exists *only for the lifetime of that session* — rows are closed out (not deleted) when the session ends, which is what keeps the merge temporary rather than permanent.

---

## D. Detailed Table Design

Identifier strategy used throughout: **UUID (v7 preferred)** as the primary key on every table. Reasoning is in Feature 2, but in short — auto-increment integers create collision risk between a local/offline database and the cloud database when both generate IDs independently; UUIDs (especially time-ordered UUIDv7 or ULIDs) avoid that entirely and let you defer the sync design without ever touching the PK strategy. Human-facing sequence numbers (`order_number`, `bill_number`) are separate, restaurant-scoped columns — never the primary key.

### 1. Restaurants

**Purpose:** Root tenant entity. Every restaurant-scoped table traces back here, enabling multi-restaurant/SaaS support without a future redesign.

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Restaurant identifier |
| name | VARCHAR(150) | NOT NULL | | | | | Restaurant/branch name |
| legal_name | VARCHAR(200) | NULL | | | | | For invoicing/tax purposes |
| timezone | VARCHAR(50) | NOT NULL | | | | 'UTC' | Needed once sync spans time zones |
| is_active | BOOLEAN | NOT NULL | | | | TRUE | Deactivate a branch without deleting data |
| created_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |
| updated_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |

### 2. Users

**Purpose:** Staff accounts and login credentials, scoped to a restaurant.

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | User identifier |
| restaurant_id | UUID | NOT NULL | | FK → Restaurants.id | | | Tenant scope |
| full_name | VARCHAR(150) | NOT NULL | | | | | Display name |
| email | VARCHAR(150) | NULL | | | UNIQUE per restaurant | | Login (optional if phone-based login preferred) |
| phone | VARCHAR(20) | NULL | | | UNIQUE per restaurant | | Alternate login |
| password_hash | VARCHAR(255) | NOT NULL | | | | | Hashed credential |
| role | VARCHAR(20) | NOT NULL | | | | | 'ADMIN','WAITER','COOK','CASHIER' — see Section J |
| is_active | BOOLEAN | NOT NULL | | | | TRUE | Disable without deleting |
| created_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |
| updated_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |
| deleted_at | TIMESTAMPTZ | NULL | | | | NULL | Soft delete — staff history must remain attached to past orders |

> `email`/`phone` are **unique per restaurant**, not globally — the same person could work at two branches under this schema, and two different restaurants might independently have a "manager@..." style login pattern.

### 3. Floors

**Purpose:** Named zones that group tables. Kept as its own table (not an enum) because it's admin-managed, arbitrarily named per restaurant, and used purely as a grouping/display concept for tables — a natural low-cardinality reference table, not a status.

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Floor identifier |
| restaurant_id | UUID | NOT NULL | | FK → Restaurants.id | | | Tenant scope |
| name | VARCHAR(100) | NOT NULL | | | UNIQUE per restaurant | | e.g. "Ground Floor", "Outdoor" |
| display_order | SMALLINT | NOT NULL | | | | 0 | UI ordering |
| is_active | BOOLEAN | NOT NULL | | | | TRUE | Retire without deleting |
| created_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |
| updated_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |

### 4. RestaurantTables

**Purpose:** The physical table entity.

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Table identifier |
| restaurant_id | UUID | NOT NULL | | FK → Restaurants.id | | | Tenant scope |
| floor_id | UUID | NOT NULL | | FK → Floors.id | | | Which floor/section |
| table_number | VARCHAR(20) | NOT NULL | | | UNIQUE per restaurant | | e.g. "T1", "12" |
| seating_capacity | SMALLINT | NOT NULL | | | | 4 | Used to suggest table combos for large groups |
| status | VARCHAR(20) | NOT NULL | | | | 'AVAILABLE' | 'AVAILABLE','OCCUPIED','BILL_REQUESTED','PAYMENT_PENDING' — see Section J |
| is_active | BOOLEAN | NOT NULL | | | | TRUE | Retire a table (e.g. removed from floor) |
| created_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |
| updated_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |

### 5. DiningSessions

**Purpose:** Represents one active customer visit, independent of how many physical tables are involved. This is what lets Table 1 + Table 2 behave as one billing/ordering unit while remaining two separate physical rows in `RestaurantTables`.

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Session identifier |
| restaurant_id | UUID | NOT NULL | | FK → Restaurants.id | | | Tenant scope |
| session_number | BIGINT | NOT NULL | | | UNIQUE per restaurant | sequence | Human-readable, e.g. #1001 |
| status | VARCHAR(20) | NOT NULL | | | | 'ACTIVE' | 'ACTIVE','BILLED','COMPLETED','CANCELLED' |
| party_size | SMALLINT | NULL | | | | | Optional, useful for reporting |
| opened_by | UUID | NOT NULL | | FK → Users.id | | | Waiter who opened it |
| opened_at | TIMESTAMPTZ | NOT NULL | | | | now() | |
| closed_at | TIMESTAMPTZ | NULL | | | | NULL | Set when session becomes COMPLETED/CANCELLED |

### 6. DiningSessionTables (junction)

**Purpose:** Many-to-many bridge between a session and the physical tables it occupies, scoped to the session's lifetime. Deleting/merging tables permanently is avoided entirely — this table is the *only* place the "merge" exists, and it's temporary by construction.

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Row identifier |
| dining_session_id | UUID | NOT NULL | | FK → DiningSessions.id | | | Session this table belongs to |
| table_id | UUID | NOT NULL | | FK → RestaurantTables.id | | | Physical table |
| assigned_at | TIMESTAMPTZ | NOT NULL | | | | now() | |
| released_at | TIMESTAMPTZ | NULL | | | | NULL | Set when the table is freed |

**Concurrency constraint:** a **partial unique index** on `table_id` **where `released_at IS NULL`** — i.e., a table can appear in at most one *open* `DiningSessionTables` row at any time. This is the mechanism that stops Waiter B from assigning Table 2 while Waiter A's session still holds it: the second insert simply fails at the database level, no application-level race condition possible. Table assignment should still be wrapped in a transaction with `SELECT ... FOR UPDATE` on the target `RestaurantTables` rows as a first line of defense, with the unique index as the guaranteed backstop.

### 7. MenuCategories

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Category identifier |
| restaurant_id | UUID | NOT NULL | | FK → Restaurants.id | | | Tenant scope |
| name | VARCHAR(100) | NOT NULL | | | UNIQUE per restaurant | | e.g. "Pizza" |
| display_order | SMALLINT | NOT NULL | | | | 0 | Menu UI ordering |
| is_active | BOOLEAN | NOT NULL | | | | TRUE | Hide without deleting |
| created_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |
| updated_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |

### 8. MenuItems

**Purpose:** Sellable items and their *current* price/availability. Historical prices are never edited here — they're snapshotted into `OrderItems` at order time.

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Item identifier |
| restaurant_id | UUID | NOT NULL | | FK → Restaurants.id | | | Tenant scope |
| category_id | UUID | NOT NULL | | FK → MenuCategories.id | | | Parent category |
| name | VARCHAR(150) | NOT NULL | | | UNIQUE per restaurant+category | | e.g. "Margherita" |
| description | TEXT | NULL | | | | | Optional menu description |
| price | NUMERIC(10,2) | NOT NULL | | | | | Current price |
| image_url | VARCHAR(500) | NULL | | | | NULL | Optional |
| is_available | BOOLEAN | NOT NULL | | | | TRUE | 86'd / out of stock (column, not a table — see Section J) |
| is_active | BOOLEAN | NOT NULL | | | | TRUE | Discontinued item, hidden from menu but preserved for historical orders |
| created_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |
| updated_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |

> `MenuItemName` is unique **per restaurant + category**, not globally — "Margherita" can legitimately exist in two different restaurants, or even conceptually differ across categories.

### 9. Orders

**Purpose:** One order per dining session. Carries a denormalized *rollup* status for fast dashboard queries, while the source of truth for kitchen progress lives on `OrderItems` (see Section H for the split explanation).

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Order identifier |
| restaurant_id | UUID | NOT NULL | | FK → Restaurants.id | | | Denormalized for query performance (see Section E) |
| dining_session_id | UUID | NOT NULL | | FK → DiningSessions.id | UNIQUE | | One order per session |
| order_number | BIGINT | NOT NULL | | | UNIQUE per restaurant | sequence | Human-readable, e.g. #1050 |
| status | VARCHAR(20) | NOT NULL | | | | 'NEW' | 'NEW','IN_PROGRESS','PARTIALLY_READY','READY','SERVED','BILLED','CANCELLED' — denormalized rollup |
| created_by | UUID | NOT NULL | | FK → Users.id | | | Waiter who created it |
| created_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |
| updated_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |

### 10. OrderItems

**Purpose:** Line items. Preserves the price *at the time of ordering* — this is the historical-snapshot mechanism the whole system depends on. Also carries the granular per-item kitchen status.

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Line item identifier |
| order_id | UUID | NOT NULL | | FK → Orders.id | | | Parent order |
| menu_item_id | UUID | NOT NULL | | FK → MenuItems.id | | | What was ordered (reference for reporting; not the price source) |
| item_name_snapshot | VARCHAR(150) | NOT NULL | | | | | Name at order time — protects history if the item is later renamed |
| unit_price | NUMERIC(10,2) | NOT NULL | | | | | Price *at the time of ordering* — never updated retroactively |
| quantity | SMALLINT | NOT NULL | | | | 1 | Must be > 0 (CHECK) |
| line_total | NUMERIC(10,2) | NOT NULL | | | | | `unit_price * quantity`, stored (intentional denormalization — avoids recomputation risk if price logic changes later) |
| special_instructions | TEXT | NULL | | | | NULL | e.g. "no onions" |
| status | VARCHAR(20) | NOT NULL | | | | 'NEW' | 'NEW','ACCEPTED','PREPARING','READY','SERVED','CANCELLED' — source of truth for kitchen |
| created_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit — also supports "add items to an existing order" (new rows, later timestamp) |
| updated_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |

### 11. Bills

**Purpose:** One financial snapshot per order — subtotal, discount, tax, total, computed once and frozen.

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Bill identifier |
| restaurant_id | UUID | NOT NULL | | FK → Restaurants.id | | | Denormalized for query performance |
| order_id | UUID | NOT NULL | | FK → Orders.id | UNIQUE | | One bill per order |
| bill_number | BIGINT | NOT NULL | | | UNIQUE per restaurant | sequence | Human-readable |
| subtotal | NUMERIC(10,2) | NOT NULL | | | | | Sum of order item line totals |
| discount_amount | NUMERIC(10,2) | NOT NULL | | | | 0 | Flat/percentage resolved to an amount at bill time |
| discount_reason | VARCHAR(150) | NULL | | | | NULL | Free text/reason code, sufficient for current requirements |
| tax_amount | NUMERIC(10,2) | NOT NULL | | | | 0 | Computed tax |
| total_amount | NUMERIC(10,2) | NOT NULL | | | | | `subtotal - discount + tax` |
| status | VARCHAR(20) | NOT NULL | | | | 'PENDING' | 'PENDING','PARTIALLY_PAID','PAID','CANCELLED' |
| generated_by | UUID | NOT NULL | | FK → Users.id | | | Cashier who generated it |
| created_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |
| updated_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |

### 12. Payments

**Purpose:** One or more payments against a bill — required for split payment (e.g., part cash, part card).

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Payment identifier |
| bill_id | UUID | NOT NULL | | FK → Bills.id | | | Parent bill |
| amount | NUMERIC(10,2) | NOT NULL | | | | | Must be > 0 (CHECK) |
| payment_method | VARCHAR(20) | NOT NULL | | | | | 'CASH','UPI','CARD' — see Section J |
| status | VARCHAR(20) | NOT NULL | | | | 'PENDING' | 'PENDING','SUCCESS','FAILED','REFUNDED' |
| reference_number | VARCHAR(100) | NULL | | | | NULL | Gateway/transaction reference (UPI/card) |
| received_by | UUID | NOT NULL | | FK → Users.id | | | Cashier who took the payment |
| paid_at | TIMESTAMPTZ | NOT NULL | | | | now() | |

---

## E. Relationship Details

- **Restaurant 1 ─── N Users** — each staff member belongs to exactly one restaurant.
- **Restaurant 1 ─── N Floors** — floors are restaurant-specific.
- **Floor 1 ─── N RestaurantTables** — each table sits on exactly one floor.
- **Restaurant 1 ─── N RestaurantTables** — direct FK kept even though it's derivable via Floor, because table queries ("show me all tables for restaurant X") are extremely frequent and shouldn't require a join through Floors.
- **DiningSession N ─── M RestaurantTables** (via DiningSessionTables) — a session can span multiple tables; a table can be reused across sessions over time, but only one open session at a time (enforced by the partial unique index).
- **DiningSession 1 ─── 1 Order** — enforced via `UNIQUE` on `Orders.dining_session_id`. One order per customer group, items are added to it over time rather than creating new orders.
- **MenuCategory 1 ─── N MenuItems** — standard grouping.
- **Order 1 ─── N OrderItems** — line items of the order.
- **MenuItem 1 ─── N OrderItems** — historical reference only; `OrderItems` does not depend on `MenuItems.price` after creation.
- **Order 1 ─── 1 Bill** — enforced via `UNIQUE` on `Bills.order_id`.
- **Bill 1 ─── N Payments** — supports split payment; the bill is `PAID` once `SUM(Payments.amount WHERE status='SUCCESS') >= Bills.total_amount`.
- **User 1 ─── N Orders / DiningSessions / Bills / Payments** — via `created_by`/`opened_by`/`generated_by`/`received_by`, for accountability and reporting.

**Where `restaurant_id` is intentionally duplicated vs. not:**
- Duplicated on: `Users`, `Floors`, `RestaurantTables`, `MenuCategories`, `MenuItems`, `DiningSessions`, `Orders`, `Bills` — these are queried directly and constantly filtered "for restaurant X," so paying the small storage cost to avoid a join chain is the right tradeoff.
- **Not** duplicated on: `DiningSessionTables`, `OrderItems`, `Payments` — these are always accessed through their parent (`DiningSession`, `Order`, `Bill` respectively), so the FK chain is enough and duplicating would just be extra columns to keep in sync for no query benefit.

---

## F. Normalization Analysis

The design is in **3NF** with two deliberate, explained exceptions:

**Where duplication could occur, and how it's avoided:**
- Menu item price is not copied anywhere except `OrderItems.unit_price` — and that's not duplication, it's a required historical snapshot, not the same fact stored twice for convenience.
- Table status is derived state (`AVAILABLE`/`OCCUPIED`/etc.) computed from whether an open `DiningSessionTables` row exists for that table. Storing `RestaurantTables.status` as a column is a controlled denormalization for read performance (floor-plan views need to render fast), kept in sync by the application/transaction that opens or closes a session — not an independent source of truth.
- `restaurant_id` on several transactional tables (Section E) is a textbook denormalization for query performance; it's derivable from parent FKs but duplicated deliberately.

**Intentional denormalization, explicitly called out:**
1. `OrderItems.line_total` — could be computed as `unit_price * quantity` on the fly, but is stored so historical bills never shift if calculation logic changes later.
2. `Orders.status` — a rollup of `OrderItems.status` values, stored for dashboard/list-view performance instead of aggregating on every read.
3. `restaurant_id` duplication described above.

Nothing here is over-normalized for theoretical purity — e.g., `Floors` was kept as a table (not collapsed into a `RestaurantTables.floor_name` string) specifically because it's admin-managed and reused, which *is* a normalization concern, not a stylistic one.

---

## G. Constraints

**Primary Keys:** every table has a UUID surrogate `id` as PK (listed in Section D).

**Foreign Keys:** all listed in Section D's tables; on delete, use `RESTRICT` for anything with financial/historical implications (`MenuItems`, `Users`, `RestaurantTables` referenced by `OrderItems`/`DiningSessionTables`/etc.) — you soft-delete instead of hard-deleting these.

**UNIQUE constraints:**
- `Users(restaurant_id, email)`, `Users(restaurant_id, phone)` — unique per restaurant, not globally.
- `RestaurantTables(restaurant_id, table_number)` — unique per restaurant.
- `Floors(restaurant_id, name)`, `MenuCategories(restaurant_id, name)` — unique per restaurant.
- `MenuItems(restaurant_id, category_id, name)` — unique per restaurant+category.
- `DiningSessions(restaurant_id, session_number)`, `Orders(restaurant_id, order_number)`, `Bills(restaurant_id, bill_number)` — unique per restaurant, not globally.
- `Orders.dining_session_id`, `Bills.order_id` — unique (enforces the 1:1 relationships).
- `DiningSessionTables(table_id)` **partial unique where `released_at IS NULL`** — the concurrency guard from Section D.6.

**NOT NULL:** all identifying, foreign-key, and financial-amount columns are NOT NULL (listed per table above); free-text/optional fields (`description`, `special_instructions`, `discount_reason`, `image_url`, `reference_number`) are nullable.

**CHECK constraints (recommended, not yet SQL):**
- `OrderItems.quantity > 0`
- `Payments.amount > 0`
- `Bills.total_amount >= 0`
- `RestaurantTables.status IN ('AVAILABLE','OCCUPIED','BILL_REQUESTED','PAYMENT_PENDING')`
- Equivalent CHECK/enum-style constraints for every status/enum column listed in Section H.

**DEFAULTs:** `created_at`/`updated_at` default to `now()`; `is_active`/`is_available` default `TRUE`; `status` columns default to their initial state (`NEW`, `AVAILABLE`, `ACTIVE`, `PENDING` as appropriate); `quantity` defaults to `1`; `discount_amount`/`tax_amount` default `0`.

---

## H. Status Design

| Entity | Column | Values | Type | Why |
|---|---|---|---|---|
| RestaurantTables | status | AVAILABLE, OCCUPIED, BILL_REQUESTED, PAYMENT_PENDING | VARCHAR + CHECK | Fixed, small, no attributes of its own — a table |
| DiningSessions | status | ACTIVE, BILLED, COMPLETED, CANCELLED | VARCHAR + CHECK | Same reasoning |
| Orders | status | NEW, IN_PROGRESS, PARTIALLY_READY, READY, SERVED, BILLED, CANCELLED | VARCHAR + CHECK | Denormalized rollup, not the kitchen source of truth |
| OrderItems | status | NEW, ACCEPTED, PREPARING, READY, SERVED, CANCELLED | VARCHAR + CHECK | **Source of truth** for kitchen workflow — this is where "Pizza PREPARING, Coke READY" actually lives |
| Bills | status | PENDING, PARTIALLY_PAID, PAID, CANCELLED | VARCHAR + CHECK | Derived from Payments but stored for fast lookups |
| Payments | status | PENDING, SUCCESS, FAILED, REFUNDED | VARCHAR + CHECK | Individual transaction outcome |

**Why Order status *and* OrderItem status both exist (this was explicitly asked):** kitchen operations happen per item — one dish can be `READY` while another is still `PREPARING` — so the granular truth must live on `OrderItems`. But a waiter or manager dashboard listing "all open orders" shouldn't have to aggregate every item's status on every page load. `Orders.status` is a maintained rollup (e.g., `PARTIALLY_READY` once at least one item is `READY` and at least one isn't) — a deliberate, explained denormalization, not duplicated business logic.

None of these get a lookup table: they're small, fixed, and have no independent attributes (no description text, no per-restaurant configuration, no relationships to other entities). If you ever need per-restaurant customization of statuses (e.g., a restaurant wants a custom "AWAITING_APPROVAL" order state), that would tip the balance toward a lookup table — not needed today.

---

## I. Audit Design

| Table | created_at | updated_at | created_by/updated_by | Soft delete |
|---|---|---|---|---|
| Restaurants | ✔ | ✔ | — | not needed (tenant deactivation via `is_active`) |
| Users | ✔ | ✔ | — | ✔ (`deleted_at`) — staff history must stay attached to past orders/bills |
| Floors, RestaurantTables, MenuCategories, MenuItems | ✔ | ✔ | optional (`updated_by` useful for MenuItems price-change accountability) | via `is_active`, not hard delete — historical `OrderItems` still reference them |
| DiningSessions, Orders, Bills | ✔ | ✔ | ✔ (`opened_by`/`created_by`/`generated_by`) | **never** — financial/order records are never deleted, only moved to `CANCELLED` status |
| OrderItems, Payments | ✔ | ✔ (OrderItems only) | implicit via parent | **never** — same reasoning |

**Reasoning:** audit fields are added where accountability or debugging value is real — not blanket-applied. Lookup-ish reference tables (`Floors`, `MenuCategories`) get basic timestamps but not full `created_by`/`updated_by`/soft-delete machinery unless there's a concrete need. Financial and transactional records (`Orders`, `OrderItems`, `Bills`, `Payments`, `DiningSessions`) are explicitly designed to be **immutable once created except via status transitions** — cancel, don't delete. This is both a data-integrity requirement and, not incidentally, exactly what most tax/audit regulations require of POS systems.

---

## J. Table vs Column Decisions

| Concept | Table or Column? | Decision | Reason |
|---|---|---|---|
| Order status | Column | `Orders.status` | Fixed set, denormalized rollup, no independent data |
| Order item status | Column | `OrderItems.status` | Fixed set; this is the real per-item kitchen state |
| Payment method | Column | `Payments.payment_method` | Only 3 fixed values, no attributes — becomes a table only if you need per-method config later |
| Payment status | Column | `Payments.status` | Fixed set, transaction-scoped |
| Table status | Column | `RestaurantTables.status` | Fixed set, derivable/denormalized |
| User role | Column | `Users.role` | Only 4 fixed roles, no per-user multiplicity, no permission matrix requested |
| Category | **Table** | `MenuCategories` | Has its own attributes (display order, active state) and a real one-to-many relationship to items |
| Restaurant | **Table** | `Restaurants` | Genuine entity, root of multi-tenancy |
| Floor | **Table** | `Floors` | Admin-managed, named, reused by many tables — a real reference entity, not a fixed enum |
| Menu item availability | Column | `MenuItems.is_available` | Simple boolean toggle, no history requirement stated |
| Tax type | Column (for now) | `Bills.tax_amount` (computed amount, not a type) | No requirement for multiple configurable tax rates/rules yet; if you later need per-item tax categories (GST slabs, etc.), *that* would justify a `TaxRates` table |
| Discount type | Column (for now) | `Bills.discount_amount` + `discount_reason` | Current requirement is just "apply permitted discounts" — no reusable rule engine requested |

---

## K. Final Recommended Schema

**Essential tables (12):** Restaurants, Users, Floors, RestaurantTables, DiningSessions, DiningSessionTables, MenuCategories, MenuItems, Orders, OrderItems, Bills, Payments.

**Relationships summary:**
```
Restaurants 1─N Users
Restaurants 1─N Floors
Floors 1─N RestaurantTables
DiningSessions N─M RestaurantTables (via DiningSessionTables, session-scoped)
DiningSessions 1─1 Orders
MenuCategories 1─N MenuItems
Orders 1─N OrderItems
MenuItems 1─N OrderItems (historical reference only)
Orders 1─1 Bills
Bills 1─N Payments
```

**Deferred, not built yet:** Roles, PaymentMethods (as a table), OrderStatusHistory, DiscountRules, SyncQueue/SyncLogs/ConflictRecords, Permissions/RolePermissions.

---

## L. What NOT to Build (Yet)

- **A Roles table / role-permission matrix** — no requirement describes per-user multiple roles or configurable permissions. A `role` column enforced in the application layer is correct today.
- **PaymentMethods, OrderStatuses, PaymentStatuses, TableStatuses as tables** — all fixed, small, attribute-less sets; enums with CHECK constraints are the right call.
- **A generic ItemAvailability history table** — you weren't asked to track *when* an item became unavailable, only whether it currently is.
- **A configurable Discount/Tax rules engine** — current requirement is "apply permitted discounts," which two columns on `Bills` satisfy.
- **SyncQueue, SyncLogs, ConflictRecords, OfflineOrders, OfflinePayments** — premature. The core schema is already sync-ready (UUID PKs, timestamped rows, status-based state machines) without dedicated sync tables. Build these only once you're actually implementing the sync engine (see Feature 2 below).
- **A generic OrderStatusHistory / audit-log table for every status change** — nice for analytics later, not required by any workflow described. Add it when you actually need "how long did each order sit in PREPARING" reporting.
- **Permanent table merging** — explicitly rejected; `DiningSessionTables` gives you the merge behavior without ever mutating `RestaurantTables` rows.

---

## Feature 1 — Multiple Physical Tables → One Dining Session (Detail)

- **Is `DiningSessions` necessary?** Yes — it's the only entity that represents "one customer group," decoupled from table count. Without it, you'd have to invent an artificial "primary table" for a merged group and awkwardly link the others to it, which conflates a physical asset with a billing/ordering concept.
- **Is `DiningSessionTables` necessary?** Yes — it's a genuine many-to-many relationship (session ↔ tables) that is *time-bounded* (`assigned_at`/`released_at`), which a single FK column on either side cannot express.
- **How are physical tables associated with a session?** Through open (`released_at IS NULL`) rows in `DiningSessionTables`.
- **How is one order associated with the session?** `Orders.dining_session_id`, enforced unique — one order per session, items added to it over time via new `OrderItems` rows.
- **How is one bill associated with the order/session?** `Bills.order_id`, enforced unique — the bill is reached via the order, not directly via the session, since the order is already the 1:1 anchor.
- **How are tables released after payment?** The application sets `released_at = now()` on all open `DiningSessionTables` rows for that session, sets `RestaurantTables.status = 'AVAILABLE'` on each, and sets `DiningSessions.status = 'COMPLETED'` — all in one transaction.
- **How is concurrent assignment prevented?** The partial unique index on `DiningSessionTables(table_id) WHERE released_at IS NULL` (Section D.6) — the database itself rejects a second concurrent "open" assignment of the same table, regardless of what the application layer does or doesn't check first.
- **How does merging stay temporary rather than permanent?** Nothing about `RestaurantTables` ever changes to reflect a merge — no `merged_with_table_id`, no group ID stamped onto the table row. The *only* place the grouping exists is the session-scoped junction table, which naturally becomes historical (closed rows) once the session ends. Table 2 is immediately eligible for a brand-new, unrelated session the moment its row is released.

---

## Feature 2 — Offline POS → Local Database → Cloud Synchronization (Detail)

**Recommended architecture:** POS devices talk only to a **Local POS API backed by a Local Database** at the restaurant. That local database is the operational source of truth while offline. A separate **Synchronization Layer** pushes/pulls changes to a **Cloud API / Cloud Database** whenever connectivity is available. Devices never talk to the cloud database directly — this keeps the local restaurant fully operational regardless of internet state, and it means the sync layer can be built, tested, and even swapped out later without touching how waiters/cooks/cashiers interact with the system.

**Local database role:** authoritative for real-time operations (table assignment, orders, kitchen workflow, billing, payments) during the current shift/connectivity gap.

**Cloud database role:** authoritative long-term store, reporting, multi-branch aggregation, and the eventual system of record once synced.

**Synchronization direction:** primarily local → cloud (restaurant operations happen locally first); cloud → local is needed mainly for reference data pushed down to branches (e.g., a menu price change made centrally, new user accounts) rather than transactional data.

**Identifier strategy:** UUIDs (v7 preferred, or ULIDs) as primary keys everywhere, generated **at the point of creation** — on the device or local server, before any sync happens. This is what makes offline record creation collision-free: two different restaurants' local servers, or even two devices at the same restaurant, can never generate the same PK, so there's no reconciliation step needed for identity itself. Human-readable sequence numbers (`order_number`, `bill_number`, `session_number`) are separate columns, generated per-restaurant and only need to be unique *within* that restaurant — a brief numbering gap or reorder during sync recovery is cosmetically acceptable and far simpler than trying to keep them globally sequential across a distributed system.

**Which sync-readiness columns to add now (and why this avoids a redesign later):**
- `updated_at` (already present on every table) — doubles as the basis for last-write-wins conflict resolution and "what changed since last sync" queries.
- A single `sync_status` column (`SYNCED`, `PENDING`, `FAILED`) added to the tables that actually originate offline — `DiningSessions`, `Orders`, `OrderItems`, `Bills`, `Payments`. This is enough to answer "what still needs to go to the cloud" without a separate queue table.
- Optionally, an `origin_device_id` column on the same set of tables, useful for debugging and for tie-breaking if two devices ever produce conflicting writes for the same row (shouldn't happen given the concurrency design in Feature 1, but cheap to have).

**Why no SyncQueue/SyncLogs/ConflictRecords table yet:** those tables model *process*, not *data* — they track the mechanics of a sync engine that doesn't exist yet. Adding them now means guessing at retry counts, backoff timers, and conflict-resolution schemas before you've built or tested the engine that would use them. The `sync_status` column approach lets the sync engine scan for `PENDING`/`FAILED` rows across the known transactional tables — which is sufficient for a first working sync implementation — and you can introduce a dedicated `SyncLog` table later purely as an operational/debugging aid without changing anything about the core schema.

**Idempotency:** guaranteed structurally by UUID PKs — the cloud API can safely upsert-by-id, so a retried sync request for the same record is a no-op rather than a duplicate.

**Ordering/dependencies between related records during sync:** respect the natural FK dependency chain — `DiningSession` → `Order` → `OrderItems` → `Bill` → `Payments`. The sync layer should push a record only after its parent has successfully synced (or push them together in one batch/transaction against the cloud API), which the FK structure already encodes; nothing extra needs to be added to the schema to express this — it falls straight out of the foreign keys that already exist.

**Partial synchronization failure:** because every table already carries `sync_status`, a failure at any step (e.g., Bill synced, Payment failed) leaves an inspectable, queryable trail — the failed row is still `PENDING`/`FAILED` and retryable — without needing a separate failure-tracking table.

**Historical data preservation across sync:** unaffected by any of this — `OrderItems.unit_price` was already snapshotted locally at order time, so whatever price the cloud's `MenuItems` table currently shows is irrelevant to a synced historical order. This was true before sync existed and needs no special sync-time handling.

**What to postpone until implementation:** the actual sync engine/worker, retry/backoff policy, a dedicated `SyncLog` table (if you want one for observability), and any conflict-resolution UI. None of these require schema changes beyond the `sync_status`/`origin_device_id` columns already included above — which is the concrete sense in which this schema is "sync-ready without a redesign."

---

## Feature 3 — Kitchen Order Output (KDS or Kitchen Printer)

### Core principle, stated first

`Orders` and `OrderItems` (Sections D.9–D.10) already fully describe the order and its kitchen-progress state (`OrderItems.status`), and neither table has any column referencing a printer, a KDS, or a device. That's intentional and it doesn't change here. **How** the kitchen finds out about an order — paper, screen, or a person walking over and telling them — is an *output/delivery* concern layered on top of the order, never a property of the order itself. A restaurant with literally no printer and no KDS still works: staff read/update `OrderItems.status` straight from the app on any tablet, and nothing below is required.

Everything in this section is therefore **optional infrastructure that sits beside `Orders`/`OrderItems`, never inside them.**

### Analysis: what actually needs modeling?

Three distinct questions hide inside "KDS or printer":

1. **Where should a given item's ticket go?** (routing) — e.g., pizzas to the pizza-station printer, drinks to the bar screen. This only matters once a restaurant has *more than one* output destination.
2. **What physical output mechanism does a restaurant/station use?** (capability) — printer, KDS, both, or neither.
3. **Did the ticket actually get delivered, and can it be reprinted?** (delivery tracking) — this is the one place printing is inherently unreliable (paper jams, printer offline, screen disconnected) in a way that order data itself is not.

Each has a different, right-sized answer below.

### Question 1 & 2 — Routing and capability: `KitchenStations` (optional, not "essential")

**Recommendation:** a single lightweight `KitchenStations` table, used **only if** a restaurant has more than one kitchen output destination. A restaurant with one printer, one KDS, or nothing at all needs zero rows in this table — see the fallback below.

| Why a table, not just a column? | A "station" (Grill, Pizza Oven, Bar, Dessert Counter) is a genuine admin-managed entity: it has a name, an output type, and connection details, and it's *referenced by* multiple menu categories — a real many-to-one relationship, the same justification already used for `Floors` in Section J. |
|---|---|
| Is it essential? | **No — optional.** Small, single-output restaurants don't need it at all (see fallback). It only earns its place once routing becomes genuinely multi-destination. |
| Would a simpler column suffice for the simple case? | **Yes.** For a restaurant with exactly one output (or none), a single column on `Restaurants` — `kitchen_output_mode`: `NONE`, `PRINTER`, `KDS`, `BOTH` — plus a small `kitchen_output_config` (connection string/IP/device token) is sufficient. No table needed. |

**`KitchenStations`** (only created/populated for multi-station restaurants):

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Station identifier |
| restaurant_id | UUID | NOT NULL | | FK → Restaurants.id | | | Tenant scope |
| name | VARCHAR(100) | NOT NULL | | | UNIQUE per restaurant | | e.g. "Pizza Station", "Bar" |
| output_type | VARCHAR(20) | NOT NULL | | | | 'PRINTER' | 'PRINTER','KDS','BOTH' |
| connection_config | TEXT | NULL | | | | NULL | Printer IP/name or KDS device token — opaque to the schema, interpreted by the output service |
| is_active | BOOLEAN | NOT NULL | | | | TRUE | Disable a station without deleting routing history |
| created_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |
| updated_at | TIMESTAMPTZ | NOT NULL | | | | now() | Audit |

**Routing FK:** `MenuCategories` gains one **nullable** column: `kitchen_station_id UUID NULL REFERENCES KitchenStations.id`. Nullable is the whole point — `NULL` means "use the restaurant's single default output" (or "no kitchen output at all" for a fully manual restaurant), so a restaurant that never touches `KitchenStations` is unaffected. This is added to `MenuCategories`, not `MenuItems` or `OrderItems` — routing is a menu-management decision (which stations exist and what they handle), not something that needs to vary per line item, and putting it on the category avoids repeating the same station assignment on every item.

No FK is added to `Orders` or `OrderItems` at all. At the moment a ticket needs to be produced, the output service computes routing by joining `OrderItems → MenuItems → MenuCategories → KitchenStations` — the order data stays completely unaware that stations exist.

### Question 3 — Delivery tracking: `KitchenTickets` (optional, recommended once printing is actually implemented)

**The problem this solves:** printing/display delivery can fail in ways order data never should. If `OrderItems.status` depended on "did it print," a jammed printer would silently corrupt kitchen workflow. Keeping delivery tracking in a separate table means a failed print is just a failed print — visible, retryable, reprintable — and never touches the correctness of the order itself.

**Is it essential?** No. The system works without it — the output service can print/display "fire and forget" straight from an `OrderItems` query with no persistence at all. It's recommended for production because reprinting a kitchen ticket ("the printer jammed, print it again") is a near-universal real-world need, and without a record of what was already sent, a reprint either duplicates unrelated items or requires re-deriving state that's already been mutated (e.g., items may have moved to `PREPARING` by then).

**Why a snapshot rather than a live join at reprint time:** by the time someone asks for a reprint, item names/quantities on the live order might already differ from what was first sent (e.g., more items added since). The ticket should show what was sent *at that dispatch*, so its content is snapshotted — the same historical-snapshot pattern already used for `OrderItems.unit_price`.

**Granularity — one ticket per dispatch event, not per order:** because waiters "add additional items to an existing order" over time, and each addition should only print the *new* items rather than reprinting the whole order, a ticket represents one send-to-kitchen event for one station, not the order as a whole. One order can therefore have several `KitchenTickets` over its life (initial round to two stations = 2 tickets; a later added drink = 1 more ticket to the bar station).

| Column | Data Type | NULL? | PK | FK | UNIQUE | DEFAULT | Description |
|---|---|---|---|---|---|---|---|
| id | UUID | NOT NULL | PK | | | gen_uuid() | Ticket identifier |
| order_id | UUID | NOT NULL | | FK → Orders.id | | | Parent order |
| kitchen_station_id | UUID | NULL | | FK → KitchenStations.id | | NULL | NULL = restaurant's single default output |
| output_type | VARCHAR(20) | NOT NULL | | | | | 'PRINTER' or 'KDS' — which channel this specific ticket went to |
| content_snapshot | TEXT/JSON | NOT NULL | | | | | Items, quantities, special instructions, table/session number, waiter name — frozen at dispatch time |
| status | VARCHAR(20) | NOT NULL | | | | 'PENDING' | 'PENDING','SENT','FAILED','ACKNOWLEDGED' — delivery state, independent of `OrderItems.status` |
| sent_at | TIMESTAMPTZ | NULL | | | | NULL | When dispatched to the printer/KDS |
| acknowledged_at | TIMESTAMPTZ | NULL | | | | NULL | Printer confirmed / KDS staff acknowledged, if the hardware supports it |
| created_by | UUID | NOT NULL | | FK → Users.id | | | Waiter/system that triggered the send |
| created_at | TIMESTAMPTZ | NOT NULL | | | | now() | Also serves as "reprint history" — a manual reprint is just a new row with the same content_snapshot |

No junction table to individual `OrderItems` is needed — `content_snapshot` is a frozen copy for display/audit/reprint purposes, not something that needs relational queries against live order items.

### What NOT to build here

- **A generic `Devices` table separate from `KitchenStations`** — unnecessary unless one station is ever backed by more than one physical printer/screen (e.g., redundant failover hardware). Fold connection details into `KitchenStations.connection_config` until that need is real.
- **A `Printers` table distinct from KDS devices** — same reasoning; `KitchenStations.output_type` already distinguishes them, and both are just "a destination this restaurant sends tickets to."
- **A junction table between `KitchenTickets` and `OrderItems`** — the snapshot approach avoids needing one; add it only if you later need to query "which specific ticket did this line item go out on" relationally rather than by reading the snapshot.
- **Any FK from `Orders`/`OrderItems` to output infrastructure** — this is the one non-negotiable boundary. Adding e.g. `OrderItems.printer_id` would couple the order model to a specific restaurant's hardware setup and break the "must work independently of KDS/printer/neither" requirement outright.
- **Mandatory `KitchenStations` rows for every restaurant** — a restaurant with no stations configured simply uses the `Restaurants.kitchen_output_mode` fallback, or nothing at all if staff work entirely off the app screen.

### Decision summary

| Setup | What's used |
|---|---|
| No printer, no KDS (fully manual) | Nothing — staff update `OrderItems.status` directly in the app. Zero new tables/rows. |
| One printer OR one KDS, single output | `Restaurants.kitchen_output_mode` + `kitchen_output_config` columns. No `KitchenStations` row needed. |
| Multiple stations (e.g., pizza printer + bar screen) | `KitchenStations` rows + `MenuCategories.kitchen_station_id` routing. |
| Production-grade, any of the above | Add `KitchenTickets` for delivery tracking and reprints. |

In every case, `Orders` and `OrderItems` are untouched — the output mechanism can change, be added, removed, or upgraded from printer to KDS at any point without a single migration to the core order tables.
