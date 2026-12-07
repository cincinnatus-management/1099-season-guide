# 1099 Season Guide — threshold checker for the new $2,000 rule

Static, single-page guide for bookkeepers and CPAs advising small payers on the new
1099 reporting threshold ($600 → $2,000 for 2026 payments, inflation-adjusted to
$2,100 for 2027 payments) and the FIRE → IRIS e-file transition.

**Live:** https://cincinnatus-management.github.io/1099-season-guide/

## What it does

- Client-side JavaScript checker: enter payment year, amount, payment type, recipient
  type → tells you whether a Form 1099-NEC / 1099-MISC is indicated, the real due date
  for the season (with weekend shifts computed in JS), and the 10-or-more mandatory
  e-file test.
- Every figure is linked to its live IRS.gov primary source (Publication 1099,
  Instructions for Forms 1099-MISC and 1099-NEC, Rev. Proc. 2026-35 §3.52,
  IRB 2026-48, FIRE retirement notice, IR-2026-99, penalties page).
- Information only; explicit not-tax-advice disclaimer. No data collection —
  everything runs in the browser. No affiliate links, slots, or placeholders;
  no e-filing vendor is named or recommended.

## Stack

One static `index.html` (no build step, no dependencies, no analytics).
GitHub Pages serves it from `main` `/` root.

## Verifying the figures

The page tags every figure with an "as of" timestamp and links each one to the IRS
page it was read from. If an IRS page changes, the IRS page controls; re-check the
sources list at the bottom of the page.

---
Published by Cincinnatus Management LLC · info@cincinnatusmanagement.com
