# Finance — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 2 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida-mand hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### payment_recovery — customer payment recovery management for ERPNext v16
- **What/why:** overdue customer payments ERPNext ke andar chase ki jati hain — payment commitments, follow-ups, recovery accounts aur payment allocations, taake receivables ka follow-up spreadsheets mein na reh jaye.
- **Hum isay kaise istemal kar sakte hain:** accounts-heavy clients ko chhota receivables add-on ke tor par offer karein — follow-up trail ke saath structured payment chasing, un ke apne overdue invoices par demo kar ke.
- **GitHub:** https://github.com/defendicon/payment_recovery — `bench get-app https://github.com/defendicon/payment_recovery.git --branch main` (MIT, ERPNext v16; README mukhtasar hai — propose karne se pehle dev bench par test karein)

### assets_addon — ERPNext Assets ke liye Asset Card depreciation report
- **What/why:** ERPNext Assets mein Asset Card report add karta hai (monthly depreciation schedule + summary), submitted Asset form par button ke saath aur Assets workspace mein automatic linking; 5 assets ka optional demo seed bhi hai. MIT.
- **Hum isay kaise istemal kar sakte hain:** agle asset-heavy demo (manufacturing, fleet, construction) mein add karein — chhoti install jo per-asset depreciation ke bar bar poochhe gaye sawal ka jawab deti hai.
- **GitHub:** https://github.com/wazen1/assets_addon — `bench get-app https://github.com/wazen1/assets_addon.git --branch N` (README Arabic mein hai; default branch ka naam literally `N` hai)

---
