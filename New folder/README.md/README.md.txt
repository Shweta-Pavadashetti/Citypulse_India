# CityPulse India – Urban Air Quality & Weather Analytics

## Project Overview

CityPulse India is a data analytics project that explores air quality patterns across 29 Indian cities using Python.

The project analyses PM2.5 concentration to understand differences between cities, seasonal pollution patterns, monthly trends and annual changes.

The objective is to turn air quality data into meaningful insights through data cleaning, exploratory data analysis (EDA) and visualisation.

## Dataset

- **Dataset:** India Air Quality Dataset
- **Records:** 842,160
- **Cities:** 29
- **States/UTs represented in the dataset:** 29
- **Time period:** 5 August 2022 – 26 November 2025
- **Source:** [https://www.kaggle.com/datasets/saikiranudayana/india-air-quality-index-aqi-dataset-20232025]


## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. Data loading and inspection
2. Data cleaning and handling missing values
3. Data quality checks
4. Exploratory Data Analysis
5. City-wise PM2.5 analysis
6. Seasonal and monthly trend analysis
7. Annual comparison between 2023 and 2024
8. Data visualisation and interpretation

## Key Analysis and Findings

### 1. City-wise PM2.5 comparison

The highest average PM2.5 concentrations in the analysis were observed in:

| City | Average PM2.5 (µg/m³) |
|---|---:|
| Gurugram | 78.71 |
| Delhi | 70.80 |
| Patna | 59.90 |
| Kolkata | 57.04 |
| Lucknow | 56.29 |

### 2. Seasonal analysis

- Winter recorded the highest average PM2.5 concentration: **50.66 µg/m³**.
- Monsoon recorded the lowest: **21.77 µg/m³**.
- Summer average: **33.86 µg/m³**.
- Post-monsoon average: **40.63 µg/m³**.

### 3. Monthly trends

- January 2023 had the highest monthly average PM2.5: **63.79 µg/m³**.
- July 2023 had the lowest: **16.41 µg/m³**.

### 4. Annual comparison

Comparing the two complete calendar years:

- 2023 average PM2.5: **34.12 µg/m³**
- 2024 average PM2.5: **32.74 µg/m³**
- Change: **4.06% decrease**

### 5. City-wise annual comparison

The analysis also compared monthly and annual PM2.5 changes across cities.

For example:
- Visakhapatnam showed a 27.99% decrease in its annual average.
- Mumbai showed a 24.06% decrease.
- Gangtok showed a 13.72% increase.
- Shimla showed an 11.90% increase.

These are descriptive comparisons of the dataset, not proof of the causes of pollution changes.

## Visualizations

The `visualizations` folder contains charts covering:

- Top 10 cities by average PM2.5
- Seasonal PM2.5 comparison
- City-wise seasonal heatmap
- Monthly PM2.5 trend
- Annual PM2.5 comparison
- City-wise annual percentage change
- Monthly percentage change heatmap

## Project Structure

```text
CityPulse-India/
├── notebooks/
├── visualizations/
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

   `pip install -r requirements.txt`

3. Download the dataset from the source linked above.
4. Place the dataset in the appropriate project location.
5. Open the Jupyter Notebook and run the cells.

## Learning Outcomes

Through this project, I practised:

- Data cleaning and preprocessing
- Missing-value investigation
- Data quality validation
- Grouping and aggregation using Pandas
- Time-based analysis
- Exploratory Data Analysis
- Data visualisation
- Interpreting analytical results

## Future Improvements

- Explore relationships between weather variables and PM2.5.
- Develop an interactive Power BI dashboard.
- Add further city-level comparisons and insights.

---

**Project:** CityPulse India  
**Focus:** Data Analytics | Air Quality | Exploratory Data Analysis  
**Tools:** Python | Pandas | Matplotlib | Seaborn | Jupyter Notebook