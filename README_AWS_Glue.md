# Campus Recruitment Analysis using AWS Glue

## Overview
This project demonstrates how **AWS Glue** can be used to build a **data warehouse** for campus recruitment analysis. It leverages **ETL pipelines**, **Amazon S3 storage**, and **Athena** for querying, enabling scalable and automated data processing and reporting.

## Objectives
- Automate ETL using AWS Glue Visual ETL.
- Store raw and processed data in Amazon S3.
- Create dimension and fact tables for OLAP analysis.
- Enable querying through AWS Athena.
- Generate reports for placement trends and company hiring patterns.

## Architecture
- **Amazon S3**: Stores raw and processed data.
- **AWS Glue**: Handles ETL and schema transformations.
- **AWS Athena**: Executes SQL queries on processed data.
- **Glue Crawler**: Creates metadata tables in Glue Data Catalog.

## Project Steps
1. **Create S3 Bucket**
   - Folders: `raw` (college, company datasets), `processed` (output tables).
2. **AWS Glue Visual ETL**
   - Add nodes for S3 sources (college, company).
   - Apply **Custom Transform** using PySpark for:
     - Cleaning column names
     - Creating dimension tables: `college_dim`, `company_dim`, `survey_dim`, `time_dim`
     - Creating fact tables: `fact_college`, `fact_survey`
3. **Write Outputs**
   - Export processed tables to respective folders in S3.
4. **Create Database & Crawler**
   - Database: `campus_dw`
   - Crawler: Scans processed data and updates Glue Data Catalog.
5. **Query with Athena**
   - Run SQL queries for business insights.

## Business Reports
- Year-wise College Ranking
- Quarter-wise Placement
- Company-wise Student Selection

## How to Run
1. Upload datasets to S3 (`raw/college`, `raw/company`).
2. Configure AWS Glue Visual ETL job:
   - Add sources, transformations, and targets.
   - Assign IAM role and job details.
3. Run Glue job and verify processed data in S3.
4. Create crawler and run it to populate Glue Data Catalog.
5. Use Athena to query processed tables.

## Future Enhancements
- Integrate **AWS QuickSight** for dashboards.
- Add **real-time data ingestion** using AWS Kinesis.
- Implement **predictive analytics** using SageMaker.


