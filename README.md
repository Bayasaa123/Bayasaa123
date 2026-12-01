<h1 align="center">Hi, I'm Bayasaa 👋</h1>
<p align="center"><b>Data Platform Engineer · Sydney, Australia</b><br/>
10+ years building data platforms in banking and cloud, from real-time Kafka pipelines to governed Snowflake and Azure lakehouses.</p>

<p align="center">
  <a href="https://www.linkedin.com/in/bayasaa123/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:bayarbayasgalan.888@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>
<p align="center">
  <a href="YOUR-CREDLY-DP700-LINK"><img src="https://img.shields.io/badge/Microsoft-DP--700%20Fabric%20Data%20Engineer-0078D4?style=flat-square&logo=microsoft&logoColor=white" alt="DP-700"/></a>
  <a href="YOUR-DATABRICKS-CREDENTIAL-LINK"><img src="https://img.shields.io/badge/Databricks-Data%20Engineer%20Associate-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks Certified"/></a>
  <a href="YOUR-AIRFLOW-CERT-LINK"><img src="https://img.shields.io/badge/Apache%20Airflow-Fundamentals-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Airflow Fundamentals"/></a>
</p>

---

## ⚡ Impact at a glance

- **~85% faster** customer transaction notifications with real-time Kafka + Spark streaming at Mongolia's largest bank (3M+ customers)
- **58 weeks** of production output validated before replacing a manual Excel supplier process with an automated Snowflake task
- **1 → 11 retailers** served by a Logic App integration I extended
- **99.9% SLA** maintained on high-volume banking systems for six years
- **~50% less** manual database work through Python automation

---

## 🚀 Featured project: [NSW Property Pulse](https://github.com/Bayasaa123/nsw-property-pulse)

A weekly ELT lakehouse for NSW property sales, built on real NSW Valuer General data.

```
Raw .DAT files ─▶ Bronze ─▶ Silver (validated, Delta MERGE) ─▶ dbt marts (star schema) ─▶ AI/BI dashboard + Genie
                              └─▶ quarantine table for bad rows
```

- **Data quality first:** file footer counts reconciled before parsing; bad rows quarantined with issue flags instead of dropped
- **Idempotent loads:** Delta MERGE on `property_id + dealing_number`, because late reports are real (a 2022 contract reported in 2026)
- **Modelling:** star schema with Australian financial-year `dim_date` and SCD Type 2 history via dbt snapshots
- **Engineering:** pytest against a real weekly file on every PR, protected `main`, architecture decision records
- **AI-ready:** dbt docs pushed to Unity Catalog so Genie answers business questions in plain English

`Databricks` `PySpark` `Delta Lake` `dbt` `Unity Catalog` `GitHub Actions`

---

## 🧱 More projects

| Project | What it shows | Stack |
|---|---|---|
| [**AWS Lakehouse: bank transactions**](https://github.com/Bayasaa123/de-bayasaa-capstone) | Medallion lakehouse with automated ELT, data quality checks, Terraform modules and CI/CD | S3 · Glue · Athena · PostgreSQL · Airflow · dbt · Terraform |
| [**Kafka → Snowflake streaming**](https://github.com/Bayasaa123/kafka-snowflake-pipeline) | Event producers streaming through Kafka into Snowflake, the pattern I ran in production at Khan Bank | Kafka · Python · Snowflake |
| [**Netflix analytics**](https://github.com/Bayasaa123/netflix_project) | ONE-LINE SUMMARY OF WHAT IT DOES | TOOLS USED |

---

## 💼 Experience

| When | Role | What I do |
|---|---|---|
| 2026 – now | **Data Platform Engineer**, NARTA (Sydney) | Snowflake governance across DEV/PROD (tags, classification, RBAC, dynamic masking); ADF, Azure Functions and Logic Apps integrations; schemachange + Azure DevOps CI/CD; semantic views for Snowflake Intelligence |
| 2023 – 2026 | **Data Engineer**, dataIQ Australia | ELT on ADF, Synapse, dbt and PySpark; D365 → ADLS medallion layers; dbt on Snowflake; SCD Type 2; source-to-report reconciliation; Microsoft Fabric lakehouse |
| 2020 – 2022 | **Data Engineer**, Khan Bank | Real-time Kafka + Spark transaction pipelines; batch and regulatory reporting; Oracle 19c upgrade |
| 2014 – 2020 | **Site Reliability Engineer**, Golomt Bank | Python/Django APIs, mobile banking data integration, compliance reporting automation, 99.9% SLA |

---

## 🛠️ Toolbox

| | |
|---|---|
| **Warehouse & lakehouse** | Snowflake (tasks, streams, dynamic tables, semantic views) · Databricks · Microsoft Fabric · Synapse · Redshift · BigQuery |
| **Cloud** | Azure (ADF, Functions, Logic Apps, ADLS) · AWS (S3, Glue, Lambda, Athena, DMS) · GCP exposure |
| **Build** | Python · SQL · PL/SQL · PySpark · dbt · Airflow · Kafka |
| **Governance & quality** | RBAC · dynamic data masking · tagging & classification · lineage · reconciliation · dbt tests · pytest |
| **Ship** | Git · GitHub Actions · Azure DevOps · schemachange · Terraform · Docker |
| **Serve** | Power BI · Looker · Tableau |

---

<p align="center"><i>Turning raw data into trusted, meaningful insights.</i></p>
