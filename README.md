# Jakub Gańko

**Data Engineer · SnowPro Core certified**

I build data pipelines and design databases for fintech, healthcare and retail. I work directly with the people who use the data to agree on definitions, map source fields and decide what to check before a release.

I currently design and build an AWS data platform that brings together data from three fintech products. In retail, I led a SaaS rollout from data mapping through go-live and organized a team to automate source-to-target mapping with the Anthropic API.

## Featured project

### [Enterprise Knowledge Platform](https://github.com/KubiMlodziutki/Cloud-Project)

A document search project with two ways to explore it. Run a query locally and trace each match back to a PDF page, or follow the data from a Databricks job through Parquet into Snowflake.

The most interesting part for me is the handoff between systems. The loader checks the schema and every embedding before writing data. An integration test then compares row counts for the sample document and checks vector operations in Snowflake.

[Architecture](https://github.com/KubiMlodziutki/Cloud-Project#architecture) · [Local demo](https://github.com/KubiMlodziutki/Cloud-Project#local-demo) · [Integration test](https://github.com/KubiMlodziutki/Cloud-Project/blob/main/tests/test_cloud_integration.py)

## Tools I use

- **Pipelines and modeling** · Python, SQL, dbt, Apache Airflow
- **Data platforms** · Amazon Aurora, Amazon Redshift, Snowflake, Databricks
- **Infrastructure and delivery** · Terraform, Docker, GitHub Actions, Azure DevOps

[LinkedIn](https://www.linkedin.com/in/jakub-ga%C5%84ko-982022417/)
