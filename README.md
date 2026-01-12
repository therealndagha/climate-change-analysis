# Climate Change Data Analysis  
## Analysing Earth Surface Data to Prove Climate Change Is Real

---

## Project Overview

This project presents a data driven analysis of historical earth surface temperature records to demonstrate that climate change is real, persistent, and observable at global, regional, national, and local levels.

Using multiple independent datasets, the study examines long term temperature trends, compares pre industrial and modern periods, computes rolling averages and temperature anomalies, and evaluates whether observed warming can be explained by natural variability alone.

---

## Academic Context

**Institution:** School of Science and Technology  
**Department:** Computer Science and Information Systems  
**Programme:** Master of Science in Data Analytics  
**Course:** Programming for Data Science  

**Student:** Ndagha Kang’oma  
**Registration Number:** MDA/25/PG/009  
**Submission Date:** 12 December 2025  

---

## Objectives

- Analyse long term global land temperature trends
- Compare pre industrial and modern temperature averages
- Examine country level temperature changes in Malawi
- Perform regional comparisons with neighbouring countries
- Validate global and country level findings using local meteorological station data
- Counter climate change sceptic arguments using data driven evidence

---

## Datasets Used

### Global Temperatures Dataset
- Historical global average land temperatures
- Time span: 1750 to recent years
- Monthly observations aggregated into yearly and decade averages

### Global Land Temperatures by Country
- Monthly average land temperatures for individual countries
- Time span: 1743 to recent years

### MUBAS / MET Malawi Local Temperature Data
- Monthly records from Bvumbwe, Chitedze, and Chitipa
- Time span: Approximately 25 years

---

## Data Preprocessing

- Missing values handled appropriately
- Dates converted to datetime format
- Monthly data aggregated into yearly averages
- Decade averages computed
- Rolling averages applied
- Temperature anomalies calculated

---

## Key Findings

### Global Trends
- Clear warming trend since the 18th century
- Pre industrial vs modern increase of approximately **0.97°C**

### Malawi Trends
- Long term warming consistent with global patterns
- Pre industrial vs modern increase of approximately **0.82°C**

### Regional and Local Validation
- Warming observed across Southern Africa
- Local station data confirms national trends

---

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Project Structure
CLIMATE CHANGE ANALYSIS/
├── climate_change_analysis.ipynb
├── GlobalTemperatures.csv
├── GlobalLandTemperaturesByCountry.csv
├── MUBAS_temperature.xlsx
├── PLOTS/
├── REPORT.pdf
└── README.md

