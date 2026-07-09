# Automate-data-cleaning-and-reporting-workflows.
# 📊 Data Cleaning & Reporting Automation using Power BI

## 📌 Project Overview

This project demonstrates an automated data cleaning and reporting workflow using Microsoft Power BI. The primary objective is to transform raw sales data into meaningful business insights through data preprocessing, DAX calculations, and interactive dashboard visualizations. The project showcases how Power Query and Power BI can automate repetitive data preparation tasks while generating reports that update automatically whenever the source data changes.

The workflow begins with importing an Excel sales dataset into Power BI. Using Power Query Editor, the data is cleaned by removing duplicate records, handling missing values, correcting data types, and preparing the dataset for analysis. A custom **Total Sales** column is created using Quantity × Price, ensuring accurate revenue calculations. These transformation steps are saved, allowing Power BI to automatically repeat them whenever the dataset is refreshed.

The cleaned dataset is then used to build an interactive dashboard containing KPI cards, charts, tables, and slicers. The dashboard enables users to monitor sales performance, compare products, analyze city-wise sales, and observe daily sales trends. Dynamic filtering allows users to explore the data based on specific dates, cities, and products.

---

# 🎯 Objectives

- Automate data cleaning using Power Query.
- Remove duplicate records.
- Handle missing values efficiently.
- Generate automated reports and dashboards.
- Visualize business performance using interactive charts.
- Reduce manual reporting effort through automated refresh.

---

# 🛠️ Technologies Used

- Microsoft Power BI
- Power Query Editor
- DAX (Data Analysis Expressions)
- Microsoft Excel

---

# 📂 Dataset

The project uses a sample sales dataset stored in an Excel workbook.

Dataset includes:

- Order ID
- Customer Name
- City
- Product
- Quantity
- Price
- Date

---

# 🧹 Data Cleaning Process

The following preprocessing steps were performed using Power Query Editor:

- Imported Excel dataset into Power BI.
- Promoted the first row as column headers.
- Corrected column data types.
- Removed duplicate records.
- Replaced missing customer names with "Unknown".
- Replaced missing prices with default values.
- Verified data consistency.
- Created a custom **Total Sales** column using:

```
Total Sales = Quantity × Price
```

- Loaded the cleaned dataset into Power BI.

These transformations are automatically applied every time the dataset is refreshed.

---

# 📈 Dashboard Features

The dashboard includes the following visualizations:

### KPI Cards

- Total Revenue
- Total Orders
- Average Sales
- Highest Sale
- Lowest Sale

### Charts

- Product-wise Sales (Column Chart)
- City-wise Sales Distribution (Pie Chart)
- Daily Sales Trend (Line Chart)

### Table

Sales Details including:

- Order ID
- Customer
- City
- Product
- Quantity
- Price
- Total Sales

### Interactive Slicers

- Date
- Product
- City

These slicers allow users to dynamically filter all dashboard visuals.

---

# 📊 DAX Measures

The following DAX measures were created:

```DAX
Total Revenue = SUM(Sales[Total Sales])

Total Orders = COUNT(Sales[Order ID])

Average Sales = AVERAGE(Sales[Total Sales])

Highest Sale = MAX(Sales[Total Sales])

Lowest Sale = MIN(Sales[Total Sales])
```

---

# ⚡ Automation Workflow

The automation process consists of the following steps:

1. Update the Excel dataset.
2. Open the Power BI report.
3. Click **Refresh**.
4. Power Query automatically executes all cleaning steps.
5. DAX measures recalculate automatically.
6. Dashboard visuals update instantly.

This workflow eliminates repetitive manual data cleaning and reporting tasks.

---

# 📷 Dashboard Preview

The dashboard contains:

- KPI Cards
- Product Sales Analysis
- City-wise Sales Distribution
- Daily Sales Trend
- Interactive Filters
- Sales Details Table


# 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the `.pbix` file using Microsoft Power BI Desktop.
3. Ensure the Excel dataset path is correct.
4. Click **Refresh**.
5. Explore the interactive dashboard using the slicers.

---

# 💡 Key Features

- Automated data cleaning
- Duplicate removal
- Missing value handling
- Custom calculated columns
- Interactive KPI dashboard
- Dynamic filtering
- Automated report refresh
- Easy-to-understand visualizations

---

# 📌 Learning Outcomes

Through this project, the following skills were demonstrated:

- Data preprocessing using Power Query
- Data transformation techniques
- DAX measure creation
- Interactive dashboard development
- Report automation in Power BI
- Business data visualization
- Data-driven decision making

---

# 🔮 Future Enhancements

- Connect to SQL Server or MySQL database.
- Enable scheduled cloud refresh using Power BI Service.
- Integrate real-time streaming datasets.
- Add forecasting and predictive analytics.
- Create role-based dashboards.
- Include advanced business KPIs.

---


Electrical & Electronics Engineering Student

Skills:
- Power BI
- Microsoft Excel
- Data Analytics
- DAX
- Power Query
- Python
- MATLAB
