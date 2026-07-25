# Air Quality and Health Impact Analysis with Power BI

## Project Overview

This project analyzes air quality data and its potential impact on public health using Microsoft Power BI. The main objective is to explore pollution indicators, identify air quality patterns, and visualize how different environmental factors may relate to health impact levels.

The report was developed as a final Power BI assignment. It includes an interactive dashboard, the original dataset, and supporting files used during the analysis process.

## Topic

**Analysis of Air Quality and Health Impact Based on Pollution Indicators**

This topic focuses on understanding how air pollution indicators such as AQI, PM2.5, PM10, NO2, SO2, CO, and other related measures can be used to evaluate air quality conditions and possible health risks.

## Dataset

The dataset used in this project is:

```text
air_quality_health_impact_data.csv
```

The dataset contains more than 500 records and includes multiple air quality and health-related variables. It is suitable for descriptive analysis, dashboard design, and basic correlation exploration in Power BI.

## Main Files

```text
Air quality health impact.pbix
air_quality_health_impact_data.csv
Air_Quality_PowerBI_Theme.json
```

File description:

- `Air quality health impact.pbix`: Power BI report file containing the completed dashboards.
- `air_quality_health_impact_data.csv`: Original dataset used for analysis.
- `Air_Quality_PowerBI_Theme.json`: Custom Power BI theme used to keep colors and chart styles consistent.

## Dashboard Pages

The Power BI report includes several dashboard pages:

1. **Home**
   - Provides the project title and navigation buttons.
   - Helps users move quickly between dashboard pages.

2. **Overview**
   - Presents key summary indicators.
   - Shows the overall picture of air quality and health impact.

3. **Pollutant Analysis**
   - Compares major air pollution indicators.
   - Helps identify which pollutants have higher average values.

4. **Health Impact**
   - Focuses on health-related indicators.
   - Explores how pollution levels may be associated with health impact scores.

5. **Correlation and Risk**
   - Uses scatter charts and comparative visuals.
   - Helps examine possible relationships between AQI, pollutants, and health impact.

## Key Metrics

The report may include the following measures:

- Total records
- Average AQI
- Average PM2.5
- Average PM10
- Average NO2
- Average SO2
- Average CO
- Average health impact score
- Count of high-risk observations

## Tools Used

- Microsoft Power BI Desktop
- Power Query Editor
- DAX
- Git and GitHub

## Power BI Techniques Applied

This project applies several Power BI techniques, including:

- Data importing from CSV
- Data cleaning and transformation with Power Query Editor
- Creating calculated columns and measures with DAX
- Building KPI cards
- Designing bar charts, column charts, donut charts, matrix tables, and scatter charts
- Applying a custom report theme
- Creating a Home page and page navigation buttons
- Formatting dashboards with consistent colors and layout

## Suggested Color Theme

The dashboard uses a clean environmental color palette:

```text
Dark Blue: #1F4E79
Light Blue: #5B9BD5
Green: #70AD47
Orange: #F4B183
Red: #C00000
Gray: #7F7F7F
Teal: #2A9D8F
```

Color meaning:

- Green represents better or safer air quality.
- Orange represents warning or medium risk.
- Red represents high pollution or higher health risk.
- Blue is used as the main dashboard color for consistency.

## How to Open the Report

1. Download or clone this repository.
2. Open `Air quality health impact.pbix` using Microsoft Power BI Desktop.
3. If Power BI asks for the data source path, reconnect it to `air_quality_health_impact_data.csv`.
4. Refresh the report.

## Limitations

This analysis is mainly descriptive. The dataset does not include demographic fields such as age group, gender, or geographic region, so the report does not analyze air quality by population group or location.

The visualizations show patterns and possible relationships, but they should not be interpreted as direct causal evidence.

## Conclusion

This Power BI project provides a visual analysis of air quality and health impact indicators. Through interactive dashboards, the report helps users understand pollution patterns, compare pollutant levels, and explore possible health-related risks.

The project demonstrates how Power BI can be used to transform raw environmental data into meaningful and easy-to-understand visual insights.
