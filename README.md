# Automated Job Market ELT Pipeline (dbt + DuckDB)

An end-to-end automated ELT pipeline that ingests raw Parquet job postings data (~840k rows), transforms and validates it with **dbt v2** on **DuckDB**, and publishes a query-ready analytical database along with interactive lineage documentation via **GitHub Actions**.

## Architecture

```mermaid
flowchart LR
    A[Raw Parquet Files<br/>12 monthly snapshots] --> B[Python Ingestion<br/>scripts/download_data.py]
    B --> C[(DuckDB Warehouse)]
    C --> D[dbt Transformations<br/>models + ref/source]
    D --> E[Automated Data Tests<br/>not_null / unique]
    E --> F[GitHub Actions CI/CD<br/>Scheduled & Push]
    F --> G[Published production.duckdb<br/>GitHub Releases]
    F --> H[Interactive dbt Docs<br/>GitHub Pages]
```

## Key Engineering Highlights

| Capability | Implementation | Reference |
| :--- | :--- | :--- |
| **ELT Modeling** | Modular SQL models built with `source()` and `ref()` for automatic DAG resolution | [`analytics/models/`](analytics/models/) |
| **Materialization Strategy** | Project-wide `table` default for analytics marts, overridden to `view` for base cleaning | [`analytics/dbt_project.yml`](analytics/dbt_project.yml) |
| **Data Quality Testing** | Automated `not_null` and `unique` checks executed atomically via `dbt build` | [`analytics/models/schema.yml`](analytics/models/schema.yml) |
| **Metadata & Lineage Docs** | Column/model descriptions persisted to DB metadata (`persist_docs`) and hosted online | [Live dbt Docs](https://sdenysoks.github.io/dbt-duckdb-pipeline/) |
| **Environment Separation** | Isolated `dev` (local) and `prod` (CI) targets with separate thread configs | [`ci/profiles.yml`](ci/profiles.yml) |
| **CI/CD Automation** | Scheduled weekly builds, push triggers (`master`), and automatic artifact publishing | [Actions Workflow](https://github.com/sDeNySoKs/dbt-duckdb-pipeline/actions) |

## Data Pipeline & Models

![dbt Lineage Graph](images/dag_pipeline.png)

* **`job_postings`** (`view`): Reads raw Parquet files via declared dbt sources (`sources.yml`), filters out failed scrape records (`error IS NULL`), and standardizes core columns.
* **`jobs_per_month`** (`table`): Aggregates monthly job posting volume broken down by target role (`search_term`).
* **`top_locations`** (`table`): Computes top hiring locations ranked by posting count.
* **`monthly_summary`** (`table`): Combines `job_postings` and `jobs_per_month` to track the monthly share of remote roles (`pct_remote`).

### Sample Insights from the Warehouse
* Processed **~692k valid job postings** (after filtering ~151k empty scrape error records) across 12 months.
* Remote roles consistently represent **~5–10%** of monthly postings across Data Engineering, Data Analytics, and Data Science roles. *(Заміни на точні цифри зі свого `dbt show --select monthly_summary --limit -1`)*

## Query the Published Database Directly

No local setup is required to inspect the latest production build. Run DuckDB CLI and attach the release artifact directly over HTTPS:

```sql
INSTALL httpfs;
LOAD httpfs;

ATTACH '[https://github.com/sDeNySoKs/dbt-duckdb-pipeline/releases/download/warehouse/prod.duckdb]' AS jobs;
USE jobs;

SHOW TABLES;
SELECT * FROM monthly_summary ORDER BY month;
```

## Run Locally

**Prerequisites:** Python, [`uv`](https://docs.astral.sh/uv/), and [DuckDB CLI](https://duckdb.org/).

```bash
# 1. Clone the repository
git clone [https://github.com/sDeNySoKs/dbt-duckdb-pipeline.git](https://github.com/sDeNySoKs/dbt-duckdb-pipeline.git)
cd dbt-duckdb-pipeline

# 2. Install isolated dependencies
uv sync

# 3. Download raw Parquet dataset
uv run python scripts/download_data.py

# 4. Run models and data quality tests
cd analytics
uv run dbt build --profiles-dir ../ci

# 5. (Optional) Generate and view docs locally
uv run dbt docs generate --profiles-dir ../ci
uv run dbt docs serve --profiles-dir ../ci
```

## Tech Stack
* **Transformation & Testing:** dbt v2 (Rust CLI), Jinja, SQL
* **Analytical Engine & Storage:** DuckDB, Apache Parquet
* **Environment & Automation:** Python, `uv`, GitHub Actions, GitHub Pages

## Data Source
Raw job postings dataset (July 2025 – June 2026) sourced from the public [DataNerd / Luke Barousse open dataset](https://github.com/lukebarousse/dbt_Analytics_Engineering_Course).