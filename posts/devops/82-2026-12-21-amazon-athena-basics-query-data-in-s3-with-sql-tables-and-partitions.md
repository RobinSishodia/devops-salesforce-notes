---
title: "Amazon Athena Basics: Query Data in S3 with SQL, Tables and Partitions"
date: 2026-12-21T16:18:33+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-athena-basics-query-data-in-s3-with-sql-tables-and-partitions
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/820164fb-17ff-4e93-979c-17caf5cae245.png
tags: ["AWS", "athena", "analytics", "Devops"]
brief: "Logs, exports and reports pile up in S3. To ask questions about that data you could load it into a database, or you could query it where it already sits…"
series: "DevOps & AWS"
serial: 82
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-athena-basics-query-data-in-s3-with-sql-tables-and-partitions). This is an automated backup; read and comment on the blog.

Logs, exports and reports pile up in S3. To ask questions about that data you could load it into a database, or you could query it where it already sits. Amazon Athena does the second: you run standard SQL directly on files in S3, and there are no servers to set up or manage.

## What it does

Athena is a serverless query service. You point it at data in S3, describe the data as a table, and run SQL. The data does not move. Results are written to an S3 location you choose. Athena is billed mostly by the amount of data each query scans, so check the current pricing page for the details.

## Key concepts

| Term | Meaning |
| --- | --- |
| Serverless | Nothing to provision. You just run queries |
| Table | A schema that describes the files in S3, such as their columns and format |
| Data catalog | Where table definitions are stored, for example the AWS Glue Data Catalog |
| Partition | A way to split data by a key such as date, so queries scan less |
| Columnar format | Formats like Parquet store data by column, so queries read less |
| Query results location | An S3 location where Athena writes query output |

## Good to know

- Athena reads data in place. There is no loading step.
- Cost follows data scanned, so smaller scans mean lower cost. Compression, columnar formats like Parquet and partitioning all help.
- You need to set a query results location in S3 before you can run queries.
- Athena only reads what your permissions allow, so IAM and S3 permissions still matter.
- Supported formats and features change over time. Check the current documentation.

## Hands-on: try it in your own account

Use a small test file so the cost stays tiny.

1. Create an S3 bucket and upload a small CSV file, for example a few rows of sample data, into a folder.
2. Create a second S3 location, such as another folder, for query results.
3. Open the Athena console and set the **query results location** to that second location.
4. Create a database with `CREATE DATABASE demo;`.
5. Create a table over your CSV with a `CREATE EXTERNAL TABLE` statement. List the columns, set the row format and point `LOCATION` at your data folder.
6. Run `SELECT * FROM demo.your_table LIMIT 10;` and look at the results.
7. Try a `WHERE` filter and a `COUNT(*)`. Look at how much data each query scanned.
8. Clean up: drop the table and database, then delete both S3 locations and the bucket.

## Common mistakes

- Running queries without setting a results location.
- Querying big raw CSV or JSON files with `SELECT *` and paying to scan everything.
- Skipping partitions, so every query reads the whole dataset.
- Putting many tiny files in S3, which can slow queries down.
- Forgetting that S3 and IAM permissions still apply.

## Key takeaways

- Athena runs SQL on data in S3, with no servers to manage.
- Tables describe your files, and a catalog stores those tables.
- Cost follows data scanned, so use Parquet, compression and partitions.
- Set a query results location first.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
