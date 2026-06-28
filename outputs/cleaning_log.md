# Cleaning Log — Retail Order Data

Source: `data/raw_orders.xlsx` (932 records, 21 columns)
Output: `data/cleaned_orders.xlsx` (912 records, 43 columns)

## 1. Issues Found

### Text fields
All 10 text fields (`customer_name`, `segment`, `region`, `state`, `city`, `category`,
`sub_category`, `ship_mode`, `payment_status`, `order_status`) contained inconsistent
casing (e.g. `Consumer` / `consumer` / `CONSUMER`), leading/trailing spaces, and internal
double spaces (e.g. `Rohan  Mehta`, `Office  Supplies`). No genuinely different category
names referring to the same thing were found beyond these spacing/casing variants.

### Dates
`order_date` and `ship_date` were supplied in four different formats mixed together within
the same column: `21 Jul 2024`, `07/27/2024`, `28-11-2024`, and `2024-05-24`. All 932 raw
values in both columns parsed successfully once all four formats were checked — there were
no missing dates and no unparseable text values in this dataset.

22 records had a `ship_date` earlier than the corresponding `order_date`. These are flagged
as invalid shipping records (`ship_before_order_flag = TRUE`) and excluded from "clean" status,
but were not deleted.

### Duplicates
- 20 rows were **exact** full-row duplicates of another row already in the dataset.
- 31 distinct `order_id` values appeared more than once in the raw data.
  - 20 of those order_ids' duplicate rows were the exact duplicates above (now resolved by removal).
  - 11 order_ids had duplicate rows with **conflicting data** (different `sales` value and/or
    different `order_status` between the two copies). One order_id (`ORD-2024-10124`) appeared
    three times: two copies were identical to each other, one copy conflicted.

### Missing values
- `region`: 26 missing in raw data (25 remaining after exact-duplicate removal).
- `ship_mode`: 22 missing in raw data (21 remaining after exact-duplicate removal).
- `discount`: 18 missing.

### Discount issues
- 18 missing values.
- 15 negative values (e.g. -0.24, -0.19) after exact-duplicate removal.
- 15 unusually high values (>50%) after exact-duplicate removal, including 8 values stored
  as percent-strings (`"70%"`, `"85%"`) rather than decimal fractions — these were
  numerically converted (70% → 0.70) before being flagged as out-of-range, since the normal
  observed discount range in this dataset is 0%–25% with occasional values up to 65%.

### Calculation mismatches
- 34 records (after exact-duplicate removal) where the reported `sales` value did not match
  `quantity × unit_price × (1 − discount)` within a tolerance of ±1.
- 34 records where the reported `profit` value did not match `calculated_sales − cost`
  within a tolerance of ±1.

### Order/payment status
- `order_status`: Completed (622 raw), Returned (164 raw), Cancelled (146 raw).
- `payment_status`: Paid (704 raw), Pending (87 raw), Refunded (72 raw), Failed (69 raw).
- 2 records were "Completed" order status but "Failed" payment status — these are excluded
  from the completed-sales summary per business rules.

## 2. Cleaning Actions Performed

1. **Text fields**: collapsed multiple/leading/trailing spaces, then applied title case to
   produce one consistent label per category (e.g. `OFFICE SUPPLIES`, `office  supplies`,
   `Office Supplies ` → `Office Supplies`).
2. **Dates**: parsed against all four observed formats and standardized both `order_date` and
   `ship_date` to `YYYY-MM-DD` in the cleaned file.
3. **Duplicates**: removed the 20 exact full-row duplicates (kept first occurrence). The 11
   conflicting duplicate order_ids were **not** deleted — both rows were kept and flagged with
   `is_conflicting_duplicate = TRUE` for manual review, since picking one version over the
   other would require business context this dataset doesn't provide.
4. **Discount**: converted percent-strings to decimal fractions; built `cleaned_discount` —
   missing discount is treated as 0 only when `quantity` and `unit_price` are both valid;
   negative or >50% discounts are excluded from `cleaned_discount` (set to blank) and flagged
   invalid rather than guessed at.
5. **Calculated columns** added: `cleaned_discount`, `calculated_sales`, `calculated_profit`,
   `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, `data_quality_flag`,
   plus supporting boolean flag columns for every issue type listed above and a
   `contributes_to_completed_sales` / `is_refund` indicator pair.

## 3. Business Rules Applied

| Rule | Applied as |
|---|---|
| Missing `region` | Filled as `"Unknown"`, flagged via `region_missing_flag` |
| Missing `ship_mode` | Filled as `"Unknown"`, flagged via `ship_mode_missing_flag` |
| Missing `discount` | Treated as 0 only if `quantity` and `unit_price` are valid; otherwise left blank and flagged |
| Negative discount | Flagged invalid (`discount_negative_flag`), excluded from `cleaned_discount` |
| Discount above allowed range (>50%) | Flagged invalid (`discount_too_high_flag`), excluded from `cleaned_discount` |
| Cancelled orders | Excluded from completed-sales summary via `contributes_to_completed_sales = FALSE` |
| Failed payments | Excluded from completed-sales summary via `contributes_to_completed_sales = FALSE` |
| Refunded/Returned orders | Summarized separately via `is_refund = TRUE`; see `pivot_summary.xlsx` "Non-Completed by Region" sheet |
| Ship date before order date | Flagged invalid (`ship_before_order_flag`), record kept |

## 4. Assumptions Made

- The "normal" discount range was inferred from the data itself (clustering between 0% and
  25%, with some legitimate values up to 65%); values above 50% combined with the percent-string
  formatting were treated as the "unusually high" cases the brief asks to flag, since true business
  discount caps weren't provided.
- For records with a missing discount, "all other sales fields are valid" was interpreted as
  `quantity > 0` and `unit_price > 0` being present and numeric.
- A ±1 currency-unit tolerance was used for sales/profit mismatch detection to avoid flagging
  trivial floating-point rounding differences as data quality issues.
- `calculated_sales` and `calculated_profit` use `cleaned_discount` (not the raw discount), so
  rows with an invalid discount will show a blank `calculated_sales`/`calculated_profit` rather
  than a misleading number.

## 5. Records Removed

- **20 rows removed** — exact full-row duplicates (kept the first occurrence of each).
- No other rows were removed. All flagged issues (missing values, invalid discounts, date
  sequence problems, conflicting duplicates, calculation mismatches) were **flagged, not deleted**,
  so the business can review and decide on disposition.

## 6. Records Flagged

Final `data_quality_flag` distribution across the 912 cleaned records:

| Flag | Count | Meaning |
|---|---|---|
| Clean | 757 | Passed all validation checks |
| Warning | 84 | Missing/filled field or a sales-profit mismatch, but otherwise usable |
| Invalid | 71 | Invalid discount, ship-before-order date issue, or conflicting duplicate — needs manual review |

(See `outputs/data_quality_report.xlsx` for the full breakdown by issue type.)

## 7. Limitations of the Cleaning Process

- The 11 conflicting duplicate order_ids were not resolved to a single "true" record because
  there was no reliable way (timestamp, audit trail, etc.) to determine which version was correct.
  Both versions remain in `cleaned_orders.xlsx`, flagged for manual review.
- Rows with an invalid discount have a blank `calculated_sales`/`calculated_profit` rather than
  an estimated value, since fabricating a number would misrepresent the true uncertainty.
- The "unusually high discount" threshold (>50%) is a reasonable inference from the observed
  distribution, not a confirmed company policy threshold — it should be validated with the
  business before being used to auto-reject orders.
- No customer- or product-master data was available to cross-check `customer_name` against
  `customer_id`, or `product_name` against a catalog, so duplicate-naming issues at that level
  (if any) were out of scope for this cleaning pass.
