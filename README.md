# iPhone 14 vs iPhone 15 Sales Analysis Dashboard

## Overview

This project is an interactive Power BI dashboard designed to analyze and compare the sales performance of iPhone 14 and iPhone 15 across multiple countries and stores. The dashboard provides insights into sales trends, store performance, and year-over-year comparisons using aggregated sales data.

## Dataset

The project uses three tables:

### 1. dim_stores

Contains information about stores.

* **store_id** – Unique identifier for each store
* **country_name** – Country where the store is located

### 2. fact_sales_iPhone14

Aggregated sales data for iPhone 14 (2022).

* **month** – Month and year (Sep_22, Oct_22, Nov_22)
* **store_id** – Store identifier
* **iphone14** – Sales quantity

### 3. fact_sales_iPhone15

Aggregated sales data for iPhone 15 (2023).

* **month** – Month and year (Sep_23, Oct_23, Nov_23)
* **store_id** – Store identifier
* **iphone15** – Sales quantity

## Objectives

* Compare sales performance of iPhone 14 and iPhone 15.
* Analyze sales trends across different months.
* Identify top-performing countries and stores.
* Generate insights through interactive visualizations.

## Tools & Technologies

* Power BI
* Data Modeling
* DAX
* Data Visualization

## Dashboard Features

* Sales comparison between iPhone 14 and iPhone 15
* Country-wise sales analysis
* Store-wise performance tracking
* Monthly sales trend visualization
* Interactive filters and slicers


## Learning Outcomes

Through this project, I gained hands-on experience in building interactive dashboards, creating relationships between tables, performing comparative sales analysis, and presenting business insights using Power BI.
