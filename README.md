
# 🌦️ Open-Meteo Weather API – Weather Data Analysis
### *API Integration, Data Processing, Data Validation & SQL Server Practice*

---

## ⚡ Repository Quick Access

### 📄 1. Project Documentation

| Resource | File |
|---|---|
| 📄 Project Report | [Weather API Project Report](Weather_ETL_Pipeline_Report.pdf) |
| 📘 Technical Design Document | [Technical Design Document](Weather_ETL_Technical_Design_Document.pdf) |

### 🐍 2. Python API Integration & SQL Server Practice

| Resource | File |
|---|---|
| 📓 API Integration Notebook | [Weather API Data Processing](Weather_API_ETL_Pipeline_Basics.ipynb) |
| 📓 SQL Server Notebook | [Python & SQL Server Integration](Weather_API_ETL_Pipeline_SQL_Server%20%281%29.ipynb) |

### 📁 3. Dataset & Data Processing

| Resource | File |
|---|---|
| 📊 Weather Dataset | [Hyderabad Weather Data CSV](hyderabad_weather_data.csv) |

### 🏗️ 4. Technical Documentation & Project Visuals

| Resource | File |
|---|---|
| 🏗️ Project Architecture | [Weather Data Architecture](weather-data-etl-pipeline.png.jpeg) |

### 📌 5. Repository Documentation

| Resource | File |
|---|---|
| 📖 Project README | [README.md](README.md) |

---

## 📑 Table of Contents

- 🗂️ [Project Overview](#project-overview)
- 🎯 [Project Objectives](#project-objectives)
- 🛠️ [Tools & Technologies](#tools--technologies)
- 🏗️ [Project Architecture](#project-architecture)
- 🔄 [Project Workflow](#project-workflow)
  - [Extract – API Integration](#extract--api-integration)
  - [Transform – Data Processing](#transform--data-processing)
  - [Validate – Data Quality Checks](#validate--data-quality-checks)
  - [Export – Data Storage](#export--data-storage)
  - [SQL Server Integration](#sql-server-integration)
- 📊 [Dataset Overview](#dataset-overview)
- 🔄 [Source-to-Target Data Mapping](#source-to-target-data-mapping)
- 📈 [Key Results](#key-results)
- 📁 [Project Structure](#project-structure)
- 🚀 [Future Enhancements](#future-enhancements)
- 👩‍💻 [About This Project](#about-this-project)

---

## 🗂️ Project Overview

This project demonstrates practical experience with **weather API integration, data processing, data quality validation, and SQL Server connectivity** using Python.

Hourly weather forecast data for Hyderabad was retrieved from the Open-Meteo API. The JSON response was converted into a structured Pandas DataFrame, inspected for data quality, exported into CSV format, and used for SQL Server integration practice.

The exercise focuses on understanding the individual steps involved in working with API-based data rather than presenting it as a production or automated end-to-end pipeline.

### 📌 Project Highlights

- 🌐 Retrieved hourly weather forecast data using the Open-Meteo API.
- 🐍 Converted API JSON responses into a Pandas DataFrame.
- 📊 Processed and organized weather information using Python.
- 🔍 Performed basic data quality checks.
- 📁 Exported the processed dataset into CSV format.
- 🗄️ Practiced Python-to-SQL Server connectivity.
- ✅ Practiced verifying records stored in SQL Server.

### 🔄 Overall Process

**API Extraction → Data Processing → Data Validation → CSV Export → SQL Server Integration**

---

## 🎯 Project Objectives

- 🌐 Retrieve hourly weather forecast data through API integration.
- 📡 Understand API requests and JSON responses.
- 🐍 Convert JSON responses into structured datasets.
- 📊 Process and transform data using Python and Pandas.
- 🔍 Inspect dataset structure, missing values, and duplicate records.
- ✅ Perform basic data quality checks.
- 📁 Export processed weather data into CSV format.
- 🗄️ Understand Python-to-SQL Server connectivity.
- 📈 Practice loading and verifying records in SQL Server.

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| 🐍 Python | Data processing and API integration |
| 🐼 Pandas | Data manipulation and transformation |
| 🌐 Requests | API requests and response handling |
| ☁️ Open-Meteo API | Weather data source |
| 📄 JSON | API response format |
| 📁 CSV | Processed dataset export |
| 🗄️ Microsoft SQL Server | Database storage and practice |
| 🔌 PyODBC | Python database connectivity |
| ⚙️ SQLAlchemy | Database engine and SQL integration |
| 📓 Jupyter Notebook | Development and execution environment |
| 🐍 Anaconda | Python environment management |

---

## 🏗️ Project Architecture

### 🌦️ Weather API Data Processing Workflow

The architecture illustrates how weather data moves from API extraction through Python-based processing, validation, CSV export, and SQL Server integration.

![🌦️ Weather Data Architecture](weather-data-etl-pipeline.png.jpeg)

### 🔄 Architecture Workflow

```text
☁️ Open-Meteo Weather API
          ↓
🌐 API Request & JSON Response
          ↓
🐍 Python & Pandas
          ↓
📊 Data Processing
          ↓
🔍 Data Quality Validation
          ↓
📁 CSV Export
          ↓
🗄️ SQL Server Integration Practice
          ↓
✅ Record Verification
```

---

## 🔄 Project Workflow

### 1️⃣ Extract – API Integration

- 🌐 Connected to the Open-Meteo Weather API.
- 📍 Retrieved hourly weather forecast data for Hyderabad, India.
- 🗺️ Used latitude and longitude coordinates to specify the location.
- 🌡️ Extracted temperature, relative humidity, wind speed, and precipitation data.
- 📡 Practiced handling API responses and request errors.

### 2️⃣ Transform – Data Processing

- 📄 Converted the API JSON response into a Pandas DataFrame.
- 📊 Organized the extracted information into rows and columns.
- 📅 Converted the time column into datetime format.
- 🐍 Prepared the dataset for validation and export.

### 3️⃣ Validate – Data Quality Checks

Performed basic data quality checks using Pandas.

**Validation Activities:**

- 🔍 Inspected dataset columns and structure.
- 📊 Checked the number of rows and columns.
- ❌ Checked for missing values.
- 🔄 Identified duplicate records.
- 📈 Generated descriptive statistics.
- 🏷️ Inspected column data types.

### 4️⃣ Export – Data Storage

- 📄 Worked with the original API JSON response.
- 📁 Exported the processed weather dataset into CSV format.
- 💾 Stored the dataset for further analysis and database practice.

### 5️⃣ SQL Server Integration

- 🗄️ Practiced connecting Python to Microsoft SQL Server.
- 🔌 Used PyODBC and SQLAlchemy for database connectivity.
- ⚙️ Created a SQLAlchemy database engine.
- 📥 Worked with loading the processed weather dataset into SQL Server.
- ✅ Practiced verifying the records stored in the database.

---

## 📊 Dataset Overview

The dataset contains hourly weather forecast information for Hyderabad, India.

### 📌 Dataset Summary

| Attribute | Details |
|---|---|
| 📍 Location | Hyderabad, India |
| 🌐 Latitude | 17.3850 |
| 🌐 Longitude | 78.4867 |
| 📅 Forecast Period | 1 Day |
| 📊 Total Records | 24 |
| 📁 Total Columns | 5 |

### 📋 Dataset Columns

| Column | Description |
|---|---|
| `time` | Weather timestamp |
| `temperature_2m` | Temperature at 2 metres |
| `relative_humidity_2m` | Relative humidity |
| `wind_speed_10m` | Wind speed at 10 metres |
| `precipitation` | Precipitation amount |

---

## 🔄 Source-to-Target Data Mapping

The following table shows how the API response fields were organized into the Pandas DataFrame and SQL Server columns.

| API Source Field | DataFrame / SQL Server Column | Data Type | Transformation |
|---|---|---|---|
| `time` | `time` | datetime | Converted to datetime format |
| `temperature_2m` | `temperature_2m` | float | Structured using Pandas |
| `relative_humidity_2m` | `relative_humidity_2m` | integer | Structured using Pandas |
| `wind_speed_10m` | `wind_speed_10m` | float | Structured using Pandas |
| `precipitation` | `precipitation` | float | Structured using Pandas |

---

## 📈 Key Results

### ✅ Data Processing Results

- 🌐 Successfully retrieved weather data through API integration.
- 📊 Processed **24 hourly weather records**.
- 📁 Organized the data into **5 structured columns**.
- ❌ Identified **0 missing values**.
- 🔄 Identified **0 duplicate records**.
- 🐍 Converted JSON data into a structured Pandas DataFrame.
- 📄 Exported the processed dataset into CSV format.
- 🗄️ Practiced Python-to-SQL Server integration.
- 🔍 Practiced verifying records stored in the database.

### 📊 Dataset Summary

| Metric | Result |
|---|---:|
| Total Records | 24 |
| Total Columns | 5 |
| Missing Values | 0 |
| Duplicate Records | 0 |
| Forecast Period | 1 Day |

---

## 📁 Project Structure

The repository files are maintained directly in the main project directory.

```text
Open-Meteo-Weather-API/
│
├── README.md
│
├── Weather_API_ETL_Pipeline_Basics.ipynb
├── Weather_API_ETL_Pipeline_SQL_Server (1).ipynb
│
├── Weather_ETL_Pipeline_Report.pdf
├── Weather_ETL_Technical_Design_Document.pdf
│
├── hyderabad_weather_data.csv
│
└── weather-data-etl-pipeline.png.jpeg
```

---

## 🚀 Future Enhancements

- ⏰ Automate scheduled API data extraction.
- 🌍 Extend data collection to multiple locations.
- 🌐 Integrate additional weather APIs.
- 📊 Store larger historical weather datasets.
- 📈 Develop interactive Power BI dashboards.
- 🔍 Perform weather trend and pattern analysis.

---

## 👩‍💻 About This Project

This is a practical API integration and data processing exercise focused on understanding how external API data can be retrieved, transformed, validated, exported, and connected to a relational database.

### 👩‍💻 Author

**Shaik Asmatha**

Aspiring Data Analyst | Data Science Graduate

- 🐙 **GitHub:** [As-01-Asma](https://github.com/As-01-Asma)
- 🌐 **Portfolio:** [My Portfolio](https://celadon-tartufo-fc56fc.netlify.app)

---
