# RetailBrain AI — Task 1: Create Your Business and Its Reports

## Project status
This is a fictional, synthetic case-study dataset created for the RetailBrain AI project. No real customer or business data is used.

## Business
Nisha owns two fictional bread shops:
- **Campus Crust (ST01):** college-area shop serving students and staff.
- **Homestead Bakes (ST02):** residential-area shop serving families.

Products:
- Classic White Bread — ₹40 per loaf
- Whole-Wheat Bread — ₹50 per loaf
- Multigrain Bread — ₹60 per loaf

Sales channels:
- COUNTER — purchases made directly at the shop.
- ONLINE — orders placed through the online ordering channel.

## Reporting period and rules
- Period: 30 November 2026 through 13 December 2026 (14 consecutive calendar days).
- Each store/channel is expected to submit one daily report for each date.
- Reports are due by 10:00 AM on the following calendar day.
- A report marked `RECEIVED` means a report arrived and was checked.
- `CONFIRMED_ZERO` means the report arrived and explicitly confirmed zero orders.
- `MISSING` means the expected report did not arrive by the deadline. It is unknown, not zero.
- The daily report register contains 14 days × 2 stores × 2 channels = 56 expected report slots.

## Special cases included
1. Discounts: item-level discounts are recorded in `discount_inr`; line totals are after discount.
2. Genuine similar purchases: two different customers placed separate orders for the same two-loaf whole-wheat basket at Homestead Bakes on 2 December. They have different order IDs and source transaction IDs, so they are not duplicates.
3. Large order: `ORD-EVENT-01` is an 120-loaf college event order at Campus Crust on 5 December. It is labelled `COLLEGE_EVENT` and should be analysed separately from ordinary household/student demand.
4. Confirmed zero sales: Campus Crust online on 6 December has a `CONFIRMED_ZERO` report and no orders in the canonical order data.
5. Missing report: Homestead Bakes counter report for 9 December is `MISSING`. Do not interpret this as zero sales.
6. Duplicate upload: the raw POS file intentionally contains a second copy of the first POS order. `duplicate_audit.csv` documents it. The cleaned Orders table retains one canonical order per `source_transaction_id`.

## Data model / relationships
- `Stores.store_id` → `Orders.store_id` and `Daily_Reports.store_id`
- `Customers.customer_id` → `Orders.customer_id`
- `Orders.order_id` → `Order_Items.order_id`
- `Products.product_id` → `Order_Items.product_id`
- `Source_Manifest` identifies source files, their grain, owners and expected frequency.

The canonical `Orders` and `Order_Items` tables are in the processed folder and workbook. Raw files are preserved separately under `data/raw/`.

## Files
- `data/RetailBrainAI_Task1_DataWorkbook.xlsx`: all core tables in separate sheets.
- `data/raw/pos_orders_raw.csv`: raw counter export; contains one intentionally duplicated upload.
- `data/raw/online_orders_raw.csv`: raw online export.
- `data/raw/order_items_raw.csv`: raw order item lines.
- `data/processed/orders_clean.csv`: deduplicated canonical orders.
- `data/processed/order_items_clean.csv`: canonical item lines.
- `data/processed/daily_report_register.csv`: expected/received/zero/missing report register.
- `data/processed/duplicate_audit.csv`: duplicate investigation log.
- `data/source_manifest.csv`: source inventory.
- `documentation/Technical_Documentation.docx`: detailed technical documentation.
- `video/Video_Demonstration_Script.docx`: suggested video walkthrough.

## Important limitations
This is a designed teaching dataset, not evidence of real trading. The daily report register is a reporting-control register populated from the designed order data for received reports. In a real deployment, source reports should be ingested independently and reconciled against transaction-level records. This task does not yet forecast demand or make inventory recommendations.

## Reproducibility check
Run `python scripts/validate_dataset.py` from the project root after installing pandas. The script checks core scope, report coverage, referential integrity, discounts, event tagging and the raw duplicate-upload condition.
