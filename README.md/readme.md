# Delhi NCR Air Quality Analysis

## Project Overview
This project analyzes Air Quality Index (AQI) data for five cities in Delhi NCR:
- Delhi
- Gurugram
- Noida
- Ghaziabad
- Faridabad

The objective is to understand air quality patterns, compare cities, identify seasonal trends, and examine changes in AQI over time using Python.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

## Project Structure
```text
Delhi_NCR_Air_Quality_Project/
│
├── data/
│   ├── delhi-daily-aqi.csv
│   ├── gurugram-daily-aqi.csv
│   ├── noida-daily-aqi.csv
│   ├── ghaziabad-daily-aqi.csv
│   └── faridabad-daily-aqi.csv
│
├── notebooks/
│   └── air_quality_analysis.ipynb
│
├── outputs/
│   ├── delhi_cleaned.csv
│   ├── gurugram_cleaned.csv
│   ├── noida_cleaned.csv
│   ├── ghaziabad_cleaned.csv
│   ├── faridabad_cleaned.csv
│   ├── overall_aqi_ranking.csv
│   ├── aqi_category_comparison.csv
│   └── yearly_aqi_comparison.csv
│
└── README.md
```

## Analysis Performed
1. Loaded and inspected AQI datasets.
2. Cleaned data and handled missing AQI values.
3. Checked duplicate records and dates.
4. Analyzed AQI category distributions.
5. Identified days with the highest AQI.
6. Compared monthly and yearly average AQI.
7. Created visualizations using Matplotlib.
8. Compared air quality across the five cities.
9. Exported cleaned datasets and comparison results.

## Key Findings

The overall average AQI comparison for the common analysis period (May 4, 2017 – December 13, 2026) showed:

| City | Average AQI |
|---|---:|
| Ghaziabad | 210.16 |
| Delhi | 205.09 |
| Noida | 198.24 |
| Gurugram | 192.72 |
| Faridabad | 191.81 |

- Ghaziabad recorded the highest average AQI.
- Faridabad recorded the lowest average AQI.
- Ghaziabad had the highest share of Poor, Very Poor, and Severe AQI days among the five cities.
- November and December frequently recorded high monthly average AQI values.

## Important Notes
- AQI represents an air quality index, not the concentration of a particular pollutant.
- City datasets have different starting dates and may contain missing daily observations.
- The cross-city comparison uses a common date range, but the available observation dates are not necessarily identical.
- 2017 and 2026 are partial years in the common-period comparison.
- Original pollutant labels were preserved rather than guessing corrections for unusual values.

## Conclusion
This project demonstrates how Python can be used to clean, analyze, visualize, and compare real-world environmental data. It provides insights into air quality patterns across five major Delhi NCR cities.

## Author
Data Analytics Portfolio Project