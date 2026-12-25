# Ascension CodeX PRIME — Core Engine 0.1

A mobile-first, dark-mode personal finance PWA foundation.

## Included in this milestone
- Multiple cash/bank accounts with opening balances.
- Income, expenses and internal transfers.
- Funded envelopes and virtual budgets.
- Funded envelope allocations and spend validation.
- Monthly income/expense/net cash-flow summary.
- Lending records and outstanding lent balance.
- Search/filter transaction ledger.
- JSON backup and restore.
- Local-first storage and basic offline caching.

## Important limitations
This milestone is **local-device only**. It does not yet provide secure sign-in, cloud database, cross-device sync, bank API connections, bank statement import, transaction editing/deletion, loan repayment entry, savings/fixed deposits, assets, or full audit-history screens. Do not treat this as a secure cloud finance system yet.

Data is stored in browser localStorage. Export backups regularly. Clearing browser website data can erase local records. The app starts with a blank dataset; no personal financial information is embedded.

## Publish
Upload the contents of this folder to the repository branch `prime-foundation` under a folder named `prime/`. GitHub Pages must be configured to serve the `prime/` folder, or use a separate deployment configuration. Never commit secrets or actual financial records.

## Accounting rules
- Transfers change account balances but are not income or expenses.
- Funded envelope allocations change the envelope reserve, not spending.
- Expenses reduce the selected payment account once.
- Expenses linked to a funded envelope also reduce that envelope reserve once.
- Virtual budgets track limits and expenses without reserving cash.
- Debit cards are payment methods, not separate asset accounts.
