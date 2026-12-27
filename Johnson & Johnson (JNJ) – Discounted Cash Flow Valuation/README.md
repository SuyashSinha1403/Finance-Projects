# Johnson & Johnson (JNJ) – Discounted Cash Flow Valuation

**Valuation date:** 24 December 2026  
**First version:** December 2025, valued on 2024 results

## Project Overview
This project presents a bottom-up intrinsic valuation of Johnson & Johnson (JNJ) using a Discounted Cash Flow (DCF) framework. The objective is to estimate the intrinsic equity value per share based on normalized operating performance and long-term business fundamentals.

The model is designed with a clear separation between assumptions, operating forecasts, cash flow generation, and valuation outputs to ensure transparency and auditability.

This update moves the model forward a year. It starts from 2025 actual results, uses the September 2026 balance sheet, and discounts cash flows from 2027 to 2031.

## Result

| | 2025 version | 2026 update |
|---|---|---|
| Intrinsic value per share | $189.60 | $202.06 |
| WACC | 6.14% | 7.26% |
| Beta | 0.35 | 0.54 |
| Terminal growth | 2.25% | 2.25% |

JNJ closed at $257.76 on 24 December 2026, so the model's value is about 22% below the market price. The peer comparison gives $177 to $198 per share.

| Case | Value per share | Sales growth a year, 2026 to 2031 | Operating margin in 2031 |
|---|---|---|---|
| Bear | $169.54 | 3.7% | 26.6% |
| Base | $202.06 | 5.4% | 28.5% |
| Bull | $241.67 | 7.5% | 30.5% |

The bear and bull cases mix sourced figures with judgement. The Assumptions sheet says which is which.

## Methodology
The valuation follows a standard unlevered DCF approach:

- Forecast operating performance over a 5-year explicit period
- Compute unlevered free cash flows (UFCF)
- Discount cash flows using the Weighted Average Cost of Capital (WACC)
- Estimate terminal value using the Gordon Growth Model
- Convert enterprise value to equity value by adjusting for net debt and unpaid talc claims
- Derive intrinsic value per share using diluted shares outstanding

This approach isolates operating performance from financing decisions and reflects long-run, sustainable cash generation.

## Model Structure
The Excel model is organized into clearly defined sections:

- **Assumptions**: Every input once, with its date, source and reason, plus one switch that picks the bear, base or bull case
- **Assumption review**: Each 2025 assumption against the current one, and its effect on the price
- **Operating Forecast**: Revenue, operating income, depreciation, CapEx, and working capital projections
- **WACC**, **FCF**, **Terminal Value** and **Discounting**: Step-by-step valuation
- **EV to Equity Value**: Conversion of enterprise value to equity value per share
- **FULL DCF**: The whole valuation on one page
- **Cases**: Bear, base and bull worked out in full, side by side
- **Sensitivity**: Four tables (WACC and terminal growth, beta and risk premium, beta and Treasury yield, sales growth and margin), plus five what-if cases
- **Price bridge**: What moved the price from the 2025 version to this one
- **Financial statements**: Income statement, cash flow and balance sheet, 2021 to 2025
- **Sources and open items**: Where each figure comes from and what is still open

All key assumptions are editable in the Assumptions sheet, enabling easy scenario and sensitivity analysis.


## Relative Valuation
`RelativeValuation.xlsx` compares JNJ with eight large drug makers on EV/EBITDA, using results for the 12 months to September 2026 (Roche to June 2026). Figures are converted to US dollars. Eli Lilly and UnitedHealth are shown but not counted.

- Peer average: 13.3x, or about $177 per JNJ share
- Weighted by market value: 14.8x, or about $198 per JNJ share
- JNJ itself: 19.0x

## Data Extraction & Preprocessing
For the first version, financial statements (Income Statement, Cash Flow Statement, and Balance Sheet) were programmatically extracted using Python via the `yfinance` library.

The extraction script:
- Pulls full historical financial statements from Yahoo Finance
- Formats year-wise columns
- Scales values to USD millions
- Exports cleaned data to Excel for downstream valuation modeling

This ensures data transparency, reproducibility, and a clear separation between data sourcing and valuation logic.

The 2026 update adds 2025 results and the latest balance sheet from JNJ's SEC filings, the company's own guidance and targets, market data of 24 December 2026, and risk premiums from Damodaran (NYU Stern, January 2026).


## Key Outputs
- Enterprise Value (EV)
- Equity Value
- Intrinsic Value per Share
- Sensitivity of valuation to discount rate and terminal growth assumptions
  
## Key Insights
- Valuation is highly sensitive to WACC and terminal growth assumptions, as expected for a mature large-cap company
- Beta matters most: with JNJ's own five-year beta of 0.235 the value is $277, and with the 0.54 used here it is $202
- Even at JNJ's own growth and margin targets the model gives $233, below the market price
- The terminal value is about 80% of enterprise value, so most of the price depends on what happens after 2031
- Conservative normalization choices lead to intrinsic values that may differ materially from current market prices
- The model focuses on sustainable cash flows rather than short-term accounting noise or one-off items

