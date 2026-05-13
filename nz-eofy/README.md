# NZ EOFY - Owner Tax Statement Generation

End-of-financial-year tax statement generation for New Zealand managed owners. Statements are PDF documents published to each owner's Camplify dashboard.

> **Note:** Unlike AU/UK/ES/DE reports, this is **not a data analytics pipeline**. The code lives in the `chl/` Rails app and is executed by an engineer. The data analyst role is limited to validation queries and coordination.

---

## Overview

| | |
|---|---|
| **Regulation** | IRD (Inland Revenue Department, NZ) owner income reporting |
| **Output** | PDF tax statement per NZ managed owner |
| **Delivery** | Published to owner dashboard (camplify.com.au) + email notification |
| **Reporting period** | NZ Financial Year: 1 April to 31 March |
| **Target release date** | ~30 April of the same year |
| **Managed owners only** | Yes. Filter: `MANAGED_OWNER_ID IS NOT NULL` |

---

## Financial Year Reference

| FY label | Dates | `year` param |
|----------|-------|--------------|
| FY 2024/25 | 1 Apr 2024 to 31 Mar 2025 | `2025` |
| FY 2025/26 | 1 Apr 2025 to 31 Mar 2026 | `2026` |
| FY 2026/27 | 1 Apr 2026 to 31 Mar 2027 | `2027` |

The `year` parameter in the Rails code resolves via `FinancialYearHelper` (e.g., `year: 2026` = FY 25/26).

---

## Process (Who Does What)

| Step | Owner | Notes |
|------|-------|-------|
| Confirm FY and `year` param | Data analyst (Maynard, now handover) | Verify dates with Finance |
| Source Netsuite CSV | Finance (Ben Alexander/Peta Keast) | See CSV convention below |
| Place CSV in Rails repo | Engineer | Path: `db/files/nz_netsuite_invoices_{year}.csv` |
| Write/adapt rake task | Engineer | After_party task, based on prior year (HIRER-557) |
| Run on staging, QA | Engineer + Accounts team | Test 2-3 owner statements |
| Deploy to prod, run | Engineer | Monitor Sidekiq |
| QA on prod | Accounts (Elle Tamihana, Peta Keast) | Check numbers, PM fees, damage claims |
| Trigger owner notification | Engineering/Product | Owner dashboard notification + newsletter |

---

## Code References (in `chl/` Rails app)

| Reference | Description |
|-----------|-------------|
| `tax_statement_service.rb` | Core service generating the PDF statements |
| `FinancialYearHelper` | Resolves `year` param to Apr-Mar date range |
| after_party rake task | Queued job that processes all eligible owners |
| `db/files/nz_netsuite_invoices_{year}.csv` | Netsuite billing data (damages, charges, personal claims credit notes). Year-stamped filename. |
| HIRER-557 | Original implementation (Bibek, FY2024/25) |
| HIRER-601 | Netsuite CSV export tooling (`feat: add Netsuite CSV export to owner payouts`, commit 17fb843f69) |

---

## Netsuite CSV

From FY 2024/25, damages, charges, and personal claims moved from Xero to Netsuite. The service now pulls from both but Xero is no longer needed (confirmed FY 2025/26).

The file expected by the code: `db/files/nz_netsuite_invoices_{year}.csv`

For FY 2025/26: `db/files/nz_netsuite_invoices_2026.csv`

Source: Finance team (Ben Alexander coordinates with accounts). Export tooling under HIRER-601.

---

## Chargebee (Platform Membership fees)

PM (Platform Membership) subscription invoices are pulled from Chargebee in the tax statement. Note: staging environment is not connected to production Chargebee, so PM fees can only be validated on prod.

---

## Metabase Validation Query

**Q5047 - NZ Managed Owners for EOFY Statement**
https://metabase.camplify.com.au/model/5047-model-fy2024-2025-nz-managed-owners-for-eofy-statement

Use this to cross-check days listed, days available, booked days, and rental income figures against what appears in the generated PDFs. SQL in `sql/managed_owners.sql`. Update the date filters for the new FY before running.

---

## Run History

| FY | Year param | Run by | Deployed | Notes |
|----|------------|--------|----------|-------|
| FY 2023/24 | 2024 | Bibek (engineering) | ~Apr 2024 | Original implementation (HIRER-557) |
| FY 2024/25 | 2025 | Bibek + Abi | ~Apr 2025 | |
| FY 2025/26 | 2026 | Abigail Hall | 1 May 2026 | Maynard coordinated/handed over to Abi. Xero no longer needed. Address on statement updated (old accountant removed). PM fees verified pulling correctly. |

---

## Known Issues

- **Deactivated vans with no activity** may appear in statements. Has been raised in prior years; check if still present.
- **PM fees (Chargebee)** can only be validated on prod (staging not connected to prod Chargebee).
- **Address on statement:** Updated in FY 2025/26 run by Abi. Old accountant address was removed. Confirm this is correct each year.
- **Xero no longer needed** as of FY 2025/26. Only Netsuite CSV required.

---

## Related Jira

| Ticket | Title |
|--------|-------|
| [AXR-1411](https://chlgroup.atlassian.net/browse/AXR-1411) | NZ EOFY owner tax statements - operational run (epic) |
| [AXR-1412](https://chlgroup.atlassian.net/browse/AXR-1412) | NZ EOFY: run tax statement generation and owner comms |
| [HIRER-557](https://chlgroup.atlassian.net/browse/HIRER-557) | EOFY_NZ: Create report for EOFY for NZ (original implementation) |
| [HIRER-601](https://chlgroup.atlassian.net/browse/HIRER-601) | Netsuite CSV export tooling |
| [AXR-516](https://chlgroup.atlassian.net/browse/AXR-516) | Prior NZ EOFY analytics request |
