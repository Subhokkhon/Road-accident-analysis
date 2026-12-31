# 🚦 Road Accident Analysis

An end-to-end analysis of road accident casualties for **2021 and 2022**, built with **SQL**, **Python** and **Power BI**. It compares the current year (CY, 2022) with the previous year (PY, 2021) and shows where, when and under what conditions casualties happen.

## 📌 Objectives

- Measure total casualties and accidents for the current year
- Break down casualties by severity (Fatal, Serious, Slight)
- Compare monthly casualty trends, 2022 vs 2021
- Analyse casualties by vehicle type, road type, area and light condition
- Identify the local authorities with the most casualties

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Excel | Raw dataset |
| SQL (SQL Server syntax) | KPI and breakdown queries |
| Python (pandas, NumPy, Matplotlib, Seaborn, Plotly) | Analysis and charts |
| Power BI | Interactive dashboard |

## 📂 Repository Structure

```
├── Road_Accident_Data.xlsx        # Raw dataset
├── ROAD_ACCIDENT_ANALYSIS.docx    # SQL queries
├── Road_Accident_Analysis.ipynb   # Python analysis
├── Road_accident_analysis.pbix    # Power BI dashboard
└── README.md
```

## 🗃️ Dataset

- **Records:** 307,973 rows, 21 columns (sheet `Sheet1`)
- **Period:** 1 January 2021 to 31 December 2022
- **Total casualties:** 417,883

| Group | Columns |
|---|---|
| Accident | `Accident_Index`, `Accident Date`, `Day_of_Week`, `Time`, `Accident_Severity` |
| Location | `Latitude`, `Longitude`, `Local_Authority_(District)`, `Police_Force`, `Urban_or_Rural_Area` |
| Road | `Road_Type`, `Road_Surface_Conditions`, `Speed_limit`, `Junction_Control`, `Junction_Detail`, `Carriageway_Hazards` |
| Conditions | `Light_Conditions`, `Weather_Conditions` |
| Impact | `Number_of_Casualties`, `Number_of_Vehicles`, `Vehicle_Type` |

## 📊 Key Results (2022)

| KPI | 2022 | 2021 | Change |
|---|---|---|---|
| Casualties | 195,737 | 222,146 | -11.9% |
| Accidents (records) | 144,419 | 163,554 | -11.7% |
| Fatal casualties | 2,855 | 4,280 | -33.3% |
| Serious casualties | 27,045 | 32,267 | -16.2% |
| Slight casualties | 165,837 | 185,599 | -10.6% |

The 2021 fatal figure includes 52 casualties misspelled as `Fetal` in the raw data.

## 🔍 Key Insights

- **Vehicle type:** Cars account for 155,804 casualties (about 80%), followed by vans and goods vehicles (15,905) and two-wheelers (15,610).
- **Road type:** Single carriageways have the most casualties (144,653, about 74%).
- **Area:** 61.95% of casualties are in urban areas and 38.05% in rural areas.
- **Light:** 73.84% of casualties happen in daylight and 26.16% in darkness.
- **Monthly trend:** November was the highest month in both years. 2022 was lower than 2021 in every month except February.
- **Location (2021–2022):** Birmingham (8,611), Leeds (5,821) and Bradford (4,431) have the most casualties.

These are casualty counts, not risk rates, as the data does not include traffic volume.

## 📈 Power BI Dashboard

A single-page interactive report containing:

- **KPI cards:** CY casualties, CY accidents, fatal, serious and slight casualties, with year-over-year indicators
- **Area chart:** CY vs PY monthly casualty trend
- **Bar charts:** casualties by road type and by vehicle type
- **Donut charts:** casualties by light condition and by urban/rural area
- **Map:** casualties by location
- **Slicers:** weather conditions and road surface

<!-- Add a screenshot at images/dashboard.png, then remove these comment markers
![Dashboard preview](images/dashboard.png)
-->

## 🧮 SQL Analysis

The Word document holds 13 queries on a table named `road_accident`, covering total and current-year KPIs, severity, vehicle groups, monthly trends, road type, urban/rural share, light conditions and the top 10 locations.

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Python notebook

```bash
pip install pandas numpy matplotlib seaborn plotly openpyxl notebook
```

The notebook reads a CSV with lowercase column names. Create it from the Excel file by running this in the project folder:

```python
import pandas as pd

df = pd.read_excel("Road_Accident_Data.xlsx")
df.columns = df.columns.str.lower().str.replace(" ", "_")
df = df.rename(columns={"local_authority_(district)": "local_authority"})
df.to_csv("road_accident.csv", index=False, date_format="%d-%m-%Y")
```

Then change the loading line in the notebook from `/content/road_accident.csv` (Google Colab path) to `road_accident.csv`.

### 3. SQL queries

Import `road_accident.csv` into SQL Server as a table named `road_accident`, with `accident_date` as a date column (day-month-year). Then run the queries from the Word document.

### 4. Power BI

Open `Road_accident_analysis.pbix` in Power BI Desktop. If a refresh fails, update the file path under **Transform data → Data source settings**.

## ⚠️ Data Quality Notes

- **Accident IDs:** many `Accident_Index` values in the Excel file are damaged (for example, 110,304 rows share `2010000000000`), probably by conversion to scientific notation. A distinct count of this column from the Excel file undercounts accidents (94,766 for 2022 instead of 144,419 records). The accident figures above count records.
- **Spelling errors:** `Fetal` should be `Fatal`, and `Auto traffic sigl` should be `Auto traffic signal`.
- **Missing values:** mainly in `Carriageway_Hazards`, `Weather_Conditions` and `Road_Type`.

## 👤 Author

**Your Name**
[GitHub](https://github.com/<your-username>) · [LinkedIn](https://linkedin.com/in/<your-profile>)
