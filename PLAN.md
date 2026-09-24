# Investment Tracker — Project Plan

A personal web app for tracking investments. Data is entered by hand, one user, runs locally.

## Goals

- Record every investment transaction (buys, sells, dividends, fees, deposits, withdrawals).
- Always know what you hold, what it cost, what it's worth now, and how much you've gained or lost.
- See the portfolio at a glance: total value, gains, and allocation by asset class and account.
- Keep it simple, correct, and easy to back up.

## Non-goals (for v1)

- Automatic syncing with banks or brokers.
- Live market prices (current prices are typed in by hand; an API can be added later).
- Multiple users, public sign-up, or tax filing.

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Language | Python 3.12+ | Matches the repo setup |
| Web framework | Django 5 | Built-in database migrations, form validation, and an admin panel that gives a data-entry UI from day one |
| Database | SQLite | One file, zero setup, easy to back up; fine for a single user |
| UI | Django templates + HTMX + Pico.css | Server-rendered pages with light interactivity and no JS build step |
| Charts | Chart.js (from a CDN) | Allocation pie chart and value bar charts |
| Tooling | uv (dependencies), ruff (lint + format), pytest + pytest-django (tests) | Fast and standard |
| CI | GitHub Actions | Runs lint and tests on every push |

**Money rule:** all amounts and quantities use `Decimal`, never `float`. Quantities allow up to 10 decimal places so crypto and fractional shares work.

## Data model

```
Account          name, kind (brokerage / retirement / crypto / other), currency, notes
Asset            symbol, name, asset_class (stock / etf / fund / bond / crypto / cash / other), currency
Transaction      account → Account, asset → Asset (nullable for cash moves),
                 kind (BUY / SELL / DIVIDEND / INTEREST / FEE / DEPOSIT / WITHDRAWAL / SPLIT),
                 date, quantity, price, fees, notes
PricePoint       asset → Asset, date, price   (the manually entered "current" price, with history)
```

Holdings are **not stored**. They're always worked out from the transactions, so they can't drift out of sync.

## Portfolio engine (the core)

A plain Python module (`portfolio/engine.py`) with no Django dependencies, so it's easy to test thoroughly:

- **Positions:** quantity held per asset (and per account), with splits taken into account.
- **Cost basis:** FIFO lots (default). Average cost may be added later as a setting.
- **Realized gain/loss:** worked out when lots are sold.
- **Unrealized gain/loss:** latest `PricePoint` × quantity − remaining cost basis.
- **Income:** dividends and interest, per asset and in total.
- **Cash balance** per account: deposits − withdrawals − buys + sells + income − fees.
- **Allocation:** market value by asset class, by account, and by asset.
- **Validation:** refuse a sell larger than the quantity held on that date.

## Pages

1. **Dashboard:** total value, total cost, unrealized and realized gain, income, and an allocation chart.
2. **Holdings:** a table of each position (quantity, average cost, price, value, gain $ and %), filterable by account.
3. **Transactions:** a filterable list plus add/edit/delete forms.
4. **Prices:** one form to update the current price of every held asset at once, showing when each was last updated.
5. **Accounts & Assets:** simple management pages. The Django admin also covers everything.
6. **Export:** download all transactions as a CSV file for backup.

## Milestones

| # | Milestone | Done when |
|---|---|---|
| 0 | **Project setup:** Django project, uv, ruff, pytest, GitHub Actions CI, README with run instructions | `uv run python manage.py runserver` shows a page; CI is green |
| 1 | **Data model:** models, migrations, admin registration, sample-data command | Transactions can be entered through the admin panel |
| 2 | **Portfolio engine:** positions, FIFO cost basis, realized/unrealized gains, income, cash, allocation | Unit tests cover buys, partial sells, splits, dividends, fees, and overselling |
| 3 | **Core pages:** Transactions (list + forms), Holdings, Prices | Everyday use works without the admin panel |
| 4 | **Dashboard:** summary numbers + allocation chart | The whole portfolio is visible on one screen |
| 5 | **Polish:** CSV export, input validation messages, empty states, mobile-friendly layout | Ready for daily use |

Each milestone is a small, reviewable commit series with tests.

## Future ideas (after v1)

- Fetch prices automatically from a market-data API (e.g. Yahoo Finance or Alpha Vantage).
- Import transactions from broker CSV exports.
- Multiple currencies with exchange rates.
- Portfolio value over time and time-weighted return (needs price history).
- Login + deployment so it can be reached from a phone.

## Open decisions

1. **Currency:** one base currency (which one?), or several currencies?
2. **Cost basis method:** FIFO (proposed), or average cost?
3. **Asset types:** which ones do you actually hold? (stocks, ETFs, funds, bonds, crypto…)
4. **Where it runs:** only on your computer (proposed for v1), or hosted online so you can reach it from your phone? Hosting online requires a login.
