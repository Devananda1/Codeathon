# Power BI Sales Data Analysis

## Project Overview
This project focuses on analysing customer order and sales information using Microsoft Power BI. The objective is to clean the dataset, create meaningful visualizations and use DAX calculations to identify important business insights.

## Dataset
**File:** `SalesData_1000Rows_WithIssues_copy.csv`

The dataset contains customer order information, including:
- Order ID
- Order Date
- Customer Name
- Region
- Product
- Category
- Quantity
- Unit Price
- Sales
- Cost
- Profit

## Tools and Technologies
- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- CSV Dataset

## Data Cleaning and Preparation
The following data cleaning operations were performed using Power Query Editor:

1. Imported the CSV dataset into Power BI.
2. Changed the OrderDate column to Date data type.
3. Removed duplicate rows.
4. Handled missing text values by replacing them with "Unknown".
5. Handled missing numerical values using appropriate calculations based on available data.
6. Managed missing order dates.
7. Removed unnecessary temporary columns.
8. Loaded the cleaned dataset into the Power BI model.

## Data Visualizations

### 1. Order Distribution by Region
A pie chart representing the distribution of customer orders across different regions.

### 2. Top 5 Trending Products
A column chart displaying the five most frequently ordered products based on order count.

### 3. Profit Trend Over Time
A line chart illustrating changes in profit across different years.

## DAX Calculations

### 1. Calculated Table – EastRegionOrders
Created a calculated table using the FILTER function to display only orders belonging to the East region.

### 2. Calculated Column – ProfitCostDifference
Calculated the difference between Profit and Cost for each order.

Formula:
```dax
ProfitCostDifference = [Profit] - [Cost]
```

### 3. Calculated Measure – TotalProfit
Calculated the total profit earned across all orders.

Formula:
```dax
TotalProfit = SUM([Profit])
```

## Key Insights
- The East region recorded the highest order share.
- Monitor and Laptop were the two most frequently ordered products.
- Profit fluctuated over time, showing variations in business performance.
- Regional order distribution was relatively balanced.

## Conclusion
This project demonstrates the use of Power BI for data cleaning, data transformation, visualization and analysis. The combination of Power Query and DAX helped transform raw sales data into meaningful business insights that support data-driven decision-making.

## Project Files
- `Codeathon assignment.pbix` – Power BI report containing the visualizations and DAX calculations.
- `SalesData_1000Rows_WithIssues_copy.csv` – Original dataset.
