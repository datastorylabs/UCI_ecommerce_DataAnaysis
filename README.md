# End-to-End E-Commerce Data Analytics Pipeline (Python + Power BI)

An end-to-end data analytics and business intelligence solution that builds a robust data processing pipeline from raw, uncleaned transactional records to production-ready dashboard interfaces. Using a real-world retail dataset, this project demonstrates data wrangling, algorithmic feature engineering, exploratory profiling, and interactive data storytelling.

---

## 📊 Dataset Context

The system utilizes the **UCI Online Retail Dataset**, a live transactional ledger capturing approximately **541,000 transaction records** from a UK-based e-commerce storefront operating between **2010 and 2011**. 

* **Data Characteristics:** The raw workbook is highly unnormalized and realistic, featuring structural challenges like anonymous customer indicators, entry reversals, negative unit pricings, and duplicate data strings.

---

## 🏗️ System Architecture & Folder Layout

The repository splits the extraction, cleaning, and optimization layers into distinct modules to enforce sound data engineering boundaries and prevent downstream metric skewing:

```text
ecommerce_project/
│
├── ecommerce_project_guide.xlsx         # Contains all information about the project in detail, with the dataset sources
├── ecommerce_project.py           # Ingestion, validation handling, ETL script, EDA
├── ecommerce_projecct_dashbords.pbix # Multi-page interactive Power BI workspace
└── README.md                  # System orientation directory# UCI_ecommerce_DataAnaysis
