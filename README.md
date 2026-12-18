# Citypulse_India
India Air uality Analytics using Python
## Interactive Power BI Dashboard (Page 1: National AQI Overview)

* **Power BI File:** `AQI_Dashboard.pbix`
* **Demo Video:** [Watch Dashboard Walkthrough (`dashboard_demo.mp4`)](Dashboard_Demo.mp4)
* **Key Metrics:** Avg India AQI (`145.9`), Avg PM AQI (`69.8`), Avg PM2.5 (`35.5`), Unhealthy Days (`14.6%`), Severe Days (`327`).
* **Highlights:** Dynamic severity color rules, India bubble map with auto-zoom, Top 10 Most Polluted Cities, Monthly AQI Trend (2022–2026), and CPCB category breakdown.
* **Status:** Page 1 complete — *Page 2 (Pollutant Drivers & Seasonal Heatmap) coming next.*
## Interactive Power BI Dashboard (3-Page Complete Suite)

* **Power BI File:** `AQI_Dashboard.pbix`
* **Dataset:** 77,400 daily records across 50 Indian cities (Aug 2022 – Oct 2026)
* **Tools:** Power BI Desktop, Power Query, DAX

### Page 1: National AQI Overview
![Page 1: National AQI Overview](page1_overview.png)
* **Key KPIs:** Avg India AQI (`145.9`), Avg PM AQI (`69.8`), Avg PM2.5 (`35.5`), Unhealthy Days (`14.6%`), Severe Days (`327`).
* **Visuals:** Interactive Year/City/Season/Category slicers, India bubble map with CPCB severity colors, Top 10 Most Polluted Cities (`Delhi`, `Agra`, `Amritsar`, `Patna`, `Ludhiana`), Monthly AQI Trend (2022–2026), and 100% stacked category breakdown.

### Page 2: Pollutant Drivers & Seasonal Patterns
![Page 2: Pollutant Drivers](page2_pollutant_drivers.png)
* **Visuals:**
  * **Seasonal Pollutant Intensity Heatmap (Matrix):** Tracks `PM2.5`, `PM10`, `NO2`, `SO2`, `dust_mean`, and `o3_8h_max` across Monsoon, Post-Monsoon, Summer, and Winter.
  * **Dominant Pollutant Share:** Shows `O3` leading by total city days (~70K), followed by `PM2.5` (~5K).
  * **Satellite Aerosol vs. Ground PM2.5:** Scatter plot correlating `aod_mean` with `Avg PM2.5` (bubble size = avg `dust_mean`).
  * **Top 10 Cleanest Cities:** Bottom-N filtered bar chart with CPCB color rules (`Port Blair`, `Surat`, `Imphal`, `Coimbatore`, `Panaji`, `Bengaluru`, etc.).

### Page 3: City Deep-Dive & Daily Profile
![Page 3: City Deep-Dive](page3_city_deepdive.png)
* **Visuals:** Single-city focus slicer, dynamic city KPI cards (`Unhealthy Days %`, `Avg India AQI`, `Severe Days`), full-width **Daily AQI Time Series** with a dashed red **Unhealthy Threshold line (`200`)**, monthly pollutant comparison (`PM2.5`, `PM10`, `O3`), and a newest-first daily details table.

### Key DAX Features
* Dynamic `Unhealthy Days %` using `KEEPFILTERS()` for accurate slicing across all AQI categories.
* Zero-handling (`+ 0`) on `Severe Days` so clean cities display `0` cleanly instead of blank.
* CPCB-standard severity color rules (Green `#00B050` → Dark Maroon `#800000`).
