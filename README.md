<h1 align="center">Hi, I'm Bayasaa 👋</h1>
<p align="center"><b>Data Engineer · Sydney, Australia</b><br/>
I build lakehouses that turn messy source data into tables the business can trust.</p>

<p align="center">
  <a href="https://www.linkedin.com/in/YOUR-LINKEDIN/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:bayarbayasgalan.888@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="YOUR-CREDLY-DP700-LINK"><img src="https://img.shields.io/badge/DP--700-Fabric%20Data%20Engineer-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="DP-700"/></a>
  <a href="YOUR-DATABRICKS-CREDENTIAL-LINK"><img src="https://img.shields.io/badge/Databricks-Data%20Engineer%20Associate-FF3621?style=for-the-badge&logo=databricks&logoColor=white" alt="Databricks Certified"/></a>
</p>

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
| [**Bank transactions lakehouse**](https://github.com/Bayasaa123/de-bayasaa-capstone) | Infrastructure as code plus an ELT pipeline for banking data, with an analytical data model | AWS · Terraform · Docker · dbt · Airflow |
| [**Kafka → Snowflake streaming**](https://github.com/Bayasaa123/kafka-snowflake-pipeline) | Event producers streaming into Kafka and landing in Snowflake | Kafka · Python · Snowflake |
| [**Netflix analytics**](https://github.com/Bayasaa123/netflix_project) | ONE-LINE SUMMARY OF WHAT IT DOES | TOOLS USED |

---

## 💼 At work

- Built an **Azure Synapse** platform that brings D365 and CSV sources into ADLS through Bronze/Silver/Gold layers, ending in Power BI-ready tables
- Built **dbt** staging and mart models with `unique`, `not_null` and reconciliation tests on Snowflake and Redshift
- Built **data quality and reconciliation checks** across source systems, warehouse and reports, cutting manual investigation

---

## 🛠️ Toolbox

| | |
|---|---|
| **Platforms** | Microsoft Fabric · Azure Synapse · Data Factory · ADLS · Databricks · Snowflake · AWS |
| **Build** | Python · SQL · PySpark · Spark SQL · dbt · Airflow · Kafka |
| **Quality** | dbt tests · pytest · reconciliation · monitoring |
| **Serve** | Power BI · semantic models · Databricks AI/BI |
| **Ship** | Git · GitHub Actions · Docker · Terraform · Linux |

---

<p align="center"><i>Turning raw data into trusted, meaningful insights.</i></p>
