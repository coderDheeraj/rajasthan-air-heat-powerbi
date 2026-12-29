# Rajasthan Air & Heat Watch - Power BI Dashboard

**A Power BI report exploring air quality, extreme heat, and their overlap across Rajasthan.**

The report brings daily air-quality estimates and weather data together to help answer:
**Where and when do people face poor air, extreme heat, or both?**

It covers all **33 districts** and **7 administrative divisions** of Rajasthan, with a district-level daily dataset spanning **January 1, 2024 to December 29, 2026**.

> **Data note:** Air-quality values are modeled estimates from CAMS, not readings from a network of ground-based regulatory monitors. Treat the report as an analytical project, not as an official health advisory or warning system.

## Report preview

| Overview | Air quality |
| --- | --- |
| ![Overview page](docs/screenshots/overview.png) | ![Air quality page](docs/screenshots/air-quality.png) |

| Heat analysis | District detail |
| --- | --- |
| ![Heat analysis page](docs/screenshots/Heat-analysis.png) | ![District detail page](docs/screenshots/District-detail.png) |

Open [Rajasthan_Air_Heat_Watch.pbix](Rajasthan_Air_Heat_Watch.pbix) in Power BI Desktop to explore the report.

## Project highlights

- **36,102 district-day records** across 33 districts and 1,094 calendar days.
- **2,513 alert records** for district-level air-quality and heat events.
- **18 DAX measures** for AQI, poor-air and heatwave days, district rankings, state comparisons, and more.
- A four-page report with district and seasonal analysis, conditional formatting, and district drill-through.
- A reproducible Python data-model build script and a custom Power BI theme.

## Report pages

1. **Overview** - KPI cards, a district bubble map, AQI and temperature trends, and season/division filters.
2. **Air quality** - District-by-month AQI heatmap, category mix by division, poor-air rankings, and a detailed observations table.
3. **Heat analysis** - Heatwave-day comparisons, temperature trends by division, and a scatter plot highlighting districts with both poor air and heat.
4. **District detail** - Drill-through page comparing a selected district with the state average, with district rankings and alert details.

## Findings in the current data snapshot

- **Alwar** recorded the highest India AQI value: **500 (Severe)** on May 24, 2025.
- **Jodhpur** recorded the highest daily maximum temperature: **48.3 C** on May 27, 2024.
- **Jaisalmer** had the most poor-air district-days (**576**) and the most days with both poor air and a heatwave (**3**).
- Across the dataset, poor air and a heatwave occurred together on **7 district-days**.

These are descriptive results from the included data snapshot, not causal conclusions. The project flags a poor-air day as AQI category **Poor or worse**, and a heatwave day as **Heatwave or Severe Heatwave**. A double-burden day requires both flags for the same district and date.

## Data and methodology

The input data is produced by the [Rajasthan Air & Heat Watch pipeline](https://github.com/coderDheeraj/rajasthan-air-heat-watch), which combines Open-Meteo weather data with CAMS air-quality estimates. The upstream project identifies the data under **CC BY 4.0**; see it for source attribution and pipeline details.

This repository contains the generated model tables used by the report. The upstream raw CSV inputs are not included. The Python build script derives:

| Table | Grain / purpose |
| --- | --- |
| `fact_daily` | One row per district per day, with weather, AQI, categories, and poor-air/heatwave flags |
| `fact_alerts` | District-level air-quality and heat alert records |
| `dim_district` | District names, administrative divisions, and map coordinates |
| `dim_date` | Calendar attributes, month sorting, weekdays, and Indian seasons |

The model uses a star schema: `dim_district` and `dim_date` relate one-to-many to both fact tables. Poor-air and heatwave flags are derived from the category ranks in `src/build_model.py`. The AQI color measure uses CPCB-style AQI bands, and the PM2.5 comparison measure uses a 15 ug/m3 24-hour guideline.

## Open the report

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open `Rajasthan_Air_Heat_Watch.pbix`.
3. If Power BI asks for data source locations, point the CSV queries to this repository's `data/model/` folder.
4. Use the report filters, visuals, and district drill-through to explore the data.

## Rebuild the model

Python 3.9 or newer is required. The build script uses only the Python standard library.

1. Obtain `gold_daily.csv`, `gold_alerts.csv`, and `districts.csv` from the upstream pipeline.
2. Place those files in `data/raw/` using those exact filenames.
3. From the repository root, run:

   ```powershell
   python src/build_model.py
   ```

The script writes the four CSV tables to `data/model/` and prints a summary of the data period and notable AQI, temperature, and district-level results. It overwrites the generated model CSVs.

For instructions to recreate the Power BI model and visuals from the CSVs, see [BUILD.md](BUILD.md). Measure definitions are in [measures.dax](measures.dax), and the report theme is in [theme.json](theme.json).

## Repository structure

```text
.
|-- Rajasthan_Air_Heat_Watch.pbix   # Power BI report
|-- BUILD.md                        # Step-by-step report build guide
|-- measures.dax                    # DAX measure definitions
|-- theme.json                      # Custom report theme
|-- data/
|   |-- model/                      # Generated CSV tables used by the report
|   `-- raw/                        # Local upstream inputs (not committed)
|-- docs/
|   `-- screenshots/                # Report page previews
`-- src/
    `-- build_model.py              # Creates the Power BI model tables
```
