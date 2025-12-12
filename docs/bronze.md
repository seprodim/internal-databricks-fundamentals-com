# 🥉 Bronze Layer - Data Ingestion

**Objective:** Learn 4 different data ingestion methods and understand trade-offs  
**File:** `databricks_factory_bronze.sql`

---

## Overview

The Bronze layer is the **raw data ingestion layer** in the Medallion Architecture. Data is loaded "as-is" from source systems with minimal transformation—just enough to land it in Delta Lake format.

In this exercise, you'll learn **4 different methods** to ingest the same dataset, comparing their strengths and weaknesses.

**📍 Data Source:** `/Volumes/factory/ext/external/nyc_air_quality.json`  
⚠️ **Important:** This dataset contains **intentional data quality issues** (typos, whitespace, missing values, inconsistent formats) that you'll address in the Silver layer.

---

## 📋 Tasks & Deliverables

### Method 1: SQL COPY INTO (Batch)

**Deliverable:** `bronze_air_quality_json_sql` table created via SQL COPY INTO

**Learning:**
- Simplest approach for ad-hoc loads
- SQL-native, no code required
- Good for one-time or scheduled batch loads
- Requires manual reruns (not incremental)

**Key Concepts:**
- SQL COPY INTO syntax
- File format specification (JSON)
- Target table creation

**Sample Code:**
```sql
COPY INTO firstname_lastname.bronze_air_quality_json_sql
FROM 'abfss://path/to/data/*.json'
FILEFORMAT = JSON;
```

---

### Method 2: PySpark with select/alias

**Deliverable:** `bronze_air_quality_json_pyspark` table using explicit column selection

**Learning:**
- Programmatic control over ingestion
- Column renaming during load
- Apply transformations at ingestion time
- Better for complex logic

**Key Concepts:**
- PySpark DataFrame API
- `.select()` method
- `.alias()` for renaming
- `.write.saveAsTable()`

**Sample Code:**
```python
df = spark.read.json("abfss://path/to/data/*.json")
df_renamed = df.select(
    col("original_name").alias("new_name"),
    col("another_column")
)
df_renamed.write.saveAsTable("firstname_lastname.bronze_air_quality_json_pyspark")
```

---

### Method 3: PySpark with withColumnRenamed

**Deliverable:** `bronze_air_quality_json_pyspark_renamed` table with renamed columns

**Learning:**
- Alternative PySpark pattern for same outcome
- Method chaining approach
- Multiple rename strategies (single vs batch)

**Key Concepts:**
- `.withColumnRenamed()` method
- Chaining multiple renames
- When to use select vs withColumnRenamed

**Sample Code:**
```python
df = spark.read.json("abfss://path/to/data/*.json")
df_renamed = (df
    .withColumnRenamed("old_name1", "new_name1")
    .withColumnRenamed("old_name2", "new_name2")
)
df_renamed.write.saveAsTable("firstname_lastname.bronze_air_quality_json_pyspark_renamed")
```

---

### Method 4: Auto Loader (Streaming)

**Deliverable:** `bronze_air_quality_json_autoloader` table with streaming ingestion

**Learning:**
- Production-grade incremental processing
- Automatic schema inference and evolution
- Checkpoint management for fault tolerance
- Ideal for continuous ingestion

**Key Concepts:**
- `cloudFiles` format for streaming
- `.readStream()` vs `.read()`
- Checkpoint locations for state management
- `mergeSchema` option for schema evolution
- Trigger modes: `availableNow` vs continuous

**Sample Code:**
```python
df = (spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", "dbfs:/checkpoints/schema")
    .load("abfss://path/to/data/")
)

(df.writeStream
    .option("checkpointLocation", "dbfs:/checkpoints/bronze")
    .option("mergeSchema", "true")
    .trigger(availableNow=True)
    .toTable("firstname_lastname.bronze_air_quality_json_autoloader")
)
```

---

### Metadata Tracking

**Deliverable:** All tables include `ingestion_time` column

**Learning:**
- Track when data arrived for debugging and lineage
- Use `current_timestamp()` for automatic timestamping
- Critical for troubleshooting and auditing

**Implementation:**
```sql
-- SQL approach
SELECT *, current_timestamp() AS ingestion_time
FROM source_data;

-- PySpark approach
df.withColumn("ingestion_time", current_timestamp())
```

---

### Schema Comparison

**Deliverable:** Compare schemas across 4 methods, understand differences

**Learning:**
- Schema inference behavior differences
- Explicit vs implicit schemas
- Impact of column renaming on downstream queries

**Exercise:**
```sql
-- Compare table schemas
DESCRIBE EXTENDED firstname_lastname.bronze_air_quality_json_sql;
DESCRIBE EXTENDED firstname_lastname.bronze_air_quality_json_pyspark;
DESCRIBE EXTENDED firstname_lastname.bronze_air_quality_json_pyspark_renamed;
DESCRIBE EXTENDED firstname_lastname.bronze_air_quality_json_autoloader;
```

---

## 🎓 Key Learning Outcomes

By completing the Bronze layer, you will:

- ✅ Understand **batch vs streaming ingestion**
- ✅ Know **when to use SQL vs PySpark**
- ✅ Recognize **trade-offs** (simplicity vs flexibility vs automation)
- ✅ Learn **Auto Loader** for production pipelines
- ✅ Implement **metadata tracking** for lineage
- ✅ Compare **schema inference** across methods

---

## 🧭 Decision Matrix: Which Method to Use?

| Scenario | Recommended Method | Why? |
|----------|-------------------|------|
| One-time historical load | SQL COPY INTO | Simplest, no code needed |
| Ad-hoc data exploration | SQL COPY INTO | Quick and easy |
| Complex transformations during load | PySpark select/alias | Full programmatic control |
| Column renaming only | PySpark withColumnRenamed | Clean, readable code |
| Production incremental pipeline | Auto Loader | Fault-tolerant, automatic |
| Schema changes expected | Auto Loader | Schema evolution support |
| New files arriving continuously | Auto Loader | Streaming ingestion |

---

## 📝 Getting Started

1. **Open Bronze Notebook**
   ```
   File: databricks_factory_bronze.sql
   ```

2. **Set Your Schema Context**
   - Find the `USE SCHEMA [firstname_lastname];` cell at the top
   - Replace `[firstname_lastname]` with your actual schema name
   - Example: `USE SCHEMA tamas_juhasz;`

3. **Run Each Method Sequentially**
   - Execute Method 1 (SQL COPY INTO)
   - Verify table creation: `SHOW TABLES;`
   - Execute Method 2 (PySpark select/alias)
   - Execute Method 3 (PySpark withColumnRenamed)
   - Execute Method 4 (Auto Loader)

4. **Compare Results**
   - Query each table to see data
   - Compare schemas using `DESCRIBE EXTENDED`
   - Note differences in column names, data types, metadata

5. **Document Your Learnings**
   - Which method felt most intuitive?
   - Which would you use for production?
   - What questions do you have about each approach?

---

## 🎯 Next Steps

Once you've completed all 4 ingestion methods, proceed to:
- [Silver Layer →](./silver.md) - Clean and validate your data

---

## 🆘 Troubleshooting

### Common Issues

**"Schema not found"**
- Ensure you ran setup notebook first
- Verify schema name matches exactly (case-sensitive)
- Check: `SHOW SCHEMAS LIKE 'your_firstname_lastname';`

**"Path does not exist"**
- Verify ADLS path in notebook is correct
- Check permissions to storage account
- Contact Tamas Marczin or Simon Nagy

**Auto Loader checkpoint errors**
- Ensure checkpoint path includes your personal namespace
- Delete checkpoint if schema changed: `dbutils.fs.rm("dbfs:/checkpoints/...", True)`
- Use unique checkpoint locations for each table

**PySpark syntax errors**
- Check parentheses and commas in method chaining
- Verify imports: `from pyspark.sql.functions import col, current_timestamp`
- Switch cell type to Python if in SQL notebook

---

## 💡 Pro Tips

- **Start with SQL COPY INTO** to understand the data first
- **Use Auto Loader in production** for reliability and performance
- **Keep checkpoint locations organized** by table name
- **Always include ingestion_time** for debugging
- **Document your choices** - future you will thank you

---

**Ready to clean your data?** → [Silver Layer Guide](./silver.md) 🚀
