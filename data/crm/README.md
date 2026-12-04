# CRM Export

Snapshot of Tidewell's CRM as of **Dec 3, 2026**. All records are fictional.

- `Tidewell_CRM.xlsx` — full workbook: Pipeline Summary (live formulas), Accounts, Contacts, Deals, Activities, Support Tickets, Leads, Products, Users, Stages
- `csv/` — same objects as flat CSV files

## Relationships
```
Accounts (account_id)
 ├── Contacts (account_id)
 ├── Deals (account_id) ── Activities (deal_id)
 └── Support Tickets (account_id)
Users (owner_id) own Accounts, Deals, Activities, Tickets, Leads
```
