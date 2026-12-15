# Group C Capstone Expo Q&A Notes

Devon Atrium Poster Session: Dec 9, 11:30 AM - 1:30 PM (Group C evaluation slot at 1:02 PM)
Live App: https://capstone.somethingsomething.fyi

## 1. Quick 15-Second Pitch

- Oilfield chemical yards used to track products in disconnected spreadsheets using only total gallons, so workers could not tell if 1,650 gallons meant five totes or thirty drums, and monthly billing close took too long.
- We built a live web and mobile inventory app that tracks stock by physical container type (bulk tanks, 330-gallon and 275-gallon totes, 55-gallon drums, and 5-gallon pails), pairs chemicals with package codes automatically, and logs every receipt, transfer, and usage in one shared audit trail.

## 2. Shared Q&A (Anyone Can Answer)

- Why paper QR labels instead of NFC or RFID tags? Metal drums, steel tote cages, and rough yard conditions make hardware chips expensive and unreliable. Printable QR sheets stick onto any container, scan with a regular phone camera, pre-fill the container volume, and still let workers edit the number when a tote comes back partly full.
- What happens when there is no cell signal in a yard? Inside steel containment bays, the app saves actions locally on the phone or tablet and pushes them to the server automatically when signal returns. The database also lets multiple scanners and desktop browsers read and save at the same time without freezing.
- What changed after meeting with the client? We removed chemical formulas, CAS numbers, unit costs, and dollar prices from yard screens and Excel exports to protect proprietary blends and pricing. We also added custom 3-letter yard codes, monthly billing filters, and simple green inbound and red outbound quick-log buttons.
- How do you handle ethics, privacy, and legal compliance? Public signup is turned off so only invited users can enter, sensitive formulas and pricing are stripped from field spreadsheets to respect client confidentiality, and every inventory change or edit records who made it and why for audit accountability.

## 3. Individual Notes by Team Member

### Arika Khor (Architecture, Infrastructure, and Handoff)

What you built:
- Designed the overall app structure and database tables so stock is tracked per container type instead of one lumped gallon total.
- Built the Yard Transfers backend so moving stock out of one yard and into another happens together as one safe step (never losing gallons in transit if something fails).
- Built the Field Demo Simulator so anyone testing or watching a demo can replay realistic deliveries, stock checks, and transfers with one click.
- Built the backend for custom roles and permissions so admins can create new roles, rename them, and change permissions without editing code.
- Set up secure public hosting behind a zero-trust tunnel and reverse proxy, and wrote the client handoff manual for maintenance and backups.

Likely follow-up questions and answers:
- Why use a local database instead of a separate cloud database server? Field yards need fast, reliable performance without monthly database hosting bills or cloud lock-in, and write-ahead logging lets multiple devices work concurrently on one file.
- How do you prevent accidental data wipes during handoff or testing? The inventory reset button requires typing an exact confirmation phrase and only clears test balances and sample logs, leaving chemical catalogs, yards, roles, and user accounts untouched.
- How do users access the site safely from phones without a VPN? Traffic enters through an encrypted zero-trust tunnel and reverse proxy on our custom domain, while the app server itself only listens locally on the host machine.

### Noah Faught (Security, Access Control, and Ledger Auditing)

What you built:
- Built user login, encrypted password hashing, and multi-device browser sessions so different operators can stay logged in at the same time without kicking each other off.
- Built the invite-only registration flow where new users activate accounts through single-use expiring email links instead of open public signup.
- Built the Admin and Users page and permission checks that enforce what each role can view or modify across the app.
- Added direct audit ledger editing so supervisors can fix operator typos (like 150 gallons instead of 15) while keeping a note and name attached to the edit.
- Hardened the phone QR camera scanner so it falls back smoothly between cameras and provides a manual entry option if permissions or hardware fail.

Likely follow-up questions and answers:
- Why block public signup? This is an internal chemical operations tool, so letting random people create accounts would expose yard inventory and operational logs.
- Can an admin change permissions later without calling a developer? Yes, admins can edit role names, descriptions, and feature permissions live from the Admin and Users page, and custom roles take effect right away.
- What happens if an operator types the wrong number on a delivery? An authorized supervisor can edit the ledger entry directly with an explanation rather than deleting history, keeping the audit trail transparent.

### Khoi Huynh (Offline Sync, Health Monitoring, and Data Import)

What you built:
- Built the offline sync queue so phones and tablets inside steel containment bays store stock updates locally when signal drops and flush them to the server once connection returns.
- Built the system health monitoring check that reports database response speed, record counts, and server uptime.
- Built the Excel physical count import workflow along with a downloadable template so yard staff can upload physical count sheets instead of retyping dozens of rows by hand.
- Tested mobile phone layouts and low-bandwidth workflows to make sure buttons, tables, and modals work smoothly on smaller screens in the field.

Likely follow-up questions and answers:
- What if two people update stock or lose signal at the same time? Queued offline actions carry timestamps and send in order once reconnected, and the server handles concurrent writes with a wait timeout so requests do not drop.
- Why keep Excel import if the app already has quick-add forms? Yard clerks still walk pads with count sheets or reconcile existing spreadsheets, so uploading a standardized template saves time during monthly counts.
- How do you know the live deployment is healthy before a yard shift? The health endpoint checks live database connectivity and response time directly against the active database.

### Arianna Penrod (Frontend UI, Yard Screens, and Reporting)

What you built:
- Designed and built the Dashboard showing monthly chemical usage, 45-day reserve status, and active reorder warnings.
- Built the Master Inventory table with physical container counts, column sorting, and the Quick-Add modal featuring green inbound and red outbound buttons plus a collapsible QR scanner.
- Built the discrepancy alert banner to flag volume mismatches and the Yard Management page where staff can add new yards with 3-letter codes and edit decimal reorder thresholds.
- Built the QR Generator layouts for printable container label sheets, dynamic billing-month filters across views, and sanitized Excel exports for inventory and audit ledgers.

Likely follow-up questions and answers:
- Why show both container counts and gallons in the Inventory table? Knowing you have 1,650 gallons does not tell a driver or yard worker whether to bring a forklift for five totes or thirty drums.
- Why hide dollar values and chemical formulas from the main tables and exports? Field workers only need container counts, gallons, and reorder thresholds, and Innospec wants proprietary formulas and pricing kept off yard floor printouts.
- How do billing-month filters help the client? Accounting can pick a specific month on the Dashboard or Audit Ledger and export just that month's yard-tagged movements for faster billing close.

### Ryan P King (Deployment Packaging, Chemical Catalog, and QA)

What you built:
- Maintained the containerized Docker setup and persistent storage configuration so the app runs identically on any local machine or server.
- Expanded the chemical catalog to 17 real oilfield product categories (demulsifiers, scale inhibitors, corrosion inhibitors, biocides, solvents, and more) while stripping out unnecessary lab fields.
- Integrated safety hazard indicators (GHS/NFPA ratings) across catalog records so operators can check handling safety quickly.
- Built and verified automated test checks covering multi-package SKUs, QR capacity defaults, custom yards, decimal reorder thresholds, billing months, and sanitized Excel exports.

Likely follow-up questions and answers:
- Why use containers if the live app runs on a local server? Packaging the app and dependencies inside a container guarantees someone else on Innospec's IT team can move or redeploy the system later without setup headaches.
- Why simplify the chemical creation form? Field operators complained about having to look up CAS numbers and chemical formulas just to log stock, so cutting setup down to name, SKU, type, and reorder threshold prevents bottlenecks.
- How did you verify that all client feedback changes work together? We wrote automated check scripts against the real database and ran clean production builds with zero errors before handoff.
