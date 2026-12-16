# Debt-maturity schedules from SEC filings

`maturity.csv`: one row per company and fiscal year, from the debt-maturity table (ASC 470) that US filers tag in their 10-K.
Fiscal years 2008 to 2025, 28,286 schedules from 4,908 filers.

| Column | Meaning |
|---|---|
| `cik` | SEC Central Index Key |
| `fiscal_end` | Balance-sheet date of the schedule |
| `filed` | Date the 10-K was filed (EDGAR index) |
| `avail` | First day the schedule is usable: the day after filing |
| `wall1` | Principal due within 12 months ÷ total assets |
| `wall2` | Principal due in years 1-2 ÷ total assets |
| `netwall2` | (Principal due in years 1-2 − cash) ÷ total assets |
| `short_share` | Principal due in years 1-2 ÷ total scheduled principal |

**Source.** SEC XBRL frames API (`data.sec.gov/api/xbrl/frames`, us-gaap tags `LongTermDebtMaturitiesRepaymentsOfPrincipal*`, `Assets`, `CashAndCashEquivalentsAtCarryingValue`) and EDGAR quarterly master indexes, downloaded 2026-12-16. US government filings; no other data is included.

**Caveats.** Only filers that tag the maturity table appear. Assets and cash can come from the following year's 10-K comparative column. Later amendments are ignored. No warranty.

SHA-256 of `maturity.csv`: `2502d9471d1640fd7a3d721676cc90c2c457bd849fcfb2723678c7d5a1f643b8`
