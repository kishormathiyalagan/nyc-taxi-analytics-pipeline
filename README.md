# NYC Yellow Taxi Analytics Pipeline

A batch data engineering pipeline that ingests, cleans, and aggregates New York City yellow taxi trip data using the **Medallion architecture** (Bronze → Silver → Gold) on Databricks and PySpark.

## Problem Statement

A taxi operations team needs to understand demand patterns — when and where trips happen, how fares vary, and how riders pay — so they can position drivers efficiently and inform pricing decisions. This project builds a batch pipeline that turns raw, messy trip records into clean, analytics-ready tables that answer those business questions.

## Architecture

The pipeline follows the Medallion architecture, where data flows through three progressively refined layers:

| Layer | Purpose | Output |
|-------|---------|--------|
| **Bronze** | Raw ingestion — land source data as-is, no transformations | `bronze_trips`, `bronze_zones` |
| **Silver** | Cleaning & enrichment — filter bad records, add derived columns, join zone names | `silver_trips` |
| **Gold** | Business aggregations — summarized tables ready for analysis | 4 `gold_*` tables |

All tables are stored as **Delta** tables.

## Tech Stack

- **Databricks** (Community Edition) — compute and notebook environment
- **PySpark** — distributed data processing
- **Delta Lake** — table storage format
- **NYC TLC Trip Record Data** — source dataset

## Data Source

Data comes from the [NYC Taxi & Limousine Commission Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page).

This project uses:
- **Yellow Taxi Trip Records** — January 2023 (Parquet)
- **Taxi Zone Lookup Table** (CSV) — maps location IDs to zone names

> **Note:** Data files are not committed to this repo (they are large and publicly available). See [`data/README.md`](data/README.md) for download instructions.

## Pipeline Layers

### Bronze — `01_bronze_ingestion`
Reads the raw Parquet trip file and zone lookup CSV and writes them to Delta tables exactly as received. No cleaning or transformation.

### Silver — `02_silver_cleaning`
Cleans and enriches the trip data:
- Removes records with non-positive trip distance or fare
- Keeps valid passenger counts (1–6)
- Removes trips where pickup is not before dropoff
- Drops rows with null pickup/dropoff location IDs
- Caps trip duration to a sane range (1–120 minutes)
- Adds derived columns: `trip_duration_minutes`, `pickup_hour`, `pickup_date`
- Joins zone names for readable pickup/dropoff locations

### Gold — `03_gold_aggregation`
Produces four business-facing aggregate tables:

| Table | Business Question |
|-------|-------------------|
| `gold_demand_by_hour` | When are we busiest, and how does fare vary by hour? |
| `gold_busiest_pickup_zones` | Where should we position drivers? |
| `gold_revenue_by_payment_type` | How do riders pay, and where is revenue coming from? |
| `gold_daily_trips` | What does demand look like day over day? |

### Pipeline Runner — `00_run_pipeline`
Orchestrates the three layers in order (Bronze → Silver → Gold) using `dbutils.notebook.run()`, chaining the full pipeline into a single runnable job.

## Key Insights

> _Replace the bracketed values with your actual numbers once finalized._

- **Busiest hour:** Demand peaks at **6 PM (hour 18)** — consistent with the evening commute.
- **Top pickup zone:** **JFK Airport** is the single busiest pickup location.
- **Payment mix:** Card payments outnumber cash roughly **5.5 to 1** (~85% card vs ~15% cash).
- **Daily revenue range:** [min day $___ → max day $___].

## How to Run

1. Download the source data (see [`data/README.md`](data/README.md)) and upload it to your Databricks workspace.
2. Import the four notebooks from `notebooks/` into Databricks.
3. Run `00_run_pipeline` to execute the full Bronze → Silver → Gold pipeline, **or** run each notebook in order manually.
4. Query the `gold_*` tables to explore the results.

## Repository Structure

```
nyc-taxi-analytics-pipeline/
├── README.md
├── .gitignore
├── notebooks/
│   ├── 00_run_pipeline.ipynb
│   ├── 01_bronze_ingestion.ipynb
│   ├── 02_silver_cleaning.ipynb
│   └── 03_gold_aggregation.ipynb
├── docs/
│   └── architecture.png
└── data/
    └── README.md
```

## Possible Future Improvements

- Schedule the pipeline with Azure Data Factory or Databricks Workflows
- Add data quality checks and row-count validation between layers
- Expand to multiple months and add month-over-month trend analysis
- Build a dashboard on top of the Gold tables
