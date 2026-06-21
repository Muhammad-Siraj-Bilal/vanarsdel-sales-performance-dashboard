# 📊 VanArsdel Sales Performance Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Data%20Visualization-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-217346)
![DAX](https://img.shields.io/badge/DAX-Business%20Analytics-0078D4)
![Data Modelling](https://img.shields.io/badge/Data%20Modelling-Star%20Schema-6A5ACD)
![Status](https://img.shields.io/badge/Status-Completed-success)

An interactive **Power BI sales analytics dashboard** developed to evaluate VanArsdel's revenue performance across markets, products and manufacturers.

The project transforms raw international sales data into meaningful business insights through data preparation, dimensional modelling, DAX calculations and interactive visualisations.

---

## 🎯 Project Objective

The objective of this project was to create an executive-level business intelligence dashboard that enables users to:

- Monitor total revenue and units sold
- Compare current revenue against the previous year
- Measure year-over-year revenue growth
- Analyse performance by country and hemisphere
- Evaluate product categories, segments and individual products
- Compare manufacturer performance
- Identify strong and underperforming areas
- Explore performance across different years using interactive filters

---

## 📑 Dashboard Pages

The report contains three main analytical pages:

### 1. Market Analysis

Provides a geographic view of sales performance across international markets.

Key features include:

- Total Revenue KPI
- Total Units Sold KPI
- Previous-Year Revenue KPI
- Revenue Growth KPI
- Revenue growth trend by year
- Geographic revenue map
- Country and hemisphere performance matrix
- Product revenue distribution
- Country slicer
- Interactive year selection

### 2. Product Analysis

Examines revenue performance across product categories, segments and individual products.

Key features include:

- Product-level revenue KPIs
- Category performance indicator
- Segment-wise revenue comparison
- Revenue distribution by product hierarchy
- Product performance matrix
- Category and segment contribution analysis
- Category slicer
- Interactive year selection

### 3. Manufacturer Analysis

Evaluates the contribution and performance of individual manufacturers.

Key features include:

- Manufacturer revenue KPIs
- Manufacturer performance indicator
- Manufacturer-wise revenue comparison
- Revenue contribution by manufacturer
- Manufacturer and product category analysis
- Detailed manufacturer performance matrix
- Manufacturer slicer
- Interactive year selection

---

## 📌 Core Performance Indicators

The dashboard uses the following key business measures:

| KPI | Purpose |
|---|---|
| Total Revenue | Measures total sales revenue generated |
| Units Sold | Shows the total quantity of products sold |
| Previous-Year Revenue | Provides the equivalent revenue from the preceding year |
| Revenue Growth | Measures year-over-year change in revenue |
| Revenue Contribution | Shows each market, product or manufacturer's share of total revenue |

These indicators provide both a high-level performance summary and detailed analytical context.

---

## 🗂️ Dataset Overview

The analytical model includes information relating to:

- Sales revenue
- Units sold
- Transaction dates
- Countries
- States
- Hemispheres
- Product categories
- Product segments
- Individual products
- Manufacturers

The data is structured to support analysis across time, geography, products and manufacturers.

---

## 🧹 Data Preparation

The dataset was prepared and transformed using **Power Query** before being loaded into the Power BI data model.

The preparation process included:

- Reviewing and correcting column data types
- Cleaning inconsistent and incomplete values
- Preparing date fields for time-based analysis
- Organising geographic attributes
- Structuring the product hierarchy
- Creating relationships between sales and descriptive tables
- Preparing numerical fields for aggregation
- Optimising the dataset for interactive reporting

---

## 🏗️ Data Model

The project uses a dimensional modelling approach centred around an international sales fact table.

```text
                         Date
                           |
                           |
Geography -------- International Sales -------- Product
                           |
                           |
                     Manufacturer
```

### Fact Table

The central sales table contains transactional measures such as:

- Revenue
- Units sold
- Date references
- Product references
- Geographic references
- Manufacturer references

### Dimension Tables

- **Date:** Supports year-based and time-series analysis
- **Geography:** Contains hemisphere, country and state attributes
- **Product:** Contains category, segment and product hierarchies
- **Manufacturer:** Contains manufacturer-level descriptive information

This structure enables efficient filtering and consistent analysis across all dashboard pages.

---

## 📐 DAX Measures

The dashboard uses DAX measures to calculate and compare business performance.

Core measures include:

- **Total Revenue**
- **Previous-Year Revenue**
- **Revenue Growth**
- **Units Sold**
- **Revenue Contribution Percentage**

A simplified representation of the measure logic is shown below:

```DAX
Total Revenue =
SUM('International Sales'[Revenue])
```

```DAX
Units Sold =
SUM('International Sales'[Units])
```

```DAX
Previous-Year Revenue =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR('Date'[Date])
)
```

```DAX
Revenue Growth =
DIVIDE(
    [Total Revenue] - [Previous-Year Revenue],
    [Previous-Year Revenue],
    0
)
```

```DAX
Revenue Contribution % =
DIVIDE(
    [Total Revenue],
    CALCULATE(
        [Total Revenue],
        ALLSELECTED()
    ),
    0
)
```

> The exact table and column names may differ slightly within the Power BI model.

---

## 📊 Visualisations

The dashboard uses a combination of visualisations to communicate performance clearly.

### KPI Cards

Display the main performance indicators:

- Total revenue
- Units sold
- Previous-year revenue
- Revenue growth

### Revenue Growth Chart

Combines revenue and growth measures to show how business performance changes across years.

### Bar Charts

Compare sales performance across:

- Product segments
- Manufacturers
- Markets and geographic groups

### Donut Charts

Show proportional revenue contribution by:

- Product category
- Product segment
- Manufacturer

### Geographic Map

Displays revenue distribution across different countries and supports geographic performance analysis.

### Performance Matrix

Provides detailed comparisons using:

- Revenue
- Revenue contribution
- Previous-year revenue
- Growth
- Units sold

### KPI and Gauge Visuals

Compare current performance against previous-year results or performance targets.

### Interactive Slicers

Allow users to filter the report by:

- Year
- Country
- Product category
- Manufacturer

### Page Navigation

Enables smooth movement between the Market, Product and Manufacturer analysis pages.

---

## 🔍 Business Insights Supported

The dashboard enables users to identify:

- Markets generating the highest revenue
- Geographic areas with stronger or weaker growth
- Product categories contributing the most revenue
- High-performing product segments
- Manufacturers responsible for the largest sales contribution
- Differences between current and previous-year performance
- Revenue concentration across markets and product groups
- Opportunities for sales growth and portfolio optimisation

The interactive filters allow these insights to be explored at different levels of detail.

---

## 🛠️ Tools and Technologies

| Technology | Purpose |
|---|---|
| Power BI Desktop | Dashboard development and interactive reporting |
| Power Query | Data cleaning and transformation |
| DAX | KPI creation and business calculations |
| Dimensional Modelling | Organisation of analytical data |
| Bing Maps | Geographic sales visualisation |
| GitHub | Version control and project documentation |
| Git LFS | Management of the Power BI project file |

---

## 💡 Skills Demonstrated

- Business intelligence development
- Sales performance analysis
- Data cleaning and transformation
- Power Query
- DAX measure development
- Dimensional data modelling
- Year-over-year analysis
- Product portfolio analysis
- Market and geographic analysis
- Manufacturer performance analysis
- Interactive dashboard development
- KPI design
- Data visualisation
- Data storytelling

---

## 📁 Repository Structure

```text
vanarsdel-sales-performance-dashboard/
│
├── README.md
├── VanArsdel-Sales-Performance-Dashboard.pbix
├── .gitattributes
├── .gitignore
│
└── assets/
    ├── market-analysis.png
    ├── product-analysis.png
    └── manufacturer-analysis.png
```

---

## 🚀 How to Use the Dashboard

### 1. Clone the repository

```bash
git clone https://github.com/Muhammad-Siraj-Bilal/vanarsdel-sales-performance-dashboard.git
```

### 2. Open the repository folder

```bash
cd vanarsdel-sales-performance-dashboard
```

### 3. Install Git LFS

```bash
git lfs install
```

### 4. Download the Power BI file

```bash
git lfs pull
```

### 5. Open the dashboard

Open the following file using **Microsoft Power BI Desktop**:

```text
VanArsdel-Sales-Performance-Dashboard.pbix
```

Use the slicers, page navigator and interactive visuals to explore market, product and manufacturer performance.

> Microsoft Power BI Desktop is required to open and interact with the PBIX file.

---

## 🔮 Potential Future Improvements

The project could be extended through:

- Sales forecasting
- Target-versus-actual performance analysis
- Profit and margin analysis
- Customer segmentation
- Regional drill-through pages
- Product-level tooltip pages
- Automated anomaly detection
- Monthly and quarterly performance views
- Power BI Service deployment
- Row-level security
- Mobile dashboard optimisation
- Integration with live sales data

---

## 📚 Project Context

This project was developed to demonstrate the application of Power BI for commercial and sales performance analysis.

It focuses on converting structured sales data into actionable insights using market, product and manufacturer perspectives.

---

## 👤 Author

**Muhammad Siraj Bilal**

- GitHub: [Muhammad-Siraj-Bilal](https://github.com/Muhammad-Siraj-Bilal)
- Repository: [VanArsdel Sales Performance Dashboard](https://github.com/Muhammad-Siraj-Bilal/vanarsdel-sales-performance-dashboard)

---

## ⭐ Support

If you found this project useful or interesting, please consider giving the repository a **star**.
