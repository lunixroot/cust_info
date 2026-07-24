# 👥 Customer Information ETL Pipeline (cust_info)

## 🎯 Objective
The **Customer Information ETL Pipeline** is a data engineering project designed to ingest, clean, standardize, and structure raw customer data. In real-world scenarios, customer data is often messy, duplicated, and unformatted. This project demonstrates how to build a robust pipeline that transforms this raw data into a clean, analytical-ready dataset.

---

## 🏗️ Architecture Flow

```mermaid
graph TD
    A["Raw Customer Data (CSV/JSON)"] -->|"Ingestion"| B[("Bronze: Raw Storage")]
    B -->|"Python/Pandas/SQL"| C{"Data Transformation"}
    C -->|"Deduplication & Standardization"| D[("Silver: Cleaned Data")]
    D -->|"Aggregation/Modeling"| E[("Gold: Analytics Ready")]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#cd7f32,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#87ceeb,stroke:#333,stroke-width:2px,color:#fff
    style D fill:#c0c0c0,stroke:#333,stroke-width:2px,color:#fff
    style E fill:#ffd700,stroke:#333,stroke-width:2px,color:#fff
```


🛠️ Tech Stack Used
Language: Python

Data Processing: Pandas / SQL

Techniques: Data Cleansing, Deduplication, String Manipulation, Handling Missing Values

🚀 Pipeline Breakdown
1. Extract (Data Ingestion)
Reads raw customer data containing inconsistencies (e.g., missing values, varied date formats, unformatted text).

Loads data into a DataFrame for in-memory processing.

2. Transform (Data Cleansing & Standardization)
Standardization: Normalizes text fields (e.g., converting all emails to lowercase, removing trailing spaces).

Formatting: Standardizes date formats (e.g., converting DD-MM-YYYY and MM/DD/YY to a uniform YYYY-MM-DD).

Deduplication: Identifies and drops duplicate customer records based on unique identifiers like Email or Phone Number.

Handling Nulls: Imputes or drops missing critical values based on business logic.

3. Load (Storage)
Saves the cleaned and structured data into an output directory (CSV/Parquet format) ready for reporting, BI dashboards, or CRM integration.
