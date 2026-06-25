# Cleaning Log — Retail Orders Dataset

**Analyst:** Aparna Srivastava  
**Dataset:** raw_orders.xlsx  
**Total Raw Records:** 932  
**Records in Cleaned Dataset:** 912  

---

## 1. Issues Identified

### 1.1 Text Field Inconsistencies
- **Segment:** Values appeared in mixed case, all-caps, with leading/trailing spaces, and internal double spaces (e.g., `"  Consumer "`, `"SMALL BUSINESS"`, `"Small  Business"`).
- **Region:** Similar case and spacing problems across all four region values (North, South, East, West).
- **Category / Sub-Category:** Same pattern — some values fully uppercased, others with extra whitespace, some with double internal spaces (e.g., `"Office  Supplies"`).
- **Ship Mode:** Mixed case and spacing issues (e.g., `"Standard  Class"`, `"  First Class "`).
- **Payment Status / Order Status:** Inconsistent capitalisation and trailing spaces throughout.

### 1.2 Duplicate Records
- **Exact duplicate rows:** 20 rows were fully identical across all 21 fields.
- **Conflicting duplicate Order IDs:** After removing exact duplicates, 12 unique `order_id` values appeared more than once with differing data (e.g., different quantities or statuses). These rows total 32 records.

### 1.3 Date Format Problems
- `order_date` and `ship_date` contained at least 5 distinct date formats within the same column:
  - `21 Jul 2024` (day-month-year text)
  - `08/31/2024` (MM/DD/YYYY)
  - `06/08/2024` (ambiguous — treated as MM/DD/YYYY)
  - `28-11-2024` (DD-MM-YYYY)
  - `2024-05-24` (ISO 8601)
- No missing dates were present in the raw file, but mixed formats made direct comparison impossible.
- **21 records** had a ship date that preceded the order date — logically invalid.

### 1.4 Discount Field Problems
- **18 records** had a null/blank discount.
- **15 records** carried a negative discount value (e.g., `-0.19`, `-0.23`), which is commercially invalid.
- **8 records** stored discount as a percentage string (e.g., `"70%"`, `"85%"`) rather than a decimal.
- These anomalies caused widespread sales calculation mismatches.

### 1.5 Missing Values
- **Region:** 26 records had no region value.
- **Ship Mode:** 22 records had no ship mode value.
- All other columns were fully populated.

### 1.6 Sales Calculation Mismatches
- 65 records had a reported `sales` value that did not match the formula `quantity × unit_price × (1 − discount)` within a ±0.50 tolerance.
- Root causes: negative discounts inflating sales, percentage-formatted discounts not applied correctly in source system, and missing discount treated inconsistently.

---

## 2. Cleaning Actions Performed

| Field | Action |
|---|---|
| `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status` | Applied `TRIM` equivalent (strip), collapsed internal multiple spaces, then applied canonical value mapping |
| Exact duplicate rows | Removed 20 rows; kept the first occurrence of each |
| Conflicting duplicate Order IDs | Flagged with `data_quality_flag = Warning`; no deletion |
| Date fields (`order_date`, `ship_date`) | Parsed using multi-format detection; standardised to `YYYY-MM-DD` in cleaned file |
| `shipping_delay_days` | Computed as `ship_date − order_date` in calendar days |
| `discount` | Converted `%`-string values to decimal; kept negative values flagged as Invalid |
| Missing discount | Filled to `0` where all other sales fields were valid |
| Missing `region` | Filled with `"Unknown"`; flagged in quality report |
| Missing `ship_mode` | Filled with `"Unknown"`; flagged in quality report |

---

## 3. Business Rules Applied

| Rule | Decision |
|---|---|
| Missing region | Filled as `Unknown`; flagged in data quality report |
| Missing ship_mode | Filled as `Unknown`; flagged in data quality report |
| Null discount | Treated as `0` only when quantity, unit_price, and other fields are valid |
| Negative discount | Retained in dataset; flagged as `Invalid` in `data_quality_flag` |
| Discount > 1.0 | No such instances found in this dataset |
| Cancelled orders | Excluded from completed-sales pivot summaries |
| Failed payments | Excluded from completed-sales pivot summaries |
| Refunded orders | Included in a dedicated refund summary sheet in pivot report |
| Ship date before order date | Flagged as `Invalid`; record retained for audit trail |
| Exact duplicate rows | Removed — keeping one occurrence is standard deduplication practice |
| Conflicting duplicate Order IDs | Retained; flagged for manual review |

---

## 4. Assumptions Made

1. Where both `MM/DD/YYYY` and `DD/MM/YYYY` interpretations were valid for a given date string, `MM/DD/YYYY` was assumed as the intended format (consistent with the majority of unambiguous records in the dataset).
2. A `null` discount was assumed to mean "no discount applied" (i.e., equivalent to 0) when the remaining row was otherwise complete and internally consistent.
3. The column `sales` in the raw file is treated as the **reported** value; the new column `calculated_sales` is the analyst-verified figure. Both are retained for transparency.
4. For pivot summaries labelled "business performance," only orders with `order_status = Completed` AND `payment_status = Paid` were included, per standard retail reporting conventions.
5. Records with conflicting `order_id` values (same ID, different data) are assumed to be data entry errors at the source system — they are flagged rather than arbitrarily deleted.

---

## 5. Records Removed

| Removal Reason | Count |
|---|---|
| Exact duplicate rows | 20 |
| **Total Removed** | **20** |

---

## 6. Records Flagged

| Flag Value | Count | Reason |
|---|---|---|
| `Clean` | 776 | No quality issues detected |
| `Warning` | 100 | Minor issues: duplicate order_id, missing region/ship_mode, sales mismatch |
| `Invalid` | 36 | Critical issues: ship before order date, negative discount |

---

## 7. Calculated Columns Added

| Column | Formula / Logic |
|---|---|
| `cleaned_discount` | Normalised discount: `%` strings converted to decimal; nulls → `0` |
| `calculated_sales` | `quantity × unit_price × (1 − cleaned_discount)` |
| `calculated_profit` | `calculated_sales − cost` |
| `profit_margin` | `calculated_profit / calculated_sales` (0 where sales = 0) |
| `shipping_delay_days` | `ship_date − order_date` in calendar days |
| `order_month` | Month number extracted from `order_date` |
| `order_year` | Year extracted from `order_date` |
| `data_quality_flag` | `Clean`, `Warning`, or `Invalid` based on rule evaluation |

---

## 8. Limitations

- Date parsing for ambiguous formats (e.g., `06/08/2024`) follows a `MM/DD/YYYY` priority assumption, which may misclassify some records where the day was intended first.
- Negative discount records are flagged but not corrected — the actual intended discount value cannot be inferred without source system clarification.
- The `calculated_sales` column is the analyst's best approximation; unexplained mismatches (65 records) may indicate additional source-system logic not visible in this dataset (e.g., bundled pricing, applied coupons).
- Screenshots in this repository show data in a specific state at time of export; the cleaned file may differ slightly if reprocessed.
- No external lookup or reference data was used to validate product names, customer IDs, or pricing.
