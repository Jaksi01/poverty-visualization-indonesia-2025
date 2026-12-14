# Data files

- `poverty_2025.csv` — cleaned wide table copied from the user's Downloads folder. It has 39 rows (38 provinces plus Indonesia) and 9 columns.
- `raw/bps_2025_table.txt` — original source text, pending.

A long-format table may be generated for paired-period plots. Keep the Indonesia total out of province comparisons. Document parsing, missing values, units, and derived measures before charting.

Derived measures in the CSV:

- Poverty-rate change = September rate minus March rate (percentage points).
- Poor-population change = September count minus March count (thousand people).

Initial validation: 39 rows, no duplicate province labels, and both derived measures match their period-to-period differences to two decimal places.
