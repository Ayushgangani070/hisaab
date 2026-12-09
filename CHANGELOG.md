# Changelog

All notable changes to Hisaab are listed here.

## [1.1.0] – 2026-12-09

### Party panels
- Each party can have its own login, with features chosen by the owner.
- Helper role: send stock to the main place, bring stock back, and note returns of the owner's orders. Every entry waits for the owner's approval.
- Helper overview: stock at home and at the main place, and today's orders and returns there.
- Main place: parcels and own-use returns only.
- Supplier role: stock sent and money paid on the owner's behalf, both sent for approval.
- Every entry shows who added it.

### Owner
- Each accept or reject request opens a confirmation screen showing the details and the resulting stock.
- Statements: monthly or yearly figures for each party, including stock, payments and the balance at the end of each period.

### Performance
- App data is cached on the server and refreshed after every save. The refresh button always loads fresh data.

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
