# Part 1 — Business Data Cleaning, Validation & Excel Reporting

**Analyst:** Aparna Srivastava  
**Course:** Business Analytics with Generative & Agentic AI  
**Institution:** BITS School of Management  

---

## Problem Summary

A retail company exports order-level transactional data from multiple internal systems. The raw dataset accumulates issues over time — inconsistent text casing, mixed date formats, duplicate records, invalid discount values, and calculation mismatches between reported and expected figures. This project delivers a fully cleaned, validated, analysis-ready version of the data along with structured quality reports and pivot-based business summaries.

---

## Dataset Description

| Attribute | Value |
|---|---|
| File | `raw_orders.xlsx` |
| Total Records | 932 |
| Columns | 21 |
| Domain | Retail order management |
| Geographic Scope | Multiple Indian regions (North, South, East, West) |
| Time Period | 2024–2025 |

**Column Overview:**

`order_id`, `order_date`, `ship_date`, `customer_id`, `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `product_name`, `ship_mode`, `quantity`, `unit_price`, `discount`, `sales`, `cost`, `profit`, `payment_status`, `order_status`

---

## Tools Used

| Tool | Purpose |
|---|---|
| Python 3 | Core scripting for cleaning and file generation |
| pandas | Data loading, transformation, and aggregation |
| openpyxl | Excel file creation, formatting, and pivot sheet generation |
| Excel (for screenshots) | Visual preview of outputs |

---

## Cleaning Steps Performed

### Step 1 — Preserve Raw Data
The original `raw_orders.xlsx` is kept unmodified inside `data/`. All transformations were applied to an in-memory copy and written to a separate `cleaned_orders.xlsx`.

### Step 2 — Text Field Standardisation
All string-type categorical columns were processed through a three-stage pipeline:
1. Strip leading and trailing whitespace
2. Collapse internal multiple spaces to a single space
3. Apply a canonical value mapping (e.g., `"SMALL BUSINESS"` → `"Small Business"`)

Fields processed: `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`

### Step 3 — Date Cleaning and Standardisation
Both `order_date` and `ship_date` contained at least five distinct date format patterns. A multi-format parser was written to handle each systematically. All dates in the cleaned file are stored in `YYYY-MM-DD` format. A new column `shipping_delay_days` calculates the difference in calendar days. Records where ship date preceded order date were flagged as `Invalid`.

### Step 4 — Duplicate Handling
- **Exact duplicates** (20 rows): Removed using drop-duplicates on all columns.
- **Conflicting Order IDs** (12 unique IDs, 32 rows): Retained and flagged with `data_quality_flag = Warning`.

### Step 5 — Business Rule Enforcement
All six business rules from the specification were applied (see Business Rules section below).

### Step 6 — Discount Standardisation
- Percentage strings (e.g., `"70%"`) converted to decimal equivalents.
- Null discounts set to `0` where row was otherwise valid.
- Negative discounts flagged as `Invalid`.

### Step 7 — Calculated Column Creation
Eight derived columns were added to `cleaned_orders.xlsx` (see Calculated Columns section).

### Step 8 — Data Quality Report
Eight-sheet quality report (`data_quality_report.xlsx`) documenting all findings.

### Step 9 — Pivot Summary Report
Seven pivot summary sheets covering all required business dimensions.

---

## Business Rules Applied

| Rule | Outcome |
|---|---|
| Missing `region` | Filled as `Unknown`; flagged in quality report |
| Missing `ship_mode` | Filled as `Unknown`; flagged in quality report |
| Null discount with valid row | Treated as `0` |
| Negative discount | Flagged as `Invalid` |
| Cancelled orders | Excluded from completed sales pivot summaries |
| Failed payments | Excluded from completed sales pivot summaries |
| Refunded orders | Summarised in a dedicated sheet in pivot report |
| Ship date before order date | Flagged as `Invalid` |

---

## Data Quality Issues — Summary

| Issue | Count |
|---|---|
| Exact duplicate rows removed | 20 |
| Conflicting duplicate Order IDs | 12 (32 rows flagged) |
| Missing region values | 26 |
| Missing ship mode values | 22 |
| Missing discount values | 18 |
| Negative discount values | 15 |
| Discount stored as percentage string | 8 |
| Ship date before order date | 21 |
| Sales calculation mismatches | 65 |
| **Clean records** | **776** |
| **Warning records** | **100** |
| **Invalid records** | **36** |

---

## Pivot Report Summary

| Sheet | Coverage |
|---|---|
| By Region | Total sales, profit, order count, average margin — sorted by sales descending |
| By Category | Sales and profit broken down by category and sub-category |
| By Ship Mode | Order count and average delivery delay by shipping mode |
| By Segment | Average profit margin and totals by customer segment — sorted by margin |
| Exceptions by Region | Cancelled, returned, and failed-payment orders per region |
| Monthly Sales Trend | Month-over-month sales and profit across 2024–2025 |
| Refunded Orders | Regional breakdown of refunded transaction volume |

---

## Key Business Insights

1. **Data integrity concerns are significant** — over 10% of raw records carry at least one quality issue, pointing to gaps in source system validation.
2. **Discount field is unreliable at source** — three distinct encoding problems (nulls, negatives, percentage strings) suggest the discount column is populated by different tools or teams.
3. **21 logistically impossible records** (ship before order) indicate a date-entry or system-sync problem that warrants investigation at the operational level.
4. **Cancelled and failed-payment orders are regionally distributed** — the Exceptions by Region pivot can help operations teams target root-cause investigations geographically.
5. **Sub-category profitability varies widely** — the By Category pivot reveals which sub-categories drive margins and which dilute them, useful for procurement and pricing decisions.

---

## Assumptions and Limitations

- Ambiguous dates defaulted to `MM/DD/YYYY` interpretation.
- Negative discounts were not corrected — the true intended value is unknown without source data.
- `calculated_sales` replaces reported `sales` for analysis; the original column is excluded from the cleaned export but differences are documented in the quality report.
- Only `Completed` + `Paid` records are used in business performance pivot sheets.
- No external validation data (pricing catalogues, customer master) was available.

---

## Screenshots Included

| File | Content |
|---|---|
| `raw_data_preview.png` | First rows of the raw dataset before any cleaning |
| `cleaned_data_preview.png` | Cleaned dataset with all derived columns visible |
| `pivot_summary_1.png` | Sales and profit by region pivot |
| `pivot_summary_2.png` | Monthly sales trend pivot |

---

## Repository Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx          ← Original, unmodified
│   └── cleaned_orders.xlsx      ← Fully cleaned and validated
├── outputs/
│   ├── data_quality_report.xlsx ← 8-sheet quality analysis
│   ├── pivot_summary.xlsx       ← 7-sheet business pivot report
│   └── cleaning_log.md          ← Detailed decision log
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```
