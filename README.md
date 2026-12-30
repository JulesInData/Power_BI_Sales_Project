# Sales Performance Dashboard in Power BI

A four-page interactive report that shows where sales and profit come from, by product, region and customer. It's built on a star schema with DAX measures.

**[Download the .pbix file](https://github.com/JulesInData/Luxdev_DataAnalytics_Projects/blob/main/PowerBI_Project.pbix)** and open it in Power BI Desktop to explore the report. I built it during the LuxDevHQ data analytics programme.

<img width="1584" alt="Main dashboard page with KPI cards and sales charts" src="https://github.com/user-attachments/assets/8329a510-45e3-40c6-9f55-58e65c733d1f" />

## Questions it answers

- How much are we selling, and how much of it is profit?
- Which countries and cities bring in the most revenue?
- Which products and categories lead sales?
- Which customers bring in high revenue at a low margin?

## Report pages

### 1. Dashboard

KPI cards for total sales, total profit and profit margin, with sales by product, country and category. Slicers filter by country and product category.

### 2. Regional analysis

An ArcGIS map of revenue by country and region, with a city slicer.

<img width="1599" alt="Regional analysis page with a map of revenue" src="https://github.com/user-attachments/assets/fe16bc38-5f38-4488-9c71-f2aa5501622b" />

### 3. Product analysis

A treemap of sales by product, filtered by category.

<img width="1522" alt="Product analysis page with a treemap of sales" src="https://github.com/user-attachments/assets/800463c2-1926-40b4-8c03-15defac1ad01" />

### 4. Customer insights

Revenue as columns and profit margin as a line for each customer, which makes high-revenue, low-margin customers easy to spot.

<img width="1582" alt="Customer insights page comparing revenue and margin" src="https://github.com/user-attachments/assets/87fa0ce8-6eac-4e07-98ba-505aac1c2038" />

## Data model

A star schema: one fact table joined many-to-one to three dimension tables.

| Table | Holds |
|---|---|
| `Facts_Table` | Transactions: sales amount and profit |
| `Dim_Products` | Product name and category |
| `Dim_Customers` | Customer name, country, region and city |
| `Dim_Date` | Date hierarchy |

<img width="1515" alt="Star schema in the Power BI model view" src="https://github.com/user-attachments/assets/1420eeec-c4f0-4325-bc19-6d45d2d91838" />

## Key measures

```dax
Total Revenue = SUM(Facts_Table[SalesAmount])

Total Profit = SUM(Facts_Table[Profit])

% Profit Margin = DIVIDE([Total Profit], [Total Revenue], 0)

USD_Total Sales = SUMX(Facts_Table, Facts_Table[SalesAmount] * [Exchange Rate])
```

## Tools

Power BI Desktop, Power BI Service, DAX, Power Query, ArcGIS Maps for Power BI
