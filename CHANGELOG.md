# CHANGELOG

All notable changes to OblationOS are documented here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-04-30

- Hotfix for a pledge schedule edge case where recurring ACH donors set to "first business day of month" were having their next-occurrence dates calculated incorrectly when the 1st fell on a federal holiday (#1421). This was causing some giving records to show as overdue when they weren't — finance committees were not happy.
- Fixed the 990 Schedule B donor threshold export dropping one decimal place on large gift amounts. Embarrassing bug, honestly.

---

## [2.4.0] - 2026-03-14

- Restricted fund segregation now enforces hard ledger barriers between benevolence disbursements and designated capital campaign funds. Previously this was more of a soft warning, which was causing headaches at audit time (#892). CPA-export mode reflects this correctly now.
- Added configurable approval tiers to the benevolence workflow — pastoral staff can define up to four sign-off levels before a disbursement clears. Default is still two because most churches don't need more than that.
- Performance improvements across the giving dashboard for organizations with more than 50,000 active pledge records. The previous query plan was not great.
- Minor fixes.

---

## [2.3.2] - 2026-01-09

- Emergency patch for the 990-PF Schedule of Distributions line item rollup (#1337). Private foundation clients were seeing incorrect carryover amounts from the prior fiscal year when the organization's accounting period didn't align with the calendar year. This went out fast so let me know if anything else looks off.
- Tithe tracking reconciliation report now correctly handles split-household giving records where spouses give under separate donor IDs but want a single end-of-year statement.

---

## [2.3.0] - 2025-09-22

- Overhauled the pastoral leadership dashboard — giving velocity graphs are now real-time against the current pledge cycle instead of refreshing nightly. Also cleaned up the restricted vs. unrestricted fund breakdown so it's actually readable on a tablet (#441).
- IRS Form 990 Part VII compensation table now auto-populates from payroll integration if you have the Gusto or ADP connector enabled. Still requires manual review before export, I'm not liable for your W-2s.
- Benevolence fund disbursement history is now included in the full audit trail export. Finance committees were asking for this going back to the 2.1 days.
- Performance improvements.