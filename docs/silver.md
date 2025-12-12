# 🥈 Silver Layer - Data Quality & Architecture

**Objective:** Inspect data quality issues, apply cleaning transformations, make architectural decisions  
**File:** `databricks_factory_silver.ipynb`

---

## Overview

The Silver layer is the **cleaned and validated layer** in the Medallion Architecture. Data from Bronze is:
- **Inspected** for quality issues
- **Cleaned** with transformations
- **Validated** against business rules
- **Organized** for downstream consumption

This exercise teaches you to handle real-world data quality challenges and make architectural decisions about data organization.

⚠️ **Teaching Dataset:** The NYC Air Quality data (`/Volumes/factory/ext/external/nyc_air_quality.json`) contains **5 intentional data quality issues** designed to simulate real-world scenarios. Your task is to identify and fix each one.

---

## 📋 Tasks & Deliverables

### Part 1: Data Quality Inspection (5 Issues)

**Deliverable:** Identify and document all 5 intentional data quality issues

**Issues to Find:**

1. **Typos in `Measure_Info` column**
   - Problem: "pppb" instead of "ppb"
   - Impact: Incorrect unit interpretations

2. **Leading/trailing whitespace in `Geo_Place_Name`**
   - Problem: `" Manhattan "` vs `"Manhattan"`
   - Impact: Duplicate values in grouping/joins

3. **Missing/empty `Data_Value` records**
   - Problem: NULL or empty string values
   - Impact: Invalid calculations, chart errors

4. **Inconsistent date formats**
   - Problem: Mix of `MM/DD/YYYY` and `YYYY-MM-DD`
   - Impact: Parsing failures, wrong chronological order

5. **Wrong data types**
   - Problem: Numeric values stored as strings
   - Impact: Cannot perform calculations, aggregations fail

**Method:** Use PySpark and SQL to inspect, count, and display problematic records

**Sample Inspection Queries:**
```sql
-- Find typos
SELECT DISTINCT Measure_Info 
FROM bronze_table 
WHERE Measure_Info LIKE '%pppb%';

-- Find whitespace issues
SELECT Geo_Place_Name, length(Geo_Place_Name) 
FROM bronze_table 
WHERE Geo_Place_Name != trim(Geo_Place_Name);

-- Count missing values
SELECT COUNT(*) 
FROM bronze_table 
WHERE Data_Value IS NULL OR Data_Value = '';
```

---

### Part 2: Failed Schema Demonstration

**Deliverable:** Create `silver_air_quality_strict_attempt` showing TRY_CAST failures

**Learning:**
- See how improper casting silently creates NULLs (data loss)
- Understand why data cleaning BEFORE type conversion matters

**Key Concept:** 
Using `TRY_CAST` without cleaning first → Silent data loss → Misleading results

**Sample Code:**
```sql
CREATE OR REPLACE TABLE firstname_lastname.silver_air_quality_strict_attempt AS
SELECT
    Geo_Place_Name,
    Measure_Info,
    TRY_CAST(Data_Value AS DOUBLE) AS data_value_numeric,  -- May return NULL!
    TRY_CAST(Start_Date AS DATE) AS start_date_parsed       -- May fail!
FROM firstname_lastname.bronze_air_quality_json_sql;

-- Check how many NULLs were created
SELECT 
    COUNT(*) AS total_rows,
    COUNT(data_value_numeric) AS non_null_values,
    COUNT(*) - COUNT(data_value_numeric) AS null_count
FROM firstname_lastname.silver_air_quality_strict_attempt;
```

---

### Part 3: Proper Data Cleaning (SQL)

**Deliverable:** `silver_air_quality_cleaned` table with all 5 issues fixed

**Transformations Applied:**

1. **Fix Typos** - `CASE WHEN` statements
   ```sql
   CASE 
       WHEN Measure_Info = 'pppb' THEN 'ppb'
       ELSE Measure_Info
   END AS measure_info_clean
   ```

2. **Remove Whitespace** - `TRIM()` function
   ```sql
   TRIM(Geo_Place_Name) AS geo_place_name_clean
   ```

3. **Filter Invalid Records** - `WHERE` clause
   ```sql
   WHERE Data_Value IS NOT NULL AND Data_Value != ''
   ```

4. **Handle Multiple Date Formats** - `COALESCE()` with multiple attempts
   ```sql
   COALESCE(
       TRY_CAST(Start_Date AS DATE),  -- Try YYYY-MM-DD first
       TO_DATE(Start_Date, 'MM/dd/yyyy')  -- Fallback to MM/DD/YYYY
   ) AS start_date_clean
   ```

5. **Convert Data Types** - `CAST()` after cleaning
   ```sql
   CAST(Data_Value AS DOUBLE) AS data_value_numeric
   ```

**Learning:** Declarative SQL transformations, leading comma style

---

### Part 4: Borough Mapping

**Deliverable:** Temp view `silver_with_borough` joining neighborhoods to boroughs

**Method:** Inline VALUES for lookup mapping

**Key Concept:** SQL pattern for reference data without separate tables

**Sample Code:**
```sql
CREATE OR REPLACE TEMP VIEW silver_with_borough AS
SELECT 
    s.*,
    b.borough
FROM firstname_lastname.silver_air_quality_cleaned s
LEFT JOIN (
    VALUES
        ('Manhattan', 'Manhattan'),
        ('Bronx', 'Bronx'),
        ('Brooklyn', 'Brooklyn'),
        ('Queens', 'Queens'),
        ('Staten Island', 'Staten Island'),
        -- Add more neighborhood mappings
        ('Harlem', 'Manhattan'),
        ('Williamsburg', 'Brooklyn')
) AS b(neighborhood, borough)
ON TRIM(LOWER(s.geo_place_name_clean)) = TRIM(LOWER(b.neighborhood));
```

---

### Part 5: Approach A - Separate Tables

**Deliverable:** 5 separate tables (one per borough)

**Tables Created:**
- `silver_air_quality_manhattan`
- `silver_air_quality_bronx`
- `silver_air_quality_brooklyn`
- `silver_air_quality_queens`
- `silver_air_quality_staten_island`

**Learning:** Traditional table-per-entity approach

**Sample Code:**
```sql
CREATE OR REPLACE TABLE firstname_lastname.silver_air_quality_manhattan AS
SELECT * FROM silver_with_borough WHERE borough = 'Manhattan';

CREATE OR REPLACE TABLE firstname_lastname.silver_air_quality_bronx AS
SELECT * FROM silver_with_borough WHERE borough = 'Bronx';

-- Repeat for other boroughs...
```

**Characteristics:**
- ✅ Simple queries per borough
- ✅ Clear security boundaries
- ❌ Schema changes require updating all tables
- ❌ Cross-borough queries require UNION
- ❌ More tables to manage

---

### Part 6: Approach B - Partitioned Table

**Deliverable:** Single partitioned table `silver_air_quality_by_borough`

**Partitioning:** `PARTITIONED BY (borough)`

**Learning:** Modern Delta Lake partitioning, partition pruning

**Sample Code:**
```sql
CREATE OR REPLACE TABLE firstname_lastname.silver_air_quality_by_borough
PARTITIONED BY (borough)
AS
SELECT * FROM silver_with_borough;
```

**Characteristics:**
- ✅ Single table to manage
- ✅ Cross-borough queries are simple
- ✅ Schema changes update all data
- ✅ Automatic partition pruning (performance)
- ❌ More complex security (row-level)
- ❌ Can't have different retention per borough easily

---

### Part 7: Critical Thinking Exercise

**Deliverable:** Written answers for 8 real-world scenarios

**Objective:** Develop architectural decision-making skills

**Scenarios:**

1. **Single-entity daily queries**
   - *Context:* Manhattan dashboard refreshes hourly, never queries other boroughs
   - *Question:* Separate tables or partitioned table?

2. **Cross-entity comparison reports**
   - *Context:* Monthly report compares air quality trends across all boroughs
   - *Question:* Which approach makes this easier?

3. **Schema evolution**
   - *Context:* Need to add `air_quality_index` column to all borough data
   - *Question:* Which approach is simpler to update?

4. **Access control**
   - *Context:* Brooklyn analyst should only see Brooklyn data, nothing else
   - *Question:* Which approach provides better security isolation?

5. **Dynamic categories**
   - *Context:* NYC adds a new borough (hypothetically) or reclassifies neighborhoods
   - *Question:* How easy is it to add new entities?

6. **Backfilling historical data**
   - *Context:* Need to reload 5 years of data for Queens only
   - *Question:* Which approach is more efficient?

7. **Different retention policies**
   - *Context:* Keep Manhattan data for 7 years, other boroughs for 3 years
   - *Question:* Which approach supports this requirement?

8. **Performance monitoring**
   - *Context:* Need to track query performance and optimize slow queries
   - *Question:* Which approach is easier to monitor and tune?

**Learning:** There's no single "right answer" - architectural decisions depend on requirements, trade-offs, and context.

**Outcome:** Discuss with mentor (no solutions provided in notebook)

---

## 🎓 Key Learning Outcomes

By completing the Silver layer, you will:

- ✅ Identify and fix realistic data quality issues
- ✅ Understand dangers of improper type conversion
- ✅ Apply SQL cleaning transformations
- ✅ Compare architectural approaches (separate tables vs partitioning)
- ✅ Develop critical thinking about trade-offs
- ✅ Learn to articulate technical decisions

---

## 📝 Getting Started

1. **Open Silver Notebook**
   ```
   File: databricks_factory_silver.ipynb
   ```

2. **Set Your Schema Context**
   - Find cell 2: `USE SCHEMA [firstname_lastname];`
   - Replace `[firstname_lastname]` with your actual schema name
   - Example: `USE SCHEMA tamas_juhasz;`

3. **Work Through Data Quality Inspection**
   - Run inspection queries to find all 5 issues
   - Document each issue you find
   - Take screenshots or notes for discussion

4. **Implement Cleaning Transformations**
   - Create the failed schema demonstration first (see the problem!)
   - Then create properly cleaned table
   - Compare before/after results

5. **Implement Both Approaches**
   - Create 5 separate borough tables (Approach A)
   - Create single partitioned table (Approach B)
   - Query both to see differences

6. **Complete Critical Thinking Exercise**
   - Read each scenario carefully
   - Write down your reasoning (not just answers!)
   - Prepare to discuss with mentor

---

## 🎯 Next Steps

Once you've completed the Silver layer and discussed the exercise:
- [Gold Layer →](./gold.md) - Create business-ready aggregations *(Coming Soon)*

---

## 🆘 Troubleshooting

### Common Issues

**"Table not found" errors**
- Ensure Bronze tables exist first
- Check schema context: `USE SCHEMA firstname_lastname;`
- Verify table names match exactly

**TRY_CAST returning unexpected NULLs**
- This is expected! That's the point of the demonstration
- Compare with properly cleaned version

**Borough mapping missing values**
- Not all neighborhoods may have borough mappings
- This is intentional - teaches LEFT JOIN behavior
- Check for NULLs: `SELECT * FROM silver_with_borough WHERE borough IS NULL;`

**Partition not pruning queries**
- Ensure WHERE clause uses partition column (`borough`)
- Check query plan: `EXPLAIN SELECT * FROM table WHERE borough = 'Manhattan';`
- Look for "PartitionFilters" in plan

---

## 💡 Pro Tips

- **Always inspect data first** before transforming
- **Show failures before fixes** to understand why cleaning matters
- **Document your reasoning** in the critical thinking exercise
- **Discuss with peers** - different perspectives reveal trade-offs
- **There's no "right answer"** - it depends on requirements!
- **"It depends" is professional** when backed by reasoning

---

## 📚 Additional Resources

### For Students
- Work through scenarios independently first
- Prepare questions for mentor discussion
- Think about analogous situations in your projects

### For Mentors
- See `INSTRUCTOR_GUIDE_Silver_Exercise.md` for detailed solutions
- Assessment rubric values reasoning over "correct" answers
- 3 facilitation formats available (scenario-by-scenario, debate, small groups)

---

**Need solutions or facilitation guidance?** → See `INSTRUCTOR_GUIDE_Silver_Exercise.md` (mentors only) 📖

**Ready for business-ready data?** → [Gold Layer Guide](./gold.md) *(Coming Soon)* 🚀
