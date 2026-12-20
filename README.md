# FMCG Sales Performance Dashboard | Power BI

I built this project to analyse sales performance for a fictional Indian FMCG company using 18 months of data, from January 2025 to June 2026.

The report brings together primary and secondary sales, target achievement, product performance, and distributor and sales-team results. It is designed to help users explore where sales are coming from, which products are performing well, and where the business may need to investigate further.

The project includes three interactive report pages, a star-schema data model, Power Query transformations, and DAX measures.

---

## Table of contents

1. [Business problem](#business-problem)
2. [Dashboard preview](#dashboard-preview)
3. [Key findings](#key-findings)
4. [Report pages](#report-pages)
5. [Data and data model](#data-and-data-model)
6. [DAX measures](#dax-measures)
7. [Project process](#project-process)
8. [Tools and technologies](#tools-and-technologies)
9. [How to open the project](#how-to-open-the-project)
10. [Repository structure](#repository-structure)
11. [Future improvements](#future-improvements)
12. [Contact](#contact)

---

## Business problem

An FMCG sales team typically needs to combine information from several sources to understand how the business is performing. This dashboard brings key sales and distribution metrics together so users can investigate questions such as:

- How are **primary sales** (company to distributor) and **secondary sales** (distributor to retailer) changing over time?
- Is the business meeting its sales targets?
- Which categories, brands, and SKUs contribute most to sales?
- How does performance vary across states, zones, and sales channels?
- Which Area Sales Managers (ASMs) and distributors are meeting their targets?
- What does outlet coverage look like?

I organised the report into three pages, with a financial-year slicer available on each page.

## Dashboard preview

The screenshots below show the three report pages with the financial-year filter set to **FY2026–27**. The Executive Summary page displays primary sales of **65.85M** and secondary sales of **74.47M** for the selected period.

### Executive Summary

![Executive Summary dashboard](images/01_executive_summary.png)

### Product Analysis

![Product Analysis dashboard](images/02_product_analysis.png)

### Distributor Analysis

![Distributor Analysis dashboard](images/03_distributor_analysis.png)


## Key findings

The findings below are based on the project dataset for January 2025 to June 2026. The dashboard screenshots above show a selected FY2026–27 view (April–June 2026), so their displayed KPIs are for that filter selection rather than the full 18-month period.

| KPI | Result |
|---|---:|
| Primary sales (net) | **358.7M** |
| Secondary sales | **404.3M** |
| Units sold (primary) | **12.8M** |
| Average selling price | **28.0 per unit** |
| Primary target achievement | **96.7%** (against a target of 370.8M) |
| Sell-through (secondary sales / primary sales) | **112.7%** |
| Outlets billed | **70.3%** of total outlets |
| Scheme discount | **5.5%** of gross value |

### What stood out in the analysis

1. **Primary sales increased year on year.** Sales for January–June 2026 were 123.6M, compared with 113.1M for the same period in 2025, an increase of 9.4%. The dataset also shows higher-sales periods around April–May and October–November, with November 2025 recording the highest monthly primary sales at 24.6M.
2. **Tulsi Tea is the largest brand, but its sales declined.** It contributed 79.1M, or around 22% of primary sales, but declined by 11.7% in January–June 2026 compared with the same period in 2025. Beverages also declined by 7.4% over that comparison period.
3. **Swaad Masala showed strong growth.** It was the second-largest brand, with sales of 73.9M, and grew by 24.3%. The two largest brands together contributed around 43% of revenue, so changes in their performance have a noticeable effect on the overall result.
4. **Foods was the largest category.** It accounted for 37% of primary sales, followed by Personal Care and Beverages at around 26% each, and Home Care at 10%. Foods, Home Care, and Personal Care grew by 18.3%, 18.1%, and 14.0%, respectively.
5. **Sales were concentrated in a few states.** Maharashtra contributed 20.6% of sales. The top three states—Maharashtra, West Bengal, and Karnataka—accounted for 44%. The West zone had the largest share at 32%.
6. **No ASM reached the primary sales target.** Achievement ranged from 95.2% to 97.5%, suggesting that the target shortfall was spread across the sales team rather than limited to one territory.
7. **General Trade was the largest secondary-sales channel.** It contributed 47% of secondary sales, followed by Modern Trade (20%), Wholesale (17%), and E-Commerce (16%).
8. **The sell-through ratio was above 100%.** Secondary sales were higher than primary sales over the selected period. This may indicate that distributors and retailers were selling stock received earlier, but the ratio alone does not confirm inventory movement. It is a useful prompt to investigate channel stock levels and replenishment.

## Report pages

| Page | Purpose | Main visuals |
|---|---|---|
| **Executive Summary** | Review overall sales, sell-through, target achievement, and growth. | KPI cards (Primary Sales, Secondary Sales, Sell-through, Target Achievement, YoY Growth), monthly sales trend, monthly column chart, brand/category matrix, channel donut chart, and an India state shape map. |
| **Product Analysis** | Compare product performance, sales volume, and pricing across the portfolio. | KPI cards (units, SKUs, brands, categories, average selling price), monthly units sold, category matrix, category and brand donut charts, and a volume-versus-price scatter plot. |
| **Distributor Analysis** | Review distributor, outlet, and sales-team performance. | KPI cards including percentage of outlets billed, ASM matrix with growth and target achievement, monthly YoY performance by ASM, primary sales by ASM scatter plot, and State/Brand slicers. |

Each page includes a financial-year slicer and uses a consistent layout. The report pages are designed at 1920 × 1080.

## Data and data model

- **Source:** `FMCG_Sales_Data.xlsx`, a synthetic FMCG dataset used in a Power BI course. The company is fictional and the dataset does not contain real customer data. The workbook is also available as CSV files in [`/data`](data/).
- **Data volume:** 5,258 primary invoice lines, 12,637 secondary sales rows, 575 target rows, and 360 coverage rows.
- **Product and business dimensions:** 18 SKUs, 10 brands, 4 categories, 28 distributors, and 15 states.
- **Period covered:** January 2025 to June 2026, spanning FY2024–25, FY2025–26, and FY2026–27 (April–March financial years).

The model follows a star-schema structure. The fact tables—`factPrimary`, `factSecondary`, `factCoverageProductivity`, and `factTarget`—connect to the dimension tables `dimCalendar`, `dimProduct`, `dimDistributor`, `dimChannel`, and `dimSalesTeam`.

For the full list of tables, columns, and relationships, see the [data dictionary](docs/data_dictionary.md).

## DAX measures

The report includes 15 DAX measures for sales, year-on-year growth, target achievement, sell-through, product counts, and outlet coverage.

A few examples:

```dax
Target Ach% =
DIVIDE([PrimarySales], [TargetPrimary], 0)

PrimarySalesLY =
CALCULATE(
    [PrimarySales],
    SAMEPERIODLASTYEAR(dimCalendar[Date])
)

YoY % Growth =
DIVIDE(
    [PrimarySales] - [PrimarySalesLY],
    [PrimarySalesLY],
    0
)

Sell-through =
DIVIDE([SecondarySales], [PrimarySales], 0)
```

The full list of measures and explanations is available in [`dax/measures.md`](dax/measures.md).

## Project process

1. **Load the data:** Imported six sheets from the Excel workbook using Power Query (`Excel.Workbook`), promoted headers, and assigned data types.
2. **Prepare the data:** Created a calendar dimension and derived `dimChannel` and `dimSalesTeam` as de-duplicated dimension tables.
3. **Build the data model:** Set up a star schema with one-to-many relationships from the dimensions to the fact tables, alongside the relationships required by the report.
4. **Create measures:** Used DAX to calculate sales, year-on-year performance, target achievement, sell-through, and outlet coverage.
5. **Build the report:** Created three report pages using KPI cards, trend charts, matrices, donut charts, scatter plots, and a state shape map.

## Tools and technologies

- **Power BI Desktop** – report development and data modelling
- **Power Query (M)** – data loading and transformation
- **DAX** – measures and calculations
- **Excel** – source dataset

## How to open the project

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Download `FMCG_Maanak.pbix` from this repository. You can use **Code → Download ZIP**, or open the PBIX file in the repository and select the download option.
3. Open the file in Power BI Desktop. The report data is embedded in the PBIX file, so you can view the report without reconnecting to the original workbook.

> **Refreshing the data:** The Power Query source currently points to a local Excel file path. To refresh the data, open **Home → Transform data → Data source settings** and update the source path to your copy of the workbook, or update the queries to use the CSV files in `/data`.

## Repository structure

```text
.
├── FMCG_Maanak.pbix           # Power BI report
├── README.md
├── data/                      # Tables exported as CSV
├── dax/
│   └── measures.md            # DAX measures and explanations
├── docs/
│   └── data_dictionary.md     # Tables, columns, and relationships
├── images/                    # Data model, insight charts, and page screenshots
├── .gitignore
├── .gitattributes
└── LICENSE
```

## Future improvements

There are a few areas I would like to improve in a future version:

- **Secondary-sales time intelligence:** Review the date relationship used by `factSecondary`. The current data uses mid-month dates, so the date relationship and time-intelligence calculations should be checked to ensure the results reflect the intended reporting period.
- **Target analysis:** Improve the target model and its category-level analysis. In particular, review the current many-to-many relationship involving Category and consider a bridge table or a revised target-table structure.
- **Power BI Service:** Publish the report and configure scheduled refresh after replacing the local data source with an appropriate refreshable source.

## Contact

**Maanak**

- Email: maanakgadia11@gmail.com


Thanks for taking a look at this project!
