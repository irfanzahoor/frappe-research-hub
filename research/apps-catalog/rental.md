# Rental — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 3 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


Note: ERPNext core has no rental workflow of its own — these apps add hire/rental depth (deposits, serial-tracked stock out and back, damage/loss handling, rental billing).

### Rao Rental — equipment rental (tools, generators, scaffolding) for ERPNext v16
- **What/why:** rental of power tools, generators and scaffolding on ERPNext v16 — Rental Order with deposit, serial-tracked issue from yard to "On Rent", extensions, returns counted good/damaged/lost, billing to Sales Invoice (daily/weekly rates) and deposit settlement. Setup creates the warehouses, accounts, service items and price lists.
- **How we can use it:** pitch it to tool-hire, generator-rental and scaffolding businesses around Lahore's construction market — they usually run on spreadsheets, and a working rental demo on a bench beats a blank "we can build it" promise.
- **GitHub:** https://github.com/satyambitm/rao_rental — `bench get-app https://github.com/satyambitm/rao_rental` (MIT; published 5 Dec 2026, 0 stars — test on a dev bench first; built for one hire business)

### Vormela Fleet — car rental and fleet management for ERPNext v16
- **What/why:** runs a car rental business or a company's own vehicles inside ERPNext v16 (16.61+, MariaDB) — reservations with day/week/month price lists become rental contracts, handover/return inspections (odometer, fuel, damage), rental invoices as standard Sales Invoices, security deposits as standard Payment Entries, and one allocation ledger under locks so the same car cannot be double-booked; plus workshop/maintenance, fuel and operating costs, corporate vehicle assignment, document-expiry tracking, utilization/revenue/profitability reports, print formats and removable demo data. No GPS, booking website or customer portal.
- **How we can use it:** offer rent-a-car and corporate-fleet clients in Pakistan/Gulf a fixed-price "ERPNext + Vormela Fleet" package (setup, price lists, print formats, training) instead of building the rental vertical from scratch — demo it with the built-in Bluewater Car Hire data first.
- **GitHub:** https://github.com/VORMELA-CORE/vormela_fleet — `bench get-app https://github.com/VORMELA-CORE/vormela_fleet --branch version-16` (MIT; brand-new 12 Dec 2026, 0 stars — test on a dev bench first; README asks for Python 3.14)

---

### Fleet & 24/7 Roadcall — fleet maintenance, spend control and breakdown dispatch
- **What/why:** ERPNext v16 fleet app by A1ITS — 24/7 roadcall command center (contract check, depot ETA, job-card/tow-PO dispatch), zero-login driver SOS with GPS, offline pre-trip DVIR inspections auto-raising defect tickets, managed-maintenance triggers from km/month/GPS/fuel logs, spend-control limits with VMRS benchmarks, GPS tracker webhook and cost-per-km / vehicle P&L.
- **How we can use it:** pitch transport/logistics clients a fleet package (maintenance intervals + breakdown response + cost-per-km) instead of custom development; pair with workshop_dealership for clients who run their own workshop.
- **GitHub:** https://github.com/ravi854/fleet_roadcall — `bench get-app https://github.com/ravi854/fleet_roadcall --branch version-16` (MIT; announced 24 Dec 2026, 0 stars, Rand/VMRS SA defaults, GPS needs compatible trackers — test on a dev bench first)
