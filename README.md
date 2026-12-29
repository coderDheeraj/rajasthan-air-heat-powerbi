# Rajasthan Air & Heat - Power BI Report

4-page Power BI report on air quality and heat across Rajasthan's 33 districts, built on data from my [Rajasthan Air & Heat Watch](https://github.com/coderDheeraj/rajasthan-air-heat-watch) pipeline. The main question: where and when do people deal with bad air, extreme heat, or both?

The data covers 1 Jan 2024 to today (36,000+ district-days) and refreshes every morning through GitHub Actions.

| Overview | Air quality |
| --- | --- |
| ![Overview](docs/screenshots/overview.png) | ![Air quality](docs/screenshots/air-quality.png) |

| Heat | District detail |
| --- | --- |
| ![Heat](docs/screenshots/Heat-analysis.png) | ![District detail](docs/screenshots/District-detail.png) |

## Pages

1. Overview: KPI cards, bubble map of districts by AQI, AQI vs temperature trend, season and division slicers
2. Air quality: district x month AQI heatmap, AQI category mix by division, top 10 districts by poor-air days
3. Heat: heatwave days by district, temperature trend by division, heat vs AQI scatter
4. District detail: drill-through from any district, compared with the state average

## Findings

- Jaisalmer had the most poor-air days (576), then Bharatpur (407) and Sri Ganganagar (258).
- Worst single day: Alwar, AQI 500 (Severe) on 24 May 2025.
- Hottest: Jodhpur, 48.3 °C on 27 May 2024.
- Poor air and a heatwave on the same day is rare: 8 district-days in total, 4 of them in Jaisalmer. Poor air shows up in summer too (dust in May), but 45 °C+ days are only 195 of 36,102.

Poor air = AQI Poor or worse. Heatwave = max temp 45 °C or more.

## Data model

Star schema built by `src/build_model.py` (standard library only):

- `fact_daily`: one row per district per day (temps, PM2.5, PM10, India AQI, category, flags)
- `fact_alerts`: days with poor air or a heatwave
- `dim_district`: district, division, lat/long
- `dim_date`: calendar with Indian seasons

DAX measures are in `measures.dax`, the theme in `theme.json`.

To rebuild: copy `gold_daily.csv`, `gold_alerts.csv` and `districts.csv` from the pipeline repo into `data/raw/` and run `python src/build_model.py`. Then open the .pbix and hit Refresh.

AQI values are CAMS model estimates from Open-Meteo (CC BY 4.0), not CPCB station data.
