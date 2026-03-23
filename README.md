# Formula 1 Analytics Lakehouse

A Databricks-based lakehouse project that ingests Formula 1 data from the Ergast/Jolpica API, transforms nested race results into analytics-ready tables, and publishes gold-layer views for standings, race calendars, reliability, and race-performance analysis.

## Why This Project Matters

This project demonstrates end-to-end data engineering skills in a portfolio format a recruiter or hiring manager can review quickly:

- Designing a medallion architecture with raw, silver, and gold data layers
- Ingesting semi-structured API data into a lakehouse using PySpark
- Flattening and modeling nested JSON into reusable analytical tables
- Building SQL-based business views for downstream reporting and dashboarding
- Organizing notebook-based ETL in Databricks with Unity Catalog-style naming

## Architecture

The pipeline follows a medallion lakehouse pattern:

### Raw Layer

`f1_ingest_raw.ipynb` pulls multiple Formula 1 endpoints from the API, including:

- races
- drivers
- constructors
- circuits
- results

The notebook captures payloads by season and endpoint, applies pagination, retry logic, and basic rate limiting, and stores the raw JSON for reproducible downstream processing.

### Silver Layer

`f1_silver_result_flatten.ipynb` parses nested API responses with explicit Spark schemas and builds cleaned, deduplicated tables such as:

- driver dimensions
- constructor dimensions
- circuit dimensions
- race dimensions
- flattened race results

This layer converts semi-structured data into relational tables that are easier to query and join.

### Gold Layer

`f1_gold_views.ipynb` creates analytics-ready tables and views for consumption by BI tools or dashboards, including:

- `driver_standings`
- `constructor_standings`
- `race_calendar`
- `places_gained`
- `driver_reliability`

These outputs turn event-level race data into business-style metrics and leaderboard views.

## Tech Stack

- Databricks
- Apache Spark / PySpark
- Spark SQL
- Unity Catalog
- REST API ingestion
- Notebook-based ETL development

## Key Engineering Highlights

- Parameterized ingestion by season to support incremental refreshes
- Schema-driven JSON parsing for nested motorsport data
- Parallelized API collection with retry and rate-control handling
- Deduplication logic for cleaner downstream joins
- Window functions for cumulative driver and constructor standings
- Separation of ingestion, transformation, and serving layers

## Example Analytical Questions Answered

This project supports questions such as:

- How do driver standings evolve round by round across a season?
- Which constructor leads the championship at each stage of the calendar?
- Which drivers gain the most positions relative to starting grid?
- Which drivers have the strongest finish rates and reliability?
- What does the season calendar look like by circuit and country?

## Repository Structure

```text
Formula-1-Analytics-Lakehouse/
├── README.md
├── f1_ingest_raw.ipynb
├── f1_silver_result_flatten.ipynb
└── f1_gold_views.ipynb
