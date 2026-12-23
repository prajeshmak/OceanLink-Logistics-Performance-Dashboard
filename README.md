# OceanLink Logistics | End-to-End Logistics Analytics

**An end-to-end business intelligence case study for maritime shipping, container logistics, operational performance and financial profitability.**

**SQL Server · Python · Pandas · NumPy · Power BI · DAX · Power Query**

**Reporting period:** January 2023 – December 2025  
**Data snapshot:** 31 December 2025  
**Author:** Prajesh Makootan

> OceanLink Global Logistics is a fictional company. This portfolio project uses a synthetic, reproducible logistics dataset; its findings are illustrative and do not represent any real shipping company's performance.

## Project overview

OceanLink needs a consolidated view of shipment reliability, carrier performance, trade lane profitability, equipment utilization, customer profitability, and demurrage and detention recovery. Operational and financial records are stored at different levels of detail, making reliable reporting difficult without cleaning, reconciliation and a carefully designed data model.

This project demonstrates a complete analytics workflow: defining business requirements, acquiring and preparing data, developing SQL analytics views, performing logistics-specific analysis in Python, and designing a seven-page interactive Power BI report to support management decisions.

## Business objectives

- Monitor shipment volumes, completion, delivery reliability and transit efficiency.
- Compare route profitability and carrier performance using meaningful benchmarks.
- Identify unusually high operating costs and prioritize the leading recorded delay reasons.
- Measure loaded container utilization while accounting for incomplete movement information.
- Classify customers by profitability and identify charge recovery opportunities.
- Provide consistent metrics, traceable definitions and actionable management insights.

## Technology stack

| Technology | Application |
|---|---|
| SQL Server / T-SQL / SSMS | Raw data ingestion, cleaning, relational modelling, validation, analytics views and SQL EDA |
| Python / Jupyter Notebook | Advanced analysis, feature engineering, validation and analytical exports |
| Pandas / NumPy | Data transformation, aggregation, percentile scoring and statistical calculations |
| Matplotlib | Exploratory charts and analytical visualization |
| SQLAlchemy / pyodbc | SQL Server-to-Python connectivity |
| Power BI / Power Query / DAX | Semantic modelling, interactive reporting, measures, slicers and navigation |

## Project architecture

```mermaid
flowchart LR
    A[Business requirements] --> B[Synthetic logistics CSVs]
    B --> C[SQL Server raw schema]
    C --> D[Clean relational tables]
    D --> E[SQL analytics views]
    E --> F[Python advanced analysis]
    F --> G[Power BI-ready CSVs]
    G --> H[Power BI semantic model]
    H --> I[Seven-page report]
```

## Dataset

The dataset contains 12 source tables covering shipment, equipment, customer and financial activities. Exact duplicate rows, inconsistent formatting and missing values were deliberately introduced to simulate data-quality challenges.

| Source table | Raw rows | Expected logical records |
|---|---:|---:|
| Shipments | 123,414 | 120,000 |
| Container movements | 219,216 | 216,488 |
| Shipment events | 961,767 | 952,212 |
| Containers | 11,367 | 11,316 |
| Invoices | 115,662 | 113,625 |
| Shipment costs | 415,409 | 410,482 |
| Demurrage and detention | 114,646 | 113,293 |
| Customers | 4,527 | 4,500 |
| Trade lanes | 176 | 176 |
| Ports | 24 | 24 |
| Carriers | 12 | 12 |
| Exchange rates | 252 | 252 |
| **Total** | **1,966,472** | **1,942,380** |

The generator's source manifest identifies **24,092 exact duplicate rows** across the raw data. The analysis-ready shipment extract contains **120,000 unique bookings** and **4,362 identified customers with bookings** (not all 4,500 customer master records).

## End-to-end implementation

### 1. Business requirements and data acquisition

- Defined the project scope, stakeholders' reporting needs, business questions, KPI definitions and acceptance criteria in the BRD.
- Acquired a reproducible synthetic dataset with shipment, container, movement, event, invoice, cost, charge and reference tables.

### 2. SQL Server: cleaning, modelling and exploratory analysis

- Imported 12 CSVs into the `raw` schema and preserved the original source data.
- Removed exact duplicates in a separate `clean` schema, normalized identifiers and categories, parsed mixed date formats, converted data types and retained unresolved missing values.
- Established primary and foreign keys, indexes and data-quality reconciliation checks.
- Created reusable `analytics` views, aggregating child transactions before joining to the shipment grain to avoid multiplying costs and revenue.
- Performed SQL-based exploratory analysis across 20 business questions, including volume, transit, delays, carriers, routes, customers, TEU and financial performance.

### 3. Python: advanced logistics analytics

| Method | Business application |
|---|---|
| Pareto analysis | Prioritize the recorded reasons contributing most to delayed shipments |
| Route-mix-adjusted benchmarking | Compare carrier actual on-time rates with expected lane-based performance |
| Percentile-based performance scoring | Assess trade lanes by reliability and margin, and carriers by adjusted and raw reliability |
| IQR anomaly detection | Flag high operating cost per TEU relative to the same lane and arrival-year peer group |
| Weighted interval-based utilization | Estimate loaded equipment utilization using available container-days and lower/upper bounds |
| Profitability segmentation | Classify identified customers by aggregate margin, profit and data sufficiency |
| Charge recovery analysis | Compare eligible, recovered and unrecovered demurrage/detention amounts |

For cost anomalies, the upper peer threshold is `Q3 + 1.5 × (Q3 − Q1)`. Comparison groups require sufficient observations and a positive IQR. Flagged shipments are investigation candidates, not proven errors.

Customer segments are business-defined **profitability bands**, not RFM or machine-learning clusters. The notebook exports 13 analytical CSV datasets plus an export manifest.

### 4. Power BI: semantic model and interactive report

- Imported the Python-generated analytical tables using Power Query.
- Built separate shipment, charge and equipment-month facts with shared dimensions where applicable, including calendars, customers, equipment type and ownership.
- Used DAX measures for weighted rates, matched profitability, carrier benchmark gaps, cumulative Pareto shares and charge recovery.
- Designed consistent navigation, filter controls, KPI cards, charts, tooltips and conditional formatting.
- Preserved the distinction between dynamic measures and fixed 2023–2025 Python scores, customer bands and asset snapshots.

## Power BI report pages

| Page | Dashboard | Purpose |
|---|---|---|
| 1 | Home & Navigation | Project overview and page navigation |
| 2 | Executive Overview | Business KPIs, booking trends, financial performance and carried TEU |
| 3 | Shipment Operations | Status breakdown, completion, booked vs carried TEU, ports and transit duration |
| 4 | Trade Lane & Finance | Route profit, reliability vs margin, loss-making shipments and high-cost review |
| 5 | Carrier & Delays | Adjusted carrier benchmarking, delay Pareto and late shipment volumes by port |
| 6 | Equipment Utilization | Weighted utilization bounds, equipment mix, ownership and known empty repositioning |
| 7 | Customers & Charges | Customer profitability bands, top customers, D&D recovery and unrecovered balances by port |

<!-- Add your actual report screenshots to screenshots/ and uncomment the relevant lines before publishing.
![Home and Navigation](screenshots/01-home.png)
![Executive Overview](screenshots/02-executive-overview.png)
![Shipment Operations](screenshots/03-shipment-operations.png)
![Trade Lane and Finance](screenshots/04-trade-lane-finance.png)
![Carrier and Delays](screenshots/05-carrier-delays.png)
![Equipment Utilization](screenshots/06-equipment-utilization.png)
![Customers and Charges](screenshots/07-customers-charges.png)
-->

## Key findings

The following results were reconciled against the analysis-ready export for the full reporting period.

| KPI | Result |
|---|---:|
| Shipment bookings | 120,000 |
| Completed shipments | 112,861 (94.05% of bookings) |
| Booked / carried TEU | 346,385 / 334,872 |
| Eligible arrivals | 112,953 |
| On-time arrival rate | 54.92% |
| Delayed shipments | 50,916 |
| Average delay among late shipments | 4.28 days |
| Matched revenue | $468.93M |
| Matched operating costs | $403.22M |
| Matched gross profit | $65.71M |
| Gross profit margin | 14.01% |
| Loss-making shipments | 26,761 (24.32% of fully priced completed shipments) |
| High-cost anomaly flags | 1,352 of 109,364 cost-evaluated shipments |
| Identified equipment assets | 11,316 |
| Loaded container utilization | 64.23%–64.33% |
| Identified customers | 4,362 |
| Matched eligible charges | $50.04M |
| Recovered / unrecovered charges | $35.59M / $14.45M |
| Charge recovery rate | 71.12% |

### Business insights and recommendations

- **Delivery reliability:** Port congestion, carrier schedule changes, weather and customs holds account for 84.14% of recorded late shipments. Prioritize mitigation based on impact and controllability.
- **Carrier benchmarking:** Northwind Container Lines outperformed its lane-adjusted benchmark by 2.59 percentage points. TidalBridge Shipping was 3.53 percentage points below its benchmark. Investigate scheduling and service patterns.
- **Route profitability:** Kochi → Los Angeles generated the highest matched gross profit (approximately $756.85K). Although all 176 routes recorded positive aggregate matched profit in the full period, 26,761 individual shipments were loss-making; review pricing and cost drivers at shipment level.
- **Equipment utilization:** Lower-estimate loaded utilization decreased from 72.19% in 2023 to 60.84% in 2025. Examine fleet growth, demand and equipment allocation rather than assuming all unallocated days are idle.
- **Customer profitability:** 2,845 identified customers met the 10% margin band, 713 had low margins, 77 were loss-making and 727 had insufficient data. Prioritize individual account reviews where appropriate.
- **Charge recovery:** $14.45M remained unrecovered at the snapshot. Kochi had the largest associated unrecovered amount (approximately $1.68M). Review collection and reconciliation processes.

## Data quality and analytical safeguards

- On-time performance uses eligible arrivals, not all bookings.
- Financial metrics use 110,019 fully priced completed shipments; missing revenue or cost values are not treated as zero.
- Charge recovery uses 112,503 comparable records; 790 other records are excluded. D&D is evaluated separately from shipment invoice revenue and direct operating costs.
- Customer counts exclude the 332 bookings without identified customer IDs, but those bookings remain in overall shipment totals.
- Equipment rates use total loaded days divided by total available days. Unallocated days include uncertain allocations; they are not necessarily confirmed idle time. Lower/upper estimates are interval bounds, not statistical confidence intervals.
- Carrier lane baselines and customer classifications use the full reporting period; these are descriptive comparisons, not causal estimates or predictions.
- The reporting date is 31 December 2025. Recent booking cohorts may be less mature, and recent charges have had less time to be recovered.

## Suggested repository structure

Organize the original project deliverables as follows. The report file and screenshot paths below are intended for your own Power BI artifacts.

```text
OceanLink-Logistics-Analytics/
├── README.md
├── docs/
│   └── OceanLink_Logistics_BRD.docx
├── data/
│   ├── OceanLink_Logistics_Raw_Dataset.zip
│   └── OceanLink_PowerBI_Ready.zip
├── sql/
│   ├── 01_create_database_and_raw_tables.sql
│   ├── 02_import_csv_files.sql
│   ├── 03_raw_data_quality.sql
│   ├── 04_clean_and_validate.sql
│   ├── 05_create_analytics_views.sql
│   └── 06_business_analysis.sql
├── python/
│   └── OceanLink_Segment_6_Advanced_Logistics_Analysis.ipynb
├── powerbi/
│   ├── OceanLink_Logistics.pbix
│   └── OceanLink_PowerBI_Theme.json
└── screenshots/
    ├── 01-home.png
    ├── 02-executive-overview.png
    ├── 03-shipment-operations.png
    ├── 04-trade-lane-finance.png
    ├── 05-carrier-delays.png
    ├── 06-equipment-utilization.png
    └── 07-customers-charges.png
```

## How to reproduce the project

**Prerequisites:** SQL Server 2017+ with SSMS, Python 3 with Jupyter, Microsoft ODBC Driver 17 or 18 for SQL Server, and Power BI Desktop.

1. Download the repository and extract the raw dataset ZIP. Preserve all 12 CSVs inside the `raw` folder.
2. In SSMS, execute SQL scripts 01–06 sequentially. In script 02, update the `@folder` variable to the server-accessible path of the extracted raw CSVs. Verify each script's output before continuing; do not repeat the raw import without resetting the database intentionally.
3. Install the Python dependencies:

   ```bash
   pip install pandas numpy matplotlib sqlalchemy pyodbc jupyter
   ```

4. Open the Segment 6 notebook in Jupyter. Set `SERVER` to your SQL Server instance and `DATABASE` to `OceanLink_Logistics`. Use your authorized authentication method and keep passwords out of source control.
5. Run the notebook cells in sequence. Confirm the validation checks and the `OceanLink_PowerBI_Ready/` export folder with its 13 datasets and manifest. Alternatively, extract the prepared export ZIP to explore the Power BI report.
6. Open the PBIX file after adding it to the repository, point its Power Query CSV connections to the extracted export folder, and refresh. If creating the report from scratch, import the shipment, charge, equipment and snapshot datasets and build the model and visuals described above.
7. Compare the report KPIs with the reconciliation figures in this README.

## Project outcome

This project demonstrates the transformation of approximately 1.97 million raw logistics records into a validated analytical pipeline and a management-focused report design.

It showcases practical skills in requirements analysis, data cleaning, relational databases, analytical feature engineering, statistical methods, BI modelling, DAX, dashboard design and translating business findings into recommendations.

## Author

**Prajesh Makootan**  
Data Analytics & Business Intelligence Portfolio
