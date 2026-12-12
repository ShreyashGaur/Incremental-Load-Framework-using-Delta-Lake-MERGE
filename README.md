# Retail Product Data Pipeline & Analytics | Azure

## Project Overview
An end-to-end Retail Product Data Engineering and Analytics project built using Microsoft Azure services. The project implements a Medallion Architecture to ingest retail product data from Azure SQL Database, store and process data in Azure Data Lake Storage (ADLS), orchestrate workflows using Azure Data Factory (ADF), and generate analytical insights through dashboards.

## Technology Used
- Azure SQL Database
- Azure Data Lake Storage (ADLS Gen2)
- Azure Data Factory (ADF)
- Apache Spark / PySpark
- Python
- Delta Lake
- Medallion Architecture
- Data Visualization & Dashboards

## Project Architecture

```text
Azure SQL Database
        |
        v
Azure Data Factory
        |
        v
Azure Data Lake Storage
        |
        v
   Bronze Layer
        |
        v
   Silver Layer
        |
        v
    Gold Layer
        |
        v
    Dashboard
```

## Project Implementation

### Phase 1: Setting Up Azure SQL Database
- Created and configured Azure SQL Database.
- Prepared the source database for retail product data.
- Established the source environment for data extraction.

### Phase 2: Creating ADLS Container
- Created an Azure Data Lake Storage container.
- Configured the storage environment for data ingestion and processing.
- Organized storage for the Medallion Architecture layers.

### Phase 3: Setting Up Azure Data Factory
- Created an Azure Data Factory instance.
- Configured the required connections and linked services.
- Established connectivity between Azure SQL Database and ADLS.

### Phase 4: Creating Data Pipeline in ADF
- Designed an Azure Data Factory pipeline.
- Configured data extraction and movement from Azure SQL Database to ADLS.
- Orchestrated the data ingestion process.

### Phase 5: Bronze Layer – Raw Data Ingestion
- Ingested source data into the Bronze layer.
- Preserved the raw data for downstream processing.
- Maintained the initial representation of source data.

### Phase 6: Silver Layer – Data Cleaning and Transformation
- Processed data from the Bronze layer.
- Performed data cleaning and transformation.
- Standardized data to improve consistency and reliability.

### Phase 7: Gold Layer – Business Analytics
- Transformed Silver-layer data into business-ready datasets.
- Prepared aggregated and analytical data for reporting.
- Structured data for dashboard consumption.

### Phase 8: Dashboard Creation
- Connected analytical datasets to the dashboard.
- Developed visual reports to present retail
