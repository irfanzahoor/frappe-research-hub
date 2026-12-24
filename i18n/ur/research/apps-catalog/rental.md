# Rental — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 3 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida deta hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


Note: ERPNext core mein apna koi rental workflow nahi hai — ye apps hire/rental depth add karte hain (deposits, serial-tracked stock out aur back, damage/loss handling, rental billing).

### Rao Rental — equipment rental (tools, generators, scaffolding) for ERPNext v16
- **What/why:** ERPNext v16 par power tools, generators aur scaffolding ki rental — deposit ke saath Rental Order, yard se "On Rent" tak serial-tracked issue, extensions, returns good/damaged/lost ke tor par count, Sales Invoice tak billing (daily/weekly rates) aur deposit settlement. Setup warehouses, accounts, service items aur price lists bana deta hai.
- **Hum isay kaise istemal kar sakte hain:** Lahore ki construction market ke aas-paas tool-hire, generator-rental aur scaffolding businesses ko pitch karein — ye aam tor par spreadsheets par chalte hain, aur bench par aik working rental demo khali "hum bana dein ge" promise se behtar hai.
- **GitHub:** https://github.com/satyambitm/rao_rental — `bench get-app https://github.com/satyambitm/rao_rental` (MIT; 5 Dec 2026 ko publish hua, 0 stars — pehle dev bench par test karein; aik hire business ke liye banaya gaya)

### Vormela Fleet — car rental and fleet management for ERPNext v16
- **What/why:** ERPNext v16 (16.61+, MariaDB) ke andar car rental business ya company ki apni gaariyan chalata hai — day/week/month price lists wali reservations rental contracts ban jati hain, handover/return inspections (odometer, fuel, damage), rental invoices standard Sales Invoices ke tor par, security deposits standard Payment Entries ke tor par, aur aik allocation ledger locks ke saath taake aik hi gaari double-book na ho; saath workshop/maintenance, fuel aur operating costs, corporate vehicle assignment, document-expiry tracking, utilization/revenue/profitability reports, print formats aur removable demo data. GPS, booking website ya customer portal nahi hai.
- **Hum isay kaise istemal kar sakte hain:** Pakistan/Gulf ke rent-a-car aur corporate-fleet clients ko fixed-price "ERPNext + Vormela Fleet" package (setup, price lists, print formats, training) offer karein, rental vertical scratch se banane ki bajaye — pehle built-in Bluewater Car Hire demo data se demo dein.
- **GitHub:** https://github.com/VORMELA-CORE/vormela_fleet — `bench get-app https://github.com/VORMELA-CORE/vormela_fleet --branch version-16` (MIT; 12 Dec 2026 ko bilkul naya, 0 stars — pehle dev bench par test karein; README Python 3.14 maangta hai)

---

### Fleet & 24/7 Roadcall — fleet maintenance, spend control aur breakdown dispatch
- **Kya/kyun:** A1ITS ki ERPNext v16 fleet app — 24/7 roadcall command center (contract check, depot ETA, job-card/tow-PO dispatch), zero-login driver SOS GPS ke saath, offline pre-trip DVIR inspections jo khud defect tickets banati hain, km/month/GPS/fuel logs se managed-maintenance triggers, VMRS benchmarks ke saath spend-control limits, GPS tracker webhook aur cost-per-km / vehicle P&L.
- **Hum isay kaise istemal kar sakte hain:** transport/logistics clients ko fleet package pitch karein (maintenance intervals + breakdown response + cost-per-km) bajaye custom development ke; jo client apna workshop chalata hai us ke liye workshop_dealership ke saath jodein.
- **GitHub:** https://github.com/ravi854/fleet_roadcall — `bench get-app https://github.com/ravi854/fleet_roadcall --branch version-16` (MIT; 24 Dec 2026 announce hui, 0 stars, Rand/VMRS SA defaults, GPS ke liye compatible trackers chahiyein — pehle dev bench par test karein)
