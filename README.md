# Sales Data Dashboard (Assignment 2)

Data cleaning in Python and an interactive Power BI dashboard built from a sales dataset.
Course project for **MGMT-6217 Data Analytics for CRM**, Fanshawe College (Data Analytics program).

![Dashboard preview](images/dashboard_preview.png)

## About the Project

A sales team needs to see how the business is doing and where sales are lagging. I took a raw sales file
(1,330 orders, 48 countries, orders from Jan 2010 to Jul 2017), cleaned it with Python (pandas), and
built a one-page Power BI dashboard with:

- Filters: date range, item type and country
- KPI cards: revenue, profit, profit margin and units sold (current month and year to date)
- Revenue trend by month, with the peak and the dip highlighted
- Revenue by sales channel (online vs. offline) and by customer segment
- Revenue and profit by item type, with the profit margin shown on each item
- Top 5 and bottom 5 item types by revenue

I also wrote a one-page methodology note about the data cleaning steps, my assumptions, and the limits of the data
for finding the reasons behind a lagging region.

## Your Role

**100% my own work.** I did every part of the project on my own:

- Data cleaning and checks (Python / pandas)
- Data model and DAX measures (Power BI)
- Dashboard design (wireframe, layout, colors, titles)
- Written communication (methods note)

## Key Skills & Tools

- **Python (pandas, Jupyter):** loading, checking and cleaning data. See [notebooks/Assignment2_Dashboard.ipynb](notebooks/Assignment2_Dashboard.ipynb)
- **Data cleaning:** date conversion, duplicate checks, ship date vs. order date checks, negative values, missing values, snake_case column names. See [notebooks/](notebooks/) and [data/clean/](data/clean/)
- **Power BI and Power Query:** column renaming and a custom customer segment column. See [powerbi/Assignment2_Dashboard.pbix](powerbi/Assignment2_Dashboard.pbix)
- **DAX:** calendar table, current month and YTD measures, profit margin, peak and dip markers. See [powerbi/Assignment2_Dashboard.pbix](powerbi/Assignment2_Dashboard.pbix)
- **Dashboard design:** wireframe, clear titles, consistent colors, slicers and filters. See [docs/dashboard_wireframe.png](docs/dashboard_wireframe.png) and [images/](images/)
- **Business writing:** [docs/Methodology_Note_Miguel_Garzon.pdf](docs/Methodology_Note_Miguel_Garzon.pdf)

## Project Highlights

- Checked and cleaned the raw file (**1,330 orders**): text dates converted to real dates, and no duplicate order IDs, missing values, negative values or ship dates before order dates.
- Total revenue across the full history is about **$1.70B**, with an overall profit margin of about **29%**.
- **Item types with the most revenue are not the most profitable.** Clothes has the highest margin (about 67%) and Meat the lowest (about 14%).
- Online and offline channels are close (about $830M online vs. $873M offline over the full history).
- Dashboard default view (Feb to Jul 2017) shows the revenue **peak in March ($24.1M)** and the **dip in April ($14.4M)**. Current month (Jul 2017) has $23.5M revenue and a 31.4% margin.

## How to Navigate the Repo

```
sales-data-dashboard/
├── README.md
├── data/
│   ├── raw/        Original file (Assignment2_data.csv)
│   └── clean/      Cleaned file used in Power BI (Assignment2_data_clean.csv)
├── notebooks/      Jupyter notebook with the cleaning steps (Assignment2_Dashboard.ipynb)
├── powerbi/        Power BI file (Assignment2_Dashboard.pbix)
├── docs/           Methodology note (PDF) and dashboard wireframe
└── images/         Dashboard preview (PNG) and PDF export
```

To follow the work in order: (1) `data/raw`, (2) `notebooks`, (3) `data/clean`, (4) `powerbi`, (5) `docs`.
To open the dashboard you need Power BI Desktop (free, Windows).

## Privacy / Client Note

The dataset was provided by the course for learning. It is a sample sales dataset, not real client data,
and it contains no personal information (no customer names or contact details). Nothing was anonymized
or changed to hide a client.

## Notes and Assumptions

- The data has no customer segment field, so I used **Order Priority** (C, H, M, L = Critical, High, Medium, Low) as a stand-in. This is an assumption.
- All countries are in one region (Europe), so the "lagging region" is treated as the lagging country.
- July 2017 is a partial month (the data ends on 2017-07-23).

---
*Miguel Garzon, Data Analytics, Fanshawe College*
