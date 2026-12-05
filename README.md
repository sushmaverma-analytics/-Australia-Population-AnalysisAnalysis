# -Australia-Population-AnalysisAnalysis
- An end-to-end data analysis of Australian quarterly population change (June 1981 to September 2020), built in a Microsoft Fabric notebook with PySpark and Python.

# Dataset
- Rows: 158 (quarterly records)
- Period: 1 June 1981 to 1 September 2020

- |Column	|Description|
- |Date	Quarter start date (format dd.mm.yyyy in the raw file)
- |Births|	Number of births|
- |Deaths|	Number of deaths|
- |Interstate_Arrivals|	People arriving from other Australian states|
- |Interstate_Departures	|People leaving for other Australian states|
- |Overseas_Arrivals	|People arriving from overseas|
- |Overseas_Departures	|People leaving for overseas|

# Tools Used
- Microsoft Fabric (Lakehouse and Notebook)
- PySpark and Python
- pandas, NumPy
- Matplotlib, Seaborn
- 
# Project Workflow
- Load: read the lakehouse table into a pandas DataFrame.
- Inspect: check shape, data types, missing values and duplicates (head, info, describe, isna, duplicated).
### Clean:
- Promoted the first data row to the column header.
- Converted Date to datetime (dd.mm.yyyy).
- Converted all numeric columns from text to numbers.
- Sorted by date and reset the index.
### EDA: summary statistics, yearly totals, correlations.
- Feature engineering: created Year, Quarter, Month, Natural_Increase, Net_Interstate, Net_Overseas, Net_Migration and Total_Growth.
- Visualization: line chart, bar chart, histogram, boxplot and correlation heatmap.
Save: wrote the cleaned data to a lakehouse table and a CSV file.

# Engineered Features
-|Feature|	Formula|
-|Natural_Increase	|Births - Deaths|
-|Net_Interstate	|Interstate_Arrivals - Interstate_Departures|
- |Net_Overseas|	Overseas_Arrivals - Overseas_Departures|
-|Net_Migration	|Net_Interstate + Net_Overseas|
-|Total_Growth	|Natural_Increase + Net_Migration|

# Data Quality Notes
- No missing values (158 non-null in every column).
- No duplicate dates.
- All columns were stored as text in the source table and had to be converted to numeric types before calculations.
- Column names with spaces cannot be saved to a Delta table, so spaces were replaced with underscores before saving.

# Key Findings

### Data quality

- The dataset covers 158 quarterly records from June 1981 to September 2020, about 39 years.
- There are no missing values and no duplicate dates, so no rows had to be removed.
- All numeric columns arrived as text and were converted to proper numeric types, which made calculations, correlations and charts possible.

# Analysis

- Total population change was split into two parts: natural increase (births minus deaths) and net migration (interstate plus overseas).
- Interstate movement only shifts people between states, so the overseas component is the part that changes the national total. This is worth checking against your Net_Interstate column.
- Deaths per quarter stay within a fairly narrow band compared with births, as the boxplot shows, with a few unusual quarters visible as outliers.

# Visualizations
<img width="1062" height="546" alt="Screenshot 2026-12-06 045143" src="https://github.com/user-attachments/assets/4f0ff84e-3ab9-48a2-8563-dea7aa00dbad" />
<img width="1075" height="610" alt="Screenshot 2026-12-06 045128" src="https://github.com/user-attachments/assets/d6bacc4b-a6cc-4625-93f2-d92eb00de45f" />
<img width="822" height="660" alt="Screenshot 2026-12-06 045116" src="https://github.com/user-attachments/assets/ceeb559e-6851-4b1f-8883-fcd991515f71" />
<img width="822" height="660" alt="Screenshot 2026-12-06 045116" src="https://github.com/user-attachments/assets/b310b481-392d-4389-96c9-aa98993f6662" />


### 1. Births vs Deaths per Quarter (1981 to 2020)

- Births vs Deaths per Quarter

- Line chart. Births stay well above deaths throughout. Births step up after about 2006, and deaths rise steadily with a strong seasonal pattern.

### 2. Net Migration by Year

- Net Migration by Year

- Bar chart of yearly totals. Net migration rises strongly after 1999 and peaks in 2009. The very low 2020 bar reflects an incomplete year.

### 3. Correlation Between Population Components

- Correlation Heatmap

- Heatmap. Interstate arrivals and departures are almost perfectly correlated, overseas arrivals and departures are strongly related (0.89), and interstate movement has weak links with births and deaths.

### 4. Distribution of Quarterly Births

- Distribution of Quarterly Births

- Histogram with density curve. The two peaks show two periods: before and after the step up around 2006.

### 5. Spread of Quarterly Deaths

- Spread of Quarterly Deaths

- Boxplot. The middle half of quarters sits roughly between 30,000 and 37,000 deaths, with no clear outliers.

Author

Sushma Verma, Data Analyst |[https://www.linkedin.com/in/sushmaverma17)| sushmaverma0011@gmail.com
