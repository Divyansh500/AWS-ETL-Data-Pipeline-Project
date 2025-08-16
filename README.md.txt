# AWS ETL Data Pipeline with S3, Glue, and Redshift

This project demonstrates a complete, serverless ETL (Extract, Transform, Load) pipeline built on Amazon Web Services. The pipeline processes raw e-commerce order data from S3, transforms it using AWS Glue, and loads it into Amazon Redshift for analytics and business intelligence.

## Architecture

The data flows through the following steps:

1.  **S3 Raw Data Bucket**: Raw order data lands in a designated S3 bucket (`s3://your-raw-data-bucket/orders/`).
2.  **AWS Glue Trigger**: A trigger (can be scheduled or event-based) initiates the AWS Glue ETL job.
3.  **AWS Glue ETL Job**: A PySpark script fetches the raw data, cleans it, performs transformations (e.g., calculates `total_price`), and converts it to Parquet format.
4.  **S3 Processed Data Bucket**: The transformed, query-ready data is stored in another S3 bucket (`s3://your-processed-data-bucket/orders_parquet/`).
5.  **Amazon Redshift**: The `COPY` command is used to efficiently load the processed Parquet data from S3 into a structured table in the Redshift data warehouse for analysis.

!

## Technology Stack

* **Data Storage**: Amazon S3 (Simple Storage Service)
* **ETL**: AWS Glue (Serverless Spark)
* **Data Warehouse**: Amazon Redshift
* **Language**: Python (PySpark) & SQL

## How to Set Up

1.  **Create S3 Buckets**: Create two S3 buckets: one for raw data and one for processed data.
2.  **Upload Raw Data**: Upload the `raw_orders.csv` file from the `/data` directory to your raw data S3 bucket.
3.  **Set up Redshift Cluster**: Launch an Amazon Redshift cluster and run the `create_schema.sql` script from the `/redshift` directory to create the target table. Ensure your cluster has an associated IAM Role that can read from your S3 buckets.
4.  **Create Glue Job**:
    * Navigate to AWS Glue in the console.
    * Create a new Spark ETL job.
    * Point it to the `glue_job_script.py` script in the `/src` directory.
    * Configure the source (your raw S3 bucket) and target (your processed S3 bucket) paths within the script arguments or directly in the script.
    * Assign an IAM Role to the job that has permissions for S3 (read/write) and Glue.
5.  **Run the Pipeline**:
    * Manually run the Glue job.
    * Once the job succeeds, connect to your Redshift cluster using a SQL client.
    * Run the `COPY` command (provided in the `create_schema.sql` file) to load the data from the processed S3 bucket into your Redshift table.

## Data Schema

### Raw Data (`raw_orders.csv`)
- order_id
- customer_id
- order_date
- product_id
- quantity
- price_per_unit

### Transformed Data (in Redshift Table `orders_analysis`)
- order_id (INTEGER)
- customer_id (VARCHAR)
- order_date (DATE)
- product_id (INTEGER)
- quantity (INTEGER)
- price_per_unit (DECIMAL)
- **total_price** (DECIMAL) - *Calculated field*