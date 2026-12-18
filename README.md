# India Air Quality Index (AQI) Analysis & Interactive Power BI Dashboard (2022–2026)

An end-to-end data analytics project analyzing **77,400 daily air quality records across 50 Indian cities** (August 2022 – October 2026) to uncover national pollution trends, seasonal pollutant drivers, and city-level daily profiles.

---

## Project Overview
* **Dataset:** 77,400 daily records across 50 Indian cities (Aug 2022 – Oct 2026)
* **Power BI File:** `AQI_Dashboard.pbix`
* **Tools Used:** Power BI Desktop, Power Query, DAX, Python (Jupyter Notebook for EDA)
* **Standards:** CPCB (Central Pollution Control Board) AQI color-coding (Green `#00B050` → Dark Maroon `#800000`)

---

## Interactive Power BI Dashboard (3-Page Suite)

### Page 1: National AQI Overview
![Page 1: National AQI Overview](AQI_Dashboard_img/page1_overview.jpg)
* **Executive KPIs:** Avg India AQI (`145.9`), Avg PM AQI (`69.8`), Avg PM2.5 (`35.5`), Unhealthy Days (`14.6%`), Severe Days (`327`).
* **Visuals:** Interactive Year, City, Season, and Category slicers, CPCB color-coded India bubble map, Top 10 Most Polluted Cities (`Delhi`, `Agra`, `Amritsar`, `Patna`, `Ludhiana`), Monthly AQI Trend (2022–2026), and 100% stacked AQI category breakdown.

### Page 2: Pollutant Drivers & Seasonal Patterns
![Page 2: Pollutant Drivers](AQI_Dashboard_img/page2_pollutant_drivers.png)
* **Seasonal Pollutant Intensity Heatmap (Matrix):** Tracks `PM2.5`, `PM10`, `NO2`, `SO2`, `dust_mean`, and `o3_8h_max` across Monsoon, Post-Monsoon, Summer, and Winter—highlighting winter particulate spikes and summer dust surges.
* **Dominant Pollutant Share:** Shows `O3` leading by total city days (~70K), followed by `PM2.5` (~5K).
* **Satellite Aerosol vs. Ground PM2.5:** Scatter plot correlating `aod_mean` with `Avg PM2.5` (bubble size = average `dust_mean`).
* **Top 10 Cleanest Cities:** Bottom-N filtered bar chart with CPCB color rules (`Port Blair`, `Surat`, `Imphal`, `Coimbatore`, `Panaji`, `Bengaluru`, `Thiruvananthapuram`, `Mangaluru`, `Madurai`, `Mysuru`).

### Page 3: City Deep-Dive & Daily Profile
![Page 3: City Deep-Dive](AQI_Dashboard_img/page3_city_deepdive.png)
* **Single-City Focus:** Dynamic city selector with KPI cards (`Unhealthy Days %`, `Avg India AQI`, `Severe Days`).
* **Daily AQI Time Series:** Full-width daily line chart featuring a dashed red **Unhealthy Threshold line (`200`)**.
* **Pollutant Breakdown by Month:** Clustered column chart comparing `Avg PM2.5`, `PM10`, and `O3` from January through December.
* **Day-by-Day City Details Table:** Newest-first log displaying `date`, `india_aqi_category`, `Avg India AQI`, `PM10`, and `dominant_pollutant`.

---

## Key DAX & Technical Highlights
* **`Unhealthy Days %`:** Built using `KEEPFILTERS()` to maintain accurate dynamic filtering across AQI categories.
* **Zero-Handling (`+ 0`):** Ensures clean cities display `0` Severe Days instead of blank cards.
* **CPCB Conditional Formatting:** Rule-based color scale applied across maps and bar charts (`0–50` Good Green, `51–100` Satisfactory Light Green, `101–200` Moderate Yellow, `201–300` Poor Orange, `301–400` Very Poor Red, `401–500` Severe Maroon).

---

## How to Explore
1. Download **`AQI_Dashboard.pbix`** from this repository.
2. Open it in **Power BI Desktop**.
3. Use the slicers across all three tabs to filter by **Year**, **Season**, **City**, or **AQI Category**.
