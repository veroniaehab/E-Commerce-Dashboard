 E-Commerce Dashboard | Power BI

An interactive Power BI dashboard analyzing e-commerce sales performance — covering revenue, orders, quantities, customers, and payment behavior across products, geography, and time.

Preview
<img width="1470" height="806" alt="Dashboard" src="https://github.com/user-attachments/assets/e86dff36-756d-4db7-b8a9-7d48dbd67e6f" />
<img width="1526" height="809" alt="Dashboard2" src="https://github.com/user-attachments/assets/0eb7b172-a6be-4564-81d6-680a77c04d50" />

Project Overview

This project transforms raw e-commerce transaction data into a single-page, KPI-driven dashboard that lets stakeholders track sales performance and spot month-over-month trends at a glance.

Key questions the dashboard answers:

What are total sales, orders, quantities sold, and customer count — and how do they compare to the previous month?
Which product categories and payment methods drive the most revenue?
How is revenue distributed across countries/continents?
How does performance trend over time (month by month)?

Data Model

The report uses a star schema with one fact table and several dimension tables, connected through single-direction relationships.
<img width="1280" height="726" alt="Data Modeling" src="https://github.com/user-attachments/assets/4f2cfcb5-7343-4c80-9c49-ce78ea3c3029" />
TableTypeDescriptionecommerce_dataFactOrder-level transactions: Order ID, Date, Customer ID, Product, Quantity, Price, Total Sale Amount, Payment Method/Status, CountryDim ProductDimensionProduct ID, Product Name, Category, imageDim GeographyDimensionCountry, Continent, imageDim Payment MethodDimensionPayment Method lookupDim Payment StatusDimensionPayment Status lookupProduct ImagesDimensionProduct images used for visualsCountry FlagsDimensionCountry flag imagesMeasures (2)Measures tableDedicated table holding all DAX measures

Relationships:


ecommerce_data[Product ID] → Dim Product[Product ID] (M:1)
ecommerce_data[Payment Method] → Dim Payment Method[Payment Method] (M:1)
ecommerce_data[Payment Status] → Dim Payment Status[Payment Status] (M:1)
ecommerce_data[Product Name] → Product Images[Product Name] (M:1)
ecommerce_data[Dim Geography.Geography ID] → Dim Geography[Geography ID] (M:1)

DAX Measures

All measures are centralized in a dedicated Measures table for clean organization.

Core KPIs

daxTotal Sales   = SUM(ecommerce_data[Total Sale Amount])
Total Qty     = SUM(ecommerce_data[Quantity])
# Orders      = COUNT(ecommerce_data[Order ID])
# Customers   = DISTINCTCOUNT(ecommerce_data[Customer ID])
# Product     = DISTINCTCOUNT('Dim Product'[Product ID])

Month-over-Month Comparison

Each KPI has a matching "Previous Month" and "Growth %" measure, e.g.:

daxTotal Sales PV_M = CALCULATE([Total Sales], PREVIOUSMONTH(DimDate[Date]))

Sales Growth = DIVIDE([Total Sales] - [Total Sales PV_M], [Total Sales PV_M])

The same pattern (PV_M + Growth) is applied to Sales, Quantity, Orders, and Customers.

Conditional Formatting Helpers

Dynamic colors that turn KPI cards green/red based on growth direction:

daxSales Color = IF([Sales Growth] > 0, "Green", "Red")

Applied similarly for Total Qty Color, Orderss Color, and Customer Color.

Month Slicer Logic

daxMonth Switch =
SWITCH(
    SELECTEDVALUE('Monther'[Monther]),
    1, "Jan", 2, "Feb", 3, "Mar", 4, "Apr",
    5, "May", 6, "Jun", 7, "Jul", 8, "Aug",
    9, "Sep", 10, "Oct", 11, "Nov", 12, "Dec"
)

Used with a Month Highlight Color measure to visually highlight the currently selected month in a custom slicer.
<img width="1628" height="362" alt="KPI Example" src="https://github.com/user-attachments/assets/c0ae66db-5e99-487d-8340-55dea63868bc" />

Dashboard Features
KPI Cards — Total Sales, Total Qty, # Orders, # Customers with month-over-month growth indicators
Category Breakdown (Donut Chart) — Sales distribution by product category
Monthly Trend (Clustered Column Chart) — Sales/Qty performance over time
Interactive Month Slicer — Custom-built with dynamic highlight color
Geography Slicer — Filter by country
Detail Table — Order-level or product-level breakdown

Tools & Techniques Used
Power Query (M) — Data import and cleaning from CSV sources
Data Modeling — Star schema design with fact/dimension tables
DAX — Time intelligence (PREVIOUSMONTH), conditional logic (SWITCH, IF), dynamic formatting
Power BI Desktop — Report design and visualization

How to Use


Clone this repository
Open E-Commerce_Dashboard_Veronia_Ehab.pbix in Power BI Desktop
Explore the KPI cards, slicers, and charts on the Dashboard page
bashgit clone

Author

Veronia Ehab
Business Information Systems (BIS) Student | Aspiring Data Analyst / AI-ML
LinkedIn: <!--https://www.linkedin.com/in/veronia-ehab-132a27388 -->
