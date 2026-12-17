# Changelog

## v2026.12.2 (2026-12-16)

- The data dictionary gives `first_observation_date`, `last_observation_date` and `days_observed` the type `string`, and `sample.parquet` stores `days_observed` as text, like the other two: in this sample the three are left blank. In v2026.12.1 the dictionary gave the types of the full file (`date` and `int32`) and `sample.parquet` typed `days_observed` as an integer. The rows and the aggregates are unchanged.

## v2026.12.1 (2026-12-16)

- In this open sample the store is not shown: the `store` column reads `Named in the full file` in every row. The full file has the store of each row.
- Stores' own brands appear as `Store private label`, with the product line left blank; where the source gave the store's name as the brand of another brand's product, the brand is blank, and `flag_brand_missing` stays 0. The fixed text that one store adds to its product names was removed from the product lines.
- The first and last observation dates and `days_observed` of each product are left blank; `observation_date` is exact.
- Products are in random order, each with its days in date order, and carry new product identifiers, drawn at random.
- The aggregates are by brand, month and currency (`prices_by_brand_month.csv`, with the number of stores in each cell) and by month (`coverage_by_month.csv`), computed on all 2,661,653 rows; the stores' own labels are counted together as «Store private label», and the brands left blank as «Not stated». Prices, flags and the other values are unchanged.

## v2026.12 (2026-12-15)

- A 13,500-row sample of 2,661,653 daily price rows (0.51 %), drawn by stratum with fixed seed 2612147; each channel keeps its own 90 % of the group and its own product identifiers. With it, aggregates with price statistics and coverage computed on all 2,661,653 rows (cells under 10 rows are left out) and the data dictionary, whose percentages are measured on the daily rows.
