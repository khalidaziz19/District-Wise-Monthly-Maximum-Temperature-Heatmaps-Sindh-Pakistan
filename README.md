# District-Wise-Monthly-Maximum-Temperature-Heatmaps-Sindh-Pakistan
Python-based climate data visualization project generating year-wise monthly maximum temperature heatmaps for six selected districts of Sindh, Pakistan. The project highlights seasonal temperature patterns, historical variations, and extreme heat conditions using district-wise visualizations with a consistent colour scale.


Monthly Maximum Temperature Trends by District
Overview

This script generates individual monthly maximum temperature trend charts for each district using historical temperature data from NASA.

It displays monthly maximum temperatures across different years, highlighting the latest five years in distinct colours while representing earlier years in grey. This approach facilitates comparison of recent temperature patterns against historical records.

Key Features
District-wise analysis: Generates a separate temperature trend chart for each district.
Monthly temperature trends: Visualizes maximum temperatures from January to December.
Historical comparison: Displays earlier years in grey for historical context.
Recent-year highlighting: Highlights the latest five years using distinct colours.
Hottest temperature annotation: Identifies and annotates the highest temperature recorded during the highlighted years.
Date identification: Displays the date associated with the hottest recorded temperature.
Data quality filtering: Excludes months with fewer than 20 observation days.
High-resolution output: Saves charts at 300 DPI for reporting and publication purposes.
Methodology
Load the monthly temperature dataset.
Standardize district names.
Filter records based on a minimum threshold of 20 observation days.
Group temperature records by district, year, and month.
Extract monthly maximum temperature values.
Display historical years using grey lines.
Highlight the latest five available years using distinct colours.
Identify and annotate the highest temperature among the highlighted years, including its recorded date.
Generate and export individual district-level trend charts.
Input Data Requirements
Column	Description
DISTRICT	District name
Year	Observation year
Month	Month number (1–12)
MAX_TEMP_C	Monthly maximum temperature (°C)
MAX_TEMP_DATE	Date of maximum temperature
N_DAYS	Number of days with available observations
Configuration
python
CSV = "sindh_monthly_temperature_2025_NASA.csv"

MIN_DAYS = 20
HIGHLIGHT = 5

OUTPUT_FOLDER = "district_temperature_plots"

CSV: Input temperature dataset.
MIN_DAYS: Minimum observation days required.
HIGHLIGHT: Number of most recent years to highlight.
OUTPUT_FOLDER: Directory for saving generated charts.
Output

The script generates one monthly maximum temperature trend chart per district and saves the images in the district_temperature_plots directory.

Applications
Historical and recent temperature trend comparison.
Identification of seasonal temperature variations.
Assessment of recent extreme heat conditions.
District-level climate monitoring.
Identification of the hottest recorded temperature and its date.
Climate reporting and dashboard development.
