# Sales Data Dashboard

**Python data cleaning + an interactive Power BI dashboard for sales performance analysis.**

A practice project to show an end-to-end analytics workflow: clean a raw sales file with Python, model it in Power BI, and present the results in a one-page dashboard that a sales team can use.

![Dashboard preview](images/dashboard_preview.png)

## About the Project

Sales teams need a quick way to see how the business is performing and where sales are falling behind. This project takes a raw sales dataset (1,330 orders, 48 European countries, January 2010 to July 2017) and turns it into a dashboard that answers those questions.

**The dashboard includes:**

- **Filters:** date range, item type and country
- **KPI cards:** revenue, profit, profit margin and units sold, each for the current month and year to date
- **Revenue trend:** six-month line chart with the peak and the dip highlighted
- **Revenue by sales channel** (online vs. offline) and **by customer segment**
- **Revenue and profit by item type**, with the profit margin shown for each item
- **Top 5 and bottom 5 item types** by revenue

A one-page [methodology note](docs/Methodology_Note_Miguel_Garzon.pdf) explains the cleaning steps, my assumptions and the limits of the data.

## My Role

This was an individual project, and I did all of the work:

- Data cleaning and validation (Python, pandas)
- Data modeling and DAX measures (Power BI)
- Dashboard design: wireframe, layout, colors and titles
- Documentation and written communication

## Key Skills & Tools

| Skill / Tool | What I did | Where to look |
|---|---|---|
| **Python (pandas, Jupyter)** | Loaded, checked and cleaned the data | [notebooks/Assignment2_Dashboard.ipynb](notebooks/Assignment2_Dashboard.ipynb) |
| **Data quality checks** | Converted text dates to dates; checked duplicate IDs, missing values, negative values and ship dates before order dates | [notebooks/](notebooks/), [data/clean/](data/clean/) |
| **Power Query** | Renamed columns to snake_case; created a customer segment column | [powerbi/Assignment2_Dashboard.pbix](powerbi/Assignment2_Dashboard.pbix) |
| **DAX** | Calendar table, current month and YTD measures, profit margin, peak and dip markers | [powerbi/Assignment2_Dashboard.pbix](powerbi/Assignment2_Dashboard.pbix) |
| **Dashboard design** | Wireframe, KPI cards, slicers, charts with consistent colors | [docs/dashboard_wireframe.png](docs/dashboard_wireframe.png), [images/](images/) |
| **Documentation** | Methodology note with assumptions and limitations | [docs/Methodology_Note_Miguel_Garzon.pdf](docs/Methodology_Note_Miguel_Garzon.pdf) |

## Project Highlights

- Checked and cleaned the raw file (1,330 orders). There were no duplicate order IDs, missing values, negative values or ship dates before order dates.
- Total revenue over the full history is about **$1.70B**, with an overall profit margin of about **29%**.
- **The items with the most revenue are not the most profitable.** Clothes has the highest margin (about 67%) and Meat the lowest (about 14%).
- Online and offline sales are close: about **$830M online vs. $873M offline** over the full history.
- In the default view (Feb to Jul 2017), revenue **peaks in March ($24.1M)** and **dips in April ($14.4M)**. The current month (July 2017) shows $23.5M revenue and a 31.4% margin.

## How to Navigate the Repo

```
Sales-Data-Dashboard/
├── README.md
├── data/
│   ├── raw/        Original file (Assignment2_data.csv)
│   └── clean/      Cleaned file used in Power BI (Assignment2_data_clean.csv)
├── notebooks/      Jupyter notebook with the cleaning steps
├── powerbi/        Power BI dashboard file (.pbix)
├── docs/           Methodology note (PDF) and dashboard wireframe
└── images/         Dashboard preview (PNG) and PDF export
```

Suggested order: `data/raw` → `notebooks` → `data/clean` → `powerbi` → `docs`.
To open the dashboard file you need Power BI Desktop (free, Windows).

## Assumptions & Limitations

- The data has no customer segment field, so I used **Order Priority** (C, H, M, L = Critical, High, Medium, Low) as a stand-in. This is an assumption.
- All countries are in one region (Europe), so a "lagging region" is treated as a lagging country.
- July 2017 is a partial month (the data ends on 2017-07-23).
- The data covers orders only (no customer, marketing or competitor data), so it can show *where* sales are low but not *why*.

## Privacy Note

The dataset is a sample sales dataset used for practice. It is not real client data and contains no personal information (no customer names or contact details). Nothing was anonymized or altered to protect a client.

---
**Miguel Garzon** | Data Analytics
