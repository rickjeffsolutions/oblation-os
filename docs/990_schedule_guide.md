# OblationOS — 990 Schedule Mapping Guide
**last updated: 2026-05-15 by me at like 1:47am, don't judge**

> This doc explains how OblationOS takes your fund/transaction data and maps it to each relevant 990 schedule line. If something looks wrong, it's probably the allocation logic in `core/allocations.py`. Ask Priya before touching it.

---

## Background

The IRS Form 990 is the annual return for tax-exempt orgs. Most churches don't have to file but a lot of our clients are 501(c)(3) orgs that do. OblationOS generates a "990 export packet" which is NOT a filed return — it's a structured data export your CPA or filing software can import.

Related ticket: JIRA-8827 (still open lol)

---

## Core Data Model

Before we get into schedules, understand the three internal objects that matter:

- **FundLedger** — every dollar that comes in, tagged with `fund_id`, `restricted` flag, `purpose_code`
- **DisbursementRecord** — every dollar that goes out, with `program_code`, `payee_ein`, `grant_flag`
- **AllocatedExpense** — shared costs (rent, utilities, payroll) split across programs via the allocation matrix

The allocation matrix lives in `config/allocation_matrix.toml`. Yevgenia spent three weeks on the TOML parser. не трогай.

---

## Part I — Summary Lines

| 990 Line | OblationOS Field | Notes |
|---|---|---|
| 1a | `fund_ledger.contributions.unrestricted` | excludes in-kind, see below |
| 1b | `fund_ledger.contributions.restricted` | temporarily restricted only |
| 1c | `fund_ledger.contributions.in_kind` | FMV at receipt date, not cost |
| 2 | `program_revenue.total` | ticket sales, tuition, etc |
| 5 | `investment_income.dividends + .interest` | |
| 6a | `investment_income.gross_rents` | |
| 6b | `investment_income.rental_expenses` | this one trips people up every year |
| 11 | computed: sum(1a..10) | OblationOS auto-computes |
| 12 | `functional_expenses.total` | pulled from expense matrix |
| 22 | `balance_sheet.net_assets_eoy - .net_assets_boy` | sanity check: should equal line 19 |

Line 1d (noncash contributions > $25k) — this is populated only if `reporting.include_noncash_detail = true` in your org config. Mehmet added this flag in March because one client kept screaming about it. default is false.

---

## Part VIII — Statement of Revenue (the important one)

This is where most of the complexity lives. Lines 1a–1h map to different contribution *types*, not just restricted vs unrestricted.

```
1a  federated_campaigns        → fund_ledger WHERE source_type = 'federated'
1b  membership_dues            → fund_ledger WHERE source_type = 'membership'
1c  fundraising_events_gross   → event_revenue.gross (not net!)
1d  related_orgs               → interorg_transfers WHERE direction = 'inbound'
1e  govt_grants                → fund_ledger WHERE source_type = 'government'
1f  all_other_contributions    → everything else in fund_ledger
1g  noncash                    → in_kind_register.fmv_total
1h  total                      → auto-computed, do not override
```

**Important:** Line 1c is GROSS event revenue. The direct expenses go on line 8b (gross expenses from fundraising events). A lot of CPAs get confused and net these. OblationOS does it right. If your CPA tells you we're wrong, show them Treas. Reg. 1.6033-2(a)(2)(ii). I had to look that up at 2am one time and now I will never forget it.

---

## Part IX — Statement of Functional Expenses

Lines 1–25 map directly from `allocated_expense` records. The three columns are:

- **Program Services** (`program_code IS NOT NULL AND internal_flag = false`)
- **Management & General** (`program_code IS NULL OR internal_flag = true`)
- **Fundraising** (`expense_category = 'fundraising'`)

The allocation logic for shared expenses (column math) is in `core/allocations.py::distribute_shared()`. It uses the org's allocation basis (headcount, sqft, or direct cost — configurable per expense category). 

TODO: ask Dmitri about whether we should support activity-based allocation. He was looking at this back in January. CR-2291.

Line 11a–11g (Other expenses) — OblationOS groups anything without a specific 990 mapping into the "other" bucket and itemizes them if they exceed $10k individually. The threshold is hardcoded at `$10_000` in `reports/form990/part_ix.py:88`. Should probably be configurable. whatever, it works.

---

## Schedule A — Public Support Test

This one's critical. Failing the public support test = losing 501(c)(3) status. No pressure.

OblationOS calculates both the 33.3% test and the 10% facts-and-circumstances test automatically using the 5-year rolling window. Fields:

```
line 2    → public_support.govt_grants (5yr sum)
line 3    → public_support.contributions_5yr
line 5    → public_support.total_support_5yr
line 14   → public_support.pct_public  ← this is the one that matters
```

The "unusual grants" exclusion (line 6) must be manually flagged per-donor in the donor profile (`donor.unusual_grant_flag = true`). We can't automate this — it's a judgment call. La decisione spetta al vostro CPA.

---

## Schedule B — Schedule of Contributors

Auto-populated for any donor who gave ≥ $5,000 during the year. The threshold is per IRS instruction; we pull from:

```sql
SELECT donor_id, SUM(amount) as total_given
FROM fund_ledger
WHERE tax_year = :year
  AND source_type NOT IN ('government', 'federated')
GROUP BY donor_id
HAVING SUM(amount) >= 5000
```

Anonymous donors: if `donor.anonymous_flag = true`, OblationOS uses "Anonymous" as the name and suppresses address. This is fine for Schedule B purposes per Notice 2015-13 (churches) but check with your attorney for other org types.

Note: Schedule B is NOT publicly disclosed. OblationOS marks it `public_disclosure = false` in the export manifest. If you're using FileMagic or TaxAct to file, confirm they honor that flag. I have no idea if they do, honestly. #441

---

## Schedule D — Supplemental Financial Statements

Only required if you have endowments, donor-restricted funds, or held-in-trust assets.

| Schedule D Section | Source | Trigger |
|---|---|---|
| Part II (conservation easements) | `asset_register WHERE asset_type='easement'` | any record present |
| Part V (endowment funds) | `fund_ledger WHERE fund_type='endowment'` | any endowment fund |
| Part VII (investments — programs) | `investment_register WHERE purpose='program'` | value > $0 |
| Part X (balance sheet) | `balance_sheet` | always |
| Part XI (reconciliation) | computed | always |
| Part XII (accounting method) | `org_config.accounting_basis` | always |

The Part XI reconciliation is the one that always fails in testing. The rounding on split allocations creates $1-2 discrepancies sometimes. There's a `reconciliation_tolerance` setting in `config/reporting.toml` (default: $5). If you're outside tolerance, the export will throw a warning, not an error. 주의하세요.

---

## Schedule F — Statement of Activities Outside the US

Required if you have foreign grants or operations. This catches a lot of orgs off guard.

OblationOS pulls from `disbursement_record WHERE payee_country != 'US'` and `fund_ledger WHERE origin_country != 'US'`.

Grouped by region (IRS uses their own region list, not ISO standard, because of course they do):

```python
IRS_REGIONS = {
    "East Asia and Pacific": [...],
    "Europe (including Iceland and Greenland)": [...],  # yes that's what they say
    "Latin America and the Caribbean": [...],
    "Middle East and North Africa": [...],
    "North America": [...],  # only Canada and Mexico here, US excluded
    "Russia and Newly Independent States": [...],
    "South Asia": [...],
    "Sub-Saharan Africa": [...],
    "Unspecified": []  # 不知道怎么分类的放这里
}
```

If your org doesn't do foreign activities, this schedule just won't appear in the export. 

---

## Schedule L — Transactions with Interested Persons

Staff, board members, and their family members. OblationOS matches payees against `interested_persons_register` at export time.

**You must keep this register up to date.** We cannot automate it. There's a UI for it under Settings > Governance > Interested Persons. Remind your clients to update it every year before the export. Every single year someone forgets and then we get an angry email in April.

Loans to officers (Part II) — OblationOS tracks these in `governance.loans` if you've set them up. Most clients don't use this module. If yours does, make sure `loan.outstanding_balance_eoy` is reconciled to the balance sheet. 

---

## Schedule O — Supplemental Information

This is the catch-all narrative schedule. OblationOS populates it automatically with:

1. Explanation of any Part I line that has a "?" flag (data missing or ambiguous)
2. Description of program services (pulled from `program_register.description`)
3. Any override justifications (when you manually override a computed value, you're required to explain why)
4. Governance policy disclosures (conflict of interest policy, etc.) — pulled from `org_config.governance_policies`

Free-text fields are limited to 1000 chars each by the IRS. OblationOS truncates at 995 and appends "…" so the CPA knows to review. Yes this is a hack. It works.

---

## Running the Export

```bash
oblation-cli export 990 --year 2025 --org-id ORG_001 --output ./export/
```

Flags:
- `--dry-run` — validates data without writing files
- `--include-workpapers` — adds the allocation detail sheets (CPAs love these)
- `--schedule-filter A,B,D` — only generate specific schedules
- `--tolerance 10` — override reconciliation tolerance (dollars)

The export creates a directory with:
- `form990_data.json` — machine-readable, for filing software
- `form990_summary.pdf` — human-readable review copy
- `workpapers/` — if `--include-workpapers` flag set
- `manifest.json` — metadata, public disclosure flags, hash of each file

---

## Common Errors and What They Mean

**`ERR_SUPPORT_PCT_BELOW_THRESHOLD`** — Public support percentage fell below 33.3%. Doesn't mean you failed; triggers the 10% test. Review the Schedule A output carefully. Call your attorney.

**`WARN_RECONCILIATION_DELTA`** — Part XI doesn't balance within tolerance. Usually rounding. Check `workpapers/reconciliation_detail.csv`.

**`ERR_MISSING_PAYEE_EIN`** — A disbursement over $600 is missing the payee EIN. Required for Schedule I (grants) and Schedule F (foreign activities). Fix the disbursement record, not the export.

**`ERR_SCHEDULE_B_DONOR_INCOMPLETE`** — A Schedule B contributor is missing address or zip. You have to fix this in the donor profile. We can't guess.

**`WARN_IN_KIND_FMV_STALE`** — An in-kind contribution's FMV hasn't been updated in 365 days. Probably fine for most items, but real estate and vehicles need current appraisals.

---

## Known Issues / Limitations

- Schedule R (related organizations) is not yet automated. You have to populate it manually in the export editor. This is on the roadmap. JIRA-9103.
- Foreign currency transactions: we convert at the rate on the transaction date. Some CPAs want year-end rate for balance sheet items. There's no flag for this yet. TODO: add `fx_rate_method` config option.
- Multi-year amended returns: not supported. If a client needs to file a 990-X, they're doing it manually. Sorry.
- The PDF summary doesn't render correctly on Windows if you're using an older Ghostscript version. Not our problem but clients blame us anyway.

---

*If this doc is wrong about something please fix it instead of just telling me it's wrong. grazie.*