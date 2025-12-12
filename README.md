# Databricks Fundamentals Workshop

This is a stepping stone towards the Capstone project, but not a prerequisite. If you posit the view that your skills surpass the level of this course, you can jump straight to Capstone. Both projects are designed as a **collaborative learning experience** that evolves continuously. Each contribution enhances the learning journey for future participants.

*Your expertise and feedback help make this training program top-notch.*

---

## Overview

 - This repository contains a hands-on learning experience for data professionals who want to learn the ropes of **building a Lakehouse** on **Azure Databricks**.

## 🎯 Project Goals

- Build expertise in Azure Databricks Lakehouse architecture
- Get experience in using Apache Spark (PySpark) as a data professional, conceptually and in practice as well. 
- Get introduced to data governance with Unity Catalog

## 📚 Workshop Structure

The workshop follows the **Medallion Architecture** pattern with three progressive layers:

### 0️⃣ Setup - Personal Workspace

 **File:** `databricks_factory_setup.ipynb`

**What you'll do:**
- Connect GitHub to Databricks with Personal Access Token (PAT)
- Create personal Unity Catalog schema (`firstname_lastname`)
- Verify permissions and data source access
- Set up your isolated learning environment

**📖 [Detailed Setup Guide →](./docs/setup.md)**

---

### 🥉 Bronze Layer - Data Ingestion
**File:** `databricks_factory_bronze.ipynb`

**What you'll learn:**
- 4 different ingestion methods (SQL COPY INTO, PySpark select/alias, withColumnRenamed, Auto Loader)
- Batch vs streaming patterns
- When to use SQL vs PySpark
- Checkpoint management and schema inference
- Metadata tracking with `ingestion_time`

**📖 [Detailed Bronze Guide →](./docs/bronze.md)**

---

### 🥈 Silver Layer - Data Quality & Architecture
**File:** `databricks_factory_silver.ipynb`

**What you'll learn:**
- Identify 5 intentional data quality issues (typos, whitespace, missing values, date formats, wrong types)
- Apply SQL cleaning transformations (CASE, TRIM, COALESCE, CAST)
- Compare separate tables vs partitioned table approaches
- Make architectural decisions with 8 real-world scenarios
- Develop critical thinking about trade-offs

**📖 [Detailed Silver Guide →](./docs/silver.md)**

---

### 🥇 Gold Layer - Business-Ready Data
**File:** `databricks_factory_gold.ipynb`

**What you'll learn:**
- Create aggregated, business-ready tables optimized for analytics
- Build 6 comprehensive business questions into data models
- Calculate year-over-year changes and trend analysis
- Implement percentile ranking methodology for worst events
- Categorize data (pollutants, health outcomes, traffic metrics)
- Design pre-computed aggregations for dashboard consumption
- Apply partitioning strategies for analytical performance

**📖 [Detailed Gold Guide →](./docs/gold.md)**

---

## 📂 Repository Structure

```
.
├── docs/
│   ├── setup.md                              # GitHub connection & Unity Catalog setup
│   ├── bronze.md                             # Bronze layer detailed guide
│   ├── silver.md                             # Silver layer detailed guide
│   └── gold.md                               # Gold layer detailed guide
├── src/
│   ├── databricks_factory_setup.ipynb        # Setup notebook
│   ├── databricks_factory_bronze.ipynb       # Bronze ingestion methods
│   ├── databricks_factory_silver.ipynb       # Silver data quality & architecture
│   └── databricks_factory_gold.ipynb         # Gold business-ready data
└── README.md                                 # This file
```

---

## 📚 Learning Philosophy

This course is **not a pass/fail exam**; it’s a self-improving, continuous learning process.

Collaboration is key: share your experiences, best practices, and even the challenges you face with others.

Suggestions for improving the course are encouraged and appreciated!


## 📚 Additional Resources

### Detailed Guides
- **[Setup Guide](./docs/setup.md)** - GitHub connection, Unity Catalog, permissions
- **[Bronze Layer](./docs/bronze.md)** - 4 ingestion methods with examples
- **[Silver Layer](./docs/silver.md)** - Data quality, cleaning, architectural decisions
- **[Gold Layer](./docs/gold.md)** - Business-ready data (coming soon)

### Databricks Documentation
- [Databricks Unity Catalog](https://docs.databricks.com/data-governance/unity-catalog/)
- [Auto Loader](https://docs.databricks.com/ingestion/auto-loader/)
- [Delta Lake Guide](https://docs.databricks.com/delta/)
- [SQL Language Reference](https://docs.databricks.com/sql/language-manual/)

---

## 🚀 Required Access Permissions

**Important**: New learners must request access permissions from **Tamas Marczin** or **Simon Nagy**.

### Pre-configured Resources
- **Shared Catalog**: `factory` (pre-created)
- **Personal Schemas**: Create using `firstname_lastname` convention
- **Workspace**: `INT-MUL-DEV-DBXFactory`
- **Storage**: ADLS with NYC Air Quality data pre-loaded

### Required Permissions
- Unity Catalog: `USE CATALOG` on `factory`
- Table Operations: `CREATE`, `SELECT`, `MODIFY` on personal schemas


**📖 [Full Setup Instructions →](./docs/setup.md#-required-access-permissions)**

---

## 📚 External Learning Resources

### 🎓 Official Databricks Materials

#### Partner Academy
- **[Partner Academy DE Learning Plan](https://partner-academy.databricks.com/)** - Official learning materials, preparation for Data Engineer Associate exam
- **[Partner Labs](https://partner-academy.databricks.com/pages/47/partner-labs)** - Hands-on exercises and labs

#### Databricks Resources
- **[Solutions Accelerators](https://www.databricks.com/solutions/accelerators)** - Production-ready reference architectures and implementations
- **[The Delta Lake Series](https://drive.google.com/file/d/1rKaqWJ9wngW6s9edeI_D31PRfNrjfcyF/view)** - Official learning materials about Delta Lake (Google Drive)
- **[Data+AI Summit 2024 Recap](https://drive.google.com/file/d/1rKaqWJ9wngW6s9edeI_D31PRfNrjfcyF/view)** - Latest announcements and best practices

### 📝 Certification Preparation

#### Exam Resources
- **[DP Team - Exam & Learning Tracker](https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID)** - Curated learning materials for multiple Databricks certifications
- **[ExamPrepper](https://examprepper.com/)** - Practice questions for:
  - Certified Associate Developer for Apache Spark
  - Certified Data Analyst Associate
  - Certified Data Engineer Associate
  - Certified Data Engineer Professional
  - Certified Generative AI Engineer Associate
  - Certified Machine Learning Professional

#### Interview Preparation
- **[Databricks Interview Guide](https://docs.google.com/document/d/YOUR_DOC_ID)** - DPP vetting preparation (requires minimum Associate certification)

### 🗂️ Internal Knowledge Base

#### Hiflylabs Resources IN PROGRESS
- **[Databricks Factory Path](https://github.com/Hiflylabs/internal-databricks-factory-path.git)** - This repository contains comprehensive learning materials and resources for Databricks and Apache Spark development.

- **Google Drive**: `Megosztott meghajtók/common/Knowledge/Tudastar_(szakmai)/Databricks/`
  - Contains both practical and theory-focused PDFs
  - **Official subfolder**: Official learning materials from Databricks
  - **Delta Lake Series**: Deep-dive materials on Delta Lake

- **Team DP Resources**: `Megosztott meghajtók/team-DP/`
  - **DBX Kerekasztal**: Team knowledge sharing sessions
  - **Exam Materials**: `Vizsga/InfosAndMaterials/Databricks/`
    - Lakehouse Fundamentals
    - Data Engineer Associate
    - Data Engineer Professional

### 🌐 Community & Open Source

- **[Apache Spark Documentation](https://spark.apache.org/docs/latest/)** - Official Spark 4.0.1+ documentation
- **[AI Data Scientist Roadmap](https://roadmap.sh/ai-data-scientist)** - Comprehensive learning path reference
- **[Latest Team Learning Materials](https://drive.google.com/drive/folders/1TTnHDjY9CWLyrek_nDrqetasquT8P8xM)** - Current team study resources

### 📊 Learning Levels Guide

- **Fundamentals**: Lakehouse basics, Unity Catalog, basic SQL/PySpark
- **Associate**: Production data pipelines, Delta Lake optimization, data quality
- **Professional**: Advanced architectures, performance tuning, complex transformations
- **DPP Vetting**: Professional-level + interview preparation (requires Associate cert minimum)

---

## 🎯 Expected Outcome

By the end of this workshop, you will:
- Understand the **medallion architecture** (Bronze, Silver, Gold)
- Be able to **ingest raw data into Delta tables** using multiple methods
- Apply **data quality checks and cleaning transformations**
- Make **informed architectural decisions** about data organization
- Gain hands-on experience with **PySpark, Delta Lake, and Unity Catalog**
- Develop **critical thinking** about data engineering trade-offs

---

## 📞 Support

For questions or issues:
- Create GitHub issues for technical problems
- Use team channels for discussions and collaboration
- Schedule office hours for one-on-one help

---
