# Tokyo Olympics Data Engineering Project | Azure Databricks & PySpark

## Project Overview

This project focuses on processing and analyzing Tokyo Olympics datasets using **Azure Databricks, PySpark, and Azure Data Lake Storage Gen2 (ADLS Gen2)**.

The project demonstrates how raw CSV datasets can be accessed, processed, transformed, analyzed, and stored using Azure Data Engineering technologies.

## Technologies Used

- Azure Databricks
- Azure Data Lake Storage Gen2 (ADLS Gen2)
- Apache Spark
- PySpark
- Python
- SQL

## Datasets

The project uses five Tokyo Olympics datasets:

- Athletes
- Coaches
- Entries Gender
- Medals
- Teams

## Project Architecture

**Raw CSV Data → Azure Data Lake Storage Gen2 → Azure Databricks → PySpark Transformation → Data Analysis → Transformed Data in ADLS Gen2**

## Project Workflow

1. Connected Azure Databricks with Azure Data Lake Storage Gen2.
2. Accessed raw Olympic datasets stored in ADLS Gen2.
3. Loaded CSV files into PySpark DataFrames.
4. Explored datasets and examined their schemas.
5. Converted Female, Male, and Total columns in the Entries Gender dataset into integer data types.
6. Analyzed countries based on gold medal counts.
7. Calculated average female and male participation across different disciplines.
8. Stored the transformed datasets back into ADLS Gen2.

## Key Analysis

- Analysis of countries based on gold medal performance.
- Gender participation analysis across Olympic disciplines.
- Dataset exploration and schema validation.
- Data transformation using PySpark.

## Project Structure

```text
Tokyo-Olympic-Azure-Data-Engineering/
│
├── Tokyo Olympic Transformation.ipynb
├── README.md
│
├── raw-data/
│   ├── athletes.csv
│   ├── coaches.csv
│   ├── entriesgender.csv
│   ├── medals.csv
│   └── teams.csv
│
└── transformed-data/
    └── Processed Olympic datasets
```

## Project Outcome

Successfully explored, transformed, and analyzed Tokyo Olympics datasets using Azure Databricks and PySpark, with the processed outputs stored in Azure Data Lake Storage Gen2.

## About Me

**Rajashekhar Kappa**

Aspiring Azure Data Engineer with a GIS Engineering background and hands-on project experience in Azure Data Engineering.

**Technical Skills:** Azure Data Factory, Azure Databricks, PySpark, SQL, Python, ADLS Gen2, ETL Pipeline Development, and Delta Lake.

*Note: The technologies listed in my skills are not all implemented in this particular project.*

## Connect With Me

- **LinkedIn:** https://www.linkedin.com/in/rajashekhar-ks
- **GitHub:** https://github.com/rajashekhar9390
- **Location:** Hyderabad, Telangana, India

---

If you find this project useful, feel free to ⭐ the repository!
