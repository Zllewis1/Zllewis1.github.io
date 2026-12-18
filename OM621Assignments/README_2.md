# OM 621 Assignments — Transportation Invoice Delay & Cost Forecasting

This repository contains work for OM 621 on a transportation dataset that was provided to us. The work is split into three parts that build on each other

1. **Assignment 1 — The story:** a Who, What, How, a 3-minute story, and a storyboard for the business problem.
2. **Assignment 2 — Python notebook:** exploring invoice delays and finding patterns that could support a forecast.
3. **Power BI dashboard:** an interactive 4-page dashboard with delay, cost, and a 12-month forecast.

---

---

## Executive Summary

Freight invoices often show up weeks or months after the shipments they are for, so a company can't budget accurately or assign costs to the right division. This project looks at that problem in three steps.

- **Storytelling (Assignment 1)**
  - I picked Men's Wearhouse (where I work) and wrote a Who, What, and How for the Director of Supply Chain.
  - I told the problem as a 3-minute story and a 5-card storyboard. The idea was to forecast invoice costs a few months ahead, compare them to the invoices that actually arrive, and use the error to make the next forecast better.
- **Python notebook (Assignment 2)**
  - I tested that idea on 208,799 real transactions (2022–2024) worth about $2.67B in invoices.
  - I created a delay feature (invoice date minus shipping date) and used `plotnine` to explore it by site, region, and transportation mode, then looked for the trend and seasonality a forecast would need.
- **Power BI dashboard**
  - I turned the same data into a 4-page interactive dashboard with delay and cost views, a 12-month forecast, and a definitions page.

**Main results:** invoices arrive a median of 12 days after shipping (average 20.6, max 120). Delay depends mostly on the **transportation mode** and not on the region. The container modes are the slowest to be invoiced and also make up about 84% of the invoice dollars. Costs also follow a repeating yearly pattern with growth on top of it, so each mode should be forecasted separately.

---

## Purpose

- **Tell the business problem as a story**
  - This repository shows how I took a real supply chain problem (late invoices) and explained it with a Who, What, How, a 3-minute story, and a storyboard so a non-technical person can understand it

- **Prepare and explore the data in Python**
  - The notebook shows how I built a delay feature from two date columns and then used plots to find out what drives that delay

- **Find patterns that can support a forecast**
  - The notebook shows the trend and seasonality in monthly invoice totals, both overall and by mode

- **Share the results in a dashboard**
  - The Power BI dashboard lets someone filter by city, year, and division to see delay, cost, and a 12-month forecast without writing any code

- **Document the decisions**
  - Each part includes written explanations of what was found and why, so others can follow what was done

- **E-Portfolio**
  - This repository lets someone see what was done, what I learned, and how they could view or reproduce it

---

## Repository Setup

```
.
├── README.md                          # Original README (OM 620 work)
├── README_2.md                        # This file
├── OM621Assignment_1.pdf              # Assignment 1 answers, story, and storyboard
├── data/
│   ├── tr_data_22_24.csv              # Transaction data (208,799 rows)
│   ├── site_data.csv                  # Context table for manufacturing sites
│   └── division_data.csv              # Context table for division codes and names
├── notebook/
│   └── Assignment_2.ipynb             # Python analysis (delay feature, plots, seasonality)
├── plots/
│   ├── storyboard.png                 # Assignment 1 storyboard
│   ├── site_task_counts.png           # Tasks by site
│   ├── site_task_counts_by_region.png # Tasks by site and region
│   ├── mode_task_counts.png           # Tasks by mode
│   ├── delay_hist_by_region.png       # Delay histogram by region
│   ├── delay_hist_by_site.png         # Delay histogram by site
│   ├── delay_density_by_region.png    # Delay density by region
│   ├── delay_density_by_site.png      # Delay density by site
│   ├── delay_vs_amount.png            # Delay vs invoice amount
│   ├── delay_vs_amount_by_region.png  # Delay vs invoice amount by region
│   ├── delay_vs_amount_by_site.png    # Delay vs invoice amount by site
│   ├── delay_by_mode_boxplot.png      # Delay by mode
│   ├── invoice_time_raw.png           # Raw invoice over time chart
│   ├── aggregation_levels.png         # Weekly, monthly, quarterly
│   ├── monthly_invoice_by_mode.png    # Monthly totals by mode
│   ├── seasonality_by_mode_draft.png  # Year over year by mode (first version)
│   └── seasonality_by_mode_final.png  # Year over year by mode (final version)
└── pbi/
    ├── <dashboard_name>.pbix          # Power BI dashboard file
    ├── 01_overview.png                # Overview page screenshot
    ├── 02_delay_analysis.png          # Delay Analysis page screenshot
    ├── 03_forecast_by_mode.png        # Forecast page screenshot
    └── 04_data_terms_definitions.png  # Definitions page screenshot
```

---

## Data Info

Three CSV files were provided to us.

| File | Description |
|---|---|
| tr_data_22_24.csv | The fact table with 208,799 transactions |
| site_data.csv | Context table for the 5 manufacturing sites (city, country, carriers, currency) |
| division_data.csv | Context table for 12 division codes and their names |

The transaction data includes the following columns:

| Column | Description |
|---|---|
| site | Manufacturing site code |
| mode | Transportation mode (truck load, std air, etc.) |
| division | Division code |
| region | AMER, APAC, or EMEA |
| destination | Where the shipment went |
| shipping_date | Date the shipment moved |
| invoice_date | Date the invoice was created |
| usda_invoice_amount | The billed amount for each shipment |

Shipping dates go from 2022-01-01 to 2024-12-30 and invoice dates go to 2025-04-28.

| Site code | City | Country |
|---|---|---|
| US77 | Louisville | USA |
| US62 | Cincinnati | USA |
| TH2E | Chon Buri | Thailand |
| CH22 | Guangzhou | China |
| NL6F | Rotterdam | Netherlands |

**Note on missing values:** the files use the text `NA` for unknown values (8,250 rows for site, 22,956 for division, and 642 for mode). Python reads these as missing, which is why the notebook charts show a `nan` bar. I kept these rows because they still have valid dates and invoice amounts.

---

## Part 1 — Assignment 1: The 3-Minute Story and Storyboard

**Goal:** Explain the late invoice problem for a real company and plan how data could solve it. The full written answers are in [OM621Assignment_1.pdf](OM621Assignment_1.pdf).

**What was done**

- **Who, What, How**

  | | |
  |---|---|
  | **Who** | Men's Wearhouse, which is where I work. Specifically the Director of Supply Chain. The company has multiple divisions and in real life mainly uses third party logistics and transportation for deliveries |
  | **What** | Invoices arrive weeks or months after shipments move, so the company can't budget accurately or assign costs to each brand. The Director needs to know what freight spending has been incurred but not invoiced and what to expect next quarter |
  | **How** | A forecast vs actual cost model that shows the difference between each, plus a forecast for the future |

- **Getting to know the audience:** I would read public articles and materials to see how the company describes its priorities, and interview someone who works or used to work there to understand their culture and how my solution could tie into what they need.
- **Data need:** invoice date and amount, shipping date, fees accrued, weight and volume of the containers, destinations, mode of transportation, the item or ID, and what it would normally cost to ship. When I checked this against the real dataset in Assignment 2, it matched most of the list. The only things missing were weight/volume and the fees separated from the invoice amount.

**The 3-Minute Story**

> Our barn door has closed after our horse escaped, we had an opportunity to get the horse in while the door was opened but we didn't. That is the situation we are in right now, one wave of our invoices have arrived six weeks after our quarter ended. This delay on invoices creates a huge problem financially for what has been billed versus what has been shipped. I propose for every month we forecast the range for the next few months with the invoice costs. When the shipments arrive we should track our errors and see how much we are off by and then try to recalculate the months to come based on our findings.

**The Storyboard**

![Storyboard](plots/storyboard.png)

The storyboard has 5 handwritten cards that are read in the order of the arrows:

| Card | What it says |
|---|---|
| 1 | Shipments move daily (cost). Invoices arrive weeks late consistently |
| 2 | Budgets are wrong. Inventory is off overall, too much stock or too little in some places |
| 3 | We know our data exists when our shipment arrives and how late our invoice arrives |
| 4 | Figure out the cost between then and when the actual cost arrives (is calculated) |
| 5 | Present evidence of loss due to late shipments and display it against what we could have saved and possibly gained |

*Cards 3 and 4 are my best reading of my own handwriting.*

**Key results from Assignment 1**

- **Planned visualization:** a scatter plot with a trend line over time to estimate the loss from late invoices and show how much could be saved or gained
- **What a successful solution looks like:** a model that shows projected cost, actual cost, shipment arrival date, the time before the invoice arrives, and the loss, and then updating it bi-weekly or monthly so it gets more accurate

**How the later parts connect to the story**

| Idea from the story | Where it shows up |
|---|---|
| Invoices arrive weeks late | The `invoice_delay` feature in the notebook (median 12 days, up to 120) |
| Forecast the next few months | Seasonality and trend in the notebook, and the 12-month forecast in Power BI |
| Track errors and recalculate | Not built yet. The dashboard forecasts forward but doesn't compare the forecast to actual invoices |

---

## Part 2 — Assignment 2: Python Notebook

**Goal:** Test the story with real data by building an invoice delay feature, finding what drives it, and looking for the trend and seasonality that a forecast would need. The notebook is `notebook/Assignment_2.ipynb` (*Transportation Cost Estimation and Forecasting*).

**What was done**

| Step | What I did | Result |
|---|---|---|
| Load data | Read `tr_data_22_24.csv` into `transdata` | 208,799 rows and 8 columns |
| Question 1: Data expectation | Compared the data to my Assignment 1 data need | Matches most of it. No weight/volume or separate fees. Missing site and division values were kept as their own group |
| Question 2: Basic visuals | Bar charts of tasks by site, by site within region, and by mode | US77 is the top site in every region. Less truck load and truck load are tied for top mode |
| Question 3: Delay feature | Converted both date columns with `pd.to_datetime` and subtracted them to make `invoice_delay` | Mean 20.6, median 12, range 1–120 |
| Question 3: Distributions | Histograms and density plots by region and by site | Right skewed everywhere. Region doesn't matter. The international sites have thicker tails |
| Question 3: Delay vs amount | Scatter plots with a line (log scale on x) overall, by region, and by site | Weak positive relationship that holds across regions and sites |
| Question 4: Delay by mode | Boxplot, since there are 10 mode levels to compare on one axis | Delay goes from 1 day (parcel) up to about 60 days (less container load) |
| Question 5: Time series | Raw line, then weekly/monthly/quarterly, then monthly by mode, then year over year by mode | The raw line is unreadable. Monthly is the best level. Clear yearly seasonality plus growth |

**Key results from the notebook**

- **Size of the data**
  - 208,799 transactions and about $2.67B in total invoices
  - Invoice totals by shipping year: $716M (2022), $890M (2023), and $1.06B (2024)
  - Tasks by region: AMER 101,886, APAC 54,634, EMEA 52,279 (AMER is about double the other two)
- **Sites and modes**
  - US77 (Louisville) placed the most transportation tasks at 113,989, which is a little over half of all tasks. US62 is second with 37,900
  - This stays true in all three regions, so it isn't coming from just one region
  - Less truck load (41,413) and truck load (41,175) are basically tied for the most used mode
- **Delay (days between shipping date and invoice date)**
  - Average is 20.6 days, median is 12, min is 1, and max is 120. The data is right skewed with a long tail
  - Region doesn't change the delay, but the mode does:

    | Mode | Average delay (days) |
    |---|---|
    | Parcel air / parcel ground | 1 |
    | Express air | 4 |
    | Standard air | 7.5 |
    | Truck load | 11 |
    | Less truck load | 18 |
    | Full container load | 30.6 |
    | Less container load | 60.5 |

  - The three international sites average about 26.5–26.9 days and the two US sites about 18.9–19.0 days. In the notebook I said this could be the mode driving the delay and not the site, but I didn't test that directly
  - Bigger invoices tend to take a bit longer, but the relationship is weak so amount alone can't predict delay
- **Cost**
  - Less container load is the biggest cost at about $1.39B (52%) and full container load is next at about $853M (32%), so the two container modes together are about 84% of all invoice dollars
- **Trend and seasonality**
  - Monthly totals start low in January, climb through the year, peak around October–November, and drop in December. In 2024 it went from about $59.0M in January to about $123.3M in November and then down to about $67.5M in December
  - Based on my notebook, less container load, express air, less truck load, parcel air, and truck load are growing each year while full container load, standard air, parcel ground, and other are mostly flat
  - Because of this I recommend forecasting each mode separately
  - With only three years of data I can't tell for sure if this is true seasonality or something the company does every year, like budget cycles

**Selected outputs**

![Tasks by site](plots/site_task_counts.png)

![Delay by mode](plots/delay_by_mode_boxplot.png)

![Seasonality by mode](plots/seasonality_by_mode_final.png)

**All plots in the `plots/` folder**

| File | What it shows |
|---|---|
| site_task_counts.png | Transportation tasks by site |
| site_task_counts_by_region.png | Tasks by site, split by region |
| mode_task_counts.png | Tasks by transportation mode |
| delay_hist_by_region.png | Delay histogram by region |
| delay_hist_by_site.png | Delay histogram by site |
| delay_density_by_region.png | Delay density by region |
| delay_density_by_site.png | Delay density by site |
| delay_vs_amount.png | Delay vs invoice amount |
| delay_vs_amount_by_region.png | Delay vs invoice amount by region |
| delay_vs_amount_by_site.png | Delay vs invoice amount by site |
| delay_by_mode_boxplot.png | Delay by transportation mode |
| invoice_time_raw.png | First invoice over time chart (not useful) |
| aggregation_levels.png | Weekly, monthly, and quarterly totals |
| monthly_invoice_by_mode.png | Monthly invoice totals by mode |
| seasonality_by_mode_draft.png | Year over year by mode (first version) |
| seasonality_by_mode_final.png | Year over year by mode (final version) |
| storyboard.png | Assignment 1 storyboard |

---

## Part 3 — Power BI Dashboard

**Goal:** Let someone explore delay, cost, and the forecast without writing code. The dashboard uses the same three CSV files, with `tr_data_22_24` as the fact table and the site and division files as context tables, all connected in the model view. It has 4 pages.

**What was done**

- **Page 1 — Overview**

  ![Overview](pbi/01_overview.png)

  - Multi-row cards by city show the average delay and the total cost
  - A clustered bar chart shows the sum of invoice amount by transportation mode and region

- **Page 2 — Delay Analysis**

  ![Delay Analysis](pbi/02_delay_analysis.png)

  - A clustered bar chart with error bars shows the average delay by transportation mode
  - A binned column chart shows how many transactions fall at each delay length for each mode
  - Slicers let you view by city, year, and division

- **Page 3 — Forecast by Mode**

  ![Forecast](pbi/03_forecast_by_mode.png)

  - A line chart of the sum of invoice amount by year and month with a 12-month forecast made with the Analyze tab
  - Drill down was used to look at specific years and months

- **Page 4 — Data Terms and Definitions**

  ![Definitions](pbi/04_data_terms_definitions.png)

  - Gives an overview of the project, the data source, the two YouTube tutorials I used for the multi-row cards, and definitions for Avg Delay, City, Delay, Invoice amount, Mode, Region, Site, and Year

**Key results from the dashboard**

- Louisville has the highest total cost at $1.24B, followed by Cincinnati ($405.9M), Guangzhou ($356.7M), Chon Buri ($349.2M), and Rotterdam ($239.1M)
- Chon Buri, Guangzhou, and Rotterdam have the longest average delays (about 26.5–26.9 days) compared to about 19 days for Louisville and Cincinnati
- Less container load averages about 60 days of delay and full container load about 30, while parcel is about 1. These match the notebook
- Less container load and full container load are the largest cost in every region
- The confidence band on the forecast is wide and goes below zero, so the forecast should be read as a rough range and not an exact number

**How to use the dashboard**

1. Open the `.pbix` file in Power BI Desktop
2. Use the page tabs to move between the 4 pages
3. Use the city, year, and division slicers to filter what you see
4. Hover over a visual to see exact values, and use drill down on the forecast page to switch between year and month

---

## How to Run

**Python notebook**

1. Clone the repository and make sure `tr_data_22_24.csv` is in the `data/` folder
2. Open VS Code and install the Jupyter Notebook Extension and Python Extension
3. Install the packages needed:

   ```
   pip install pandas numpy plotnine jupyter
   ```
4. Open `notebook/Assignment_2.ipynb`. The notebook reads the data from `../data/tr_data_22_24.csv`, so keep the `notebook/` and `data/` folders next to each other
5. Run the notebook from top to bottom. The plots and written explanations are also saved in the notebook so it can be read on GitHub without running it

**Power BI dashboard**

1. Install Power BI Desktop (free, Windows)
2. Open the `.pbix` file in the `pbi/` folder
3. If Power BI asks for the data, point it to the three CSV files in `data/`
4. To just preview it, look at the screenshots in `pbi/`

**Tools used:** Python, pandas, NumPy, plotnine, VS Code (Jupyter Notebook Extension), Power BI Desktop

---

## What Was Accomplished

| Assignment 1 |
| --- |
| Chose Men's Wearhouse and wrote a Who, What, and How for the Director of Supply Chain |
| Wrote how to get to know the audience and listed the data needed |
| Wrote a 3-minute story and made a 5-card storyboard |
| Picked a scatter plot with a trend line and described a successful solution |

| **Assignment 2** |
| --- |
| Checked the data against my Assignment 1 data need |
| Made bar charts of tasks by site, region, and mode |
| Created the invoice delay feature from the shipping and invoice dates |
| Made histograms, density plots, scatter plots, and a boxplot to explore delay |
| Aggregated invoices weekly, monthly, and quarterly and picked monthly |
| Found yearly seasonality and mode level growth to support forecasting |

| **Power BI Dashboard** |
| --- |
| Connected the fact table and the two context tables in the model view |
| Built 4 pages: Overview, Delay Analysis, Forecast by Mode, and Data Terms and Definitions |
| Added slicers for city, year, and division, error bars, and a binned delay chart |
| Added a 12-month forecast of invoice amount |

**Next steps:** add a forecast vs actual comparison (the "track errors and recalculate" idea from my story), forecast each mode separately, and fix the forecast band so it doesn't go below zero.

---

## Author and Course Info

**Zachary Lewis**
Master of Science in Supply Chain Analytics, California State University San Marcos
Course: OM 621 (Professor Majid Karimi)
Questions about the dashboard: Lewis210@csusm.edu

**References**

- Majid Karimi, *OM621 Course Material*
- Kibirige, H. *plotnine: A grammar of graphics for Python*. https://plotnine.org
- The pandas data library. *pandas.Grouper*. https://pandas.pydata.org/docs/reference/api/pandas.Grouper.html
- Just Ask Jake, *How to use Multi-Row Card Visualizations in Power BI* (YouTube)
- Jack Kristers, *How to use Multi-Row Card Visualizations in Power BI* (YouTube)

**Related work:** the original [README.md](README.md) covers my earlier OM 620 work (data cleaning and safety stock on a different dataset). It is separate from the OM 621 work in this file.
