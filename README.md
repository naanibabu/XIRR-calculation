# 📈 Portfolio XIRR Calculator

### Multi-Year Stock Portfolio Return Tracking

**From three years of Zerodha tradebooks to one annualised return figure, built to track holdings and measure portfolio performance.**

![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Zerodha](https://img.shields.io/badge/Zerodha%20Tradebook-387ED1?style=for-the-badge&logo=zerodha&logoColor=white)
![XIRR](https://img.shields.io/badge/XIRR-233D4D?style=for-the-badge)

## 📌 Overview

This spreadsheet consolidates equity trades from **FY23-24, FY24-25 and FY25-26** and calculates the portfolio's **XIRR (Extended Internal Rate of Return)**, the annualised return when money is invested or withdrawn on different dates.

> 💡 Unlike simple return or CAGR, XIRR accounts for both the **amount** and the **timing** of every cash flow.

## 🎯 What It Does

| # | Goal | Sheet |
|---|---|---|
| 1 | Consolidate historical trades | `Combined_Trades` |
| 2 | Track net quantity held per stock | `Net_quantity_held`, `Open Positions` |
| 3 | Value open positions at current prices (₹) | `Open Positions` |
| 4 | Calculate the annualised return | `XIRR_calculator` |

## 🔑 Result

> ### Portfolio XIRR: **18.43%**

The figure includes realized trades and the current market value of open positions. It updates when current prices are entered.

## 🛠️ Pipeline

```
Zerodha Tradebooks (FY23-24, FY24-25, FY25-26)
        │
        ▼
 📥 Combined_Trades      →  Append years, add Trade Value and Cash Flow
        │
        ▼
 📦 Net_quantity_held    →  Bought minus sold, per symbol
        │
        ▼
 💼 Open Positions       →  Filter held stocks, enter current price
        │
        ▼
 📈 XIRR_calculator      →  Trades + current holdings → XIRR
```

## 🗂️ Data

Transaction-level equity tradebooks exported from Zerodha, one tab per financial year (1 April to 31 March).

| Stage | Columns |
|---|---|
| Raw | Symbol, ISIN, Trade Date, Exchange, Segment, Series, Trade Type, Auction, Quantity, Price |
| Retained | Symbol, Trade Date, Trade Type, Quantity, Price |
| Calculated | Trade Value (Quantity × Price), Cash Flow (signed by Trade Type) |

Conditional formatting on Trade Type distinguishes buys from sells.

## ⚙️ Key Formulas

<details>
<summary><b>▶ Show sheet formulas</b></summary>

**Unique list of symbols**

```
=SORT(UNIQUE(FILTER(Combined_Trades!A3:A, Combined_Trades!A3:A<>"")))
```

**Net quantity held**

```
=IF(A3="", "",
  SUMIFS(Combined_Trades!D3:D, Combined_Trades!A3:A, A3, Combined_Trades!C3:C, "BUY")
  - SUMIFS(Combined_Trades!D3:D, Combined_Trades!A3:A, A3, Combined_Trades!C3:C, "SELL"))
```

**Open positions only**

```
=FILTER(Net_quantity_held!A3:B, Net_quantity_held!B3:B>=1)
```

**Historical trades in `XIRR_calculator`**

```
={Combined_Trades!A3:E833, Combined_Trades!G3:G833}
```

Open positions are appended below with today's date, and their market value as a positive cash flow.

**Portfolio XIRR**

```
=XIRR(G6:G905, C6:C905, 0.1)
```

</details>

## 📐 How XIRR Works

XIRR is the rate `r` at which the Net Present Value of all cash flows equals zero.

$$
\sum_{i=0}^{n} \frac{P_i}{(1+r)^{\frac{d_i - d_0}{365}}} = 0
$$

`P_i` is cash flow *i* (negative for investments, positive for withdrawals), `d_i` is its date and `d_0` is the first date.

<details>
<summary><b>▶ Show worked example</b></summary>

| Date | Cash flow | Days |
|---|---:|---:|
| 01-Jan-2025 | -₹10,000 | 0 |
| 01-Apr-2025 | -₹5,000 | 90 |
| 01-Jul-2025 | -₹5,000 | 181 |
| 01-Jan-2026 | +₹23,000 | 365 |

₹20,000 invested returns ₹23,000, an absolute return of 15%. Since the money was not all invested for the full year, the XIRR is higher: **18.63%**.

</details>

## 🚀 How to Use

1. Add the Zerodha tradebook data to the yearly tabs.
2. Combine the rows in `Combined_Trades`.
3. Enter current market prices in `Open Positions`.
4. Read the return at the top of `XIRR_calculator`.

> **Note:** Some ranges are fixed (e.g. `A3:E833`, `G6:G905`). Extend them when adding more trades.

## 🧠 Skills Demonstrated

`Google Sheets` `XIRR` `SUMIFS` `FILTER` `UNIQUE` `Conditional Formatting` `Data Consolidation` `Portfolio Analysis`

### 📬 Let's Connect

**Ghantasala Nani Babu**, Data Analyst
[LinkedIn](https://www.linkedin.com/in/ghantasala-nani-babu-b87760255/) • [GitHub](https://github.com/naanibabu) • [Email](mailto:ghantasalananibabu@gmail.com)
