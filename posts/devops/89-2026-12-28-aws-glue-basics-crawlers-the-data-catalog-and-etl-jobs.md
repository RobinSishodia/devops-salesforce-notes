---
title: "AWS Glue Basics: Crawlers, the Data Catalog and ETL Jobs"
date: 2026-12-28T13:07:07+00:00
canonical_url: https://sishodiarobin.hashnode.dev/aws-glue-basics-crawlers-the-data-catalog-and-etl-jobs
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/2619725e-20ba-40ae-8490-f7dc1ffc9e24.png
tags: ["AWS", "AWS Glue", "Cloud", "Devops"]
brief: "AWS Glue is a serverless service for finding, preparing and moving data. It works well with Amazon S3 and Amazon Athena, and it is a good first step into…"
series: "DevOps & AWS"
serial: 89
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/aws-glue-basics-crawlers-the-data-catalog-and-etl-jobs). This is an automated backup; read and comment on the blog.

AWS Glue is a serverless service for finding, preparing and moving data. It works well with Amazon S3 and Amazon Athena, and it is a good first step into data work on AWS. This post covers the core ideas, a hands-on you can try, and the mistakes beginners make most often.

## What it does

Glue helps you get your data ready for analytics. It can scan your data and record what it finds in a catalog. It can also run jobs that extract data from a source, transform it, and load it somewhere else. You do not manage servers for any of this.

## Key concepts

| Concept | Meaning |
| --- | --- |
| Data Catalog | A central place that stores table definitions and other metadata about your data. |
| Database | A group of tables in the Data Catalog. |
| Table | The definition of your data, such as its columns and where it is stored. |
| Crawler | A tool that scans a data store and creates or updates tables in the catalog. |
| ETL job | A job that extracts data, transforms it and loads it to a target. |
| Trigger | Something that starts a job, such as a schedule or an event. |

## Good to know

- The Data Catalog stores metadata, not your data itself. The data stays where it is, for example in S3.
- Athena can use Glue Data Catalog tables to query data in S3.
- Crawlers and jobs use resources while they run, so you pay for what you use. Check the current documentation and pricing page.
- Features, supported sources and options change over time, so verify them in the docs before you build.

## Hands-on: try it in your own account

Scenario: catalog a CSV file in S3 and query it.

1. Sign in to the AWS console and open Amazon S3.
2. Create a test bucket and upload a small CSV file with a header row.
3. Open AWS Glue and create a database for your test.
4. Create a crawler that points at the folder with your CSV file.
5. Choose a role for the crawler. The console can help you create one with the permissions it needs.
6. Run the crawler and wait until it finishes.
7. Open the new table in the Data Catalog and check the columns. Optionally query it in Athena.
8. Clean up: delete the crawler, table, database and test bucket when you are done.

## Common mistakes

- Forgetting to delete test crawlers, tables and buckets.
- Pointing a crawler at the wrong folder.
- Giving the crawler a role without access to the data.
- Thinking the catalog holds the data itself.
- Not checking current features and pricing in the docs.

## Key takeaways

- Glue is a serverless service for finding, preparing and moving data.
- The Data Catalog stores table definitions, and crawlers create them for you.
- ETL jobs transform data without servers to manage.
- Athena can query S3 data using Glue catalog tables.
- Delete test resources and check the docs for current features and pricing.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
