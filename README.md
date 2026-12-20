# Buybacks in a Higher-Rate World

**Skills:** Google Sheets · WACC · free cash flow valuation · capital allocation · scenario analysis

**Keywords:** Capital allocation · Cost of capital (WACC) · Valuation · Free cash flow · Scenario analysis

Buybacks only create value if the company is buying its stock for less than it's worth. I wanted to test that once rates went up, using Apple (huge buybacks) and Intel (buybacks paused) as opposite cases.

**Model (Google Sheets, view only):** [open the model](https://docs.google.com/spreadsheets/d/1wpA_JO31PK0mlN-kghso2S5RIeTmU9Z_QyFaFlxHB9w/edit?usp=sharing)

![Buyback value test](assets/buyback_value_test.svg)

**What I found**
- **Apple spent $77.6B on buybacks in FY2023** while its market cap ($2.54T) sat about 52% above the value its free cash flow supports at an 8.47% WACC ($1.67T)
- **The gap gets wider under stress.** With rates 200 bps higher the break-even value falls to $1.25T, and with higher rates plus lower growth it falls to $1.11T
- **Intel had negative free cash flow (−$14.3B)** and paused buybacks, so it fails the test outright
- At these prices, reinvesting looks better than buybacks for Apple, and holding onto cash makes sense for Intel

**How it works:** I built a WACC for each company, then found the break-even value: free cash flow ÷ (WACC − growth). That's the market cap where buybacks just earn the cost of capital. The stress tests add +100 and +200 bps to rates, cut long-term growth, and combine the two.

**Notes:** the executive summary is in `memo/` and the full framework is in [METHODOLOGY.md](METHODOLOGY.md).

## Pipeline

```mermaid
flowchart LR
    S0["10-K data<br/>FCF, buybacks, shares"]
    S1["WACC build"]
    S2["Break-even value<br/>FCF ÷ (WACC − g)"]
    S3["Rate and growth<br/>stress tests"]
    S4["Buyback vs.<br/>alternatives"]
    S0 --> S1 --> S2 --> S3 --> S4
```
