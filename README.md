
# 🌦️ Open-Meteo Weather API – Weather Data Analysis

### *API Integration, Data Processing, Data Validation & SQL Server Practice*

## ⚡ Repository Quick Access

| Resource | Description |
|---|---|
| [📓 API Integration Notebook](Weather_API_ETL_Pipeline_Basics.ipynb) | Open-Meteo API extraction and weather data processing |
| [📓 SQL Server Notebook](Weather_API_ETL_Pipeline_SQL_Server%20%281%29.ipynb) | Python and SQL Server integration |
| [📄 Project Report](Weather_ETL_Pipeline_Report.pdf) | Project overview and results |
| [📄 Technical Design Document](Weather_ETL_Technical_Design_Document.pdf) | Technical workflow and design |
| [📊 Weather Dataset](hyderabad_weather_data.csv) | Processed hourly weather dataset |
| [🖼️ Project Architecture](weather-data-etl-pipeline.png.jpeg) | Weather data workflow diagram |
| [📘 README](README.md) | Project documentation |

---

## 📑 Table of Contents

1. [Project Overview](#project-overview)
2. [Project Architecture](#project-architecture)
3. [Project Objectives](#project-objectives)
4. [Tools & Technologies](#tools-technologies)
5. [Project Workflow](#project-workflow)
   - [Extract – API Integration](#extract-api-integration)
   - [Transform – Data Processing](#transform-data-processing)
   - [Validate – Data Quality Checks](#validate-data-quality-checks)
   - [Export – Data Storage](#export-data-storage)
   - [SQL Server Integration](#sql-server-integration)
6. [Dataset Overview](#dataset-overview)
7. [Source-to-Target Data Mapping](#source-to-target-data-mapping)
8. [Key Results](#key-results)
9. [Project Files](#project-files)
10. [Future Enhancements](#future-enhancements)
11. [Author](#author)

---

<a id="project-overview"></a>
## 📌 Project Overview

This project demonstrates practical experience with weather API integration, data processing, data quality validation, and SQL Server connectivity using Python.

Hourly weather forecast data for Hyderabad was retrieved from the Open-Meteo API. The JSON response was converted into a structured Pandas DataFrame, inspected for data quality, exported into CSV format, and used for SQL Server integration practice.

The exercise covers the following workflow:

**API Extraction → Data Processing → Data Validation → Data Export → SQL Server Integration**

---

<a id="project-architecture"></a>
## 🖼️ Project Architecture

### Weather API Data Processing Workflow

The architecture illustrates the flow of weather data from API extraction through Python-based processing and database integration.

![Weather Data Architecture](weather-data-etl-pipeline.png.jpeg)

---

<a id="project-objectives"></a>
## 🎯 Project Objectives

- Retrieve hourly weather forecast data through API integration.
- Understand API requests and JSON responses.
- Convert JSON responses into structured datasets.
- Process and transform data using Python and Pandas.
- Inspect dataset structure, missing values, and duplicate records.
- Perform basic data quality checks.
- Export processed weather data into CSV format.
- Understand Python-to-SQL Server connectivity.
- Practice loading and verifying records in SQL Server.

---

<a id="tools-technologies"></a>
## 🛠️ Tools & Technologies

- **Programming Language:** Python
- **Data Processing:** Pandas
- **API Integration:** Requests
- **Data Source:** Open-Meteo Weather API
- **Data Formats:** JSON, CSV
- **Database:** Microsoft SQL Server
- **Database Connectivity:** PyODBC, SQLAlchemy
- **Development Environment:** Jupyter Notebook (Anaconda)

---

<a id="project-workflow"></a>
## 🔄 Project Workflow

<a id="extract-api-integration"></a>
### 1. Extract – API Integration

- Connected to the Open-Meteo Weather API.
- Retrieved hourly weather forecast data for Hyderabad, India.
- Used latitude and longitude coordinates to specify the location.
- Extracted temperature, relative humidity, wind speed, and precipitation data.
- Practiced handling API responses and request errors.

<a id="transform-data-processing"></a>
### 2. Transform – Data Processing

- Converted the API JSON response into a Pandas DataFrame.
- Organized the extracted information into rows and columns.
- Converted the time column into datetime format.
- Prepared the dataset for validation and export.

<a id="validate-data-quality-checks"></a>
### 3. Validate – Data Quality Checks

Performed basic data quality checks using Pandas:

- Inspected dataset columns and structure.
- Checked the number of rows and columns.
- Checked for missing values.
- Identified duplicate records.
- Generated descriptive statistics.
- Inspected column data types.

<a id="export-data-storage"></a>
### 4. Export – Data Storage

- Worked with the original API JSON response.
- Exported the processed weather dataset into CSV format.
- Stored the dataset for further analysis and database practice.

<a id="sql-server-integration"></a>
### 5. SQL Server Integration

- Practiced connecting Python to Microsoft SQL Server.
- Used PyODBC and SQLAlchemy for database connectivity.
- Created a SQLAlchemy database engine.
- Worked with loading the processed weather dataset into SQL Server.
- Practiced verifying the records stored in the database.

---

<a id="dataset-overview"></a>
## 📊 Dataset Overview

The dataset contains hourly weather forecast information for Hyderabad, India.

| Attribute | Details |
|---|---|
| Location | Hyderabad, India |
| Latitude | 17.3850 |
| Longitude | 78.4867 |
| Forecast Period | 1 Day |
| Total Records | 24 |
| Total Columns | 5 |

### Dataset Columns

| Column | Description |
|---|---|
| time | Weather timestamp |
| temperature_2m | Temperature at 2 metres |
| relative_humidity_2m | Relative humidity |
| wind_speed_10m | Wind speed at 10 metres |
| precipitation | Precipitation amount |

---

<a id="source-to-target-data-mapping"></a>
## 🔄 Source-to-Target Data Mapping

| API Source Field | DataFrame / SQL Server Column | Data Type | Transformation |
|---|---|---|---|
| time | time | datetime | Converted to datetime format |
| temperature_2m | temperature_2m | float | Structured using Pandas |
| relative_humidity_2m | relative_humidity_2m | integer | Structured using Pandas |
| wind_speed_10m | wind_speed_10m | float | Structured using Pandas |
| precipitation | precipitation | float | Structured using Pandas |

---

<a id="key-results"></a>
## 📈 Key Results

The processed weather dataset contained:

- **24** hourly weather records.
- **5** structured columns.
- **0** missing values.
- **0** duplicate records.
- Retrieved weather data through API integration.
- Converted JSON data into a structured Pandas DataFrame.
- Exported the processed dataset into CSV format.
- Practiced Python-to-SQL Server integration.
- Verified the records stored in the database.

---

<a id="project-files"></a>
## 📁 Project Files

| File | Description |
|---|---|
| `Weather_API_ETL_Pipeline_Basics.ipynb` | API integration and weather data processing |
| `Weather_API_ETL_Pipeline_SQL_Server (1).ipynb` | SQL Server connectivity and database practice |
| `Weather_ETL_Pipeline_Report.pdf` | Project report |
| `Weather_ETL_Technical_Design_Document.pdf` | Technical design documentation |
| `hyderabad_weather_data.csv` | Processed hourly weather dataset |
| `weather-data-etl-pipeline.png.jpeg` | Project architecture diagram |
| `README.md` | Project documentation |

---

<a id="future-enhancements"></a>
## 🚀 Future Enhancements

- Automate scheduled API data extraction.
- Extend data collection to multiple locations.
- Integrate additional weather APIs.
- Store larger historical weather datasets.
- Develop interactive Power BI dashboards.
- Perform weather trend and pattern analysis.

---

<a id="author"></a>
## 👩‍💻 Author

**Shaik Asmatha**

Aspiring Data Analyst | Data Science Graduate

- **GitHub:** [As-01-Asma](https://github.com/As-01-Asma)
- **Portfolio:** [My Portfolio](https://celadon-tartufo-fc56fc.netlify.app)

---
