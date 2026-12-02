# TravelNest data pipeline

A Bronze, Silver and Gold pipeline I built in PySpark and Delta Lake for the Data Engineering course at Thomas More (May 2026). TravelNest is a made-up holiday booking platform from the course brief. The question was what drives booking revenue and customer lifetime value.

Everything is in one notebook: [`travelnest_pipeline.ipynb`](travelnest_pipeline.ipynb).

## What it does

- **Bronze**: reads the 7 source CSVs as plain text, adds an ingestion timestamp and saves them as Parquet. Nothing is changed here.
- **Silver**: gives every column the right type and fixes the 18 data quality problems I found when I profiled the files. Some examples: typos in categories, wrong city casing, negative room prices, bookings for customers that don't exist, payments in other currencies, review scores out of range. Bad rows are not just dropped. They go to a `_rejects` folder with the reason, so you can see what was removed.
- **SCD Type 2** on the dimensions that change over time, with a small test that changes one category by hand and checks that the history is kept.
- **Gold**: a star schema with 1 fact table and 5 dimensions, loaded with Delta `MERGE` so a rerun doesn't create duplicates.
- **Analysis**: cancellation types, lead time, 4 window functions and 7 charts.

## Some results

- 11,000 customer accounts, but only 9,000 real people behind them, so lifetime value has to be calculated per person.
- Revenue is spread over all accommodation types. No single type dominates.
- Review rating and revenue have almost no correlation (r = −0.01).
- Cancellation rates are almost the same in every country (17.4% to 18.6%).

## Run it

Works in Google Colab or locally with Python 3.10+.

```bash
pip install pyspark==3.5.0 delta-spark==3.1.0 matplotlib seaborn
```

Put the 7 course CSVs in `./lake/raw/` and run the notebook from top to bottom. The data came with the course, so it's not in this repo.

## Tools

PySpark, Delta Lake, Spark SQL, matplotlib, seaborn
