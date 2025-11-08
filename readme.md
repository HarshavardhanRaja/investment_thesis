# Investment Thesis – NBFC & HFC Portfolio

This repository contains my personal investment research notes and frameworks,
starting with a focused portfolio of Indian NBFCs and Housing Finance Companies.

> ⚠️ Personal research only. Not investment advice.  
> I may be wrong, markets may be crazy, and none of this is a recommendation
> for anyone else.

---

## Current Focus: NBFC + HFC Portfolio (₹10L)

I am building and tracking a concentrated portfolio of:

- **NBFCs (non-housing)**
  - Bajaj Finance (BAJFINANCE)
  - Cholamandalam Investment & Finance (CHOLAFIN)
  - Shriram Finance (SHRIRAMFIN)

- **Housing Finance Companies (HFCs)**
  - Can Fin Homes (CANFINHOME)
  - Home First Finance (HOMEFIRST)
  - Aptus Value Housing Finance (APTUS)

Target allocation (approx):

- **NBFCs:** 45%
- **HFCs:** 55%

Detailed allocation and rules are documented in my private notes and in the
quarterly tracker template.

---

## Structure

```text
investment_thesis/
├── README.md
├── nbfc_hfc/
│   ├── bajaj_finance.md
│   ├── cholamandalam_investment.md
│   ├── shriram_finance.md
│   ├── can_fin_homes.md
│   ├── home_first_finance.md
│   └── aptus_value_housing.md
└── templates/
    └── portfolio_tracker_quarterly.md
```

---

## Live Portfolio Tracker (Google Sheets)

I also track my live positions, quantities, and P&L here:

[👉 Screener Link](https://www.screener.in/watchlist/9609189/)

[👉 Open Google Sheets Portfolio Tracker](https://docs.google.com/spreadsheets/d/1NULtYhCQ_XCaz0_CWexxYnKGxH6nVmpPcKRXc4hur7U/edit?usp=sharing)

total invested in BAJFINANCE =SUMIFS(F:F, B:B, "BAJFINANCE", C:C, "BUY")
total quantity currently held = =SUMIFS(D:D, B:B, "BAJFINANCE", C:C, "BUY") - SUMIFS(D:D, B:B, "BAJFINANCE", C:C, "SELL")
average buy price =SUMIFS(F:F, B:B, "BAJFINANCE", C:C, "BUY") / SUMIFS(D:D, B:B, "BAJFINANCE", C:C, "BUY")
