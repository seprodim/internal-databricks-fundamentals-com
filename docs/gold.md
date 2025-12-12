# 🥇 Gold Layer - Business-Ready Data

**Objective:** Create business-ready aggregations and analytical views  
**Status:** ✅ Complete

---

## Overview

The Gold layer is the **business-ready layer** in the Medallion Architecture. Data from Silver is:
- **Aggregated** to business-level metrics
- **Analyzed** through comprehensive business questions
- **Optimized** for analytical queries
- **Organized** with proper partitioning strategies

This layer serves dashboards, reports, and business intelligence tools with pre-computed metrics.

---

## 📋 Workshop Content

The Gold layer workshop includes **9 parts** organized around **6 business questions**:

### Part 1: Monthly Trends Analysis
**Business Question:** "Show me air quality trends by month"
- Aggregate data by month and pollutant
- Calculate averages and create trend tables
- Partitioned by year and month for query performance

### Part 2: Borough Rankings
**Business Question:** "Which boroughs have the worst air quality?"
- Rank boroughs by pollutant levels
- Compare across different measurement types
- Identify geographic patterns

### Part 3: Pollutant-Specific Analysis (PM2.5)
**Business Question:** "What are PM2.5 levels specifically?"
- Focus on fine particulate matter (PM2.5)
- Track trends and thresholds
- Public health implications

### Part 4: Year-Over-Year Changes
**Business Question:** "How has air quality changed year to year?"
- Compare metrics across years
- Calculate percentage changes
- Identify improvement or degradation trends

### Part 5: Latest Readings
**Business Question:** "What are the most recent measurements?"
- Current state of air quality by location
- Most up-to-date values for dashboards
- Real-time monitoring support

### Part 6: Worst Events Identification
**Business Question:** "What were the worst air quality events?"
- Identify extreme pollution events
- Percentile ranking methodology (top 10%)
- Data categorization (pollutants, health outcomes, traffic)

**Note:** Performance optimization topics (OPTIMIZE, Z-Ordering, Liquid Clustering) are covered in the optional **Silver Advanced** module specifically for Data Engineers.

---

## 🎯 Learning Outcomes

By completing the Gold layer, you will:

- ✅ Design business-ready aggregations from Silver layer data
- ✅ Answer specific business questions with targeted analytics
- ✅ Implement proper partitioning strategies for analytical queries
- ✅ Work with temporal analysis (monthly trends, year-over-year changes)
- ✅ Apply ranking and categorization methodologies
- ✅ Create tables optimized for dashboard consumption
- ✅ Understand how to identify and analyze extreme events

**For Data Engineers:** Complete the optional **Silver Advanced - Performance Optimization** module to learn table optimization techniques.

---

## � Getting Started

### Prerequisites
- Completed [Bronze Layer](./bronze.md) and [Silver Layer](./silver.md)
- Active Databricks workspace access
- Silver tables in your Unity Catalog schema

### Open the Notebook
1. Navigate to your Databricks workspace
2. Open `databricks_factory_gold.ipynb` from the repository
3. Follow the instructions in each part
4. Run cells sequentially to build Gold layer tables

### What You'll Build
You'll create multiple Gold layer tables, including:
- `gold_monthly_trends` - Monthly aggregations by pollutant
- `gold_borough_rankings` - Borough-level comparisons
- `gold_pm25_analysis` - PM2.5-specific metrics
- `gold_yoy_changes` - Year-over-year trend analysis
- `gold_latest_readings` - Most recent measurements
- `gold_worst_events` - Extreme pollution event identification

---

## 💡 Key Concepts

### Business-Driven Design
Each Gold table answers a specific business question. This approach ensures:
- Tables serve clear analytical purposes
- Queries are optimized for common use cases
- Dashboards can directly consume pre-computed metrics

### Aggregation Patterns
The workshop demonstrates various aggregation techniques:
- **Temporal aggregations** (monthly, yearly)
- **Spatial aggregations** (by borough, location)
- **Categorical aggregations** (by pollutant type)
- **Statistical aggregations** (percentiles, rankings)

### Data Categorization
Learn how to organize metrics into meaningful categories:
- **Pollutants** (PM2.5, NO2, O3, etc.)
- **Health Outcomes** (asthma, cardiovascular indicators)
- **Traffic Metrics** (density, street metrics)

This categorization helps users understand data relationships and build focused analyses.

---

## 🔍 Advanced Topics

### Partitioning Strategy
Gold tables use strategic partitioning for query performance:
```sql
PARTITIONED BY (year, month)
```
This allows efficient filtering on time ranges, which is common in analytical queries.

### Percentile Analysis
The workshop includes methodology for identifying extreme events:
- Calculate percentile thresholds (e.g., 90th percentile)
- Filter data above thresholds
- Categorize and rank results

### Dynamic Filtering
Learn to avoid hardcoded lists by using dynamic data-driven filtering, making queries maintainable and adaptable to new data.

---

## 📖 Related Resources

- **[Setup Guide](./setup.md)** - Initial workspace configuration
- **[Bronze Layer](./bronze.md)** - Data ingestion fundamentals
- **[Silver Layer](./silver.md)** - Data quality and cleaning
- **[Main README](../README.md)** - Full workshop overview

**For Data Engineers:**
- **Silver Advanced Module** (optional) - OPTIMIZE, Z-Ordering, Liquid Clustering, partition strategies

---

## 💬 Discussion Topics

After completing the Gold layer, consider:

1. **Design Decisions**
   - When should you pre-aggregate vs. query on-demand?
   - How granular should Gold tables be?
   - What's the tradeoff between table count and query complexity?

2. **Business Questions**
   - What other business questions could this data answer?
   - How would you design tables for those questions?
   - What additional aggregations would be useful?

3. **Performance Considerations**
   - How does partitioning affect query performance?
   - When should you create separate tables vs. filter one table?
   - How do you balance storage costs with query speed?

4. **Maintenance & Evolution**
   - How would you handle schema changes in Gold layer?
   - What happens when business requirements change?
   - How do you version control analytical logic?

---

## � Support

For questions or issues:
- Create GitHub issues for technical problems
- Use team channels for discussions and collaboration
- Schedule office hours for one-on-one help

---
- Follow team channels for announcements

---

**Go back to:** [← Setup](./setup.md) | [← Bronze Layer](./bronze.md) | [← Silver Layer](./silver.md)

**Return to main:** [📖 Main README](../README.md)
