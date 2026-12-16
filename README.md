
# The Billion Dollar Club: Global Unicorn Companies Analysis

![Project Header](Unicorn_header.png)

## Executive Summary

This project analyzes the global landscape of unicorn companies using Power BI, focusing on company valuations, industry performance, geographic distribution, startup growth, and funding.

The analysis covers 1,074 unicorn companies with a combined valuation of approximately $3.71 trillion and an average valuation of $3.46 billion. On average, companies took 7.01 years to achieve unicorn status.

Fintech recorded the highest combined industry valuation, while 2021 experienced the largest increase in new unicorn companies. The findings provide insights that can support market research, investment screening, and strategic decision-making.

## Business Context

Venture capitalists and senior investors need to understand how startup valuations vary across industries and geographic markets. Identifying these patterns can help investors recognize emerging opportunities and assess the relationship between funding and company valuation.

This project presents an interactive executive dashboard designed to make these insights accessible and support data-driven decision-making.

## Objectives

- Evaluate the overall size and valuation of the unicorn market.
- Analyze historical trends in companies achieving unicorn status.
- Identify the four leading industries by total valuation.
- Examine the geographic distribution of company valuations.
- Explore the relationship between funding raised and company valuation.

## Data Overview

The analysis is based on the Unicorn Companies dataset provided by Torillo Academy as part of the Data Analytics Power BI Module Project.

- Total company records analyzed: 1,074
- Original dataset columns: 10
- Geographic coverage: Global
- Data type: Historical company, funding, and valuation information

The dataset contains the following fields:

| Field | Description |
| --- | --- |
| Company | Name of the company |
| Valuation | Reported company valuation |
| Date Joined | Date the company achieved unicorn status |
| Industry | Industry classification |
| City | City where the company is based |
| Country | Country where the company is based |
| Continent | Geographic region |
| Year Founded | Year the company was established |
| Funding | Reported funding raised |
| Select Investors | Selected investors associated with the company |

The dataset represents a historical snapshot and should not be interpreted as a current market valuation.

## Data Preview

![Unicorn Companies Dataset](unicorn_data_preview.png)

## Key Findings

- The combined valuation of the companies analyzed was approximately $3.71 trillion.
- The average company valuation was $3.46 billion.
- The dataset contained 1,074 unicorn companies.
- Companies took an average of 7.01 years to achieve unicorn status.
- The number of new unicorn companies peaked in 2021.
- Fintech recorded the highest total valuation among industries.
- The United States and China emerged as major geographic centers of unicorn valuation.
- Higher funding did not consistently correspond to higher company valuations.

## Dashboard

![The Billion Dollar Club Dashboard](unicorn_dashboard.png)

The Power BI dashboard contains four key performance indicators, four analytical visualizations, and interactive slicers for Industry and Continent.

These slicers allow users to explore company valuations, startup growth, geographic distribution, and funding patterns across different market segments in the original Power BI report.

## Power BI Report

The report has been published to Power BI Service. A publicly accessible interactive report link is currently unavailable.

[Download the Power BI Project (.pbix)](https://raw.githubusercontent.com/ihunanyaonyekwere/unicorn-companies-analysis/main/unicorn_companies_analytics.pbix)

Open the downloaded file using Microsoft Power BI Desktop to explore the report and its interactive visualizations.
## Data Cleaning and Transformation

Power Query was used to prepare the dataset for analysis.

The following transformations were performed:

- Promoted the first row of the dataset to column headers.
- Assigned appropriate data types to text, date, and numerical fields.
- Standardized inconsistent capitalization in the Artificial Intelligence industry category.
- Converted valuation and funding amounts into a consistent numerical format expressed in billions of US dollars.
- Extracted the year from the Date Joined column to support historical trend analysis.
- Calculated the number of years between company formation and achieving unicorn status.
- Handled invalid negative values in the Years to Unicorn calculation.
- Created a company label combining company name and country for company-level analysis.
- Created a valuation-to-funding ratio while accounting for missing or non-positive funding values.

These transformations made the dataset more consistent and suitable for analysis and visualization.

## Detailed Findings & Analysis

### 1. Key Performance Indicators

| Metric | Result |
| --- | ---: |
| Total Valuation | $3.71 trillion |
| Average Valuation | $3.46 billion |
| Total Unicorn Companies | 1,074 |
| Average Years to Unicorn Status | 7.01 years |

The combined valuation highlights the size of the unicorn market represented in the dataset. The average valuation provides a benchmark for comparing individual companies, while the average time to unicorn status offers insight into how long companies typically took to reach a billion-dollar valuation.

### 2. New Unicorns by Year

The line chart illustrates the number of companies achieving unicorn status each year.

The number of new unicorns increased gradually before experiencing significant growth in 2021. The subsequent decline indicates that the number of companies reaching unicorn status was not consistent throughout the period analyzed.

These trends can help investors identify periods of accelerated startup growth. However, differences in annual data coverage should be considered before drawing conclusions about market declines.

### 3. Top Four Industries by Valuation

The four leading industries by combined valuation were:

| Rank | Industry |
| --- | --- |
| 1 | Fintech |
| 2 | Internet Software & Services |
| 3 | E-commerce & Direct-to-Consumer |
| 4 | Artificial Intelligence |

Fintech recorded the highest combined valuation, followed by Internet Software & Services.

The concentration of valuation across these industries highlights their importance within the unicorn market represented in the dataset.

However, a higher combined industry valuation does not necessarily indicate stronger profitability or better investment returns.

### 4. Total Valuation by Country

The geographic visualization highlights the distribution of unicorn company valuations across countries.

The United States and China stand out as major centers of unicorn valuation. Significant activity is also visible across Europe and other parts of Asia.

The geographic distribution provides investors with a starting point for identifying established startup ecosystems and exploring opportunities in other markets.

### 5. Funding vs. Valuation

The scatter chart examines the relationship between funding raised and company valuation.

Although some highly valued companies raised substantial amounts of funding, the relationship was not consistent across all companies. Some companies achieved relatively high valuations with lower reported funding.

Comparing valuation against funding can help identify companies for further investigation. However, this relationship alone does not establish profitability, operational efficiency, or financial sustainability.

## Recommendations

- Conduct further research into Fintech and Internet Software & Services because of their substantial combined valuations.
- Evaluate opportunities across emerging startup ecosystems to identify potential areas for geographic diversification.
- Monitor historical unicorn formation trends alongside broader economic and venture capital market conditions.
- Use valuation-to-funding comparisons as an initial screening tool, supported by additional financial and operational information.
- Update the dataset regularly to account for changes in valuations, funding, acquisitions, and company status.

## Tools Used

- Microsoft Power BI Desktop
- Power Query
- Data Analysis Expressions (DAX)
- Power BI Service
- Microsoft Excel
- GitHub

## Skills Demonstrated

- Data cleaning and transformation
- Data modeling and calculated metrics
- KPI development
- Data visualization
- Interactive dashboard development
- Exploratory data analysis
- Business intelligence reporting
- Analytical interpretation

## Conclusion

The Billion Dollar Club project demonstrates how Power BI can be used to transform company-level data into meaningful business insights.

By analyzing 1,074 unicorn companies, the project identifies leading industries, geographic valuation patterns, historical startup growth, and differences in funding and valuation.

The interactive dashboard provides a structured approach to exploring the global unicorn market and demonstrates the application of data analytics and business intelligence techniques to support strategic decision-making.

---

**Author:** Ihunanya Onyekwere

**Project:** Power BI Data Analytics Module | Torillo Academy
