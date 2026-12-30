# Data Quality Report -- Retail Dataset

## 1. Data Import Validation

### Query 1: Check Row Counts After Import

``` sql
SELECT COUNT(*) AS ROWS_2009_2010 
FROM dbo.[Year 2009-2010];

SELECT COUNT(*) AS ROWS_2010_2011 
FROM dbo.[Year 2010-2011];
```

**Results:**

  Dataset           Total Rows
  ------------ ---------------
  2009--2010           541,910
  2010--2011           525,461
  **Total**      **1,067,371**

**Summary:**

Both datasets were successfully imported into SQL Server, containing a
combined total of 1,067,371 records.

------------------------------------------------------------------------

## 2. Data Type Conversion and Validation

### Query 2: Combine Both Years and Convert Data Types

``` sql
SELECT 
    Invoice, StockCode, Description, Quantity,
    COALESCE(
        TRY_CONVERT(datetime2,InvoiceDate,120),
        TRY_CONVERT(datetime2,InvoiceDate,105)
    ) AS InvoiceDate,
    TRY_CONVERT(decimal(10,2),Price) AS Price,
    Customer_ID,Country,'2009-2010' AS SourceSheet
INTO dbo.RetailCombined
FROM dbo.[Year 2009-2010]

UNION ALL

SELECT 
    Invoice, StockCode, Description, Quantity,
    COALESCE(
        TRY_CONVERT(datetime2,InvoiceDate,120),
        TRY_CONVERT(datetime2,InvoiceDate,105)
    ) AS InvoiceDate,
    TRY_CONVERT(decimal(10,2),Price) AS Price,
    Customer_ID, Country,'2010-2011' AS SourceSheet
FROM dbo.[Year 2010-2011];
```

**Summary:**

Combined both yearly datasets into a single table named
`RetailCombined`. Invoice dates were converted into `datetime2` and
prices into `decimal(10,2)`. A `SourceSheet` column was added to
identify the original dataset.

### Query 3: Validate Data Type Conversion

``` sql
SELECT COUNT(*) AS Total_Rows FROM dbo.RetailCombined;
SELECT COUNT(*) AS Failed_Dates FROM dbo.RetailCombined WHERE InvoiceDate IS NULL;
SELECT COUNT(*) AS Failed_Prices FROM dbo.RetailCombined WHERE Price IS NULL;
```

**Results:**

  Check                Result
  --------------- -----------
  Total Rows        1,067,371
  Failed Dates              0
  Failed Prices             0

**Summary:**

All 1,067,371 records were successfully combined. No invoice dates or
prices failed during type conversion.

------------------------------------------------------------------------

## 3. Data Quality Assessment

### Query 4: Check Missing Customer IDs

``` sql
SELECT COUNT(*) AS Missing_Customer_ID
FROM dbo.RetailCombined WHERE Customer_ID IS NULL;
```

**Results:**

  Check                      Count
  ---------------------- ---------
  Missing Customer IDs     243,007

**Summary:**

243,007 records have missing Customer IDs.

### Query 5: Check Negative or Zero Quantities

``` sql
SELECT COUNT(*) AS Negative_Qty
FROM dbo.RetailCombined WHERE Quantity <= 0;
```

**Results:**

  Check                            Count
  ----------------------------- --------
  Zero or Negative Quantities     22,950

**Summary:**

22,950 records contain zero or negative quantities.

### Query 6: Check Missing Product Descriptions

``` sql
SELECT COUNT(*) AS Missing_Description
FROM dbo.RetailCombined WHERE Description IS NULL;
```

**Results:**

  Check                    Count
  ---------------------- -------
  Missing Descriptions     4,382

**Summary:**

4,382 records have missing product descriptions.

### Query 7: Identify Exact Duplicate Records

``` sql
SELECT Invoice, StockCode, Description, Quantity, InvoiceDate, Price, 
       Customer_ID, Country, COUNT(*) AS ExactDupeCount
FROM dbo.RetailCombined
GROUP BY Invoice, StockCode, Description, Quantity, InvoiceDate, Price,
         Customer_ID, Country
HAVING COUNT(*) > 1;
```

**Results:**

The query returned multiple groups of duplicate records. The displayed
results included duplicate counts of 2 and 3 for individual groups.

**Summary:**

Identified exact duplicate transaction records by grouping records
across the transaction-related columns. These records were identified
for removal during the final cleaning stage.

### Query 8: Deduplicate and Create the Final Cleaned Table

``` sql
WITH Deduped AS (
    SELECT *,
        ROW_NUMBER() OVER(
            PARTITION BY Invoice, StockCode, Description, Quantity,
                         InvoiceDate, Price, Customer_ID, Country
            ORDER BY (SELECT NULL)
        ) AS RowNum
    FROM dbo.RetailCombined
)
SELECT Invoice, StockCode, Description, Quantity, InvoiceDate, Price,
       Customer_ID, Country, SourceSheet
INTO dbo.RetailCleaned
FROM Deduped
WHERE RowNum = 1;
```

**Summary:**

Used a Common Table Expression (CTE) and `ROW_NUMBER()` to identify
duplicate records based on the transaction columns. The query retained
one record from each duplicate group and created a new table named
`RetailCleaned` containing the deduplicated data.

### Query 9: Retrieve the Final Cleaned Dataset

``` sql
SELECT * FROM dbo.RetailCleaned;
```

**Summary:**

Retrieved all records and columns from `RetailCleaned` for final
inspection and export. This query does not modify the data; it displays
the cleaned dataset.

------------------------------------------------------------------------

## 4. Overall Assessment

The two yearly datasets were successfully combined into a single table containing 1,067,371 records. Date and price conversions completed without failures. The quality checks identified missing Customer IDs, zero or negative quantities, missing product descriptions and exact duplicate records. A final cleaned table was then created by retaining one record from each exact duplicate group.

Note: Missing values in columns such as Customer_ID and Description will be handled during the analysis phase, depending on the requirements of each analysis. These records have not been removed or replaced during the initial data preparation stage.
