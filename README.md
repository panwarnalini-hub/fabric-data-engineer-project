# Microsoft Fabric Sales Data Engineering Project

[![Microsoft Fabric](https://img.shields.io/badge/Microsoft-Fabric-0078D4)](https://www.microsoft.com/microsoft-fabric)
[![PySpark](https://img.shields.io/badge/PySpark-Data%20Transformation-E25A1C)](https://spark.apache.org/docs/latest/api/python/)
[![Delta Lake](https://img.shields.io/badge/Storage-Delta%20Lake-00ADD8)](https://delta.io/)

An end-to-end data engineering portfolio project that ingests retail sales data into Microsoft Fabric, applies structured transformations, maintains incremental and historical data, and produces curated analytics-ready tables.

## Table of Contents

- [Project Overview](#project-overview)
- [Data Source](#data-source)
- [Architecture](#architecture)
- [Data Model](#data-model)
- [Key Features](#key-features)
- [Repository Structure](#repository-structure)
- [Implementation](#implementation)
- [Getting Started](#getting-started)
- [Documentation](#documentation)
- [Author](#author)

## Project Overview

The project demonstrates a production-oriented data workflow in Microsoft Fabric using the following capabilities:

- Lakehouse-based raw, staging, and curated data zones
- Automated pipeline orchestration
- PySpark data cleansing and transformation
- Incremental loading with watermarking
- Slowly Changing Dimension (SCD) Type 2 history management
- Star schema design
- Row-level security for regional access control
- Scheduled and event-driven pipeline execution

## Data Source

This project uses the [Superstore Dataset Final](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) published on Kaggle.

The dataset contains retail sales transaction records, including:

- Order and ship dates
- Customer and geographic information
- Product, category, and sub-category details
- Sales, quantity, discount, and profit values

The original CSV is retained in the raw zone, then processed and stored in Delta format as it progresses through the pipeline.

## Architecture

```text
Kaggle CSV
    |
    v
Microsoft Fabric Pipeline
    |
    +--> Raw Zone
    |      |
    |      v
    +--> Staging Zone
    |      |
    |      v
    +--> Curated Zone
           |
           +--> Star Schema
           +--> Incremental Loading
           +--> SCD Type 2
           +--> Row-Level Security
```

### Processing Layers

| Layer | Purpose |
|---|---|
| Raw | Preserves the source CSV ingested into the Lakehouse |
| Staging | Standardizes columns and data types and applies initial cleansing |
| Curated | Provides analytics-ready dimensions and facts in a star schema |

## Data Model

The curated layer uses a star schema optimized for reporting and analysis.

```text
dim_customer ----\
                 \
dim_product ------> sales_fact <------ dim_date
```

| Table | Description |
|---|---|
| `sales_fact` | Transaction-level sales data |
| `dim_customer` | Customer attributes with SCD Type 2 history tracking |
| `dim_product` | Product category, sub-category, and product details |
| `dim_date` | Calendar attributes and surrogate date key |

For detailed definitions, see [Curated Schema Documentation](docs/schema_curated.md).

## Key Features

### Incremental Loading

The pipeline uses `MAX(order_date)` from the curated fact table as a watermark. Records with an order date newer than the stored watermark are processed and appended, avoiding a full reload for each refresh.

### Slowly Changing Dimensions

The customer dimension maintains historical attribute changes using SCD Type 2 fields:

- `valid_from`
- `valid_to`
- `is_current`

### Row-Level Security

A Lakehouse SQL endpoint security policy restricts query results according to the current user's region. A secure view combines the sales fact and dimensions, while a user-to-region mapping table determines access.

### Automation

- The pipeline runs on a scheduled trigger.
- File arrival events in OneLake can trigger an additional refresh.
- Fabric pipeline monitoring provides run status and activity-level execution details.

## Repository Structure

```text
fabric-data-engineer-project-main/
|-- README.md
|-- docs/
|   |-- pipeline.md
|   |-- schema_curated.md
|   |-- schema_raw.md
|   `-- transformations.md
|-- notebooks/
|   |-- staging_notebook.py
|   |-- curated_notebook.py
|   |-- watermark_notebook.py
|   `-- scd2_notebook.py
`-- sql/
    |-- create_view.sql
    `-- rls_policy.sql
```

## Implementation

### 1. Raw Data Ingestion

Copy the source CSV into the Lakehouse raw zone. Preserve the source format in this layer for traceability and reprocessing.

### 2. Staging Transformation

Run `notebooks/staging_notebook.py` to:

- Normalize column names
- Trim string values
- Replace null values
- Cast dates to a date type
- Convert sales to a numeric type

### 3. Curated Transformation

Run `notebooks/curated_notebook.py` to create the dimension and fact tables that support the star schema.

### 4. Incremental Processing

Run `notebooks/watermark_notebook.py` or use the parameterized pipeline flow to process only rows newer than the current watermark.

### 5. Historical Customer Tracking

Run `notebooks/scd2_notebook.py` to expire changed customer records and insert new active versions.

### 6. Security Configuration

Execute the SQL scripts in the following order:

1. `sql/create_view.sql`
2. `sql/rls_policy.sql`

The resulting `v_sales_secure` view is the recommended access point for regional analysts.

## Getting Started

1. Create or open a Microsoft Fabric workspace.
2. Create a Lakehouse and configure raw, staging, and curated zones.
3. Download the Superstore dataset and upload the CSV to OneLake.
4. Import the PySpark notebooks from the `notebooks` directory.
5. Configure the source and destination paths for each notebook.
6. Create and run the Fabric data pipeline.
7. Run the SQL scripts to create the secure view and row-level security policy.
8. Query the curated tables or `curated.v_sales_secure` through the SQL endpoint.

## Documentation

- [Raw Schema Documentation](docs/schema_raw.md)
- [Curated Schema Documentation](docs/schema_curated.md)
- [Transformation Summary](docs/transformations.md)
- [Pipeline and Orchestration](docs/pipeline.md)

## Author

**Nalini Panwar**

## Status

Completed portfolio project
