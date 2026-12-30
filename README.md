# IKEA Gifting: Customer Analytics and RFM Segmentation

*An end-to-end data analytics project using SQL, Python, and Power BI*

**Author:** Adeeb Hussain

---

## Disclaimer

**IKEA Gifting** is a fictional company name created for this educational portfolio project. It is not affiliated with, endorsed by, or representative of the real IKEA corporation in any way. All financial figures, customer counts, and business metrics shown in this project are derived entirely from a public, anonymized transactional dataset and do not reflect any real company's actual performance. The IKEA visual branding used in the dashboard is for design and storytelling purposes only.

---

## Project Overview

This project simulates a real-world customer analytics engagement for a fictional UK-based gifting and home decor e-commerce brand, IKEA Gifting.

The objective was to transform raw transactional data into actionable customer insights through a structured analytics workflow involving business requirement definition, data cleaning, RFM analysis, customer segmentation, churn identification, and interactive dashboard development.


### My Thinking Process

Most portfolio projects begin with a dataset and work backward to identify possible business questions. I approached this differently. Before working with the data, I developed a **Business Requirements Document (BRD)** to define the business problem, analytical objectives, key questions, and expected deliverables. This helped establish a clear business context before beginning the technical work.

I also deliberately chose to work with the raw version of the dataset rather than a pre-cleaned alternative. This allowed me to address practical data quality challenges, including inconsistent date formats, invalid transaction records, duplicate entries, and missing customer identifiers.

---

## Business Problem

The business wants to identify its most valuable customers and reduce churn among customers who are at risk of leaving. Leadership currently has no structured view of customer value, so retention efforts are reactive instead of targeted.

### Business Questions Answered

- Who are the most valuable customers, and how much revenue do they contribute?
- Which customers have become inactive and may be at risk of churning?
- How does customer value and churn trends change across months, quarters, and years?
- How does customer value and churn differ geographically?
- What actions can the business take to improve retention across different customer segments?

---

## Dataset

**Source:** [Online Retail II Dataset — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

The dataset was donated by Daqing Chen. A real, anonymized transactional dataset from a UK based, non store online retailer selling all occasion gift ware, covering December 2009 to December 2011. 1,067,371 raw transaction rows across two sheets. Licensed under Creative Commons Attribution 4.0 International.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL Server (SSMS) | Data importing, cleaning, deduplication, validation, exploratory analysis, and SQL-based transformations |
| Python (Pandas) | Data manipulation, RFM calculation, customer scoring, segmentation, and churn flagging |
| VS Code | Python development environment |
| Power BI Desktop | Interactive dashboard development |
| DAX | Measures and business metrics |

---

## Project Workflow

**Step 1 — Business Requirements Document.** Defined the business problem, project scope, key business questions, analytical definitions, and success criteria before any data work began.

**Step 2 — SQL, Data Cleaning and Exploration.** Imported both raw sheets into SQL Server, corrected data types, resolved a mixed date format issue affecting over half the dataset, removed 32,907 exact duplicate rows, and validated row counts at every step against the published UCI total of 1,067,371 records.

**Step 3 — Python, RFM Segmentation.** Loaded the cleaned data into Pandas, calculated Recency, Frequency (distinct transaction dates), and Monetary value per customer, assigned scores from 1 to 5 across each dimension, and classified 5,881 customers into six RFM segments. Added a 90-day inactivity-based churn flag.

**Step 4 — Power BI, Dashboard Build.** Merged customer-level RFM metrics, scores, segments, and churn status back onto transaction-level data to create a single analysis-ready dataset, then developed a three-page interactive Power BI report.

## Dashboard Structure

**Page 1 — Home:** Introduces the project with its title, navigation to the two analytical report pages, and a glossary defining Recency, Frequency, Monetary, and Churn %.

**Page 2 — Business Overview:** Presents total customers, total revenue, customer churn %, and average customer value as headline KPIs. Includes a Revenue/Customer view toggle, customer and revenue breakdowns by segment, and monthly, quarterly, and yearly trend analysis. Interactive filters allow users to explore data by month, quarter, year, country, customer segment, and churn status.

**Page 3 — RFM Analysis:** Provides a segment performance summary showing customer count, revenue contribution, and average Recency, Frequency, and Monetary scores for each segment. Also includes average customer value by segment and customer churn trends over time.

## Key Findings

The analysis produced several important findings about customer value, purchasing behaviour, and retention.

1. **High revenue concentration:** Champions represent approximately 22% of the customer base but contribute close to 68% of total revenue, highlighting a strong concentration of revenue among high-value customers.

2. **Significant customer inactivity:** The overall customer churn rate is approximately 50.86%, based on the project's fixed 90-day inactivity threshold.

3. **Differences in customer value:** Average customer value varies considerably across segments, ranging from a few hundred among Lost customers to several thousand among Champions.

4. **Seasonal revenue patterns:** Revenue demonstrates seasonal spikes during the fourth quarter, consistent with purchasing patterns commonly associated with gifting and seasonal retail activity.

## Business Recommendations

1. **Protect Champions:** Introduce loyalty incentives, personalised gifting offers, and early access to new collections to retain high-value customers.

2. **Re-engage At Risk customers:** Implement targeted win-back campaigns using personalised offers and purchase-history-based communication to encourage repeat purchases.

3. **Improve customer retention:** Develop segment-specific engagement strategies for New, Loyal, and Needs Attention customers, with an emphasis on improving repeat purchasing behaviour.

---
## Code Snapshots

### Sample SQL — Handling Mixed Date Formats

The `COALESCE()` and `TRY_CONVERT()` functions were used to handle inconsistent invoice date formats while converting the values into a standard datetime format.

```sql
SELECT
    Invoice,
    StockCode,
    Description,
    Quantity,
    COALESCE(
        TRY_CONVERT(datetime2, InvoiceDate, 120),
        TRY_CONVERT(datetime2, InvoiceDate, 105)
    ) AS InvoiceDate,
    TRY_CONVERT(decimal(10,2), Price) AS Price,
    Customer_ID,
    Country
INTO dbo.RetailCombined
FROM dbo.[Year 2009-2010];
```

### Sample Python — RFM Scoring

Customer scores were calculated using quintile-based scoring with `pandas.qcut()`. Recency scoring was reversed so that more recently active customers received higher scores.

```python
rfm['R_Score'] = pd.qcut(rfm['Recency'], 5,labels=[5, 4, 3, 2, 1]).astype(int)
rfm['F_Score'] = pd.qcut(rfm['Frequency'].rank(method='first'), 5,labels=[1, 2, 3, 4, 5]).astype(int)
rfm['M_Score'] = pd.qcut(rfm['Monetary'], 5,labels=[1, 2, 3, 4, 5]).astype(int)
```
## How to Reproduce the Project

**Step 1 — Obtain the Dataset:** Download both original yearly transaction datasets from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii).

**Step 2 — SQL Data Preparation:** Import both datasets into SQL Server, follow the queries in the data quality report, clean and validate the data, and create the final cleaned transactional table.

**Step 3 — Python RFM Analysis:** Export the cleaned data to CSV, load it into the Python notebook, and execute the RFM calculations, scoring, customer segmentation, and churn flagging.

**Step 4 — Power BI Dashboard:** Connect Power BI to the generated analysis-ready dataset, refresh the report, and explore the three interactive dashboard pages.

---

## Conclusion

This project demonstrates an end-to-end approach to solving a customer analytics problem, beginning with business requirement definition and ending with an interactive business intelligence solution. By combining SQL-based data preparation, Python-driven RFM analysis, and Power BI visualisation, the project translates raw transactional records into structured customer insights. The resulting analysis provides a clearer understanding of customer value, purchasing behaviour, revenue concentration, and potential churn risk. It also demonstrates how customer segmentation can support more targeted retention and engagement strategies.

**The central objective was not simply to analyse a dataset, but to build an analytical solution around a defined business problem.**