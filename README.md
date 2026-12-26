# Ecommerce-Sales-Analytics

An end-to-end data analytics project focused on analysing e-commerce transaction data, identifying sales trends, understanding customer purchasing behaviour, and generating actionable business insights through Python and Power BI.

## Project Overview

This project explores historical e-commerce sales data to understand business performance across revenue, orders, products, geographical markets, and customer retention.

Using Python for data cleaning and exploratory data analysis (EDA), followed by Power BI for interactive dashboard development, the project transforms raw transactional data into meaningful business intelligence.

**The primary objective** is to help businesses understand what drives revenue, identify valuable customers, monitor sales performance, and make data-informed decisions.

## Business Objectives

- Analyse overall sales and revenue performance.
- Identify top-performing products and countries.
- Understand monthly revenue and order trends.
- Evaluate average order value and customer contribution.
- Measure repeat customer behaviour and retention.
- Develop interactive dashboards for business performance monitoring.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Power BI | Interactive dashboards and reporting |
| Excel | Source dataset |
| Jupyter Notebook / Google Colab | Development environment |

## Project Workflow

1. **Data Loading & Inspection**
   - Imported the original Excel dataset.
   - Examined dataset dimensions, column types and statistical summaries.
   - Identified missing values, duplicates and invalid numerical entries.

2. **Data Cleaning & Preprocessing**
   - Removed duplicate records.
   - Handled missing Customer IDs.
   - Excluded cancelled transactions.
   - Removed transactions with non-positive quantities or unit prices.
   - Converted invoice dates into datetime format.
   - Created a Revenue column using Quantity × UnitPrice.

3. **Exploratory Data Analysis**
   - Analysed monthly revenue trends.
   - Identified the top 10 products by revenue.
   - Evaluated revenue contribution by country.
   - Examined monthly order volumes.

4. **Business KPI Analysis**
   - Calculated sales and customer performance metrics.
   - Evaluated average order value and revenue per customer.
   - Analysed repeat customer rates and revenue contribution.

5. **Power BI Dashboard Development**
   - Imported the cleaned dataset into Power BI.
   - Developed interactive dashboards for business performance analysis.
   - Presented KPIs and trends through visual reports.

6. **Business Insights & Reporting**
   - Interpreted dashboard findings.
   - Documented important business observations.
   - Identified potential areas for business improvement.

## Key Business Metrics

The analysis generated the following key performance indicators:

| KPI | Result |
|---|---:|
| Total Revenue | ~£8.89 Million |
| Total Orders | 18,532 |
| Total Customers | 4,338 |
| Average Order Value | £479.56 |
| Total Units Sold | 5,152,002 |
| Average Items Per Order | 278.01 |
| Average Revenue Per Customer | £2,048.69 |
| Repeat Customers | 2,845 |
| Repeat Customer Rate | 65.58% |
| Revenue from Repeat Customers | £8,273,219.33 |
| Repeat Customer Revenue Contribution | 93.09% |

*Note: Revenue figures are presented in the dataset's monetary unit (GBP). Average items per order is calculated as total units sold divided by unique orders.*

## Key Business Insights

The analysis highlights several important observations:

- **Customer Retention:** Approximately 65.58% of customers made multiple purchases, indicating a substantial repeat-purchasing customer base.
- **Revenue Contribution:** Repeat customers generated approximately 93.09% of total revenue, highlighting their importance to overall business performance.
- **Sales Performance:** Monthly revenue analysis helps identify changes in sales performance and periods of higher or lower demand.
- **Product Performance:** Product-level revenue analysis identifies the products contributing most significantly to overall sales.
- **Geographical Performance:** Country-wise revenue analysis helps identify important markets and potential opportunities for expansion.

These findings can support customer retention strategies, product planning, market analysis and business performance monitoring.

## Power BI Dashboard Preview

The Power BI dashboards provide a visual representation of sales performance, customer behaviour and business KPIs.

### Dashboard 1 – Sales Overview

![Sales Overview](dashboards/revenue_analysis.png)

### Dashboard 2 – Customer Analysis

![Customer Analysis](dashboards/customer_analysis.png)

### Dashboard 3 – Business Performance

![Business Performance](dashboards/dashboard.png)

**Interactive Dashboard:** [View the Power BI project file](dashboards/business_insights.pbix)

*Note: Download the PBIX file to explore the interactive reports using Power BI Desktop.*

## Repository Structure

```text
Ecommerce-Sales-Analytics/
│
├── dashboards/
│   ├── business_insights.pbix
│   ├── dashboard_1.png
│   ├── dashboard_2.png
│   └── dashboard_3.png
│
├── data/
│   ├── Online Retail.xlsx
│   └── cleaned_data.csv.gz
│
├── notebooks/
│   └── 01_Ecommerce_Sales_Analysis.ipynb
│
├── reports/
│   ├── Business_Dashboard_Insights.pdf
│   └── Ecommerce_Business_Insights.docx
│
├── requirements.txt
└── README.md
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/Suhanivanshij/Ecommerce-Sales-Analytics.git
```

### 2. Navigate to the project directory

```bash
cd Ecommerce-Sales-Analytics
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the analysis notebook

Open the notebook in Jupyter Notebook or Google Colab.

For Google Colab, upload the original `Online Retail.xlsx` dataset when prompted.

For local execution, update the dataset-loading step to use the local file path instead of the Google Colab upload utility.

### 5. Explore the dashboards

Download `business_insights.pbix` from the dashboards folder and open it using Microsoft Power BI Desktop.

## Future Improvements

- Develop customer segmentation using RFM (Recency, Frequency, Monetary) analysis.
- Implement sales forecasting to estimate future revenue trends.
- Perform product affinity analysis to identify cross-selling opportunities.
- Develop more advanced customer retention and cohort analysis.
- Automate data refresh and reporting workflows.

## Author

**Suhani Vanshij**

B.Tech | Electronics & Communication Engineering – AI

Interested in Data Analytics, Business Intelligence, Python and Data-Driven Decision Making.

[GitHub](https://github.com/Suhanivanshij)

---

*This project was developed as part of a practical data analytics portfolio to demonstrate the application of Python, data visualization and business intelligence tools in solving real-world business problems.*
