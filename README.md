# AI-Enabled Data Pipeline (AWS + PySpark + SageMaker + OpenSearch)

## 🚀 Project Overview
This project implements a complete **AI-driven data pipeline** using AWS, PySpark, SageMaker, MLflow, and OpenSearch.  
It processes raw data into clean analytics datasets and powers multiple ML use-cases such as:

- Product Recommendation System  
- Demand Forecasting  
- Anomaly Detection  
- Semantic Search (Vector DB + Embeddings)  
- Batch & Real-time Predictions  

The entire pipeline follows the **Bronze → Silver → Gold** medallion architecture and is orchestrated using **Step Functions**, with automated retraining, drift monitoring, and CI/CD deployment.

---

## 🧱 Architecture Overview


---

## 🛠️ Tech Stack

### Cloud & Data Engineering
- AWS S3  
- AWS EMR  
- AWS EC2  
- AWS Glue / Catalog  
- AWS Step Functions  
- AWS EventBridge  
- AWS CloudWatch  

### AI / ML
- Amazon SageMaker  
- PySpark MLlib  
- Scikit-Learn, XGBoost  
- MLflow (Experiment Tracking)  
- Sentence Transformers (Embeddings)  

### Databases & Search
- OpenSearch (k-NN vector index)  
- Qdrant (optional alternative)  

### Orchestration + CI/CD
- Step Functions  
- GitHub Actions  
- Docker + AWS ECR  
- Terraform (Infra as code)

---

---

## ⚙️ How the Pipeline Works

### 1️⃣ Bronze Layer (Raw)
- Load data from S3, Snowflake, and APIs  
- Store raw parquet files (no transformations)

### 2️⃣ Silver Layer (Clean)
- Data cleaning  
- Type correction  
- Deduplication  
- Great Expectations validations

### 3️⃣ Gold Layer (Feature Store Ready)
- Feature engineering  
- Aggregations  
- ML training dataset generation  

---

## 🧠 Machine Learning Layer

### Models Built
- **Recommendation Model (ALS + Embeddings)**  
- **Demand Forecast Model (XGBoost/Prophet)**  
- **Anomaly Detection Model (IsolationForest/Autoencoder)**  
- **Vector Search (OpenSearch / Qdrant)**  

### Training
- SageMaker Training Jobs  
- MLflow Experiment Tracking  
- Models stored in S3 & Model Registry  

### Predictions
- **Batch Predictions** → EMR → S3 / OpenSearch  
- **Real-time Predictions** → SageMaker Endpoint  

---

## 🧪 Local Setup

### Prerequisites
- Python 3.10+  
- AWS CLI configured  
- Docker installed  
- Java 8+  
- PySpark installed  

### Install Dependencies

### Run ETL Jobs Locally

---

## 🚀 Next Steps (Day 2)
We will set up:

- IAM role design  
- S3 bucket layout (bronze/silver/gold/models)  
- EMR IAM permissions  
- SageMaker IAM permissions  
- Terraform/IaC folder initialization  

---

## 🌟 Author
**Vishal Krishna**  
AI & Data Engineer  
AWS | PySpark | Snowflake | Big Data | Machine Learning  



## 📂 Directory Structure

