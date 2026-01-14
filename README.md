# Fintech SQL Data Migration into Azure Portal

## Overview

Data migration pipeline for a fintech application that moves historical data from Azure SQL Database into a Medallion architecture (Bronze → Silver → Gold) on Azure Data Lake Storage using Azure Synapse and PySpark.

## Problem Statement

Fintech companies store critical financial data in relational databases that need to be:
- Migrated to a scalable cloud data lake architecture
- Transformed through multiple layers for different use cases
- Stored in optimized formats (Delta Tables) for analytics
- Processed through automated, sequential pipelines

## Tech Stack

- **Python** - Data transformation logic
- **Azure SQL Database** - Source system with historical data
- **Azure Synapse Analytics** - Pipeline orchestration and Spark pools
- **Azure Data Lake Storage (ADLS)** - Data lake storage
- **PySpark** - Data transformation engine
- **Delta Tables** - Optimized storage format with ACID transactions

## Data Model

### Source Tables (Azure SQL Database)

| Table | Description |
|-------|-------------|
| `Customers` | Customer profile data |
| `Accounts` | Bank account information |
| `Loans` | Loan details and terms |
| `Payments` | Loan payment history |
| `Transactions` | Account transaction records |

### Medallion Architecture

**Bronze Layer** - Raw data ingested as Parquet from SQL Database

**Silver Layer** - Cleansed and enriched data with transformations:
- `Accounts` → Added `AccountAgeYears` calculation
- `Customers` → Added `FullName`, `MaskedEmail` for PII protection
- `Loans` → Added `TotalInterest`, `LoanDurationYears`
- `Payments` → Added `DaysSinceLastPayment`
- `Transactions` → Added `TransactionCategory` classification

**Gold Layer** - Business-ready dimensional model:
- `dim_customers` - Customer dimension
- `dim_accounts` - Account dimension
- `dim_loans` - Loan dimension
- `fact_payments` - Payment fact table
- `fact_transactions` - Transaction fact table

## Project Structure

```
Fintech_Data_Migration/
├── sql_database_tables/
│   ├── Accounts.sql
│   ├── Customers.sql
│   ├── Loans.sql
│   ├── Payments.sql
│   └── Transactions.sql
├── spark_notebooks/
│   ├── BronzeToSilverDataProcess.ipynb
│   └── SilverToGoldDataProcess.ipynb
└── sql_query_for_get_metadata_activity.sql
```

## Pipeline Flow

1. **SQL Database Setup** - Create schema and load historical data
2. **Bronze Ingestion** - Synapse pipeline dynamically copies all tables to ADLS as Parquet
3. **Bronze → Silver** - PySpark notebook applies transformations and writes Delta Tables
4. **Silver → Gold** - PySpark notebook creates dimensional model as Delta Tables
5. **Orchestration** - Sequential pipeline execution with dependencies

## Key Features

- Dynamic table discovery using metadata query
- Parameterized pipelines for reusability
- Delta Tables with schema auto-merge enabled
- PII masking for sensitive customer data
- Star schema design in Gold layer for BI tools

## Setup

1. Create Azure SQL Database and execute scripts in `sql_database_tables/`
2. Configure ADLS containers: bronze, silver, gold
3. Create Synapse workspace with Spark pool
4. Import notebooks from `spark_notebooks/`
5. Create and configure Synapse pipelines

## Author

Varun Pruthviraj Patil
