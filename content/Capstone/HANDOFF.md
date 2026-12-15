# Innospec Inventory Management System Technical and Operational Handoff

> Handing over an active oilfield chemical inventory system requires bridging physical yard mechanics with automated software state. Field operators measuring bulk tank strap depths in Criner and Chickasha need immediate gallon balances, while managers require verifiable billing month audit trails and clean Excel spreadsheets without accidental data loss.

Key operational notes:
- physical yard inventory spans bulk tanks, totes, drums, and pails across multiple Oklahoma facilities
- SQLite WAL mode ensures concurrent read access across web dashboards and mobile scanners without database locking
- safe administrative reset routines protect core chemical product definitions and yard stations while zeroing operational stock levels

## System Overview and Innospec Chemical Context

To start off on the operational background, Innospec Oilfield Specialties formulates, stores, and distributes specialty production chemicals across regional oil and gas basins. Managing chemical inventory in this environment differs fundamentally from standard retail warehousing because products move through distinct container package geometries:
$1$) Bulk storage tanks ($5000$ to $10000$ gallons). Fixed yard infrastructure requiring physical tape strapping calibrations.
$2$) Intermediate bulk containers ($275$ and $330$ gallon totes). Portable poly tanks encased in steel cages used for direct field delivery.
$3$) Standard steel and poly drums ($55$ gallons). Packaged units staged on containment pallets for localized treatment jobs.
$4$) Utility pails ($5$ gallons). Specialty additives, antifoams, and concentrated scale inhibitor batches.

Before starting any application code, we observed that field yards operate under harsh, high-tempo conditions where operators cannot waste time navigating multi-tiered menu hierarchies. The two primary operating nodes documented here are Criner Yard (abbreviation code CRN, the central blending and warehouse operations hub in McClain County, Oklahoma) and Chickasha Yard (abbreviation code CHK, the bulk transfer logistics station in Grady County, Oklahoma). Additional staging locations include Midland Bay (MDL) and El Reno Facility (ELR).

The inventory catalog covers core oilfield chemical families:
- demulsifiers (such as DMO-$3510$) for rapid oil-water phase separation across gathering lines and separator batteries
- scale inhibitors (such as GSW-$1930$) for continuous downhole injection preventing barium and calcium carbonate scaling
- corrosion inhibitors (such as PCO-$5150$) forming protective amine barrier films inside high-pressure production flowlines
- industrial surfactants (such as TruClean $2000$ and Surfactant Blend A) for equipment cleaning and well washdown
- bulk process acids and bases (including $32\%$ Hydrochloric Acid and Caustic Soda Solution) for pH trimming

Instead of maintaining disconnected spreadsheets at each facility, this platform centralizes on-hand container counts, physical gallon volumes, and material movements into an auditable ledger.

![Innospec Inventory Command Center Dashboard](./screenshots/01_dashboard.png)

Figure 1: Cleaned command center dashboard showing active billing month selection, top chemical usage proportions, 45-day operational reserve status, and monthly usage burn rates.

## Deployment and System Architecture

The application runs as a self-contained Next.js service on dedicated Linux host infrastructure. The architecture deliberately avoids heavy distributed microservices or cloud database subscription dependencies, relying instead on a high-concurrency local SQLite engine operating under write-ahead logging (WAL).

Deployment specifications:
- Runtime framework: Next.js $16.3.6$ on Node.js $26.7.0$ with React $19.2.8$ and TypeScript $5$
- UI styling and components: Tailwind CSS $4$ with Radix UI slot primitives and Lucide icons
- Local application port: $9030$ bound strictly to internal loopback $127.0.0.1$
- Process supervisor: systemd user service `innospec-inventory.service`
- Local web server and reverse proxy: Caddy reverse proxy routing inbound traffic to localhost port $9030$
- Public edge access: Cloudflare tunnel providing TLS encryption and edge termination at `https://capstone.somethingsomething.fyi`
- Database engine: SQLite $3$ managed via `better-sqlite3` ($13.0.3$) at path `data/inventory.db`

### systemd Service Configuration

The production server lifecycle is managed by systemd under the user session. The unit file resides at `~/.config/systemd/user/innospec-inventory.service`:

```ini
[Unit]
Description=Innospec Chemical Inventory Store System
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/innospec-inventory-system
Environment=NODE_ENV=production
Environment=PORT=9030
Environment=NEXT_PUBLIC_APP_URL=https://capstone.somethingsomething.fyi
Environment=PATH=$HOME/.nvm/versions/node/v26.7.0/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=$HOME/.nvm/versions/node/v26.7.0/bin/npm run start -- -p 9030 -H 127.0.0.1
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
```

To manage the running service via terminal:
```bash
# Check service status and recent journal logs
systemctl --user status innospec-inventory.service

# Restart the application service after code builds
systemctl --user restart innospec-inventory.service

# View live log output
journalctl --user -u innospec-inventory.service -f
```

### SQLite Engine and Concurrency PRAGMAs

Because both warehouse desktop terminals and mobile scanners write to `data/inventory.db` concurrently, the database connection in `src/lib/db.ts` enforces four critical SQLite PRAGMAs on initialization:
- `journal_mode = WAL`: enables write-ahead logging so read transactions never block write transactions
- `busy_timeout = 5000`: instructs SQLite to wait up to $5000$ milliseconds before throwing a database locked error
- `synchronous = NORMAL`: provides crash resilience while avoiding disk flush bottlenecks on every commit
- `foreign_keys = ON`: strictly enforces relational integrity across containers, transactions, and chemical records

```typescript
const db = new Database(DB_PATH);
db.pragma("journal_mode = WAL");
db.pragma("busy_timeout = 5000");
db.pragma("synchronous = NORMAL");
db.pragma("foreign_keys = ON");
```

## Operational Roles and Access Guide

The platform structures user permissions around five real-world operational roles defined in `src/lib/auth-types.ts` and enforced via session authentication in `src/lib/auth-guard.ts`.

Role Breakdown:
$1$) Administrator: System controller. Owns user provisioning, invitation token dispatch, yard station creation, database maintenance, and emergency inventory reset routines. Has unrestricted access across all system tabs.
$2$) Inventory Manager: Procurement lead. Owns chemical catalog entries, adjusts arbitrary reorder points, provisions batch QR label sheets, authorizes inbound commercial freight, and reconciles monthly usage against billing periods.
$3$) Yard Operator: Floor technician. Default active user identity Evan Perkins (`usr-evan`). Conducts daily yard container counts, operates mobile camera QR scanners, records tank strapping tape measurements, and logs field usage or tote returns.
$4$) Logistics Driver: Transport technician. Executes inter-yard transfers between Criner, Chickasha, and Midland, records bulk delivery transfers, and verifies bill of lading references without requiring oilfield rig identifiers.
$5$) Auditor: Quality control inspector. Inspects immutable transaction ledger trails, validates billing month gallon usage, reviews stock discrepancy flags, and downloads Excel balance reports. Read-only permissions on operational data.

### Operational Permissions Matrix

```text
Feature / Action        | Admin | Manager | Operator | Driver | Auditor
-----------------------+-------+---------+----------+--------+--------
View Dashboard         | Yes   | Yes     | Yes      | Yes    | Yes
Quick-Add Inbound/Usage| Yes   | Yes     | Yes      | No     | No
Direct Container Counts| Yes   | Yes     | Yes      | No     | No
Tank Strapping Dips    | Yes   | Yes     | Yes      | No     | No
Inter-Yard Transfers   | Yes   | Yes     | Yes      | Yes    | No
QR Scanner & Mobile    | Yes   | Yes     | Yes      | Yes    | Read
Batch QR Code Generator| Yes   | Yes     | Read     | No     | Read
Audit Ledger Inspection| Yes   | Yes     | Yes      | Read   | Yes
Audit Ledger Edit Tx   | Yes   | Yes     | No       | No     | No
Excel Report Export    | Yes   | Yes     | Yes      | Read   | Yes
Excel Report Import    | Yes   | Yes     | No       | No     | No
Yard Station Setup     | Yes   | Yes     | Read     | Read   | Read
Chemical Reorder Rates | Yes   | Yes     | Read     | No     | Read
Safe Inventory Reset   | Yes   | No      | No       | No     | No
User & Token Management| Yes   | No      | No       | No     | No
```

![Admin User Permissions Matrix and Safe Inventory Reset Routine](./screenshots/06_admin_management.png)

Figure 6: Administrative console displaying registered operational accounts, invite issuance controls, role capability matrix, and safety-gated inventory data reset tools.

## Complete Yard Workflows

![Innospec Inventory Multi-Container Search and Table](./screenshots/02_inventory.png)

Figure 2: Inventory master view showing dynamic billing month selector, container count columns, packaging SKUs, and sortable headers across Oklahoma storage yards.

### Workflow $1$: Inbound Stock

When transport tankers or flatbed freight trucks deliver chemical stock to Criner or Chickasha, operators record the receipt through the inventory interface:
- navigate to Inventory view and click the quick-add button (+ Inbound Stock)
- select the target chemical product and destination yard (for example, Criner Yard)
- choose the package geometry: Bulk Tank, $330$-gallon Tote, $275$-gallon Tote, $55$-gallon Drum, or $5$-gallon Pail
- enter container count and received gallon volume
- provide freight bill of lading reference (such as BOL-$44109$) and receiving notes
- submit the form

![Quick Add Modal with Collapsible QR Scanner and Inbound Outbound Colors](./screenshots/03_quick_add_modal.png)

Figure 3: Quick stock log modal featuring a collapsible QR code scanner and tag simulator, green inbound receipt styling, red outbound usage actions, and direct physical count options.

The backend increments `quantity_gallons` on the container record:
$$
Q_{\text{new}} = Q_{\text{prev}} + Q_{\text{received}}
$$
If the container package previously did not exist, the service creates the container record automatically with the derived SKU and associates it with the yard station.

### Workflow $2$: Outbound Stock

Chemical usage for wellhead batch treating, continuous capillary line injection, or pipeline descaling is recorded through Outbound Stock:
- click Log Usage from the quick-action modal or inventory table row
- enter the drawn volume in gallons and container count pulled
- enter the job reference ticket (such as JOB-$9042$) and destination well name
- submit the record

The application calculates the updated volume:
$$
Q_{\text{new}} = \max(0, Q_{\text{prev}} - Q_{\text{drawn}})
$$
If $Q_{\text{new}} \le 0.5 \times \text{ReorderPoint}$, the container status shifts immediately to reorder. If $Q_{\text{new}} \le \text{ReorderPoint}$, the status shifts to low stock, raising warning flags on the central dashboard.

### Workflow $3$: Direct Container Counts and Physical Auditing

During weekly yard walks, operators verify physical on-hand containers against system balances:
- open Quick-Add modal and select the Physical Count / Adjustment tab
- input the actual physical container count observed on the yard pad
- input the total measured gallons (or accept the package calculated capacity)
- record the verification reason (such as Weekly Criner Yard Floor Walk)

The backend directly assigns the container balance and registers an audit transaction:
```typescript
db.prepare(`
  UPDATE containers 
  SET quantity_gallons = ?, container_count = ?, status = ?, last_updated = ?
  WHERE id = ?
`).run(newQty, containerCount, newStatus, timestamp, containerId);
```

### Workflow $4$: QR Generator and Mobile Scanner

To eliminate manual typing errors on mobile phones and tablets, the system generates standardized QR codes and decodes them through the device camera.

SKU Derivation Mechanics:
When generating QR tags or importing records, the engine derives composite SKUs from base chemical names and container types:
- $55$-gallon Drum maps to suffix `-DRUM` (for example, `DMO-3510-DRUM`)
- $275$-gallon Tote maps to suffix `-275T` (for example, `DMO-3510-275T`)
- $330$-gallon Tote maps to suffix `-330T` (for example, `DMO-3510-330T`)
- Bulk Tank maps to suffix `-BULK` (for example, `DMO-3510-BULK`)
- $5$-gallon Pail maps to suffix `-PAIL` (for example, `DMO-3510-PAIL`)

Scanning Resolution:
When an operator scans a QR code using `useWebScanner` on a phone camera:
- the scanner decodes the QR string payload
- `resolveDefaultGallons(code)` maps the container type directly to standard volume ($330$, $275$, $55$, $5$, or $8000$ gallons)
- the application automatically opens the quick-action modal with container SKU, chemical ID, and default volume pre-populated

```typescript
function resolveDefaultGallons(code: string): number {
  const clean = code.trim().toUpperCase();
  if (clean.includes("BULK") || clean.includes("TANK")) return 8000;
  if (clean.includes("330")) return 330;
  if (clean.includes("275")) return 275;
  if (clean.includes("DRUM") || clean.includes("55")) return 55;
  if (clean.includes("PAIL") || clean.includes("5-GAL")) return 5;
  return 275;
}
```

### Workflow $5$: Tank Strapping Calibration

Bulk tanks at Criner Yard (such as tank T-$101$ holding Caustic Soda Solution) cannot be placed on scales. Operators climb the tank walkway and drop an innage gauge tape from the top hatch down to the tank bottom.

Calibration calculation:
- Total tank shell height: $120$ inches
- Total rated volume: $10000$ gallons
- Volumetric strapping factor: $83.33$ gallons per inch of liquid depth

Formula for volume calculation from depth $d$ in inches:
$$
V(d) = d \times 83.33\text{ gallons}
$$
For example, take a measured dip depth of $63$ inches:
$$
V(63) = 63 \times 83.33 = 5250\text{ gallons}
$$
In the Strapping Calibration module:
- select bulk tank identifier (such as T-$101$)
- enter measured depth reading in inches
- system computes strapped volume via linear interpolation against the database calibration points in `strapping_tables`
- clicking Record Dip updates `containers.quantity_gallons` and writes an audit transaction with type `adjustment`

### Workflow $6$: Inter-Yard Transfers

When Chickasha Yard experiences high demand for demulsifier, stock is transferred from Criner Yard:
- navigate to Transfers page (`/transfers`)
- select source yard (Criner Yard, CRN) and destination yard (Chickasha Yard, CHK)
- select chemical (such as DMO-$3510$ Demulsifier) and container packaging ($330$-gallon Tote)
- specify number of containers ($2$ totes) and total gallons ($660$ gallons)
- submit transfer

The database executes the transfer inside an atomic SQLite transaction:
```typescript
db.transaction(() => {
  // 1. Debit origin container
  db.prepare("UPDATE containers SET quantity_gallons = quantity_gallons - ? WHERE id = ?")
    .run(transferGallons, sourceContainerId);
  // 2. Credit destination container
  db.prepare("UPDATE containers SET quantity_gallons = quantity_gallons + ? WHERE id = ?")
    .run(transferGallons, destContainerId);
  // 3. Record audit movement
  db.prepare(`
    INSERT INTO inventory_transactions (
      id, chemical_id, container_id, site_id, dest_site_id, tx_type, quantity_gallons,
      container_count, previous_quantity, new_quantity, reason, created_by, created_at
    ) VALUES (?, ?, ?, ?, ?, 'transfer', ?, ?, ?, ?, ?, 'Evan Perkins', datetime('now'))
  `).run(...);
})();
```
If either step fails, the entire transaction rolls back, preventing phantom stock losses in transit.

### Workflow $7$: Audit Ledger and Corrections

Every movement generates an immutable transaction row in `inventory_transactions`. 
Features of the Ledger view (`/ledger`):
- Billing Month Filter: Dynamic selection populated by `getAvailableBillingMonths()` (including $2026$-$11$, $2026$-$10$, $2026$-$09$, $2026$-$08$) allowing accounting teams to isolate transactions strictly for a specific billing cycle
- Site badges: Displays the $3$-letter yard code (`CRN`, `CHK`, `MDL`, `ELR`) directly alongside each movement card
- Supervisor Corrections: If an operator recorded a typo (such as logging $150$ gallons instead of $15$ gallons), authorized supervisors can update the transaction record directly, recording the correction reason and supervisor attribution while preserving the audit trail
- Two Export Options: Export Ledger (downloading filtered movements as an Excel spreadsheet) and Export Inventory (downloading point-in-time yard stock balances)

![Transaction Ledger Audit Trail and Filtered Export Controls](./screenshots/05_ledger_exports.png)

Figure 4: Audit ledger view showing station code badges, transaction type filters, billing month selector, inline edit dialogs, and filtered Excel export buttons.

### Workflow $8$: Yard Management and Station Codes

New operational yards can be registered without modifying source code via Yard Management (`/yards`):
- click Add New Facility
- input Yard Name (for example, Chickasha North Yard)
- input $3$-letter Station Code (for example, CHK)
- input Physical Address (for example, $104$ County Road $1290$, Chickasha, OK)
- submit facility

![Yard Facilities and Chemical Reorder Deficit Management](./screenshots/04_yard_management.png)

Figure 5: Dedicated yard management tab showing registered storage stations with documentation codes, container counts, chemical reorder point editors, and deficit calculations.

The station abbreviation code immediately becomes available across inventory filters, QR code generators, ledger badges, and Excel export reports.

### Workflow $9$: Excel Import and Export with Yard Identifiers

Innospec field staff exchange data with corporate systems via Microsoft Excel spreadsheets (`.xlsx`).

Export Specification:
- executed via `generateExcelReport()` and `generateLedgerExcelReport()` in `src/lib/services/export-service.ts`
- incorporates Yard Identifier (site code) column so multi-yard datasets can be filtered in pivot tables
- incorporates Container ID, Chemical Type, Container Type, Quantity of Containers, and Gallons On Hand
- strictly excludes proprietary chemical columns: Formula, CAS Number, Unit Cost, and Total Dollar Value are omitted from field yard exports to protect proprietary blends and pricing agreements

Import Specification:
- uploaded via `/api/inventory/import`
- parses uploaded Excel worksheets and searches for `Quantity of Containers` and `Gallons On Hand`
- updates container records by matching Container ID and Item SKU
- logs an administrative batch update entry in the ledger

## Maintenance and Database Management

### Schema Migrations and Initialization

Database migrations are defined in `src/lib/db.ts` within `initSchema()` and `runMigrations()`. The system inspects SQLite table metadata using `PRAGMA table_info` before executing non-destructive column additions:
- adds `container_count` column to `containers` table if absent
- adds `container_count` column to `inventory_transactions` table if absent
- verifies default seed users (including active yard operator Evan Perkins)
- verifies default multi-container package profiles for DMO-$3510$ across drums, totes, bulk tanks, and pails

To inspect table schema manually via command line:
```bash
sqlite3 data/inventory.db ".schema containers"
sqlite3 data/inventory.db "PRAGMA table_info(containers);"
```

### Safe Admin Inventory Reset

During operational handoff, testing, or seasonal changeovers, administrators need the ability to wipe test transactions and clear on-hand gallon balances without destroying the configured chemical catalog, yard stations, container packages, or user credentials.

The reset routine is implemented at `POST /api/admin/reset-inventory` and executed through the Admin Users interface:
- requires the explicit confirmation string `RESET_CONFIRM` in the request body
- resets all container records: sets `quantity_gallons = 0`, sets `status = 'reorder'`, and timestamps `last_updated`
- completely clears all records from `inventory_transactions` table
- strictly preserves all rows in `chemicals`, `sites`, `users`, `strapping_tables`, and `invitation_tokens`

Implementation in `src/lib/services/inventory-core.ts`:
```typescript
export function resetInventoryData(): { resetContainers: number; clearedTransactions: number } {
  const db = getDb();
  let resetContainers = 0;
  let clearedTransactions = 0;

  const runReset = db.transaction(() => {
    const cRes = db.prepare(`
      UPDATE containers 
      SET quantity_gallons = 0,
          status = 'reorder',
          last_updated = datetime('now')
    `).run();
    resetContainers = cRes.changes;

    const tRes = db.prepare("DELETE FROM inventory_transactions").run();
    clearedTransactions = tRes.changes;
  });

  runReset();
  return { resetContainers, clearedTransactions };
}
```

### Database Backup and Maintenance Checklist

To maintain database health and keep disk space optimized under WAL mode:
$1$) Force WAL checkpoint:
```bash
sqlite3 data/inventory.db "PRAGMA wal_checkpoint(TRUNCATE);"
```
$2$) Create an atomic snapshot backup while the system runs:
```bash
sqlite3 data/inventory.db ".backup 'data/inventory_backup_$(date +%Y%m%d).db'"
```
$3$) Verify SQLite file integrity:
```bash
sqlite3 data/inventory.db "PRAGMA integrity_check;"
```

Following these operational procedures ensures continuous uptime, accurate chemical balances across Criner and Chickasha yards, and auditable inventory tracking throughout production operations.
