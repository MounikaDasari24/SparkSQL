The dataset consists of three MySQL tables: customers (4,372 records), products (3,958 records) and transactions (541,909 records).
Apache Spark 4.0.5 was configured with the MySQL JDBC driver to establish connectivity and load the tables into Spark DataFrames. Temporary SQL views were registered to enable SQL-based analysis.
Spark SQL was used to perform aggregations, filtering, sorting and joins. For example, the following query identifies the countries with the highest transaction volumes:
SELECT country, COUNT(*) AS total_transactions
FROM transactions
GROUP BY country
ORDER BY total_transactions DESC;
Additional queries explored product sales, monthly revenue and customer purchasing patterns.

Query execution plans were examined using explain("formatted") and explain("extended"). Optimization techniques included partition pruning, broadcast joins and shuffle partition tuning.
Adaptive Query Execution (AQE) was enabled to improve execution strategies dynamically. Spark UI was used to investigate jobs, stages, tasks, SQL execution plans and resource utilization.

Transformed datasets were saved in Apache Parquet format using Snappy compression. Transactions were partitioned by invoice year and month to improve query efficiency. Bucketing was explored for customer data.
This project demonstrates how MySQL and Apache Spark can work together for scalable data processing and analytics. It provides practical experience in JDBC connectivity, Spark SQL, query optimization, execution monitoring and efficient data storage.
