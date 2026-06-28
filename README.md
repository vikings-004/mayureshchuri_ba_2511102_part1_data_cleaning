# Part 1 — Business Data Cleaning, Validation & Excel Reporting

## Problem Summary

This project cleans, validates, and reports on retail order-level sales data exported
from a company's internal systems. The raw export contained inconsistent text formatting,
mixed date formats, duplicate records, missing values, invalid discounts, sales/profit
calculation mismatches, and order-status inconsistencies. The goal was to produce a clean,
analysis-ready dataset, document every data-quality issue found, and build summary reports
a business stakeholder could use for review.

## Dataset Description

- **Source file**: `data/raw_orders.xlsx` (unchanged from the original export)
- **Size**: 932 order records, 21 columns
- **Fields**: order/customer identifiers, order and ship dates, customer segment/location,
  product category/sub-category, ship mode, quantity, unit price, discount, sales, cost,
  profit, payment status, and order status

## Tools Used

- Python (pandas, openpyxl) for cleaning, validation, and report generation
- LibreOffice (headless) for formula recalculation and error-checking
- Excel-native formats (number formatting, conditional fills, tables, charts) for all
  output workbooks

## Cleaning Steps Performed

1. **Text fields** — trimmed extra/leading/trailing spaces and standardized casing across
   `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`,
   `ship_mode`, `payment_status`, and `order_status`.
2. **Dates** — `order_date` and `ship_date` were supplied in four mixed formats
   (`21 Jul 2024`, `07/27/2024`, `28-11-2024`, `2024-05-24`). Both were parsed against all
   four formats and standardized to `YYYY-MM-DD`.
3. **Duplicates** — removed 20 exact full-row duplicates (kept first occurrence). 11
   order_ids had conflicting duplicate rows (different sales value or order_status); these
   were **kept and flagged**, not deleted, since there was no reliable way to determine
   which version was correct.
4. **Discount** — converted percent-string values (e.g. `"70%"`) to decimal fractions,
   then validated against the normal observed range.
5. **Calculated columns** — added `cleaned_discount`, `calculated_sales`,
   `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`,
   `order_year`, `data_quality_flag`, and supporting flag columns for every issue type.

Full step-by-step reasoning and every assumption is in `outputs/cleaning_log.md`.

## Business Rules Applied

| Rule Area | Action Taken |
|---|---|
| Missing `region` | Filled as `"Unknown"`, flagged |
| Missing `ship_mode` | Filled as `"Unknown"`, flagged |
| Missing `discount` | Treated as 0 only if quantity & unit price valid, else flagged |
| Negative / >50% discount | Flagged invalid, excluded from `cleaned_discount` |
| Cancelled orders | Excluded from completed-sales summary |
| Failed payments | Excluded from completed-sales summary |
| Refunded/Returned orders | Summarized separately |
| Ship date before order date | Flagged invalid, record kept |

## Summary of Data Quality Issues Found

| Issue | Count |
|---|---|
| Exact duplicate rows (removed) | 20 |
| Conflicting duplicate order_ids (flagged, kept) | 11 groups / 22 rows |
| Missing `region` | 25 |
| Missing `ship_mode` | 21 |
| Missing `discount` | 18 |
| Negative discount | 15 |
| Unusually high discount (>50%) | 15 |
| Discount stored as percent-string (e.g. `"70%"`) | 8 |
| Ship date earlier than order date | 22 |
| Sales calculation mismatch (vs. reported) | 34 |
| Profit calculation mismatch (vs. reported) | 34 |

**Final quality breakdown** (912 cleaned records): **757 Clean**, **84 Warning**,
**71 Invalid**. Full detail in `outputs/data_quality_report.xlsx`.

## Summary of Final Pivot Reports

`outputs/pivot_summary.xlsx` contains six pivot views, each sorted and/or filtered:

1. Sales & profit by region
2. Sales & profit by category and sub-category
3. Order count by ship mode
4. Profit margin by customer segment
5. Refunded / cancelled / failed orders by region
6. Monthly sales trend (with line chart)

## Key Business Insights

- **Completed sales totaled ₹57.08L** with **₹16.73L profit** (29.3% overall margin),
  across completed, non-cancelled, non-failed-payment orders.
- **South** is the top-performing region by sales (₹15.1L), narrowly ahead of West;
  the small number of records with an unresolved missing region (`Unknown`) account for
  comparatively little volume.
- **Copiers** (Technology) is the single largest sub-category by sales, with **Chairs**
  (Furniture) and **Storage** (Office Supplies) leading their respective categories.
- **Home Office** customers carry the highest average profit margin (30.2%), while
  **Small Business** customers have the lowest (28.1%) despite generating the most
  total sales of any segment.
- **34% of all orders** (310 of 912) did not contribute to the completed-sales summary —
  they were cancelled, had a failed payment, or were returned/refunded — which is a
  meaningful share worth investigating operationally.
- Average shipping delay is **3.8 days**; 22 records show a ship date earlier than the
  order date, which is logically impossible and likely reflects a data-entry or
  system-export error worth raising with the source systems team.

## Assumptions and Limitations

- The "unusually high discount" threshold (>50%) was inferred from the data's own
  distribution (legitimate discounts cluster between 0–25%), not a confirmed company policy.
- Conflicting duplicate order_ids were not auto-resolved; both versions remain flagged in
  `cleaned_orders.xlsx` for manual review, since no audit trail field was available to pick
  a "correct" version.
- `calculated_sales` and `calculated_profit` are left blank where the discount itself is
  invalid, rather than estimated, to avoid presenting a fabricated number as fact.
- A ±1 currency-unit tolerance was used when flagging sales/profit mismatches, to avoid
  treating trivial floating-point rounding as a data issue.

## Screenshots Included

| File | Shows |
|---|---|
| `screenshots/raw_data_preview.png` | Raw dataset before cleaning — mixed date formats, casing/spacing issues, missing values, percent-string discounts |
| `screenshots/cleaned_data_preview.png` | Cleaned dataset with calculated columns and quality flags (Clean / Warning / Invalid) |
| `screenshots/pivot_summary_1.png` | Sales and profit by region |
| `screenshots/pivot_summary_2.png` | Sales by category and sub-category |

## Repository Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx
│   └── cleaned_orders.xlsx
├── outputs/
│   ├── data_quality_report.xlsx
│   ├── pivot_summary.xlsx
│   └── cleaning_log.md
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```
