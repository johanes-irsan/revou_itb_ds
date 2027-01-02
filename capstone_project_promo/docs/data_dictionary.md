# promo_history & promo_new_batch - Data Dictionary
This is a synthetic data. All companies, customers, and numbers in this data are not real.

**Period**: history up to 30 September 2026, new_batch starting from October 2026

**Intended grain:** one category in one outlet in one week/row.

| Column | Meaning |
|---|---|
| row_id | ID of the row |
| week_start | The Monday date of that week |
| outlet_id | ID of the outlet |
| city | city of the outlet |
| outlet_type | type of the outlet |
| category | Product category |
| list_price_idr | Normal price (Rp) |
| unit_cost_idr | Cost per unit (Rp) |
| discount_pct | Percentage of discount amount (%), 0 = No promotion |
| has_display | 1 = Has special display |
| is_payday_week | 1 = Payday week |
| is_ramadan | 1 = Ramadan period |
| stockout_flag | 1 = Out of stock during that week (only in history) |
| units_sold | Units sold (only in history) |
