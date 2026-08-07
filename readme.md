
# Weather Analysis Dashboard

## Overview

This project is an interactive **Weather Analysis Dashboard** built in **Power BI** using live weather data collected from a Weather API. The dashboard provides current weather conditions, 7-day forecasts, air quality information, and other key weather insights for multiple cities.

## Tools Used

- Power BI Desktop
- Weather API
- Power Query (Data Transformation)

## Data Preparation

The weather data was fetched directly from the API for five cities:

- Surat
- Goa
- Leh
- Rishikesh
- Ujjain

The API returned both **current** and **forecast** weather data. Using Power Query, the data was transformed by:

- Separating current and forecast data into different tables.
- Splitting forecast data into daily and hourly tables.
- Merging data from all cities into a unified model.
- Creating a dedicated Measures table for DAX calculations and reusable metrics.

## Dashboard Features

- Dynamic city selection using interactive buttons.
- Day-wise weather selection with navigation buttons.
- Current weather summary for the selected city.
- 7-day weather forecast with trend analysis.
- Sunrise and sunset timings.
- Air Quality Index (AQI) with pollutant details.
- Chance of rain by day.
- Weather metrics including:
  - Temperature
  - Humidity
  - Wind Speed
  - Visibility
  - Pressure
  - UV Index
  - Precipitation

## Key Highlights

- Live weather data sourced through an API.
- Advanced Power Query transformations and data modeling.
- Interactive navigation using buttons, bookmarks, and dynamic visuals.
- Responsive dashboard where all visuals update based on the selected city and forecast day.
