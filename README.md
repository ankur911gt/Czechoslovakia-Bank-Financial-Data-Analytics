# 🏦 Czechoslovakia Bank — End-to-End Financial Data Analytics

> A production-grade data analytics pipeline analyzing **1M+ banking transactions** across **14 banks** over **5 years** (2017–2022), leveraging **AWS S3 → Snowflake → Power BI** for automated ingestion, transformation, and executive-level reporting. The dataset was sourced from the **Kaggle community**, covering 8 tables with rich financial and demographic data.

---

## 📌 Project Highlights

| Metric | Value |
|--------|-------|
| **Total Records** | ~1,000,000+ transactions |
| **Tables** | 8 relational tables |
| **Time Span** | 2017 – 2022 (5 Years) |
| **Banks Analyzed** | 14 (Air Bank, DBS, Fio, J&T, Raiffeisen, etc.) |
| **Pipeline** | AWS S3 → Snowpipe → Snowflake → Power BI |
| **Automation** | Stored Procedures + Snowflake Tasks |

---

## 🏗️ Architecture

```
┌─────────────┐     ┌──────────────┐     ┌──────────────────┐     ┌─────────────┐
│  CSV Files   │────▶│   AWS S3     │────▶│   Snowflake      │────▶│  Power BI   │
│  (Raw Data)  │     │  (Storage)   │     │  (Warehouse)     │     │ (Dashboard) │
└─────────────┘     └──────────────┘     └──────────────────┘     └─────────────┘
                          │                      │
                     IAM Policies          ┌─────┴──────┐
                     S3 Bucket Policy      │ Snowpipe   │  ← Auto-ingest from S3
                                           │ Stored     │  ← Automated KPI refresh
                                           │ Procedures │
                                           │ Tasks      │  ← Scheduled execution
                                           └────────────┘
```

---

## 📊 Database Schema (8 Tables)

```
DISTRICT ──┬──▶ ACCOUNT ──┬──▶ TRANSACTIONS (1M+ rows)
            │              ├──▶ ORDER_LIST
CLIENT ────┘              ├──▶ LOAN
    │                     │
    └──▶ DISPOSITION ──▶ CARD
```

| Table | Description | Key Fields |
|-------|-------------|------------|
| **District** | 77 districts with demographics | avg salary, crime rates, urban ratio |
| **Account** | Bank accounts with types | account type (Savings/NRI/Current) |
| **Transactions** | 1M+ records across 6 years | credit/debit, balance, bank, purpose |
| **Client** | Customer demographics | gender, age, district |
| **Loan** | Loan portfolio data | amount, duration, status |
| **Card** | Card issuance records | Silver/Gold/Diamond types |
| **Disposition** | Client-Account relationships | Owner/Authorized person |
| **Order** | Standing orders | bank transfers, amounts |

---

## 🔧 Technology Stack

| Layer | Technology |
|-------|-----------|
| **Cloud Storage** | AWS S3 with IAM Role-based access |
| **Data Warehouse** | Snowflake (Compute Warehouse) |
| **Data Ingestion** | Snowpipe (Event-driven auto-ingest) |
| **Automation** | Snowflake Stored Procedures + Tasks |
| **Visualization** | Power BI Desktop + Power BI Service |
| **Database Design** | MySQL Workbench (ERD) |
| **Query Language** | SQL |

---

## 🚀 Key Features

### 1. Continuous Data Loading Pipeline
- **AWS S3 Integration** — IAM role (`bankrole`) with scoped S3 permissions for secure data access
- **Snowpipe** — 8 auto-ingest pipes monitoring S3 subfolders, automatically loading new CSV files
- **Event-Driven** — S3 event notifications trigger SQS → Snowpipe for real-time ingestion

### 2. Data Transformation & KPI Engine
- **Demographic KPIs** — Male/Female ratio, average age, district-level profiling
- **Banking KPIs** — Total accounts, transaction counts, deposit/withdrawal percentages, average balance, TPA (Transactions Per Account)
- **Loan Analysis** — Portfolio breakdown by status (Running, Finished, In Debt, Not Paying)
- **Temporal Analysis** — Year-over-year and month-over-month bank performance trends

### 3. Automated Stored Procedures + Tasks
- `CREAT_OR_REPLACE_ACC_LATEST()` — Refreshes latest transaction balances per account/month
- `CREATE_OR_REPLACE_BANKINGKPI()` — Rebuilds KPI aggregation table
- **Snowflake Tasks** — Scheduled execution (1–2 min intervals) for near-real-time KPI updates

### 4. Power BI Dashboard
Interactive dashboard with 6 key visualizations:
- 📈 **Bank Performance Over the Years** — Multi-bank stacked bar chart (2017–2022)
- 📊 **Account Holder Distribution** — Growth trends by bank with line charts
- 🍩 **Card Type Distribution** — Silver (93%) / Gold (5%) / Diamond (2%) breakdown
- 🥧 **Account Type Split** — Savings (34%) / NRI (34%) / Current accounts
- 👥 **Gender Distribution** — Male (52%) vs Female (48%) account holders
- 💰 **Loan Amount by Status** — Running contracts dominate the portfolio

---

## 📁 Project Structure

```
📂 End-To-End-Data-Analytics-Project_Banking
├── 📂 Datasets_Raw/              # Original CSV data files
│   ├── account.csv, card.csv, client.csv, disp.csv
│   ├── district.csv, loan.csv, order.csv
│   └── trnx_16.csv ... trnx_21_NEW.csv    # Yearly transaction files
│
├── 📂 Datasets_Cleaned/          # Transformed & cleaned datasets
│
├── 📂 SQL_SCRIPT/
│   ├── SQL_SCRIPT (1).sql        # DDL — Table creation with foreign keys
│   ├── cont_data_load.sql        # Snowpipe setup & S3 integration
│   └── CZEC_BANK_DATA_TRANSFORMATION (1).sql  # Data cleaning & KPI queries
│
├── 📂 AUTOMATING_STORED_PROCEDURE_THROUGH_TASKS/
│   ├── automation_query.sql      # Stored procedures + Task scheduling
│   └── TASK_CREATION_SCRIPT.sql  # Task creation examples & CRON scheduling
│
├── 📂 Diagram/
│   ├── Banking_KPI_PBI.png       # Power BI Dashboard screenshot
│   ├── CZEC_BANK_MODELLING_PBI.png  # Data model relationships
│   ├── SNOWFLAKE_DATA_TABLES_UPLOAD.png
│   ├── SNOWFLAKE_PBI_CONNECTION.png
│   └── ER.pdf                    # Entity Relationship Diagram
│
├── DASHBOARD_PBI.pdf             # Exported dashboard report
├── Problem_statement.pdf         # Business requirements document
├── Data Munupulation_cleaning.docx.pdf  # Data cleaning documentation
├── Snowflake_continuous_data_loading.docx  # Snowflake pipeline guide
└── czec_bank_json_policies.txt   # AWS S3 IAM Policy (JSON)
```

---

## 📸 Screenshots

### Power BI Dashboard
![Banking KPI Dashboard](Diagram/Banking_KPI_PBI.png)

### Data Model (Power BI)
![Data Model](Diagram/CZEC_BANK_MODELLING_PBI.png)

### Snowflake Data Tables
![Snowflake Tables](Diagram/SNOWFLAKE_DATA_TABLES_UPLOAD.png)

### Published to Power BI Service
![PBI Service](Diagram/BANKING_KPI_PUBLISH_PBI_SERVICE.png)

---

## 📋 Business Questions Answered

1. **Demographic Profiling** — Client distribution by district, age, and gender with average salary correlation
2. **Bank Performance** — Year-over-year & month-wise performance trends across 14 banks
3. **Account Analysis** — Usage patterns across Savings, NRI, and Current accounts
4. **Card Profitability** — Silver/Gold/Diamond card distribution and usage analysis
5. **Expense Optimization** — Major expense categories and reduction opportunities
6. **Loan Portfolio** — Breakdown by status, purpose, and client segments
7. **Customer Satisfaction** — Service improvement recommendations based on transaction patterns
8. **New Product Opportunities** — Data-driven suggestions for new financial products

---

## 🛠️ Setup & Reproduction

### Prerequisites
- Snowflake Account (with `COMPUTE_WH` warehouse)
- AWS Account (S3 bucket: `czechbankdata`)
- Power BI Desktop
- MySQL Workbench (for ERD viewing)

### Steps
1. **Create S3 Bucket** — Upload raw CSVs to `s3://czechbankdata/` with subfolder structure
2. **Configure IAM** — Create role `bankrole` with the policy from `czec_bank_json_policies.txt`
3. **Run Schema DDL** — Execute `SQL_SCRIPT/SQL_SCRIPT (1).sql` in Snowflake
4. **Setup Snowpipe** — Execute `SQL_SCRIPT/cont_data_load.sql` to create pipes
5. **Data Transformation** — Run `SQL_SCRIPT/CZEC_BANK_DATA_TRANSFORMATION (1).sql`
6. **Automate** — Deploy stored procedures & tasks from `AUTOMATING_STORED_PROCEDURE_THROUGH_TASKS/`
7. **Connect Power BI** — Use Snowflake connector to load transformed tables
8. **Build Dashboard** — Create visualizations using the KPI tables

---

## 👤 Author

**Ankur Das**
- 🔗 GitHub: ankur911gt

---

## 📝 License

This project is open source and available for educational and portfolio purposes.
