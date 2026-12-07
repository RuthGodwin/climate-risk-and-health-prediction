# Climate Risk and Health Prediction

## Project Overview

This project explores the relationship between climate conditions and reported deaths across different population groups and geographical locations.

Using Python for data analysis, the project examines how temperature, precipitation, age, gender, location, and climate sensitivity relate to recorded deaths.

The aim is to identify patterns that can support a better understanding of climate-related health risks and inform public health planning.

## Problem Statement

Climate change and extreme weather conditions can create significant health risks, particularly for vulnerable populations.

Understanding how climate conditions interact with demographic and geographical factors is important for identifying populations that may be more exposed to climate-related health risks.

This project investigates these relationships using a climate and health dataset.

## Project Objectives

- Explore the relationship between climate conditions and reported deaths.
- Examine death patterns across age groups and gender.
- Compare reported deaths in rural and peri-urban locations.
- Investigate the relationship between temperature, precipitation, and reported deaths.
- Examine the distribution of climate-sensitive populations.
- Perform data cleaning and quality checks.
- Generate insights that can support climate and public health research.

## Dataset Description

The dataset contains information on reported deaths, demographic characteristics, geographical locations, and climate indicators.

Key variables include:

| Variable | Description |
|---|---|
| ID | Unique record identifier |
| Zone | Geographical classification |
| Gender | Gender of the individual |
| Deathdate | Date of recorded death |
| Age | Age of the individual |
| Avg_temperature | Average temperature |
| Max_temperature | Maximum temperature |
| Min_temperature | Minimum temperature |
| Precipitation | Recorded precipitation |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |
| Location | Location classification |
| Is_climate_sensitive | Climate sensitivity indicator |

## Tools and Technologies

- Python
- JupyterLab
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization

## Data Analysis Process

The project follows these stages:

1. **Data Loading:** Importing the dataset into Python.
2. **Data Inspection:** Examining dataset structure, columns, and data types.
3. **Data Cleaning:** Checking for missing values, duplicates, and inconsistencies.
4. **Exploratory Data Analysis:** Investigating demographic, geographical, and climate-related patterns.
5. **Comparative Analysis:** Examining relationships between age, gender, location, climate sensitivity, and recorded deaths.
6. **Insight Generation:** Interpreting findings and identifying possible public health implications.

## Preliminary Findings

The analysis identified the following patterns:

- A total of 3,146 death records were examined.
- Rural locations accounted for 1,972 records, while peri-urban locations accounted for 1,174.
- Male records accounted for 1,645 deaths, compared with 1,501 female records.
- Children aged 0–4 represented the largest age-group category, with 1,733 records.
- The average temperature across the dataset was approximately 22.07°C.
- Most recorded observations fell within the low-precipitation category.

These findings describe patterns in the dataset and should not be interpreted as evidence that climate conditions directly caused the recorded deaths.

## Data Quality Checks

The analysis included checks for:

- Negative age values.
- Invalid geographical coordinates.
- Inconsistent minimum and maximum temperature values.
- Missing values and duplicate records.

No negative ages, invalid coordinates, or instances where minimum temperature exceeded maximum temperature were identified in the reported quality checks.

## Project Significance

This project demonstrates how data analysis can help uncover patterns in climate and health information.

The insights may contribute to discussions around:

- Climate-related health vulnerability.
- Population risk assessment.
- Public health planning.
- Evidence-based environmental decision-making.

## Limitations

- The findings are based on the available dataset.
- Observed relationships do not establish causation.
- Additional contextual information would be needed to explain the underlying causes of the recorded patterns.

## Project Status

Completed exploratory data analysis and preliminary insight generation.

## Authors

**Ruth Godwin-Okoh**, **Ahmed Musa Ahmed**, **Wilson Icheku**, **Abdullahi Suraj-deen**

## Repository Contents

- `Climate Risk & H.ipynb` – Jupyter Notebook containing the analysis.
- `README.md` – Project documentation.
