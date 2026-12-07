# Bank reconciler: README

Open **Bank reconciler tool.html** in Chrome. Files never leave your browser.

## Monthly steps
1. Drop in the **books workbook** (one tab per account), the **bank statements**, and any **delivery statements** (DoorDash, Uber Eats, ezCater).
2. Check the pairings. Tabs pair by the account digits in their name (e.g. "TD 0641" goes with the account ending 0641). Delivery tabs pair by platform name. Fix any pairing with the dropdowns.
3. Click **Reconcile all**.
4. Review the flags, then click **Download all reports (.zip)**.

## Banks it reads
Chase, U.S. Bank, TD Bank, Thread Bank, North Easton Savings Bank and Stock Yards Bank. Each statement is checked against its own printed totals. Any ⚠ means lines were missed.

## Bank results
- **Bank only**: on the statement, not in the books.
- **Books only**: in the books, not on the statement (outstanding).
- **Outside period**: books lines dated outside the statement month that matched nothing. They're left out of the rec.

## Delivery platforms
- Every payout is matched to the AR tab and the bank.
- **JE** (GL codes from the Toast Books COA):
  - 7607 Third Party Delivery Fees
  - 7503 Advertising – Digital
  - 4108 Refunds
  - 2140 Sales tax kept by the platform
  - Offset to AR: 1170 DoorDash, 1160 Uber Eats, 1190 ezCater
- Leftover AR is written off to 7607, so AR ends the month at zero.
- If a tab has deposits but no POS sales, the JE records the sales to 4101 Food.
- GL codes are editable and remembered in your browser.

## Files
**All_accounts_summary.xlsx** has every bank rec plus one tab per delivery platform, with its JE at the top.
