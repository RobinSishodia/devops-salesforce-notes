---
title: "Amazon Redshift Basics: A Data Warehouse for Large-Scale Analytics"
date: 2026-12-29T15:16:35+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-redshift-basics-a-data-warehouse-for-large-scale-analytics
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/54e96857-dd36-4577-9c0c-dd10646b5f28.png
tags: ["AWS", "Amazon redshift", "Cloud", "Devops"]
brief: "Amazon Redshift is a managed data warehouse built for running SQL analytics on large datasets. It is not meant to power an application's everyday reads and…"
series: "DevOps & AWS"
serial: 91
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-redshift-basics-a-data-warehouse-for-large-scale-analytics). This is an automated backup; read and comment on the blog.

Amazon Redshift is a managed data warehouse built for running SQL analytics on large datasets. It is not meant to power an application's everyday reads and writes. Think reports and dashboards over millions of rows, not a shopping cart. Today I am covering the core ideas and a small hands-on.

## What it does

Redshift stores data in columns and spreads the work across many nodes, so queries that scan a few columns across lots of rows run fast. You load data in, run SQL, and connect BI tools to the results. You can run it as a provisioned cluster, or use Redshift Serverless, where you pick a workgroup instead of managing a cluster.

## Key concepts

| Concept | What it means |
| --- | --- |
| Cluster | A leader node plus compute nodes. The leader plans the query, the compute nodes run it |
| Serverless | Namespace and workgroup instead of a cluster, so there are no nodes to size |
| Columnar storage | Data is stored by column, so a query reads only the columns it needs |
| COPY command | The usual way to load data in bulk, for example from Amazon S3 |
| Distribution and sort keys | Settings that control how rows are spread across nodes and ordered on disk |
| Query editor v2 | The browser tool for running SQL against your warehouse |
| Redshift Spectrum | Query data that stays in S3 without loading it first |

## Good to know

- Redshift is for analytics (OLAP). For an app's frequent small reads and writes, a database like Amazon RDS or DynamoDB is the better fit.
- Loading with COPY is much faster than inserting rows one at a time.
- The role you give Redshift needs permission to read your S3 bucket for COPY to work.
- Features and pricing change, so check the current AWS documentation before you pick a setup.

## Hands-on: try it in your own account

1. Create a small S3 bucket and upload a tiny CSV file, for example a few rows of sample sales data.
2. In the Redshift console, create a Redshift Serverless workgroup and namespace with the default settings.
3. Create an IAM role that Redshift can use, with read access to your bucket, and attach it to the namespace.
4. Open Query editor v2 and connect to your workgroup.
5. Create a table that matches the columns in your CSV.
6. Run a COPY command that loads the file from S3 using the IAM role.
7. Run a simple SELECT with a GROUP BY to total a column, and check the result.
8. Clean up: delete the workgroup and namespace, then delete the bucket, the file and the IAM role.

## Common mistakes

- Using Redshift as the main database for an application.
- Inserting data row by row instead of using COPY.
- Forgetting to give the Redshift role access to the S3 bucket.
- Leaving a test workgroup or cluster running and paying for it.
- Not checking current pricing before sizing a setup.

## Key takeaways

- Redshift is a managed data warehouse for SQL analytics at scale.
- A cluster has a leader node and compute nodes, and Serverless removes the cluster.
- Columnar storage reads only the columns a query needs.
- Load data from S3 with COPY.
- Try Serverless first for learning, and delete test resources when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
