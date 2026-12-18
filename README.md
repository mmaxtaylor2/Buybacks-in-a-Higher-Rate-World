# Buybacks in a Higher-Rate World

Tests whether share buybacks still create value once the cost of capital rises, using Apple and Intel as contrasting cases.

**Model (Google Sheets, view only):** [open the model](https://docs.google.com/spreadsheets/d/1wpA_JO31PK0mlN-kghso2S5RIeTmU9Z_QyFaFlxHB9w/edit?usp=sharing)

![Buyback value test](assets/buyback_value_test.svg)

## Results

- **Apple spent $77.6B on buybacks in FY2023** while trading about **52% above** the value its free cash flow supports at an 8.47% WACC ($2.54T market cap vs. a $1.67T break-even value)
- **Buybacks still fail under stress:** at +200 bps rates and lower growth, the break-even value drops to $1.11T
- **Intel had negative free cash flow (−$14.3B)** and paused buybacks, so it fails the test outright
- **Bottom line:** at these prices, reinvestment beats buybacks for Apple, and capital preservation is the rational call for Intel

## How It Works

1. **WACC:** built for each company from a 10Y rate, equity risk premium, cost of debt and target weights
2. **Break-even value:** free cash flow ÷ (WACC − growth). This is the market cap at which buybacks just earn the cost of capital
3. **Stress tests:** +100/+200 bps rates, lower terminal growth, and both together
4. **Alternatives:** debt paydown, capex/R&D, M&A and dividends, each compared against WACC

## Files

```
memo/      executive summary
assets/    headline chart and model screenshots
```

Full framework and screenshots: [METHODOLOGY.md](METHODOLOGY.md)
