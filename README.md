# COVID-19 Data Analytics & Pipeline

A comprehensive data analytics repository dedicated to cleaning, processing, and visualizing global COVID-19 metrics. This project transforms raw pandemic data into structured, time-series insights to track the global footprint of the virus across various regions.

## 🚀 Features

* **Automated Data Cleaning:** Standardizes location fields, handles missing values, and structures time-series data.
* **Global Metric Tracking:** Monitors daily Confirmed, Deaths, Recovered, and Active cases.
* **Regional Dissection:** Categorizes insights by Country/Region, Province/State, and official WHO Regions.
* **Exploratory Data Analysis (EDA):** Pre-built scripts to analyze growth rates, mortality curves, and recovery velocities.

## 📊 Dataset Structure

The pipeline processes tracking logs featuring the following core schema:

| Column Name | Description |
| :--- | :--- |
| `Province/State` | Specific state, province, or dependency (where available) |
| `Country/Region` | The nation or territory of the recorded data |
| `Lat` / `Long` | Geographic coordinates for mapping and spatial analysis |
| `Date` | Timestamp of the recorded metrics (YYYY-MM-DD) |
| `Confirmed` | Cumulative number of confirmed cases |
| `Deaths` | Cumulative number of deaths |
| `Recovered` | Cumulative number of recoveries |
| `Active` | Total active cases (`Confirmed - Deaths - Recovered`) |
| `WHO Region` | Corresponding World Health Organization regional office |

## 🛠️ Tech Stack

* **Language:** Python
* **Data Libraries:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn, Plotly (for interactive maps)

## ⚡ Quick Start

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/covid19-analytics.git](https://github.com/your-username/covid19-analytics.git)
   cd covid19-analytics
