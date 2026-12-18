---
layout: default
title: Safety Stock Calculation Project
---

# Safety Stock Calculation Project

***OM 620 - California State University San Marcos - Fall 2026***

## Project Overview

The purpose of this project is to calculate SKU-level safety stock requirements using historical inventory transaction data.

This project combines Assignments 1 and 2 and covers data cleaning, exploratory data analysis, data transformation, and parametric and non-parametric safety stock calculations.

**Tools Used:** Python, Jupyter Notebook, Pandas, NumPy, and SciPy.

[View Project Repository on GitHub](https://github.com/rlukkoor/Safety-Stock-Calculation)

## 1. Data Cleaning and Standardization

We inspected the original transaction data and addressed several data quality issues, including unusually large lead times, negative order quantities and unit prices, and missing categorical values.

![Lead time anomalies and corrections](https://raw.githubusercontent.com/rlukkoor/Safety-Stock-Calculation/main/images/SSC_01_Lead_Time.png)

![Negative and missing value corrections](https://raw.githubusercontent.com/rlukkoor/Safety-Stock-Calculation/main/images/SSC_02_Data_Cleaning_1.png)

![Negative and missing value corrections](https://raw.githubusercontent.com/rlukkoor/Safety-Stock-Calculation/main/images/SSC_02_Data_Cleaning_2.png)

![Negative and missing value corrections](https://raw.githubusercontent.com/rlukkoor/Safety-Stock-Calculation/main/images/SSC_02_Data_Cleaning_3.png)

We also extracted country information from the manufacturing site identifiers.

![Country extraction from manufacturing site identifiers](https://raw.githubusercontent.com/rlukkoor/Safety-Stock-Calculation/main/images/SSC_03_Country_Extraction.png)

## 2. Inventory Filtering and Exploratory Analysis

We filtered the transaction data to focus on Make-to-Stock (MTS) inventory with known SKU numbers.

![Filtering for Make-to-Stock inventory with known SKUs](https://raw.githubusercontent.com/rlukkoor/Safety-Stock-Calculation/main/images/SSC_04_Inventory_Filtering.png)

The filtered dataset contained 486 unique SKUs, 19 distinct manufacturing site values, and 55 distinct division values.

We also identified the top and bottom 10 transactions by order quantity and total sales value.

![Exploratory analysis of transactions by total sales value](https://raw.githubusercontent.com/rlukkoor/Safety-Stock-Calculation/main/images/SSC_05_Exploratory_Analysis_1.png)

![Exploratory analysis of transactions by total sales value](https://raw.githubusercontent.com/rlukkoor/Safety-Stock-Calculation/main/images/SSC_05_Exploratory_Analysis_2.png)

## 3. SKU-Level Data Transformation

We transformed the transaction-level data into SKU-level data using `groupby()` and `agg()`.

For each SKU, we calculated several statistics, including the average order quantity, standard deviation of order quantity, and average lead time. These statistics were used in the subsequent safety stock calculations.

![Aggregation of transaction data into SKU-level statistics](https://raw.githubusercontent.com/rlukkoor/Safety-Stock-Calculation/main/images/SSC_06_SKU_Transformation.png)

## 4. Parametric Safety Stock Calculation

We calculated safety stock requirements for each of the 486 SKUs at service levels of 75%, 90%, and 95%.

![Parametric safety stock calculation at three service levels](https://raw.githubusercontent.com/rlukkoor/Safety-Stock-Calculation/main/images/SSC_07_Parametric_Safety_Stock.png)

We then identified the SKUs with the largest and smallest safety stock requirements, along with the average safety stock across all SKUs at the 95% service level.

## 5. Non-Parametric Safety Stock Calculation

We explored an alternative approach that does not assume normally distributed demand.

Using `mquantiles()` from the SciPy library, we calculated the 95th percentile of historical order quantities for each SKU and used it to estimate safety stock.

![Non-parametric safety stock calculation using empirical quantiles](https://raw.githubusercontent.com/rlukkoor/Safety-Stock-Calculation/main/images/SSC_08_Nonparametric_Safety_Stock.png)

## Key Findings

| Metric | Parametric | Non-Parametric |
| --- | ---: | ---: |
| Maximum safety stock | 365.25 | 301.54 |
| Minimum safety stock | 32.10 | 30.27 |
| Average safety stock | 119.85 | 112.02 |

Both approaches identified the same SKU as requiring the largest safety stock. However, the non-parametric approach resulted in a slightly lower average safety stock.

These results show how different calculation methods can affect estimated inventory requirements for the same set of SKUs.

## Project Repository

The complete notebook, datasets, formulas, methodology, and results are available in the standalone GitHub repository.

[Safety Stock Calculation Project — GitHub](https://github.com/rlukkoor/Safety-Stock-Calculation)
