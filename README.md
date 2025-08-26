# 🛠 End-to-End Retail ETL & Analytics Project

## 📌 Project Title
**Retail ETL, EDA & Dashboard with Docker, LocalStack, and PostgreSQL**

---

## 📖 Overview
You will build a **complete data pipeline** that simulates a real-world analytics workflow.  
Starting with **raw transaction files stored in S3 (via LocalStack)**, you will design and implement an **ETL process**, load the cleaned data into a **PostgreSQL database**, perform **exploratory data analysis (EDA)**, and finally create and deploy an **interactive dashboard** to visualize business insights.

⚠️ **Important**: This is not only about writing code. You must also **study the concepts** of each step to understand *why* you are doing it, not just *how*.  

---

## 📂 Dataset
- **Dataset**: [Online Retail II](https://archive.ics.uci.edu/ml/datasets/online%2Bretail%2BII)  
- **Size**: ~43.5 MB (over 1M rows)  
- **Content**: Two years of transactions for a UK-based online retailer.  
- **Fields include**:
  - `InvoiceNo` – unique invoice number  
  - `StockCode` – product code  
  - `Description` – product description  
  - `Quantity` – number of items bought  
  - `InvoiceDate` – transaction date & time  
  - `UnitPrice` – product price  
  - `CustomerID` – customer identifier  
  - `Country` – customer location  

👉 To make it realistic, split the dataset into **multiple CSVs** (e.g., one per quarter or per country) and upload them to **LocalStack S3**.

---

## 🎯 Objectives

### 1. Infrastructure Setup
- Use **Docker Compose** to run:
  - **LocalStack** (S3 storage)  
  - **PostgreSQL** (database)  
  - **Streamlit** (dashboard service)  
- Ensure all containers run in the same Docker network.

📚 **Concepts to Read About:**
- What is **Docker** and why do we containerize services?  
- What is **LocalStack** and how does it emulate AWS services?  
- Basics of **S3 object storage** (buckets, objects, keys).  
- Differences between **databases vs. object storage**.  

---

### 2. ETL Pipeline
- **Extract**:
  - Upload raw CSV files to LocalStack S3.  
  - Write Python code to download them from S3.  

- **Transform**:
  - Clean invalid records (e.g., negative quantities, missing customer IDs).  
  - Standardize column formats (e.g., convert dates, handle nulls).  
  - Add calculated fields (e.g., `TotalPrice = Quantity * UnitPrice`).  

- **Load**:
  - Create a **relational schema** in PostgreSQL:  
    - `customers` (CustomerID, Country, …)  
    - `products` (StockCode, Description)  
    - `transactions` (InvoiceNo, CustomerID, StockCode, Quantity, UnitPrice, InvoiceDate, TotalPrice)  
  - Insert transformed data into the database.  

📚 **Concepts to Read About:**
- What is **ETL (Extract, Transform, Load)**?  
- Difference between **raw data** and **clean data**.  
- Why we use **relational models** (tables, relationships).  
- Basics of **SQL (DDL vs. DML)**.  

---

### 3. Exploratory Data Analysis (EDA)
Using **Jupyter Notebook**, perform and document:
- Total revenue and number of transactions  
- Number of unique customers & products  
- Top-selling products  
- Sales trends over time (daily, monthly)  
- Revenue by country  
- Customer segmentation (e.g., RFM: Recency, Frequency, Monetary value)  

📚 **Concepts to Read About:**
- What is **EDA** and why is it important before building dashboards?  
- Key statistical measures (mean, median, frequency, distribution).  
- How to use **Pandas** and **SQL** for analysis.  

---

### 4. Dashboard
- Create an **interactive dashboard** using **Streamlit**:
  - Sales over time (line chart)  
  - Top 10 products by revenue (bar chart)  
  - Sales by country (map or bar chart)  
  - Customer insights (segmentation metrics)  
- Package Streamlit app in **Docker Compose**.  
- Run locally and access at `http://localhost:<port>`.  

**Stretch Goal (Optional):**
- Deploy dashboard to **Streamlit Cloud** (free hosting) or to a VPS (e.g., DigitalOcean).  
- Try using **Metabase (BI tool in Docker)** connected to PostgreSQL for comparison.  

📚 **Concepts to Read About:**
- What is a **dashboard** and how it differs from an analysis notebook?  
- Difference between **static reporting** and **interactive visualization**.  
- Basics of **Streamlit** (widgets, charts, layouts).  

---

## 📦 Deliverables
1. `docker-compose.yml` with LocalStack, PostgreSQL, Streamlit  
2. ETL script (Python) that extracts, transforms, and loads data into PostgreSQL  
3. SQL schema definition (DDL) for the database  
4. Jupyter notebook with EDA findings  
5. Streamlit dashboard application code  
6. README file with:
   - Setup & run instructions  
   - Explanation of schema & ETL  
   - Summary of insights from analysis  

---

## 🧰 Tooling
- **Infrastructure**: Docker, Docker Compose  
- **Storage**: LocalStack (S3 emulation)  
- **Database**: PostgreSQL (preferred) or MySQL  
- **ETL**: Python (Pandas, SQLAlchemy, boto3)  
- **EDA**: Jupyter Notebook (Pandas, Plotly, Matplotlib/Seaborn)  
- **Dashboard**: Streamlit (primary), Metabase (optional stretch)  

---

## 🏆 Learning Outcomes
By completing this project, you will learn how to:
- Use Docker to orchestrate multiple services  
- Work with object storage (S3) and relational databases  
- Build a complete ETL pipeline (extract, transform, load)  
- Design relational schemas for analytical workloads  
- Perform meaningful exploratory data analysis (EDA)  
- Create and deploy interactive dashboards to share insights  
- Understand the **concepts behind the tools**, not only the code  


