# Global Digital Connectivity Dashboard | Power BI

An interactive Power BI dashboard analyzing global internet adoption, digital connectivity trends, and the evolution of internet penetration across countries from 1990 to 2025.

## Project Overview

The **Global Digital Connectivity Dashboard** explores how internet adoption has evolved worldwide and examines differences in digital connectivity across countries and regions.

Built using Microsoft Power BI, this project focuses on historical internet penetration, country-level comparisons, and digital adoption progress between 2014 and 2024.

The dashboard transforms historical internet usage data into meaningful visual insights, helping identify adoption patterns and the global digital divide.

## Dataset Information

**Dataset:** Share of Individuals Using the Internet

**Source:** Our World in Data

**Original Indicator:** Individuals using the Internet (% of population)

**Coverage:** 1990–2025

**Dataset Statistics:**
- Total Records: 6,659
- Entities: 231
- Columns: 4
- Missing Values: 0

### Dataset Columns

| Column | Description |
|---|---|
| Entity | Country or geographical aggregate |
| Code | Entity identification code |
| Year | Observation year |
| Share of the population using the Internet | Percentage of population using the internet |

**Data Source:**  
https://ourworldindata.org/grapher/share-of-individuals-using-the-internet

## Dashboard KPIs

The dashboard includes four key performance indicators:

1. **Total Entities:** Number of entities available in the dataset.
2. **Internet Penetration (2014):** Global internet adoption percentage in 2014.
3. **Internet Penetration (2024):** Global internet adoption percentage in 2024.
4. **Internet Adoption Increase:** Absolute increase in global internet penetration between 2014 and 2024, measured in percentage points.

## Visualizations & Analysis

The dashboard incorporates the following visualizations:

### 1. Global Internet Adoption Trend
- Historical internet penetration from 1990 onwards.
- Tracks the evolution of global internet connectivity.
- Highlights long-term adoption patterns.

### 2. Global Internet Penetration Map
- Geographical representation of internet adoption.
- Compares internet penetration across countries.
- Identifies geographical differences in connectivity.

### 3. Internet Distribution Across Countries
- Compares internet penetration among selected entities.
- Highlights countries with high adoption rates.

### 4. Country-Level Internet Adoption Ranking
- Horizontal bar chart comparing internet usage.
- Highlights differences in internet penetration.

### 5. Internet Adoption Comparison Across Countries
- Multi-line time-series visualization.
- Compares historical adoption patterns across selected countries and regions.

### 6. Digital Adoption Progress (2014 vs 2024)
- Compares internet penetration between two years.
- Highlights changes in internet adoption over a decade.
- Helps identify countries with significant improvements.

## Key Insights

Based on the dataset:

- Global internet penetration increased from **37.40% in 2014 to 71.20% in 2024**.
- This represents an increase of **33.80 percentage points** over the decade.
- Several countries achieved internet penetration levels close to or equal to 100% by 2024.
- Significant differences in internet adoption remain across countries.
- Historical trends demonstrate substantial expansion in global internet connectivity.

## Tools & Technologies

- **Microsoft Power BI** – Dashboard development and visualization.
- **Power Query** – Data inspection and preparation.
- **DAX (Data Analysis Expressions)** – KPI calculations and comparative analysis.
- **CSV** – Dataset format.

## DAX Measures

### Internet Penetration – 2014

```dax
Internet 2014 =
CALCULATE(
    MAX('WDI'[Share of the population using the Internet]),
    'WDI'[Year] = 2014,
    'WDI'[Code] = "OWID_WRL"
)
```

### Internet Penetration – 2024

```dax
Internet 2024 =
CALCULATE(
    MAX('WDI'[Share of the population using the Internet]),
    'WDI'[Year] = 2024,
    'WDI'[Code] = "OWID_WRL"
)
```

### Internet Adoption Increase

```dax
Internet Adoption Increase =
[Internet 2024] - [Internet 2014]
```

The result represents the absolute change in percentage points.

### Relative Internet Growth

```dax
Internet Growth % =
DIVIDE(
    [Internet 2024] - [Internet 2014],
    [Internet 2014],
    0
)
```

## Analytical Objectives

This project aims to:

- Understand historical global internet adoption.
- Compare digital connectivity across countries.
- Identify countries with high and low internet penetration.
- Evaluate changes in internet usage over time.
- Explore geographical differences in digital inclusion.
- Present development trends through interactive visualizations.

## Conclusion

The Global Digital Connectivity Dashboard provides an analytical overview of the expansion of internet access worldwide.

By combining historical trends, geographical comparisons, country rankings, and year-over-year analysis, the project demonstrates how Power BI can transform raw global development data into actionable insights.

**Project Focus:** Data Analytics | Business Intelligence | Time-Series Analysis | Global Digital Adoption

---

*Developed using Microsoft Power BI.*
