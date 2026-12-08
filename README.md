# H&M E-commerce Data Engineering & Business Intelligence

An end-to-end Azure Data Engineering and Business Intelligence project built using **Azure Databricks, Apache Spark, PySpark, Delta Lake, and Azure Data Lake Storage Gen2**.

The project transforms H&M's large-scale e-commerce transaction dataset into trusted analytical data models and an interactive business intelligence dashboard.

## Project Overview

The project implements a Lakehouse architecture following the Medallion pattern:

- **Bronze:** Raw data ingestion into Delta tables.
- **Silver:** Data cleaning, standardization, deduplication, and transformation.
- **Gold:** Dimensional modeling, fact tables, and business-level analytical marts.
- **Data Quality:** Automated validation, reconciliation, and pipeline lineage checks.
- **Business Intelligence:** Interactive dashboard and Genie Agent for natural-language analytics.

## Architecture

<img width="1408" height="768" alt="architecture (2)" src="https://github.com/user-attachments/assets/a316e400-65a9-4cb5-8a82-4a40a73889e1" />



```text
Kaggle Dataset
      |
      v
Azure Data Lake Storage Gen2
      |
      v
Azure Databricks
      |
      +---- Bronze Layer
      |       Raw Delta Tables
      |
      +---- Silver Layer
      |       Cleaned & Standardized Data
      |
      +---- Gold Layer
      |       Star Schema & Analytical Marts
      |
      +---- Data Quality
      |       Validation & Lineage
      |
      +---- BI Analysis
              |
              v
      Databricks AI/BI Dashboard
              |
              v
          Genie Agent
```

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | Microsoft Azure |
| Data Processing | Apache Spark, PySpark |
| Lakehouse | Delta Lake |
| Storage | Azure Data Lake Storage Gen2 |
| Data Platform | Azure Databricks |
| Data Modeling | Star Schema, Fact & Dimension Tables |
| Orchestration | Databricks Workflows |
| Analytics | Databricks AI/BI Dashboards, Genie |

## Dataset

Source: [H&M Personalized Fashion Recommendations – Kaggle](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations/data)

The dataset contains:

- 105,542 article records
- 1,371,980 customer records
- 31,788,324 transaction records

The dataset covers transactions from September 2018 to September 2020.

## Data Pipeline

### Bronze Layer
- Ingested raw CSV files into Delta tables.
- Applied explicit schemas.
- Added ingestion metadata and pipeline run identifiers.

### Silver Layer
- Standardized column names and data types.
- Handled data quality issues.
- Aggregated identical transaction records.
- Derived transaction quantities and line amounts.
- Added business-oriented attributes.

### Gold Layer
Created a dimensional model consisting of:

**Dimensions**
- `dim_date`
- `dim_customer`
- `dim_article`
- `dim_channel`

**Fact**
- `fact_sales`

**Analytical Marts**
- `daily_sales`
- `product_sales`
- `channel_sales`
- `customer_sales`
- `customer_age_sales`
- `article_sales`

## Data Quality & Reliability

The pipeline includes automated checks for:

- Null values and completeness
- Duplicate records and dimensional grain
- Referential integrity
- Business rules and valid metrics
- Reconciliation between Silver and Gold
- Pipeline run lineage

The latest verified quality execution passed **102 out of 102 checks**, with zero warnings and zero failures.

## Business Intelligence

An interactive Databricks AI/BI dashboard provides five analytical views:

1. Executive Overview
2. Sales Performance
3. Product Analytics
4. Customer Analytics
5. Channel Analytics

A Genie Agent enables natural-language questions against the Gold data model.

### Dashboard Preview

![H&M E-commerce Executive Dashboard](images/dashboard_overview.png)

## Important Business Definitions

- **Sales Value:** The dataset's normalized recorded price value. It is not actual currency or accounting revenue.
- **Basket Proxy:** A customer-day-channel grouping derived from available fields. The source dataset does not provide an actual order ID.
- **Sales Channels:** Store and Online labels are analytical assumptions based on the channel IDs.
- **Bulk Line:** A transaction line with quantity greater than 20, based on an analyst-defined threshold.

## Repository Structure

```text
hm-ecommerce-data-engineering/
│
├── 01_bronze_processing.ipynb
├── 02_silver_layer_updated.ipynb
├── 03_gold_layer_updated.ipynb
├── 04_data_quality_updated.ipynb
├── 05_bi_analysis_updated.ipynb
│
├── README.md
├── docs/
└── images/
```

## Running the Project

1. Obtain access to the [Kaggle dataset](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations/data).
2. Configure Azure Data Lake Storage Gen2 and Azure Databricks.
3. Configure Unity Catalog external storage access.
4. Upload the raw dataset to the configured landing location.
5. Execute the notebooks in order, or trigger the configured Databricks Workflow.
6. Review the data quality results and explore the Gold analytical tables.

Credentials, access tokens, raw datasets, and cloud-specific secrets must be configured securely and must not be committed to GitHub.

## Disclaimer

This is an educational and portfolio project built using publicly available Kaggle data. Business definitions and derived metrics are documented to distinguish source facts from analytical assumptions.
