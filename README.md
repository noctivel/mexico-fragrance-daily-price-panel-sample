# Mexico fragrance daily price panel, 15 stores (July–December 2026): sample and aggregates

**This sample: 13,500 rows of 2,661,653 (0.51 %). The aggregates cover all 2,661,653 rows.**

2,661,653 rows of daily prices, one per product, store and day with at least one observation: 122,483 fragrance products at 15 stores selling in Mexico, from July 11, 2026 to December 7, 2026. Each row has the day's last price, its lowest and highest, the list price, availability and the number of observations; product attributes (brand, line, concentration, gender, size, barcode) are joined in this sample. This dataset is a free trailer of that table: a 13,500-row sample, price statistics by brand and month, coverage by month, and the data dictionary.

Coverage is uneven: 14 of the 15 stores end before December 7, 2026.

**Full dataset:** 2,661,653 rows in 16 columns, plus a table of 122,483 products with 27 columns; CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-fragrance-daily-price-panel-sample) or write to contacto@noctivel.com

**Buy the full file online:** [https://noctivel.gumroad.com/l/fragrance-prices-mx-daily](https://noctivel.gumroad.com/l/fragrance-prices-mx-daily)

**In this open sample the store is not shown.** Stores' own brands appear as `Store private label`, with the product line left blank; where the source gave the store's name as the brand of another brand's product, the brand is blank. The first and last observation dates and `days_observed` of each product are left blank; `observation_date` is exact. The full file has the store and the exact values of every row. Details under «Stores in this sample».

## What is in this dataset

| File | What it is |
|---|---|
| `sample.csv` | 13,500 daily price rows drawn for this copy from a common 15,000-row group stratified by store; not representative of the file |
| `sample.parquet` | The same 13,500 rows as `sample.csv`, typed (Parquet) |
| `aggregates/prices_by_brand_month.csv` | Rows, rows with a usable price, number of stores, and 25th percentile, median and 75th percentile of the price, by brand, month and currency, computed on all 2,661,653 rows of the file; cells with fewer than 10 rows are left out |
| `aggregates/coverage_by_month.csv` | Number of stores, rows, products and days with rows, by month, computed on all 2,661,653 rows of the file; cells with fewer than 10 rows are left out |
| `aggregates/omitted_cells_summary.csv` | Cells published and cells left out (fewer than 10 rows), and the rows they hold, for each of the price and coverage files above |
| `data_dictionary.csv` | Each column: type, meaning and share of rows of the full file with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | Sample license, version history and file checksums |

## How the sample was drawn

- A common group of 15,000 rows is drawn once from the 2,661,653 eligible rows. Its size is 10 % of the 2,661,653 rows of the file, up to a maximum of 15,000 rows.
- Stratified by store (15 strata in the file, 15 of them in the group): half of the rows follow each stratum's share of the file and half are split equally across strata, so small strata are over-represented (the smallest stratum with rows holds 505 in the group). Within a stratum rows are drawn at random with the fixed seed 2612147.
- Each channel publishes a different 13,500 of the 15,000 rows of the group (90 %), with a product identifier of its own, drawn at random. No row was invented; the edits are listed under «Stores in this sample».
- `sample.parquet` holds the same rows as `sample.csv`, typed (numbers as numbers; codes, dates, identifiers and the three columns left blank as text).

## Stores in this sample

- In `sample.csv` and `sample.parquet`, the `store` column reads `Named in the full file` in every row: this sample does not say which store each row comes from. The full file names the store of each row.
- Where a brand held a store's own label, it reads `Store private label`, and the product line of that row is empty: 49 rows of `sample.csv`. The aggregates count the stores' own labels together under that name.
- Where a brand held the name of the store selling a product of another brand, it is empty: 6 rows. `flag_brand_missing` stays 0 in these rows, as in the full file.
- 37 product lines of `sample.csv` lost the fixed text that one store adds to its product names.
- `first_observation_date`, `last_observation_date` and `days_observed` are empty in this sample; the full file has them. `observation_date` is exact, as in the full file.
- Products are in random order, each with its days in date order, and carry new product identifiers, drawn at random for this copy (one per product).
- In this copy 1 row repeats another row of the copy in every column except the product identifier, because the edits listed here made it identical; the sample keeps it as it is.
- No row was invented. Apart from these edits nothing in the rows was changed: prices, flags and the other values are those of the original file.

## Aggregates computed on all rows

The files in `aggregates/` are computed on all 2,661,653 rows of the file, not on the sample. Cells with fewer than 10 rows are left out of the tables listed below, because a median over so few rows is not reliable. `omitted_cells_summary.csv` gives the number of cells and rows left out of each file.

- `prices_by_brand_month.csv`: brand x month (month of `observation_date`) x currency, with the number of rows, the number with a usable price, the number of stores with rows in the cell, and the 25th percentile, median and 75th percentile of the day's last price (`price`). Prices in a row flagged as having no price, a price removed, or a price that is too low or too high are not used. The brand is the one in the products table. Brands are grouped without regard to upper or lower case and are written with their most frequent spelling; rows with no brand, and those whose brand is the name of the store selling a product of another brand, form the group "Not stated", and the stores' own labels the group "Store private label".
- `coverage_by_month.csv`: number of stores, rows, products and days with rows, by month (month of `observation_date`).
- Currency is never mixed: every price statistic is computed per currency. Percentiles use linear interpolation.
- Amounts are rounded to whole numbers (halves up).
- `prices_by_brand_month.csv`: 8,587 cells published; 6,869 cells with fewer than 10 rows are left out, which hold 25,246 of the 2,661,653 rows counted (0.95 %). Where fewer than 10 rows have a usable price, `priced_rows` and the price statistics of the cell are left blank.
- `coverage_by_month.csv`: 6 cells published; no cell has fewer than 10 rows.
- `omitted_cells_summary.csv` repeats these counts.

## Coverage of the full file

- 2,661,653 daily rows, 122,483 products, 15 stores; prices in Mexican pesos.
- Observation days from 2026-07-11 to 2026-12-07 (UTC dates); 14 of 15 stores stop before the last day.
- Each row has the store (in this sample, `Named in the full file`), the day, the day's last price, lowest and highest, list price, currency, availability, the number of observations and the product's brand, line, concentration, gender, size, barcode and quality flags.

## What Noctivel adds

- One table with the same columns for every store, and a products table joined by identifier.
- Product line derived from each store's product name; concentration, gender and size in common values.
- Quality flags for testers, gift sets, sample sizes, 'inspired by' versions, body, home and accessory items, unusual prices and sizes; rows are flagged, not removed.
- Its own product identifier; no reviews, ratings, descriptions, images, web addresses, seller names or data about people.

## Provenance

Prices published online by 15 stores in Mexico. Noctivel collected them automatically, without a user account and without the stores' participation, between 2026-07-11 and 2026-12-07, with its own software. For 9 stores the data come from the data interface their web pages use (for 4 of them, also from their product pages); for the other 6, from their websites' pages. The README of the full file gives each store's origin, dates and method. No license or agreement with the stores, which do not endorse the file; not an authenticity or stock guarantee. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- Asking prices each store published online on each day, not completed sales or a market price, and no guarantee of stock or authenticity.
- A day without any observation has no row. 861,191 rows (32.4 %) hold more than one observation.
- Unusual values are kept and flagged: 0 rows with no price, 2,574 with a price flagged as low and 0 flagged as high. Filter on the flags before computing typical prices.
- It is what each store showed our software in the fragrance sections it read, not its full catalog and not the market; rows from different stores do not add up.
- A fixed-date file: it is not updated and there are no later deliveries.
- The sample is stratified and over-represents small store groups: it is not representative. Use it to see the data; use the aggregates, computed on all rows, for proportions and prices.

## License

Noctivel grants you a free, non-exclusive license to download this sample and use it to evaluate the data, including in internal analyses and tests. You may not resell or redistribute these rows, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/ This copy is marked: its rows were drawn for this channel and carry identifiers that differ from those of any other copy. No row was invented; the only edits are listed under «Stores in this sample».

## Citation

Noctivel (2026). Mexico fragrance daily price panel, 15 stores: sample and aggregates. Version v2026.12.2.
