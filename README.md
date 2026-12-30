# Geospatial Sales Analysis – India

## 1. Project Overview

This project focuses on analysing geographical sales performance across Indian cities and states using Python and interactive geographical visualisation.

The objective is to understand regional sales patterns, evaluate customer demand and presence, identify potential business expansion opportunities, and support data-driven business decisions.

This project was completed as part of the **VirtualWorks Data Analytics Internship – Task 4: Geospatial Data Analysis**.

## 2. Author and Internship Details

| Detail | Information |
|---|---|
| **Name** | ADARSH V S |
| **Internship Organisation** | VirtualWorks |
| **Internship Role** | Data Analytics Intern |
| **Task** | Task 4 – Geospatial Data Analysis |
| **Project** | Geospatial Sales Analysis – India |

## 3. Table of Contents

1. [Project Overview](#1-project-overview)
2. [Author and Internship Details](#2-author-and-internship-details)
3. [Table of Contents](#3-table-of-contents)
4. [Project Objectives](#4-project-objectives)
5. [Tools and Technologies](#5-tools-and-technologies)
6. [Dataset Information](#6-dataset-information)
7. [Geographical Sales Distribution](#7-geographical-sales-distribution)
8. [Key Business Metrics](#8-key-business-metrics)
9. [Key Findings](#9-key-findings)
10. [Demand and Presence Analysis](#10-demand-and-presence-analysis)
11. [Business Recommendations](#11-business-recommendations)
    - [Potential Expansion States](#potential-expansion-states)
    - [States Requiring Profitability Improvement](#states-requiring-profitability-improvement)
12. [Project Structure](#12-project-structure)
13. [Conclusion](#13-conclusion)
14. [Limitations](#14-limitations)

## 4. Project Objectives

- Analyse total sales, profit, orders and customers by state.
- Visualise geographical sales distribution across Indian cities.
- Evaluate customer demand and presence across states.
- Identify potential states for business expansion.
- Identify states with the lowest profitability.
- Provide data-driven business recommendations.

## 5. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical operations |
| Plotly Express | Interactive geographical visualisation |
| Jupyter Notebook | Development and analysis environment |

## 6. Dataset Information

The project uses two synthetic datasets:

| Dataset | Description |
|---|---|
| `store_sales_india.csv` | Sales transaction data across Indian cities and states |
| `city_coordinates.csv` | City latitude and longitude information |

**Dataset Details:**

- Dataset period: January 2024 – December 2025
- Total records: 8,979
- States covered: 22
- Cities covered: 45
- Unique orders: 5,401
- Unique customers: 1,596

**Note:** The datasets are synthetic and created for analytical practice.

## 7. Geographical Sales Distribution

An interactive geographical bubble map was created using Plotly Express to visualise sales distribution across Indian cities.

- Bubble size represents total sales.
- Bubble colour represents total sales.
- Geographical coordinates were used to position each city accurately.

### Sales Distribution Map

![Geographical Sales Distribution Across Indian Cities](images/sales_distribution_map.png)

**[View or Open the Geographical Sales Distribution Screenshot](images/sales_distribution_map.png)**

## 8. Key Business Metrics

| Metric | Value |
|---|---:|
| Total Sales | ₹77,706,001.22 |
| Total Profit | ₹2,389,298.99 |
| Unique Orders | 5,401 |
| Unique Customers | 1,596 |
| States Covered | 22 |
| Cities Covered | 45 |
| Average Order Value | ₹14,387.34 |
| Overall Profit Margin | 3.07% |

## 9. Key Findings

- Maharashtra recorded the highest total sales of approximately ₹12.86 million.
- Karnataka and Delhi also demonstrated strong sales performance.
- The analysis revealed differences in customer presence and average sales per customer across states.
- Kerala, Odisha and Assam showed relatively high demand with lower existing customer presence.
- Bihar and Jharkhand recorded negative total profits.

## 10. Demand and Presence Analysis

Two indicators were used to evaluate state-level business opportunities:

- **Demand:** Total sales divided by the number of unique customers in a state. This represents average sales per customer.
- **Presence:** Number of unique customers in a state. This represents the company's existing customer reach.

States with above-median demand, below-median customer presence and positive total profit were identified as potential expansion candidates.

## 11. Business Recommendations

### Potential Expansion States

The following states were identified as potential expansion opportunities:

| State | Demand per Customer | Customer Presence | Total Profit |
|---|---:|---:|---:|
| Odisha | ₹67,956.13 | 24 | ₹65,875.40 |
| Kerala | ₹67,897.60 | 43 | ₹217,436.85 |
| Assam | ₹65,439.24 | 16 | ₹45,669.19 |

**Recommendation:** Odisha, Kerala and Assam could be considered for further market expansion analysis because they combine relatively high demand, lower customer presence and positive profitability.

### States Requiring Profitability Improvement

| State | Total Sales | Total Profit | Orders | Customers |
|---|---:|---:|---:|---:|
| Bihar | ₹11,27,568.35 | -₹1,36,873.29 | 112 | 34 |
| Jharkhand | ₹8,07,707.13 | -₹62,279.37 | 78 | 22 |

**Recommendation:** Investigate pricing, operating costs and sales performance in Bihar and Jharkhand before prioritising further expansion in these markets.

## 12. Project Structure

```text
Geospatial-Sales-Analysis/
│
├── data/
│   ├── store_sales_india.csv
│   └── city_coordinates.csv
│
├── images/
│   └── sales_distribution_map.png
│
├── geospatial_sales_analysis.ipynb
│
└── README.md
```

## 13. Conclusion

This project demonstrates how geographical data analysis and interactive visualisation can help understand regional sales performance, evaluate customer demand and presence, identify potential market opportunities and support business expansion decisions.

Using Python, Pandas and Plotly Express, the analysis transformed sales transaction data into meaningful geographical and business insights.

## 14. Limitations

- The dataset is synthetic and does not represent actual Indian market conditions.
- Sales and customer patterns are intended for analytical practice.
- Expansion recommendations should be validated using real-world sales, operational cost and market data before making actual business decisions.

---

**Project developed by ADARSH V S**

*VirtualWorks – Data Analytics Internship | Task 4: Geospatial Data Analysis*
