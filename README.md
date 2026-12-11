# Supply Chain & Fleet Logistics Delay Analytics (Excel 2010)

 

An end-to-end fleet logistics and delivery delay analysis project built in **Microsoft Excel 2010**, analyzing **1,000 shipments** across 10 trucks to identify delay root causes, traffic bottlenecks, waiting-time tiers, and stockout risk exposure.

 

## Executive Dashboard Preview

 

![Supply Chain & Logistics Analytics Dashboard](03_Dashboard_Preview/dashboard.png)

 

## Key Performance Indicators (KPIs)

 

| Metric | Value | Business Context |

| :--- | :--- | :--- |

| **Total Shipments** | **1,000** | Complete shipment volume analyzed after data quality validation |

| **Delay Rate** | **56.6%** | Over half of all shipments experienced delivery delays |

| **Avg Wait Time** | **35.06 mins** | Mean waiting duration across all fleet dispatches |

| **Stockout Risk Orders** | **261** | Orders flagged at high risk of inventory stockout |

| **Delayed Order Value** | **1,70,059** | Total revenue value tied up in delayed shipments |

 

## KPI & Business Analysis Breakdown

 

![KPI & Business Analysis](03_Dashboard_Preview/kpi_business_analysis.png)

 

## Key Analytical Insights

 

* **Primary Delay Drivers:** Weather (**151** delayed shipments) and non-attributed operational gaps (**147**) account for the largest share of delays, followed by Traffic (**135**) and Mechanical Failure (**133**).

* **Traffic Impact:** Heavy traffic produces the highest concentration of delayed shipments compared to Clear and Detour routes.

* **Waiting Time Distribution:** **48%** of shipments fall into the Moderate wait tier (`16–35 mins`), **42%** in the High wait tier (`>35 mins`), and only **10%** in the Short wait tier (`<=15 mins`).

* **Fleet-Level Bottlenecks:** `Truck_10` recorded the highest delay count (**68**), while `Truck_7` (`36.73 mins`) and `Truck_4` (`36.86 mins`) experienced the longest average wait times.

 

## Repository Structure

 

* `01_Dataset/` — Raw smart logistics dataset (CSV)

* `02_Excel_Workbook/` — Complete Excel 2010 workbook (`Raw Data`, `Cleaned Data`, `Data Quality Log`, `Data Dictionary`, Pivots, KPIs & `Dashboard`)

* `03_Dashboard_Preview/` — High-resolution dashboard and KPI analysis screenshots

* `README.md` — Project documentation and findings

 

## Tools & Excel Techniques Used

 

* **Data Cleaning & Validation:** Dedicated `Raw Data`, `Cleaned Data`, `Data Quality Log`, and `Data Dictionary` tabs.

* **Dynamic Formulas:** `COUNTIFS`, `SUMIFS`, `AVERAGEIFS`, and conditional logic for KPI cards and stockout risk flags.

* **Interactive Visuals:** PivotTables, PivotCharts (Horizontal Bar, 100% Stacked Column, Doughnut, and Dual-Series

Bar), and a connected `Asset_ID` Slicer.
