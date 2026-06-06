# Flipkart AC Market Intelligence

## Project Goal

Developed an end-to-end data pipeline to make **e-commerce pricing dynamics and technology trends transparent**, allowing users to interactively analyze market positioning based on specific air conditioner specifications.

The project emphasizes that **robust data extraction and optimization-first preprocessing drive actionable business insights**, highlighting the importance of structured data engineering alongside business intelligence visualization.

## Dashboard Preview

Below is a live look at the Power BI dashboard built for this project featuring the custom sky blue theme:

![BI Dashboard](img.png)
---

## Technical Core

* **Automated Data Acquisition** Dynamically targets and scrapes multiple pages of Flipkart search results using `requests` and `BeautifulSoup` (utilizing targeted `find` and `find_all` methods).
* **Advanced Feature Engineering & Cleaning** Techniques include complex Regular Expressions (`str.extract`), currency cleaning, and string parsing using `pandas` to transition from messy raw HTML extractions to a clean, structured schema (e.g., Tonnage, Efficiency, Technology).
* **Targeted Imputation:** Handled null values in `Annual_Power_Usage(KWh)` by replacing them with the average power usage of other AC models sharing the exact same `Size(Ton)` and `Room_size(sqft)`.
* **Standardization:** Replaced missing room size values for 2.1-ton AC models with the standardized bracket `[180-250]`.


* **Task-Aware Analytics Dashboard** Power BI interface built with complex DAX logic, including Dynamic TopN measures to instantly filter and rank models based on average pricing and technical specifications.
* **Real-Time Evaluation & Visualization** Delivers high-level market KPIs (Average Discount, Flipkart Assured %, Average Power Usage) and utilizes summarized group-by tables to extract density metrics like the most common room sizes.

---

## Key DAX Measures & Logic

The Power BI dashboard relies on several advanced DAX formulas to enable dynamic interactions and granular market insights. They are categorized below:

### 1. Core Aggregations & KPIs

```dax
Total AC Models = COUNTROWS(AC_data)

total assured models = CALCULATE(COUNTROWS(AC_data), AC_data[Assured]=TRUE())

% Assured Models = DIVIDE([total assured models], [Total AC Models], 0)

Avg New Price = AVERAGE(AC_data[New_Price(₹)])

Avg Discount = AVERAGE(AC_data[Discount(%)])

Avg Rating = AVERAGE(AC_data[Rating])

Avg Power Usage(KWh) = AVERAGE(AC_data[Annual_Power_Usage(KWh)])

Avergae_price_specs = AVERAGE('AC_data (2)'[Avgerace_price])

```

### 2. Advanced Summarization & Counting

```dax
Most Common Room Size = 
VAR _tb = SUMMARIZE(ALL(AC_data), AC_data[Room_size(sqft)], "count", COUNT(AC_data[Room_size(sqft)]))
VAR _top = TOPN(1, _tb, [count], DESC)
VAR _rs = MAXX(_top, AC_data[Room_size(sqft)])
VAR _rc = MAXX(_top, [count])
RETURN _rs & "  " & _rc

CountPerModel = 
CALCULATE(
    COUNT(AC_data[Company]),
    ALLEXCEPT(AC_data, AC_data[Company])
)

```

### 3. Dynamic TopN Filtering & Ranking

```dax
TOP_n_models = 
VAR _r = RANKX(ALL(AC_data[Company]), [CountPerModel], , DESC)
RETURN
IF(
    _r <= SELECTEDVALUE('TopN'[TopN]), [CountPerModel]          
)

TopN_Avg_price = 
VAR _r = RANKX(ALL('AC_data (2)'), [Avergae_price_specs], , DESC)
RETURN 
IF(_r <= 'TopN'[TopN Value], [Avergae_price_specs])

```

---

## Key Performance Metrics

The dashboard provides side-by-side comparisons of AC models, brands, and technologies, enabling users to identify which features command premium pricing in the current market.

* **Market Overview:** 104 High-Fidelity Unique Models, Flipkart Assured splits, and Average Customer Ratings.
* **Pricing & Efficiency:** Price vs. Efficiency matrices, Dual Inverter price premiums, and projected discount strategies by model year.

---

## Repository Structure

The files are organized into logical groups to separate extraction scripts, data assets, and production dashboards.

```text
Flipkart-AC-BI-Project/
├── web_scrapping_flipkart_AC_data.ipynb  <-- Scraping engine (Extracts 10 pages of Flipkart results)
├── Flipkart_AC.ipynb                     <-- Data cleaning, EDA, and feature engineering pipeline
├── AC_dataset.csv                        <-- Raw extracted data (Pre-cleaning)
├── clean_AC_data.csv                     <-- Processed & structured dataset (104 unique models)
├── AC_bi.pbix                            <-- Interactive Power BI Dashboard file
└── README.md                             <-- Documentation

```

### How to Run the Project

1. **Extract Data:** Run the cells in `web_scrapping_flipkart_AC_data.ipynb` to fetch the latest Flipkart data. This generates `AC_dataset.csv`.
2. **Clean & Transform:** Execute the `Flipkart_AC.ipynb` notebook to apply regex transformations, remove duplicates, and engineer the final features. This outputs the `clean_AC_data.csv` file.
3. **Explore Dashboard:** Open the `AC_bi.pbix` file using Power BI Desktop. Ensure the data source settings point to your newly generated `clean_AC_data.csv` to refresh the visuals.

---