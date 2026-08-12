# 🚗 Road Accident Analysis Dashboard | Power BI

## 📊 Project Overview

The **Road Accident Analysis Dashboard** is a Power BI data analytics project designed to analyze road accident data and identify patterns related to **accident severity, casualties, vehicles, road conditions, weather, location, time, and other contributing factors**.

The project transforms a large road accident dataset into an interactive dashboard that helps users understand accident trends, identify high-risk conditions, and derive meaningful insights from the data.

---

## 🎯 Project Objectives

The main objectives of this project are to:

* Analyze overall road accident trends.
* Identify the number of accidents and casualties.
* Understand accident severity distribution.
* Analyze accidents based on road and weather conditions.
* Identify patterns based on day, time, and location.
* Compare accidents in urban and rural areas.
* Analyze the relationship between vehicles involved and casualties.
* Identify road conditions and environmental factors associated with accidents.
* Build an interactive Power BI dashboard for data-driven analysis.

---

## 🗂️ Dataset

The project uses a road accident dataset containing approximately **308K accident records**.

### Dataset Details

| Attribute          | Details             |
| ------------------ | ------------------- |
| Records            | 307,973             |
| Columns            | 21                  |
| File Format        | Excel (.xlsx)       |
| Visualization Tool | Microsoft Power BI  |
| Data Preparation   | Excel / Power Query |
| Analysis           | Power BI / DAX      |

### Important Columns

* `Accident_Index`
* `Accident Date`
* `Day_of_Week`
* `Junction_Control`
* `Junction_Detail`
* `Accident_Severity`
* `Latitude`
* `Longitude`
* `Light_Conditions`
* `Local_Authority_(District)`
* `Number_of_Casualties`
* `Number_of_Vehicles`
* `Police_Force`
* `Road_Surface_Conditions`
* `Road_Type`
* `Speed_limit`
* `Time`
* `Urban_or_Rural_Area`
* `Weather_Conditions`
* `Vehicle_Type`

---

## 🛠️ Tools & Technologies

### Data Analysis

* Microsoft Excel
* Power Query
* Data Cleaning
* Exploratory Data Analysis

### Data Visualization

* Microsoft Power BI
* Power BI Visuals
* Interactive Filters & Slicers
* Maps
* KPI Cards
* Charts

### Data Modeling & Calculations

* DAX
* Data Modeling
* Calculated Measures
* Calculated Columns

---

## 🔄 Project Workflow

```text
Raw Accident Dataset
        ↓
Data Cleaning & Transformation
        ↓
Data Validation
        ↓
Data Modeling
        ↓
DAX Measures & Calculations
        ↓
Interactive Power BI Dashboard
        ↓
Analysis & Insights
```

---

## 🧹 Data Preparation

The dataset was prepared before visualization to improve data quality and consistency.

The preparation process included:

* Removing unnecessary fields.
* Handling missing values.
* Checking duplicate accident records.
* Standardizing categorical values.
* Converting date and time fields into appropriate formats.
* Validating numerical columns.
* Checking accident severity categories.
* Preparing geographical fields for map visualization.
* Creating analysis-ready fields using Power Query and DAX.

---

## 📈 Dashboard Features

The Power BI dashboard provides interactive analysis across multiple dimensions.

### KPI Analysis

The dashboard focuses on important metrics such as:

* **Total Accidents**
* **Total Casualties**
* **Total Vehicles Involved**
* **Accident Severity**
* **Accident Trends**

### Accident Analysis

Users can analyze accidents by:

* Accident severity
* Day of the week
* Accident date
* Time
* Road type
* Speed limit
* Junction type
* Urban/Rural area

### Environmental Analysis

The dashboard analyzes the influence of:

* Weather conditions
* Light conditions
* Road surface conditions
* Carriageway hazards

### Geographic Analysis

Geographical information such as **latitude, longitude, and local authority** can be used to identify accident-prone areas and understand the spatial distribution of accidents.

---

## 🔍 Key Analysis Areas

### 1. Accident Severity

Analyze the distribution of accidents across different severity levels:

* Slight
* Serious
* Fatal

This helps identify the proportion of accidents resulting in more severe outcomes.

### 2. Road Conditions

Analyze how different road surface conditions are associated with accidents.

Examples:

* Dry
* Wet or damp
* Snow
* Frost/Ice

### 3. Weather Conditions

Explore accident patterns under different weather conditions, including:

* Fine weather
* Rain
* Snow
* Fog
* Strong winds

### 4. Light Conditions

Analyze accidents occurring under:

* Daylight
* Darkness with street lighting
* Darkness without street lighting

### 5. Road Type

Compare accidents across different road types such as:

* Single carriageway
* Dual carriageway
* One-way street
* Roundabout
* Slip road

### 6. Urban vs Rural Analysis

Compare accident patterns between:

* Urban areas
* Rural areas

### 7. Time-Based Analysis

Analyze accident patterns based on:

* Year
* Month
* Day of week
* Hour
* Time of day

---

## 💡 Business Questions Answered

This project can help answer questions such as:

1. How many accidents occurred in the dataset?
2. How many casualties were recorded?
3. What percentage of accidents were serious or fatal?
4. Which days have the highest number of accidents?
5. Which road types experience the most accidents?
6. What weather conditions are most frequently associated with accidents?
7. How do accidents vary between urban and rural areas?
8. Which speed limits are associated with the highest number of accidents?
9. How do accidents vary according to light conditions?
10. Which local authorities have a higher concentration of accidents?
11. What is the relationship between the number of vehicles and casualties?
12. Which road surface conditions are most common during accidents?

---

## 📊 Dashboard Interactivity

The dashboard includes interactive elements such as:

* Date filters
* Accident severity filters
* Road type filters
* Weather condition filters
* Urban/Rural filters
* Vehicle type filters
* Location filters
* Cross-filtering between visuals

These features allow users to explore the dataset dynamically rather than relying on static reports.

---

## 📷 Dashboard Preview

* <img width="1282" height="742" alt="image" src="\dashboard.png" />

## 📁 Project Structure

```text
Road-Accident-Analysis/
│
├── 📊 Road Accident Data.xlsx
│
├── 📈 road accident analysis.pbix
│
├── 🖼️ images/
│   └── dashboard.png
│
└── 📄 README.md
```

---

## 🧠 Skills Demonstrated

This project demonstrates practical Data Analyst skills including:

* Data Cleaning
* Data Transformation
* Exploratory Data Analysis
* Excel
* Power Query
* Power BI
* DAX
* Data Modeling
* KPI Development
* Dashboard Design
* Data Visualization
* Geographic Analysis
* Trend Analysis
* Business Problem Solving
* Data Storytelling

---

## 🚀 How to Use This Project

### Step 1 — Download the Repository

Clone or download this repository from GitHub.

### Step 2 — Open the Power BI File

Open:

```text
road accident analysis.pbix
```

using Microsoft Power BI Desktop.

### Step 3 — Explore the Dashboard

Use the available slicers, filters, charts, KPIs, and maps to explore accident patterns.

### Step 4 — Explore the Dataset

Open:

```text
Road Accident Data.xlsx
```

to examine the original dataset used for the analysis.

---

## 📌 Project Outcome

The project converts a large road accident dataset into an interactive analytical dashboard that makes it easier to identify **accident trends, severity patterns, environmental factors, road conditions, geographical patterns, and other risk-related factors**.

It demonstrates how raw data can be transformed into meaningful visual insights that support **data-driven decision making**.

---

## 👩‍💻 Author

**Mamta Mukate**

🎓 B.Sc. Information Technology
📍 Mumbai, India

### Skills

`Power BI` `Excel` `SQL` `Power Query` `DAX` `Data Analysis` `Data Visualization`

---

## ⭐ If you found this project useful

If you find this project helpful or interesting, consider giving the repository a ⭐ on GitHub.

---

### 📌 Disclaimer

This project is created for **educational and portfolio purposes**. The analysis is based on the provided road accident dataset and should not be interpreted as an official road safety report.
