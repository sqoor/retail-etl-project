# 📂 Data Folder

## What Goes Here
- The **raw dataset** you downloaded from [Online Retail II](https://archive.ics.uci.edu/ml/datasets/online%2Bretail%2BII).
- Split into multiple CSVs (e.g., per quarter or per country) before uploading to S3.
- Later, intermediate "processed" or "final" versions of the data can also be kept here for reference.

## Tasks
1. Download the dataset.  
2. Split it into multiple files (so that it feels like real-world ingestion).  
3. Keep these CSVs here **before uploading them to LocalStack S3**.  

## Concepts to Read About
- **Raw data vs. processed data**.  
- Why data engineers keep a "landing zone" for raw files.  
- The role of **object storage (like S3)** in data pipelines.
