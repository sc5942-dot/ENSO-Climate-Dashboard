# ENSO and City Temperatures
## Team Members

- Shihao Cheng
- Zhicheng Zhao
## 1. Project Overview

This project explores the relationship between the El Niño-Southern Oscillation (ENSO) and local temperature anomalies across four cities from 1950 to 2026.

An interactive dashboard was developed using Python, Plotly, and Dash to visualize historical climate patterns and compare regional differences.

## 2. Research Questions

- How has the Oceanic Niño Index (ONI) changed over time?
- How do temperature anomalies vary across different cities?
- How strongly is ONI associated with local temperature anomalies?
- Does this relationship change over time?

## 3. Selected Cities

| City | Country |
|---|---|
| Lima | Peru |
| San Francisco | United States |
| Singapore | Singapore |
| Sydney | Australia |

## 4. Data Sources

### NOAA Climate Prediction Center

The Oceanic Niño Index (ONI) was obtained from NOAA.

[NOAA ONI Dataset](https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt)

### Open-Meteo Historical Weather API

Historical temperature and precipitation data were obtained using ERA5 reanalysis data through Open-Meteo.

[Open-Meteo API Documentation](https://open-meteo.com/en/docs/historical-weather-api)

## 5. Dataset Summary

| Description | Value |
|---|---|
| Study period | 1950–2026 |
| Number of cities | 4 |
| Weather months per city | 923 |
| Available ONI months | 922 |
| Monthly weather records | 3,692 |
| Matched observations | 3,688 |
| Temperature baseline | 1991–2020 |

## 6. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data processing |
| NumPy | Numerical calculations |
| Requests | API data collection |
| SQLite | Database management |
| Plotly | Interactive visualization |
| Dash | Dashboard development |
| Bootstrap | Dashboard styling |
| Google Colab | Development environment |

## 7. Database Structure

The SQLite database contains two tables and one view.

- enso_index — Historical ONI values and classifications.
- city_weather — Monthly weather data and calculated indicators.
- dashboard_data — A SQL view combining both tables.

## 8. Dashboard Features

- Interactive ONI historical trend chart
- Temperature anomaly comparison
- Scatter plots with regression lines
- Twelve-month rolling correlation analysis
- Interactive city selection
- Adjustable date ranges
- Summary statistics cards

## 9. How to Run

1. Download El_Nino_Final_Project.ipynb and el_nino.db.
2. Open the notebook using Google Colab.
3. Upload el_nino.db to the Colab Files panel.
4. Confirm that the database is located at /content/el_nino.db.
5. Run Sections 12–14 in order to launch the dashboard.
6. Run Sections 15–16 to review the analysis and conclusions.

Sections 1–11 document the original data collection, cleaning, and database construction process.

## 10. Key Findings

- Lima showed the strongest positive correlation between ONI and temperature anomalies (r = 0.654).
- Rolling correlations varied considerably over time.
- All seven flagged extreme temperature anomalies occurred in Lima.
- All six flagged observations with available ONI data occurred during warm-threshold months.

These findings describe statistical associations and do not establish causation.

## 11. Project Files

| File | Description |
|---|---|
| El_Nino_Final_Project.ipynb | Complete project notebook |
| el_nino.db | SQLite database |
| README.md | Project documentation |

## 12. Future Improvements

- Include additional cities.
- Explore precipitation patterns.
- Investigate time-lagged relationships.
- Add interactive geographical maps.
- Automate data updates.
