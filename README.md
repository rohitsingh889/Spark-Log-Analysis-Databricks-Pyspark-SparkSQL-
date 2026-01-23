---
project: Spark Log Analysis
author: Rohit Raj Singh
tools:
  - Databricks
  - Apache Spark
  - PySpark
  - Spark SQL
  - Matplotlib
  - Seaborn
dataset:
  name: Apache Server Logs (Synthetic)
  source: Kaggle
  url: https://www.kaggle.com/datasets/vishnu0399/server-logs/code
storage_format: Parquet
category: Data Engineering Mini Project
---

# Spark Log Analysis (Databricks + PySpark + Spark SQL)

![Logo](https://github.com/rohitsingh889/Spark-Log-Analysis-Databricks-Pyspark-SparkSQL-/blob/main/Apache_Spark_logo.svg.png)


## 📌 Overview
This project implements an end-to-end **Spark-based log analytics pipeline** using **PySpark on Databricks**.  
Large-scale unstructured Apache server logs are ingested, parsed into structured Spark DataFrames, analyzed using **PySpark DataFrame API and Spark SQL**, visualized using Python libraries, and persisted in **Parquet format** for efficient analytics and data-lake–ready storage.

---

## 📁 Dataset

### 🔗 Kaggle Source
Apache Server Logs (Synthetic Dataset):  
https://www.kaggle.com/datasets/vishnu0399/server-logs/code

### 📄 Dataset Details
- **Format:** Text file (`logfiles.log`)
- **Size:** ~241 MB
- **Rows:** ~1,000,000 log entries
- **Type:** Apache-style access logs
- **Each log entry contains:**
  - Client IP address
  - Timestamp (with timezone)
  - HTTP method
  - Endpoint (API path)
  - HTTP status code
  - Response size (bytes)
  - User agent
  - Response time (milliseconds)

---

## 🎯 Project Objectives
- Read large unstructured log files using Apache Spark
- Parse raw logs into structured columns using regex
- Perform data cleaning, validation, and type casting
- Engineer meaningful features for analysis
- Generate operational insights using aggregations
- Visualize results using Matplotlib and Seaborn
- Store the final analytics-ready dataset in Parquet format

---

## ⚙️ Tech Stack

| Layer | Technology |
|------|------------|
| Platform | Databricks |
| Processing Engine | Apache Spark |
| Languages | PySpark, Spark SQL |
| Storage | Parquet |
| Visualization | Matplotlib, Seaborn |

---

## 🧩 Pipeline Architecture

### 1️⃣ Data Ingestion
- Raw log files loaded using `spark.read.text`
- Each log line ingested as a single string column (`value`)

### 2️⃣ Log Parsing & Structuring
- Used `regexp_extract` to extract:
  - `ip`
  - `timestamp`
  - `method`
  - `endpoint`
  - `status`
  - `bytes`
  - `response_time`
- Converted unstructured logs into a structured Spark DataFrame

### 3️⃣ Data Cleaning & Validation
- Cast numeric columns (`status`, `bytes`, `response_time`) to integers
- Converted timestamps to Spark `timestamp` type with timezone handling
- Validated null safety before analytics

### 4️⃣ Feature Engineering
- HTTP status categorization:
  - `success` (2xx)
  - `redirect` (3xx)
  - `client_error` (4xx)
  - `server_error` (5xx)
- Converted response size from bytes to KB
- Extracted hour from timestamp (logic implemented; dataset has fixed timestamp)

---

## 📊 Analytics Performed

### 🔴 Error Analysis
- Identified endpoints with the highest client and server errors

### 🚦 Traffic Analysis
- Determined most frequently accessed endpoints

### ⚙ Performance Analysis
- Calculated average and maximum response time per endpoint
- Identified slow APIs and potential SLA risks

### 🧠 Error Type Breakdown
- Compared client vs server errors per endpoint

All analytics were implemented using both:
- **PySpark DataFrame API**
- **Spark SQL**

---

## 📈 Visualization
Aggregated Spark results were converted to Pandas and visualized using Matplotlib and Seaborn:

- Error count by endpoint (bar chart)
- Traffic distribution by endpoint (bar chart)
- Average response time by endpoint (bar chart)
- HTTP status category distribution (pie chart)

---

## 💾 Data Persistence

Parquet was chosen for its:
- Columnar storage
- Compression efficiency
- Fast analytical query performance
- Compatibility with data lake architectures

---

## 🧠 Key Learnings
- Parsing unstructured logs at scale using Spark
- Regex-based extraction in production-style pipelines
- Importance of schema validation before aggregation
- Combining PySpark and Spark SQL effectively
- Proper visualization workflow in Spark environments
- Persisting analytics-ready datasets for downstream use

---

## ✅ Project Status
**Completed** — This project fully satisfies the requirements of a Spark-based log analysis mini project.

---

## 🚀 Future Enhancements
- Real-time log ingestion using Apache Kafka
- Delta Lake for ACID-compliant storage
- Streaming analytics with Spark Structured Streaming
- Monitoring dashboards and alerting on error thresholds

The final cleaned and feature-engineered dataset was stored in **Parquet format**:

## 📦 Notebook Access & File Size Note

Due to the large size of the Databricks notebook (generated from processing ~1 million log records and multiple visualizations), the notebook file exceeds GitHub’s recommended size limits.

To keep the repository clean and manageable, the notebook has been **compressed and uploaded as a ZIP file**.

### 🔍 How to View the Notebook
1. Download the ZIP file from this repository
2. Extract the contents locally
3. Import the notebook into your Databricks workspace  
   *(or open it using a compatible Jupyter/Databricks/VS code environment)*

This approach ensures the **full project implementation, analysis, and visualizations** are preserved and accessible without truncation or loss of content.

---

📌 *Note:* All core logic, transformations, and analytical steps are documented within the notebook itself.


## 👨‍💻 Author & Project Context

**Rohit Raj Singh**

This project is part of my professional data engineering portfolio and demonstrates an end-to-end **Apache Spark–based log analytics pipeline** built on **Databricks** using **PySpark and Spark SQL**.

The project focuses on processing large-scale unstructured Apache server logs and transforming them into analytics-ready datasets, following real-world batch data engineering practices.

### 🔑 Key skills demonstrated:
- Large-scale log ingestion using Apache Spark
- Parsing unstructured Apache logs with regex (`regexp_extract`)
- Data cleaning, schema validation, and type casting
- Feature engineering for HTTP status categorization and performance metrics
- Analytical processing using PySpark DataFrame API and Spark SQL
- Performance, traffic, and error analysis for operational insights
- Data visualization using Matplotlib and Seaborn
- Persisting refined datasets in Parquet format for data lake–ready storage

This project reflects a **production-oriented approach to batch analytics**, emphasizing scalability, data quality, and actionable insights.

📬 **LinkedIn:**  
[Connect with me professionally](https://www.linkedin.com/in/rohit-raj-singh-3030172a4?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app)


