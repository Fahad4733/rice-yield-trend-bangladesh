# Rice Yield Trend in Bangladesh (1971–2024)

*An analysis of whether Bangladesh's post-independence rice production growth was driven by yield improvements or land expansion.*

## Research Question

How have rice yield, harvested area, and production changed in Bangladesh since independence, and which factor drove the growth in output?

## Data

* **Source:** FAOSTAT, *Crops and livestock products*, Bangladesh, Rice (paddy), 1971 to 2024 (downloaded in December 2026).
* **Variables:** Yield (`kg/ha`), area harvested (`ha`), and production (`tonnes`).
* **Raw files (kept unchanged):** 
  * `FAOSTAT_data_en_12-5-2026.csv` (yield)
  * `FAOSTAT_data_en_12-4-2026.csv` (area and production)
* **Why 1971:** The analysis starts from Bangladesh's independence.

## Method

1. Downloaded the raw data from FAOSTAT as CSV files.
2. Cleaned the data in Google Sheets, keeping `Year`, `Yield`, `Area`, and `Production`.
3. Checked accuracy by confirming that `production / area` matches the reported yield.
4. Calculated the percentage change for each period using:
   $$\text{Percentage Change} = \frac{\text{Last Year} - \text{First Year}}{\text{First Year}} \times 100$$
5. Created a line chart of yield and a column chart of change by decade.

## Results

### Percentage Change Within Each Period

| Period | Yield | Area Harvested | Production |
| :--- | :---: | :---: | :---: |
| **1971–1980** | 26.1% | 10.9% | 39.8% |
| **1981–1990** | 31.3% | −0.2% | 31.0% |
| **1991–2000** | 29.2% | 5.1% | 35.9% |
| **2001–2010** | 25.2% | 7.7% | 34.9% |
| **2011–2020** | 8.8% | 1.8% | 10.7% |
| **2021–2024** | 8.7% | −1.9% | 6.7% |

### Overall Change (1971–2024)

* **Yield:** Rose from `1,602` to `5,291 kg/ha` (~3.3×).
* **Harvested Area:** Rose only ~1.2×, from `9.30` to `11.45 million ha`.
* **Production:** Rose ~4.1×, from `14.9` to `60.6 million tonnes`.

> **Conclusion:** Bangladesh's rice output growth since 1971 came mainly from higher yield per hectare, not from planting more land. Yield growth was strong until 2010 and slowed after 2011.

## Charts

### Rice Yield Trend (1971–2024)
![Rice Yield in Bangladesh, 1971 to 2024](Rice%20Yield%20in%20Bangladesh,%201971%20to%202024.png)

### Percentage Change by Decade
![Area and Production Change by Decade](Area%20and%20Production%20Change%20by%20Decade%20in%20Bangladesh.png)

## Limitations

* **National-level data only:** Differences between regions and seasons (Aus, Aman, and Boro) are not shown.
* **Crop definition:** Figures are for paddy (unhusked) rice.
* **Period boundaries:** Each period is measured from its first to its last year, so the change between periods is not counted, and `2021–2024` is shorter than the other periods.
* **Descriptive scope:** This analysis shows *what* changed, not *why*. Explaining the causes—such as improved varieties or irrigation—requires further evidence.

## Files in This Repository

The repository keeps every working step so the process can be followed from raw data to the final result:

* `FAOSTAT_data_en_12-5-2026.csv` & `FAOSTAT_data_en_12-4-2026.csv` — Raw data files from FAOSTAT.
* `rice_yield_data_cleaned.xlsx` — First cleaned file (yield only).
* `rice_yield_area_production_cleaned.xlsx` — Cleaned file with yield, area, and production.
* `rice_yield_area_production_analysis.xlsx` — Cleaned data with the decade change table added.
* `rice_yield_area_production_final_analysis.xlsx` — **Main file:** The complete final workbook with the data, decade table, and both charts.

## Tools

* Google Sheets
* Microsoft Excel
* FAOSTAT

## Author

**Fahad Bin Islam**
