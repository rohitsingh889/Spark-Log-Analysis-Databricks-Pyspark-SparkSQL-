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
**Completed** — This project fully satisfies the requirements of a Spark-based log analysis mini project and is suitable for portfolios and technical interviews.

---

## 🚀 Future Enhancements (Optional)
- Real-time log ingestion using Apache Kafka
- Delta Lake for ACID-compliant storage
- Streaming analytics with Spark Structured Streaming
- Monitoring dashboards and alerting on error thresholds

The final cleaned and feature-engineered dataset was stored in **Parquet format**:

