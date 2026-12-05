# Hisaab

**Every rupee, in its place.**

![Version](https://img.shields.io/badge/version-1.0.0-0D2638) ![PWA](https://img.shields.io/badge/PWA-installable-2E9E5B) ![Backend](https://img.shields.io/badge/backend-Google%20Apps%20Script-4285F4) ![Data](https://img.shields.io/badge/data-Google%20Sheets-0F9D58)

Hisaab is a personal finance and small-business tracker that runs as an installable web app (PWA) on your phone. A Google Sheet holds all the data, and a Google Apps Script web app serves as the API between the two. There is no separate server or database, and no monthly cost.

**Live app:** https://ayushgangani070.github.io/hisaab/

---

## Features

### Personal
- **Quick entry** – record an expense, income or transfer in a few taps. The app suggests a category from the description, and you can change it.
- **Works offline** – entries made without internet are queued on the phone (marked ⏳) and synced automatically once you're back online.
- **Bills and recurring income** – upcoming bills and expected income (salary, Meesho payouts) appear when they are due. Each payment goes through a confirmation screen and is reported as successful only after the sheet has saved it.
- **History** – a list view and a calendar view (each day colour-coded by spending). Search by name, category or account, or by amount (`>1000`, `<500`). Tap an entry to edit it.
- **Loans (khata)** – record money given or borrowed, then log repayments or further amounts on the same loan, each with its full history.
- **Overview** – total balance, the amount available to spend in each account, monthly summary, budgets, a year view and a PDF statement for any date range.
- **Locked money** – fixed deposits and minimum balances are counted in your total balance but excluded from available funds. The app warns you before an entry would dip into them.

### Business mode
Switch with the 💼 button next to Settings. Business mode uses the same bank accounts as personal mode, but keeps its own records.
- **Business khata** – every business payment out is recorded as money lent from personal to business, and every receipt as money paid back, so personal income and expenses stay clean.
- **Money in / out** – fixed categories: Packaging, Courier, Stock, Supplier payment, Rating orders, Other (out); Meesho, Party payment, Other (in).
- **Products and stock** – track stock bought from suppliers, sent to parties, used (own orders, the party's own use, damaged), returned, Meesho returns and returns to supplier. The app shows stock on hand, stock held at each party and total stock value.
- **Parties** – what each party owes you or you owe them, and a per-product breakdown of their stock.
- **Pricing and commission** – each entry stores the price at the time it was made. A change of selling price can apply to future entries only or to past entries as well. When a party pays, the stock cost goes to the business and the margin is recorded as commission income in your personal account.
- **Validation** – the app prevents negative stock, returns larger than the quantity used, and payments larger than an account's balance.

---

## How it works

```
 Phone (PWA)  ──HTTPS──▶  Hisaab API (Google Apps Script web app)  ──▶  Google Sheet
 index.html               Code.gs                                       all data + formulas
```

| Component | Location | Purpose |
|---|---|---|
| Web app | This repository (GitHub Pages) | User interface, offline queue, local calculations |
| API | Google Apps Script project "Hisaab API" (`Code.gs`) | Sign-in, reads and writes, validation, locking |
| Data | Google Sheet "New Hisaab – Personal Finance Tracker" | Single source of truth; dashboards built with formulas |

### Files in this repository

| File | Description |
|---|---|
| `index.html` | The complete app (HTML, CSS and JavaScript in one file) |
| `config.json` | URL of the Apps Script web app the app connects to |
| `manifest.json` | PWA manifest (name, colours, icons) |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | App icons |
| `CHANGELOG.md` | Release history |

### Sheet tabs

| Visible | Hidden (managed by the app) |
|---|---|
| DASHBOARD, MONTHLY, TRANSACTIONS, MONEY OWED, BUSINESS, STOCK, HOW TO USE | SETTINGS, BILLS, PRODUCTS, FDS |

Hidden tabs can be opened from **View → Hidden sheets**. Tabs marked as app-managed should only be changed through the app.

---

## Setup and updates

### Installing on a phone
Open the live app link in your phone's browser, sign in, then choose **Add to Home Screen** (Safari: Share → Add to Home Screen; Chrome: ⋮ → Install app).

### Updating the app (`index.html`)
1. In this repository, choose **Add file → Upload files**, upload the new `index.html` and commit.
2. Wait 1–2 minutes for GitHub Pages to publish, then fully close and reopen the app on your phone.

### Updating the API (`Code.gs`)
1. Open the **Hisaab API** project at [script.google.com](https://script.google.com) and replace `Code.gs`.
2. Re-enter the four private settings at the top of the file: `SHEET_ID`, `API_KEY`, `LOGIN_USER`, `LOGIN_PASS`.
3. **Save**, then **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy**.
   Do not use *New deployment*, because that changes the URL in `config.json`.

The script bound to the sheet (**Extensions → Apps Script**) uses the same `Code.gs` with the four private settings left empty. Save it there, but don't deploy it.

### Time zone
The sheet (**File → Settings**) and both script projects (**Project Settings**) must use **India Standard Time**. Otherwise dates can be off by one day.

---

## Security

- This repository is **public**. Never commit the API key, the login password or a copy of `Code.gs` with the private settings filled in.
- The API URL in `config.json` is not a secret. Every request must still be signed in with the username and password, or carry the API key.
- If a phone is lost, change `API_KEY` (and the password) in the Hisaab API project and deploy a new version. Every existing session will be signed out.
