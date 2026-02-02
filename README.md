# NYC Taxi Data Pipeline 🚕

Build a real-world **data pipeline** that downloads, cleans, and analyzes **NYC Yellow Taxi data** (2024) using Python and PostgreSQL. Whether you're learning data engineering or building something cool, this project shows you how to handle massive datasets without breaking a sweat.

The pipeline does both **full refresh** (reload everything) and **incremental load** (just add new data), and it's built to be **repeatable**, **smart about tracking progress**, and **easy to extend**.

---

## Table of Contents

1. [Project Overview](#project-overview)  
2. [Folder Structure](#folder-structure)  
3. [Environment Setup](#environment-setup)  
4. [Design Rationale](#design-rationale)  
5. [Pipeline Flow](#pipeline-flow)  
6. [Full Refresh Process](#full-refresh-process)  
7. [Incremental Load Process](#incremental-load-process)  
8. [Metadata Management](#metadata-management)  
9. [SQL Layers Explained](#sql-layers-explained)  
10. [Example Analytical Queries](#example-analytical-queries)  
11. [Key Learnings & Next Steps](#key-learnings--next-steps)


---

## What's This Project About?

Ever wondered what happens behind the scenes when companies handle tons of data? This project shows you exactly that! We're gonna:
- **Grab** real NYC taxi data (millions of rides from 2024)
- **Clean it up** to remove bad data
- **Store it smartly** in a database
- **Analyze it** to find cool patterns

The magic happens in three layers — think of it like a cleaning workflow: **Raw (messy)** → **Silver (cleaned)** → **Gold (ready for analysis)**.

---

## Folder Structure

```bash
sql_pipeline/
├── data/                              # Temporary local data storage (ignored in .gitignore)
│   ├── yellow_tripdata_2024-01.parquet
│   └── yellow_tripdata_2024.csv
│
├── sql/                               # SQL transformation scripts (core of pipeline logic)
│   ├── create_raw_table.sql           # Raw table DDL schema
│   ├── transform_silver.sql           # Cleansing, filtering, standardization logic
│   └── aggregate_gold.sql             # Aggregation and business metrics
│
├── docs/                              # Documentation deliverables
│   ├── project_documentation.md       # Full project explanation
│   └── data_dictionary.md             # Raw table field descriptions
│
├── scripts/                           # Executable scripts for pipeline automation
│   ├── full_refresh.py                # Full-year load (Raw → Silver → Gold)
│   ├── run_incremental.py             # Incremental monthly load with metadata tracking
│   └── pipeline_helpers.py            # Shared utilities (download, merge, DB ops, metadata)
│
├── requirements.txt                   # Python dependency list
├── .env                               # Environment config (Postgres credentials, paths)
├── .gitignore                         # Ignore data, env, caches, etc.
├── README.md                          # GitHub overview (walkthrough & usage)
└── ELT                                # Architecture diagram

```

---

## Getting Started (Setup Guide)

### Step 1: Get PostgreSQL Running
You need PostgreSQL on your machine. Pick one:
- **Option A:** Install it from [postgresql.org](https://www.postgresql.org)
- **Option B:** Use Docker (if you have it): 
  ```bash
  docker run --name postgres-nyc -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=nyc_taxi -p 5432:5432 -d postgres:latest
  ```

### Step 2: Clone & Setup
```bash
# Get the code
git clone <your-repo-url>
cd sql-pipeline-nyc-taxi-main

# Create a virtual environment (keeps your Python stuff clean)
python -m venv .venv
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # Mac/Linux
```

### Step 3: Install What You Need
```bash
pip install -r requirements.txt
```

**What gets installed:**
- `psycopg2-binary` — talks to PostgreSQL
- `pyarrow` — handles big data files
- `pandas` — data manipulation
- `requests` — downloads files
- `python-dotenv` — manages secrets

### Step 4: Set Your Database Password
Create a `.env` file in the project root:
```ini
# PostgreSQL connection
PG_USER=postgres
PG_PASSWORD=postgres        # Use your actual password!
PG_HOST=localhost
PG_PORT=5432
PG_DATABASE=nyc_taxi

# File and SQL paths
DATA_DIR=data
SQL_DIR=sql

# Table names
RAW_TABLE=raw_taxi_data_2024
SILVER_TABLE=silver_taxi_data_2024
GOLD_TABLE=gold_taxi_summary_2024
PIPELINE_METADATA=pipeline_metadata
```

> **Important:** Add `.env` to `.gitignore` so you don't accidentally share passwords!

---

## How It Works (The Plan)

The pipeline follows a simple strategy:

| What | How | Why |
|------|-----|-----|
| **SQL All The Way** | All data cleaning/analysis happens in SQL, not Python | Faster and easier to debug |
| **Python Does Orchestration** | Python downloads files, runs SQL scripts, tracks progress | Clean separation of concerns |
| **Smart Reruns** | Safe to run again — no duplicate data or errors | You can schedule it without worry |
| **Incremental Loading** | After first run, just loads new months | Saves time and bandwidth |
| **Progress Tracking** | Keeps metadata on what's loaded | Knows where to pick up next time |

---

## The Pipeline Flow (Step by Step)

Here's what happens when you run the code:

1. **Download** — Grab all 12 months of 2024 taxi data (Parquet format, ~3GB)
2. **Merge** — Combine all 12 files into one big CSV
3. **Load** — Stream the data into PostgreSQL's `raw_taxi_data_2024` table
4. **Clean** — Run `transform_silver.sql` to remove bad records (nulls, invalid fares, etc.)
5. **Summarize** — Run `aggregate_gold.sql` to calculate monthly stats (revenue, avg fare, etc.)
6. **Done** — Your data is ready for analysis!

---

## Running the Full Pipeline (First Time Setup)

Use `full_refresh.py` for the first run — it loads everything from scratch.

### Command
```bash
python scripts/full_refresh.py
```

### What Happens
1. Creates the raw table structure (if it doesn't exist)
2. Downloads all 12 months (checks if files already exist first)
3. Merges them into one CSV
4. Loads everything into PostgreSQL
5. Runs data cleaning
6. Runs data aggregation
7. You're done! ✅

### What You'll See in the Terminal
```
2026-02-01 20:31:02 | INFO | Starting PostgreSQL full refresh pipeline...
2026-02-01 20:31:02 | INFO | Running SQL: create_raw_table.sql
2026-02-01 20:31:02 | INFO | Done: create_raw_table.sql
2026-02-01 20:31:02 | INFO | Skipping download (exists): yellow_tripdata_2024-01.parquet
...
2026-02-01 20:37:14 | INFO | CSV successfully loaded into raw_taxi_data_2024.
2026-02-01 20:41:39 | INFO | Done: transform_silver.sql
2026-02-01 20:43:40 | INFO | Done: aggregate_gold.sql
2026-02-01 20:43:40 | INFO | FULL REFRESH COMPLETED SUCCESSFULLY.
```

---

## Incremental Load Process

**Script:** `run_incremental.py`  
Used for adding new data month-by-month.

### Steps
1. Check `pipeline_metadata` table for last loaded month.  
2. Compute the next month automatically.  
3. Download that specific month’s Parquet file.  
4. Load Parquet directly into Postgres (in-memory streaming).  
5. Run Silver and Gold SQL transformations.  
6. Update metadata table with new month.

### Run Command
```bash
python scripts/run_incremental.py
```

### Example Log
```
Starting incremental load (one month)
Last loaded month: 2024-03
Next month to load: 2024-04
In-memory load complete for yellow_tripdata_2024-04.parquet
Incremental load complete for 2024-04
```

---

## Metadata Management

**Table:** `pipeline_metadata`

| Column | Type | Description |
|---------|------|-------------|
| `pipeline_name` | TEXT (PK) | Unique identifier (e.g., “nyc_taxi_2024”) |
| `last_loaded_month` | TEXT | The most recent month successfully loaded |
| `last_loaded_at` | TIMESTAMP | When the last load occurred |

This table ensures **dynamic, resumable loading** — no hardcoded months.

---

## SQL Layers Explained

### Raw Layer
- Defined by `create_raw_table.sql`  
- Holds unmodified taxi trip records as loaded from TLC.

### Silver Layer
- Defined by `transform_silver.sql`  
- Cleans nulls, filters invalid trips, and standardizes timestamps.

Example snippet:
```sql
CREATE TABLE IF NOT EXISTS silver_taxi_data_2024 AS
SELECT *
FROM raw_taxi_data_2024
WHERE fare_amount > 0
  AND trip_distance > 0
  AND passenger_count > 0;
```

### Gold Layer
- Defined by `aggregate_gold.sql`  
- Aggregates business metrics for reporting.

```sql
CREATE TABLE gold_taxi_summary_2024 AS
SELECT
  DATE_TRUNC('month', pickup_datetime) AS month,
  COUNT(*) AS total_trips,
  ROUND(AVG(fare_amount)::numeric, 2) AS avg_fare,
  ROUND(AVG(tip_amount)::numeric, 2) AS avg_tip,
  SUM(total_amount) AS total_revenue
FROM silver_taxi_data_2024
GROUP BY 1
ORDER BY 1;
```

---

## Example Analytical Queries

### Q1 — Monthly Trip and Revenue Trends
```sql
SELECT month, total_trips, total_revenue
FROM gold_taxi_summary_2024
ORDER BY month;
```

### Q2 — Average Fare and Tip Analysis
```sql
SELECT month, avg_fare, avg_tip, (avg_tip / avg_fare) * 100 AS tip_pct
FROM gold_taxi_summary_2024;
```

### Q3 — Average Passengers per Trip
```sql
SELECT DATE_TRUNC('month', pickup_datetime) AS month,
       AVG(passenger_count) AS avg_passengers
FROM silver_taxi_data_2024
GROUP BY 1;
```

---

## Key Learnings & Next Steps

**Learnings**
- How to build a production-style SQL pipeline with both full and incremental logic.  
- The importance of metadata in ensuring dynamic, resumable ingestion.  
- How SQL layers (Raw → Silver → Gold) simplify debugging and analytics.  

**Next Steps**
- Integrate with **Airflow** for automated scheduling.  
- Store raw files in **MinIO or AWS S3**.  
- Add **data quality validation** using dbt or Great Expectations.  
- Build dashboards (Looker Studio / Metabase) powered by the Gold table.

---
