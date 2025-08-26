# 🔄 ETL Pipeline

## What Goes Here
- Python scripts that handle **Extract, Transform, and Load**.
- Any helper modules or config files (e.g., DB connection, S3 config).

## Tasks
1. **Extract**: Download the CSVs from S3 (LocalStack).  
2. **Transform**: Clean and standardize the data (fix missing values, add TotalPrice, etc.).  
3. **Load**: Insert the transformed data into PostgreSQL according to your schema.  

## Concepts to Read About
- What is **ETL (Extract, Transform, Load)** and why it matters.  
- Data quality issues (nulls, duplicates, invalid values).  
- Basics of **SQLAlchemy / psycopg2** for Python → PostgreSQL connection.  
- Why we load data into relational schemas instead of leaving them in flat files.
