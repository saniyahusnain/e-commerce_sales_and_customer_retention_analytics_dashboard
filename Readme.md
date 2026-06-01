**E-Commerce Sales Performance Dashboard with Cohort Analysis**

**Project Overview**

This project focuses on analyzing e-commerce transactional data to understand sales performance, customer purchasing behavior, and customer retention trends. The project combines data preprocessing, cohort analysis, and interactive dashboard development to generate meaningful business insights from raw transactional data.

The analysis was performed using Python for data cleaning and feature engineering, while Power BI was used to create interactive dashboards and visualizations.

------------------------------------------------------------------------

**Objectives**

- Analyze overall sales performance.

- Understand customer purchasing behavior.

- Measure customer retention using cohort analysis.

- Identify repeat purchase patterns.

- Generate actionable business insights.

- Develop interactive dashboards for decision-making.

------------------------------------------------------------------------

**Dataset Information**

**Dataset Used**

Online Retail Dataset

**Dataset Features**

- Invoice Number

- Product Description

- Quantity

- Invoice Date

- Unit Price

- Customer ID

- Country

**Dataset Size**

- More than 500,000 transaction records

- Multi-country e-commerce transactions

- Historical customer purchase data

------------------------------------------------------------------------

**Technologies Used**

**Programming Language**

- Python

**Python Libraries**

- Pandas

- NumPy

**Visualization Tool**

- Power BI

------------------------------------------------------------------------

**Project Workflow**

**1. Data Collection**

The Online Retail Dataset was imported and examined to understand its structure and quality.

**2. Data Cleaning**

The following preprocessing steps were performed:

- Removed missing CustomerID values

- Removed duplicate records

- Filtered negative quantities

- Converted InvoiceDate into datetime format

**3. Feature Engineering**

Additional columns were created to support analysis:

**Revenue**

Revenue = Quantity × UnitPrice

**Invoice Month**

Represents the month in which a transaction occurred.

**Cohort Month**

Represents the customer\'s first purchase month.

**Cohort Index**

Represents the number of months since the customer\'s first purchase.

------------------------------------------------------------------------

**Cohort Analysis**

Cohort analysis was implemented to measure customer retention over time.

**Process**

1.  Group customers by their first purchase month.

2.  Track customer activity across subsequent months.

3.  Calculate retention percentages.

4.  Visualize retention using a cohort matrix.

**Key Concepts**

**Month 0**

Represents the first purchase month.

Retention is always 100% because all customers are active during their first purchase month.

**Retention Percentage**

Measures the percentage of customers returning in future months.

------------------------------------------------------------------------

**Dashboard Development**

Interactive dashboards were created using Power BI.

**Dashboard Pages**

**1. Sales Performance Dashboard**

Includes:

- Total Revenue

- Total Orders

- Total Customers

- Average Order Value

- Revenue Trend Analysis

**2. Customer Insights Dashboard**

Includes:

- New vs Returning Customers

- Customer Activity Analysis

- Customer Contribution Metrics

**3. Cohort Analysis Dashboard**

Includes:

- Cohort Retention Matrix

- Customer Retention Trends

- Cohort Performance Analysis

------------------------------------------------------------------------

**Visualizations Used**

- KPI Cards

- Line Charts

- Bar Charts

- Donut Charts

- Matrix Heatmap

- Slicers

------------------------------------------------------------------------

**Key Insights**

- Returning customers contributed significantly to revenue.

- Customer retention decreased after the first month.

- Some cohorts performed better than others.

- Revenue was concentrated among top-performing products.

- Customer purchasing behavior varied across different months.

- Cohort analysis helped identify long-term customer engagement patterns.

------------------------------------------------------------------------

**Challenges Faced**

- Handling missing values and duplicate records.

- Understanding cohort analysis logic.

- Creating retention calculations.

- Building DAX measures in Power BI.

- Designing effective dashboard visualizations.

------------------------------------------------------------------------

**Learning Outcomes**

- Data cleaning and preprocessing.

- Feature engineering techniques.

- Customer retention analysis.

- Cohort analysis implementation.

- Power BI dashboard development.

- Business intelligence and data visualization.

- Analytical thinking and problem-solving.

------------------------------------------------------------------------

**Project Outcome**

The project successfully transformed raw e-commerce transaction data into interactive dashboards and actionable business insights. Cohort analysis enabled a deeper understanding of customer retention and repeat purchasing behavior, while Power BI dashboards provided a clear and user-friendly way to visualize business performance.
