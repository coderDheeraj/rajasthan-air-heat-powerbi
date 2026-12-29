# Rajasthan Air & Heat: Power BI Report

A 4-page Power BI report on air quality and heat across Rajasthan's 33 districts.
**Question:** where and when do people face bad air, extreme heat, or both?

Data comes from my [Rajasthan Air & Heat Watch](../rajasthan-air-heat-watch) pipeline
(Open-Meteo weather + CAMS air-quality estimates, CC BY 4.0), which refreshes daily.

## Pages
1. **Overview**: KPIs, district bubble map, AQI vs temperature trend
2. **Air quality**: district x month AQI heatmap, CPCB category mix by division
3. **Heat**: heatwave days, temperature vs AQI ("double burden") scatter
4. **District drill-through**: any district compared with the state average

## Data model
Star schema: `fact_daily`, `fact_alerts` -> `dim_district` (7 divisions), `dim_date` (Indian seasons).
About 18 DAX measures in `measures.dax`. Custom theme in `theme.json`.

## Key findings
- _write 3 findings here from your own report_

## Run
```
python src/build_model.py
```
Then open `Rajasthan_Air_Heat_Watch.pbix`, Home > Refresh.

## Report pages

![Overview](docs/screenshots/overview.png)
![Air quality](docs/screenshots/air-quality.png)
![Heat analysis](docs/screenshots/Heat-analysis.png)
![District detail](docs/screenshots/District-detail.png)
