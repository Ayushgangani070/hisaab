# Changelog

All notable changes to Hisaab are listed here.

## [1.0.0] – 2026-12-05

First tagged release.

### Personal
- Expense, income and transfer entries with suggested categories and an offline queue.
- Bills and recurring income, each paid through a confirmation screen.
- History with list and calendar views and search by text or amount (`>1000`, `<500`).
- Loans: repayments and further amounts on the same loan, each with full history.
- Overview with total balance, available funds per account, budgets, a year view and PDF statements.
- Locked money: fixed deposits and minimum balances are excluded from available funds.

### Business mode
- A separate business view that uses the same accounts, linked to personal mode through a business khata.
- Products and stock: purchases, transfers to parties, usage, returns, Meesho returns and returns to supplier.
- Party balances and a per-product breakdown of each party's stock.
- Price snapshots on every entry, and a choice to apply a new selling price to past entries as well.
- Commission on a party's own use is recorded as personal income.
- Checks that block negative stock and overpayments.

### Changed
- Removed the duplicate `Index.html`. The app is served from `index.html`.
