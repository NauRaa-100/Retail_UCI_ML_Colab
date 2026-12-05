# Online Retail Data Analysis & Machine Learning

**An End-to-End Retail Analytics Project Using Python, Pandas & Machine Learning**

## Project Overview

This project focuses on exploring and analyzing the **Online Retail Dataset** from the UCI Machine Learning Repository.

The goal is to transform raw transactional data into meaningful business insights by examining sales performance, customer purchasing behavior, product performance, and geographical sales distribution.

The project is being developed incrementally using Python and Pandas in Google Colab. It currently focuses on data understanding, data cleaning, exploratory data analysis (EDA), and business performance analysis, with further customer analytics, visualizations, and machine learning development planned.

## Project Access

- **Google Colab Notebook:** [Open Project Notebook](https://colab.research.google.com/drive/1JBDl-UCrdQGvLND742kVqOW82DXGcK02?usp=drive_link)
- **GitHub Repository:** [Retail_UCI_ML_Colab](https://github.com/NauRaa-100/Retail_UCI_ML_Colab)
- **Original Dataset:** [UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

## Business Context

The dataset contains transactional records from a UK-based online retail business.

From a business perspective, analyzing this data can help answer important questions:

- How is the business performing over time?
- Which months generate the highest revenue?
- Which countries contribute the most to total sales?
- What are the best-selling and lowest-performing products?
- How do customers behave and purchase over time?
- Who are the most valuable customers?
- What patterns can be identified in customer purchasing behavior?
- Can historical transaction data help predict future customer behavior or business performance?

The analysis aims to support data-driven decisions related to sales optimization, customer retention, product performance, and business growth.

## Dataset Description

The dataset contains transactional records with the following columns:

| Column | Description |
|---|---|
| InvoiceNo | Unique transaction/invoice identifier |
| StockCode | Product identifier |
| Description | Product name or description |
| Quantity | Number of units purchased |
| InvoiceDate | Date and time of the transaction |
| UnitPrice | Price per unit |
| CustomerID | Customer identifier |
| Country | Customer's country |

**Business Metric:**

Revenue is calculated as:

`Revenue = Quantity × UnitPrice`

The dataset includes transactions from December 2010 to December 2011.

## Tools & Technologies

- **Python:** Core programming language.
- **Pandas:** Data manipulation, cleaning, and analysis.
- **NumPy:** Numerical operations.
- **Matplotlib & Seaborn:** Data visualization (planned).
- **Scikit-learn:** Machine learning (planned).
- **Google Colab:** Development and execution environment.
- **Google Drive:** Dataset storage and access.

## Project Workflow

### 1. Data Understanding & Initial Exploration

The initial stage focused on understanding the dataset's structure, quality, and characteristics.

Tasks performed:

- Dataset dimensions and data types inspection.
- Identification of missing values.
- Detection of duplicated records.
- Analysis of unique values across columns.
- Memory usage inspection and optimization.

**Initial Data Quality Findings:**

| Data Quality Issue | Findings |
|---|---:|
| Missing Description | 1,454 |
| Missing CustomerID | 135,080 |
| Duplicate Records | 5,268 |

### 2. Data Cleaning & Preprocessing

Several preprocessing operations were performed to prepare the data for reliable business analysis.

Actions taken:

- Identified missing values and investigated their potential business context.
- Avoided blindly filling missing CustomerID and Description values without understanding their meaning.
- Removed duplicate records while keeping the first occurrence.
- Converted InvoiceDate into a proper datetime format.
- Optimized data types and memory usage.
- Identified and excluded cancelled invoices.
- Excluded records with non-positive quantities.
- Excluded records with non-positive unit prices.

**Important:** Missing customer identifiers were not artificially imputed, since doing so could create misleading customer-level analysis.

### 3. Exploratory Data Analysis (EDA)

The current analysis focuses on understanding the business performance from different perspectives.

#### Overall Sales Performance

Preliminary results after the applied cleaning and filtering steps:

| KPI | Result |
|---|---:|
| Total Revenue | 10,437,638 |
| Unique Invoices | 19,960 |
| Unique Products | 4,026 |
| Total Quantity Sold | 5,441,348 |
| Average Invoice Value | 522.93 |
| Average Quantity per Invoice | 272.61 |

*Revenue and transaction metrics are based on the current cleaned dataset.*

#### Monthly Sales Performance

Analyzed monthly revenue, total quantities sold, and each month's contribution to overall revenue.

**Preliminary findings:**

- November 2011 recorded the highest monthly revenue in the current analysis.
- Monthly revenue distribution shows variations in sales performance throughout the observation period.
- December 2010 also demonstrated strong sales activity.

#### Geographical Sales Analysis

Examined revenue and quantities sold across different countries.

**Top 5 Countries by Revenue:**

| Country | Revenue | Quantity Sold |
|---|---:|---:|
| United Kingdom | 8,797,272 | 4,515,834 |
| Netherlands | 285,446 | 200,361 |
| EIRE | 283,141 | 147,007 |
| Germany | 228,678 | 119,154 |
| France | 209,654 | 112,060 |

**Key Insight:**

The United Kingdom represents the dominant market, contributing the majority of total revenue and sales volume.

#### Product Performance Analysis

Analyzed product-level revenue to identify high-performing and low-performing products.

**Top 5 Products by Revenue:**

| StockCode | Revenue |
|---|---:|
| DOT | 206,248.77 |
| 22423 | 174,156.54 |
| 23843 | 168,469.60 |
| 85123A | 104,462.75 |
| 47566 | 99,445.23 |

The analysis also identified the lowest-revenue products, helping highlight differences in product sales performance.

## Upcoming Analysis & Development

The project is still in progress. The next stages will expand the analysis beyond general sales performance.

### Customer Analytics

- Customer purchasing behavior.
- Customer segmentation.
- Purchase frequency and recency.
- Customer Lifetime Value (CLV).
- Repeat purchase behavior.
- Identification of high-value customers.
- RFM Analysis (Recency, Frequency, Monetary).

### Advanced Business Analysis

- Revenue and sales trend visualizations.
- Customer contribution to total revenue.
- Product and customer purchasing patterns.
- Market performance comparisons.
- Business recommendations based on analytical findings.

### Machine Learning

After completing the exploratory and customer-level analysis, the project will move toward machine learning applications.

Potential directions include:

- Customer Segmentation using K-Means.
- Customer Lifetime Value Prediction.
- Customer Purchase Behavior Analysis.
- Market Basket Analysis.
- Predictive modeling based on transactional patterns.

The final modeling direction will depend on the findings and business questions identified during the analytical stages.

## Current Project Status

| Stage | Status |
|---|---|
| Data Collection | Completed |
| Initial Data Exploration | Completed |
| Data Quality Assessment | Completed |
| Data Cleaning & Preprocessing | Completed (current version) |
| Overall Sales Analysis | Completed (initial analysis) |
| Monthly Sales Analysis | In Progress |
| Geographical Analysis | Initial Analysis Completed |
| Product Performance Analysis | Initial Analysis Completed |
| Data Visualization | Upcoming |
| Customer Analytics | Upcoming |
| Feature Engineering | Upcoming |
| Machine Learning | Upcoming |

## Project Objective

The ultimate objective is to build a comprehensive retail analytics and machine learning project that demonstrates the complete analytical process:

**Raw Data → Data Cleaning → Exploratory Analysis → Business Insights → Customer Analytics → Feature Engineering → Machine Learning**

This is an evolving project, and the notebook and repository will be updated as new analytical findings, visualizations, and models are developed.

---

**Author:** NauRaa Mohamed  
**Focus:** Data Analytics | Python | Pandas | Business Intelligence | Machine Learning
