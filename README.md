# 🍽️ Swiggy Food Delivery Data Analysis Dashboard

## 📌 Project Overview

This project presents a professional **Excel-based data analysis dashboard** built using Swiggy food delivery data.  
The goal of this project is to analyze food delivery performance across different cities, states, time periods, restaurants, categories, and food types.

The analysis was primarily performed in **Microsoft Excel** using PivotTables, formulas, and dashboard visuals.  
Additionally, the same analysis was validated using **Python libraries** to ensure accuracy and consistency of the results.

## 📊 Dataset Overview

The dataset contains food/menu-order level information from Swiggy.

Key columns used in the analysis include:

- 🏙️ State and City
- 📅 Order Date, Week, Quarter, and Day
- 🍴 Restaurant Name and Location
- 🧾 Category and Dish Name
- 💰 Price (INR)
- ⭐ Rating
- 👥 Rating Count
- 🥗 Food Type

Additional calculated fields such as **Week**, **Quarter**, **Day**, and **Food Type** were created using Excel formulas.

## 🚀 Dashboard Features

The Excel dashboard includes:

- 📌 KPI cards for total sales, total orders, AOV, ratings, and rating count
- 📈 Monthly sales trend analysis
- 📅 Weekday-wise sales comparison
- 🥗 Veg vs Non-Veg food type analysis
- 🗺️ State-wise sales performance
- 🏙️ Top city sales comparison
- 📊 Weekly sales trend
- 🧮 Quarter-wise sales, orders, and ratings summary

## 📈 Key Metrics

| Metric | Value |
|---|---:|
| Total Sales | ₹53.01M |
| Total Orders / Items | 197.43K |
| Average Order Value | ₹268.51 |
| Average Rating | 4.34 |
| Total Rating Count | 5.59M |

## 🐍 Python Validation

To make the analysis more reliable, the same calculations were also validated using Python libraries.

Python was used to verify:

- Total sales
- Total order count
- Average order value
- Average rating
- Rating count
- Monthly sales trend
- State-wise and city-wise sales summaries
- Food type level calculations

### Python Libraries Used

- `pandas` for data cleaning and aggregation
- `numpy` for numerical validation
- `matplotlib` / `seaborn` for optional visual comparison
- `openpyxl` for reading Excel files, if required

This validation helped confirm that the Excel PivotTable outputs and dashboard KPIs matched the Python-generated results.

## 💡 Key Insights

- Bengaluru is one of the top-performing cities by sales.
- The dashboard highlights sales trends across months, weeks, and weekdays.
- State-wise analysis helps identify strong regional markets.
- Food type analysis gives a quick view of Veg and Non-Veg contribution.
- Rating and rating count metrics help understand customer engagement.
- Python validation confirms that the Excel-based calculations are consistent and reliable.

## 🗂️ Workbook Structure

The Excel workbook contains the following sheets:

| Sheet Name | Description |
|---|---|
| `Swiggy Data` | Raw and enriched dataset |
| `Analysis` | PivotTables and supporting calculations |
| `Dashboard` | Final visual dashboard and KPI summary |

## 🛠️ Tools Used

- Microsoft Excel
- Excel Tables
- PivotTables
- Pivot Charts
- Excel Formulas
- Python
- Pandas
- NumPy
- Matplotlib / Seaborn / Plotly
  

## 📌 How To Use

1. Open the Excel workbook.
2. Go to the `Dashboard` sheet to view the final analysis.
3. Use the `Analysis` sheet to explore PivotTables and calculations.
4. Use filters in the `Swiggy Data` sheet to analyze specific states, cities, restaurants, or food categories.
5. Refresh PivotTables if the dataset is updated.
6. Optionally, run the Python validation script/notebook to cross-check the Excel results.

## 📎 Repository Contents

```txt
Swiggy-Food-Delivery-Analysis/
│
├── Swiggy Dashboard.xlsx
├── Python Validation.ipynb
└── README.md
