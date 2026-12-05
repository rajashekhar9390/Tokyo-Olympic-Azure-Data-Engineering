# Tokyo Olympic Data Analytics | Azure Data Engineering Project

## Project Overview

This project demonstrates an end-to-end Azure Data Engineering workflow using the Tokyo Olympics datasets.

The solution uses Azure Data Factory for data ingestion, Azure Data Lake Storage Gen2 for raw and transformed data storage, Azure Databricks with PySpark for data transformation, and Azure Synapse Analytics for analytical querying.

The processed data is used for dashboard development and visualization using Power BI, Looker Studio, and Tableau.

## Project Architecture

The project follows this end-to-end data engineering architecture:

```text
                 Tokyo Olympics Data Source
                           |
                           v
                 Azure Data Factory
                    (Data Ingestion)
                           |
                           v
              Azure Data Lake Storage Gen2
                      (Raw Data)
                           |
                           v
                   Azure Databricks
                  (PySpark Transformation)
                           |
                           v
              Azure Data Lake Storage Gen2
                  (Transformed Data)
                           |
                           v
                Azure Synapse Analytics
                  (Data Analytics)
                           |
                           v
                  Dashboard & Reporting
                           |
              +------------+------------+
              |            |            |
              v            v            v
           Power BI   Looker Studio   Tableau
```

## Technologies Used

| Category | Technologies |
|---|---|
| Data Ingestion | Azure Data Factory |
| Cloud Storage | Azure Data Lake Storage Gen2 |
| Data Transformation | Azure Databricks, PySpark |
| Data Analytics | Azure Synapse Analytics, SQL |
| Programming | Python, SQL |
| Visualization | Power BI, Looker Studio, Tableau |

## Dataset Description

The project uses five Tokyo Olympics datasets:

1. **Athletes** – Information about Olympic athletes.
2. **Coaches** – Information about coaches.
3. **Entries Gender** – Gender participation across different disciplines.
4. **Medals** – Olympic medal information by country.
5. **Teams** – Information about participating teams.

## Project Workflow

### 1. Data Ingestion – Azure Data Factory
- Used Azure Data Factory for data ingestion.
- Created the data ingestion workflow to move source data into Azure Data Lake Storage Gen2.

### 2. Raw Data Storage – ADLS Gen2
- Stored the source Olympic datasets in the raw data layer.
- Organized the datasets for downstream processing.

### 3. Data Transformation – Azure Databricks
- Connected Azure Databricks with Azure Data Lake Storage Gen2.
- Loaded CSV datasets into PySpark DataFrames.
- Explored datasets and examined their schemas.
- Converted Female, Male, and Total columns in the Entries Gender dataset into integer data types.
- Analyzed countries based on gold medal counts.
- Calculated average female and male participation across different disciplines.

### 4. Transformed Data Storage – ADLS Gen2
- Stored the processed datasets in the transformed data layer.
- Prepared the transformed data for analytical use.

### 5. Data Analytics – Azure Synapse Analytics
- Used Azure Synapse Analytics for analytical querying.
- Prepared transformed data for downstream analysis.

### 6. Dashboard & Visualization
Used the following visualization tools in the project architecture:

- Power BI
- Looker Studio
- Tableau

## Key Analysis

- Country-wise gold medal analysis.
- Gender participation analysis.
- Average male and female participation by discipline.
- Olympic dataset exploration and validation.
- Data transformation using PySpark.

## Project Structure

```text
Tokyo-Olympic-Azure-Data-Engineering/
│
├── Tokyo Olympic Transformation.ipynb
│
└── README.md
```

## Project Outcome

Built an end-to-end Azure Data Engineering solution for processing and analyzing Tokyo Olympics datasets.

The architecture covers data ingestion, cloud storage, PySpark-based transformation, analytical querying, and dashboard visualization using Azure services and BI tools.

## Technical Skills

- **Azure Cloud:** Azure Data Factory, Azure Databricks, Azure Synapse Analytics, ADLS Gen2
- **Big Data:** Apache Spark, PySpark
- **Programming:** Python, SQL
- **Data Engineering:** ETL Pipelines, Data Ingestion, Data Transformation, Data Processing
- **Data Visualization:** Power BI, Looker Studio, Tableau

## About Me

**Rajashekhar Kappa**

Aspiring Azure Data Engineer with a GIS Engineering background and hands-on project experience focused on Azure Data Engineering technologies.

## Connect With Me

- **LinkedIn:** https://www.linkedin.com/in/rajashekhar-ks
- **GitHub:** https://github.com/rajashekhar9390
- **Location:** Hyderabad, Telangana, India

---

If you find this project useful, feel free to ⭐ the repository!
