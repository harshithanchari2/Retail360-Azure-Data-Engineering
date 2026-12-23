# Retail360 - End-to-End Azure Data Engineering Project

## Project Overview

Retail360 is an end-to-end Azure Data Engineering
project designed to build a scalable retail data
processing and analytics platform.

The project integrates data from multiple sources,
processes it using Azure services, and prepares
business-ready datasets for reporting.

## Business Scenario

A retail company operates across multiple cities
in India, including Hyderabad.

The company receives data from different systems:

- SQL Server: Customer and transaction data
- CSV files: Product and sales data
- JSON files: Customer activity and order events
- SFTP: External vendor data

The objective is to consolidate this information
into a centralized Azure Data Lake.

## Technology Stack

- Azure Data Factory (ADF)
- Azure Data Lake Storage Gen2 (ADLS)
- Azure SQL Database
- Azure Databricks
- PySpark
- Python
- SQL
- Delta Lake
- GitHub

## Data Architecture

Source Systems
    |
    v
Azure Data Factory
    |
    v
Bronze Layer (Raw Data)
    |
    v
Azure Databricks / PySpark
    |
    v
Silver Layer (Cleaned Data)
    |
    v
Gold Layer (Business Aggregations)
    |
    v
Analytics and Reporting

## Data Lake Architecture

### Bronze Layer
Stores raw source data without modifying its
original structure.

### Silver Layer
Stores cleaned and validated data.

Transformations include:
- Removing duplicates
- Handling null values
- Data type conversions
- Data quality validations
- Joining datasets

### Gold Layer
Stores business-ready datasets.

Examples:
- Daily sales summary
- Monthly revenue
- Top-selling products
- Customer purchase analysis
- City-wise sales performance

## Project Implementation

### Phase 1: Azure Environment Setup
- Create Azure Resource Group
- Create Storage Account
- Create Bronze, Silver, and Gold containers
- Create Azure SQL Database
- Create GitHub repository

### Phase 2: Data Ingestion
- Configure Azure Data Factory
- Create linked services
- Create datasets
- Build parameterized ingestion pipelines
- Load source data into Bronze

### Phase 3: Data Transformation
- Configure Azure Databricks
- Read Bronze data using PySpark
- Apply
