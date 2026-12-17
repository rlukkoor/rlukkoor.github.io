---
layout: default
title: Transportation Cost Estimation and Forecasting
---

# Transportation Cost Estimation and Forecasting

***OM 621 - California State University San Marcos - Fall 2026***

[View Project Repository on GitHub](https://github.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting) · [Back to Portfolio](/)

## Executive Summary

For my three OM 621 assignments, I worked on a transportation cost estimation and forecasting problem. The main issue is that companies often receive transportation invoices weeks or even months after shipments are made, making it difficult to budget for expenses.

In Assignment 1, I chose Ralphs as my hypothetical client and developed a 3-minute story and storyboard outlining a possible solution. In Assignment 2, I used Python to explore transportation data, analyze invoicing delays, and identify cost patterns. In Assignment 3, I built an interactive Power BI dashboard to further explore these findings and forecast monthly transportation costs.

Some of my main findings were:

- US77 had the highest number of transportation tasks across all three regions.
- Less Than Truckload was the most commonly used transportation mode.
- Container shipments generally had longer and more variable invoicing delays.
- Transportation costs tended to peak toward the end of the year.

Based on these findings, I developed a dashboard that allows users to filter transportation data and view a 12-month forecast with annual seasonality.

**Project links:** [Storytelling and storyboard](#assignment-1--business-context-and-data-storytelling) · [Python notebook](https://github.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/blob/main/notebooks/assignment_2.ipynb) · [Power BI dashboard demos](#assignment-3--power-bi-dashboard)

## Assignment 1 — Business Context and Data Storytelling

### Who, What, and How

- **Who:** Director of Supply Chain at Ralphs.
- **What:** Difficulty budgeting for transportation costs and allocating expenses across divisions due to delayed invoices.
- **How:** Record shipment details, estimate transportation costs, and compare the estimates with actual invoices.

I chose Ralphs for this hypothetical case study. The dataset provided for the subsequent assignments is not confirmed to be Ralphs data.

### 3-Minute Story

The Director of Supply Chain at Ralphs has contacted me regarding an issue the company is facing. Ralphs relies on third-party transportation companies for internal and customer-order shipments. However, it can take weeks or even months for the company to receive invoices for these shipments. This makes it difficult to budget for transportation costs and allocate expenses across divisions.

As I see it, there are three steps we can take to address this problem.

**Step 1 — Record shipment information.** Ralphs should maintain a log of shipments leaving its distribution centers. This should include the shipment type (internal or external), distance, contents (perishable or non-perishable), carrier contract terms, and mode of transportation.

**Step 2 — Estimate transportation costs.** Using the information collected in the first step, Ralphs can develop a formula to estimate the cost of each shipment. Each factor can be assigned a weight based on how much it contributes to the overall cost. This would allow the company to account for transportation expenses before receiving the actual invoices.

**Step 3 — Compare estimated and actual costs.** Once an invoice is received, Ralphs can compare the actual cost with the original estimate. An acceptable margin of error can be established to determine how accurate the formula is. The difference can then be recorded and used to make adjustments to the formula.

Over time, as more shipment and invoice data becomes available, Ralphs can use statistical analysis to improve the accuracy of its estimates. The goal is to give the company a better idea of its outstanding transportation expenses and make budgeting and cost allocation easier.

### Storyboard

![Original Assignment 1 storyboard](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/storytelling/storyboard.png)

My storyboard shows the three steps of the proposed solution and how the cost estimation formula can be improved over time.

### Data Requirements

| Category | Required information |
| --- | --- |
| Shipment manifests | Shipment type, distance, contents, carrier contracts, transportation mode |
| Cost estimates | Estimated costs, category weights, historical formula adjustments |
| Carrier invoices | Actual expenses and additional fees |

My goal was to help Ralphs estimate outstanding expenses more accurately. The shipment-level estimation formula was a proposed solution, not a model I implemented.

[View the complete Assignment 1 PDF](https://github.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/blob/main/storytelling/OMS%20621%20Assignment%201.pdf), including original storyboard image credits.

## Assignment 2 — Exploratory Data Analysis

[View the Python analysis notebook](https://github.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/blob/main/notebooks/assignment_2.ipynb) · [Browse all refined plots](https://github.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/tree/main/plots/)

### Data Expectations and Analytical Approach

The dataset included manufacturing sites, transportation modes, regions, destinations, shipping dates, invoice dates, and invoice amounts in US dollars. However, it did not include estimated shipment costs or carrier contract rates, which I had originally hoped to use in Assignment 1.

Instead, I focused on shipment volumes, invoicing delays, and historical cost patterns. I converted the two date columns to datetime format and calculated delay by subtracting the shipping date from the invoice date. I used Plotnine to create and refine my visualizations.

### Shipment Volume by Manufacturing Site and Mode

![Transportation tasks by manufacturing site](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/site_count.png)

US77 had over 100,000 transportation tasks, more than any other site. This was also the case in all three regions ([regional breakdown](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/site_count_by_region.png)).

![Transportation tasks by mode](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/transport_mode_count.png)

Less Than Truckload was the most commonly used transportation mode.

### Invoicing Delay Distributions

![Invoicing delay histograms by region](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/invoice_delay_by_region_hist.png)

Most delays were under 40 days across regions and sites. AMER had considerably more records than the other regions, so I also used density plots to compare the distributions.

Additional plots: [Regional density](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/invoice_delay_by_region_density.png) · [Site histograms](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/invoice_delay_by_site_hist.png) · [Site density](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/invoice_delay_by_site_density.png).

### Relationship Between Delay and Invoice Amount

![Average invoice amount and delay by manufacturing site](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/manufacturing_site_vs_avg_invoice_amount.png)

CH22, NL6F, and TH2E had higher average delays and invoice amounts than US62 and US77. The differences between regions were less noticeable ([regional comparison](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/region_vs_avg_invoice_amount.png)). These averages do not necessarily mean that longer delays cause higher invoice amounts.

### Delay by Transportation Mode

![Delay distributions by transportation mode](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/delay_by_mode.png)

Less Than Container Load had a median delay of around 60 days, compared to around 30 days for Full Container Load. Container shipments also had more variation in delays, while expedited air and parcel shipments generally had shorter delays. I used boxplots to make these differences easier to compare.

### Historical Transportation Cost Patterns

![Monthly invoice amounts by shipping month and transportation mode](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/shipping_month_vs_total_invoice_amount_by_mode.png)

Grouping invoice amounts by shipping month made it easier to identify seasonal patterns. Costs generally increased toward November and December and declined in January. I noticed similar patterns in the [site-level](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/shipping_month_vs_total_invoice_amount_by_site.png) and [regional](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/plots/shipping_month_vs_total_invoice_amount_by_region.png) analyses. This is why I incorporated annual seasonality into the forecast. Holiday demand could be a factor, although the data does not confirm this.

## Assignment 3 — Power BI Dashboard

[Download the Power BI dashboard](https://github.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/blob/main/pbi/Assignment_3.pbix)

For Assignment 3, I built a Power BI dashboard using the transportation invoice, manufacturing site, and division datasets. I cleaned the data in Power Query, connected the three tables, and used DAX to calculate invoicing delay in days.

### Overview

This page shows transportation costs and average delays by city, along with a breakdown of costs by mode and region.

| All years | 2024 selected |
| --- | --- |
| [![All years](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/overview.png)](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/overview.png) | [![2024 selected](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/overview_filtered.png)](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/overview_filtered.png) |

The screenshots show how selecting 2024 changes the results.

### Delay Analysis

I used a bar chart with error bars (±1 standard deviation) and histograms with five-day bins to compare delays across transportation modes. Users can filter by city, division, and year.

| All cities | Cincinnati selected |
| --- | --- |
| [![All cities](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/delay_analysis.png)](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/delay_analysis.png) | [![Cincinnati selected](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/delay_analysis_filtered.png)](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/delay_analysis_filtered.png) |

Here, I selected Cincinnati to show how the delay analysis changes for a specific city.

### Forecasting by Mode

This page shows historical monthly invoice amounts and a 12-month forecast with 12-month seasonality and a 95% confidence interval. Users can filter by city, division, and mode.

One important difference is that I grouped costs by **shipping date** in Assignment 2 and by **invoice date** in Assignment 3.

| All modes | Less Than Truckload selected |
| --- | --- |
| [![All modes](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/forecasting_by_mode.png)](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/forecasting_by_mode.png) | [![Less Than Truckload selected](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/forecasting_by_mode_filtered.png)](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/forecasting_by_mode_filtered.png) |

Selecting Less Than Truckload allows me to view the forecast for that mode alone.

### Data, Terms, and Definitions

This page includes the project overview, data sources, and definitions. It can be accessed using the information button on any of the other three pages.

![Data, Terms, and Definitions](https://raw.githubusercontent.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/main/pbi/Power%20BI%20Final%20Screenshots/data_terms_definitions.png)



## Conclusions and Recommendations

Based on my analysis, I would recommend accounting for longer invoicing delays when budgeting for container shipments and incorporating seasonal patterns into monthly transportation budgets. I would also recommend analyzing costs and delays by site and mode rather than relying only on company-wide averages.

If more shipment details and estimated costs become available, the next step would be to develop and test the estimation formula proposed in Assignment 1. I have not independently tested the accuracy of the Power BI forecast against future data.

## Project Repository

The complete Python notebook, datasets, Power BI project, and instructions for reproducing the analysis are available in the [GitHub repository](https://github.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting). Power BI Desktop on Windows is required to interact with the PBIX file.

## Tools Used

Python · Pandas · Plotnine (ggplot) · Jupyter Notebook · Microsoft Power BI · Power Query · DAX · GitHub

## References

- OM 621 course assignment descriptions, lecture materials, and course-provided transportation datasets, California State University San Marcos, Fall 2026.
- [Pandas datetime formatting reference used in Assignment 2](https://www.geeksforgeeks.org/pandas/pandas-series-dt-strftime/).
- [Plotnine theme documentation](https://plotnine.org/reference/theme.html).
- Original storyboard image acknowledgments are retained in the [Assignment 1 PDF](https://github.com/rlukkoor/Transportation-Cost-Estimation-and-Forecasting/blob/main/storytelling/OMS%20621%20Assignment%201.pdf).
