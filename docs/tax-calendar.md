# Tax Reporting Calendar

All Camplify tax reporting deadlines across jurisdictions. Internal targets should be 2 to 4 weeks before statutory deadlines to allow for Finance review and partner submission time.

---

## Annual Overview

| Jurisdiction | Reporting Period | Statutory Deadline | Internal Target | Submission Method |
|---|---|---|---|---|
| AU ATO-SERR (Jul-Dec) | 1 Jul to 31 Dec | ~31 Jan | ~15 Jan | ATO portal (Peta Keast) |
| AU ATO-SERR (Jan-Jun) | 1 Jan to 30 Jun | ~31 Jul | ~15 Jul | ATO portal (Peta Keast) |
| UK MDRP | 1 Jan to 31 Dec | ~31 Jan | ~15 Jan | HMRC portal (Peta Keast) |
| ES DAC7 (Form 238) | 1 Jan to 31 Dec | ~2 Feb | ~15 Jan | Leialta (external partner) |
| DE/AT/NL DAC7 (PaulCamper) | 1 Jan to 31 Dec | ~31 Jan | ~15 Jan | BZSt BOP portal |
| NZ EOFY statements | 1 Apr to 31 Mar | ~30 Apr | ~25 Apr | Owner dashboard (Rails rake task) |

---

## Month-by-Month Calendar

### January

- **AU ATO-SERR (Jul-Dec):** Submit by ~31 Jan. Data ready by ~15 Jan.
- **UK MDRP (prior CY):** Submit by ~31 Jan. Data pipeline run by ~15 Jan.
- **ES DAC7 (prior CY):** Statutory deadline ~2 Feb. Send to Leialta by ~15 Jan.
- **DE DAC7 PaulCamper (prior CY):** Submit to BZSt by ~31 Jan.

January is the busiest month. AU, UK, ES, and DE all due at roughly the same time. Coordinate with Finance to stagger reviews.

### February

- **ES DAC7:** Statutory deadline ~2 Feb (Leialta submits).
- No other statutory deadlines. Use February to verify submissions, resolve any queries from tax authorities.

### March

- **NZ EOFY prep:** Confirm FY dates with Finance. Begin NZ Netsuite CSV sourcing.
- Source the `nz_netsuite_invoices_{year}.csv` from Finance.

### April

- **NZ EOFY:** FY ends 31 March. Run validation query (Metabase Q5047).
- Engineer writes/adapts after_party rake task and tests on staging with accounts team.
- Target release by 30 April.

### May

- **NZ EOFY:** Deploy to prod if testing incomplete by 30 April.
- Post-release: check for owner queries via CS.

### June

- No statutory deadlines. Good time to review prior year issues and update documentation.

### July

- **AU ATO-SERR (Jan-Jun):** Submit by ~31 Jul. Data ready by ~15 Jul.

### August to December

- No statutory deadlines.
- **December:** Begin preparing for Jan submission rush. Pre-run issues checks for all jurisdictions (ES Q6776, UK warning CSV, AU seller/transaction models).

---

## Preparation Checklist (Start of Each Cycle)

For each jurisdiction, do these before running:

- [ ] Update date filters in SQL/Metabase queries for the new period
- [ ] Run any pre-submission data quality checks (ES Q6776, UK warnings, AU seller checks)
- [ ] Collect manual overrides / corrections from Finance (especially ES)
- [ ] Source supporting files (Netsuite CSV for NZ, etc.)
- [ ] Notify Finance and external partners of expected delivery date
- [ ] Confirm submission contacts are still current (Leialta, HMRC, ATO portal access)
