# Climate Analysis - Rio Grande do Sul, Brazil

## 📊 Project Overview

This project analyzes historical weather data from Rio Grande do Sul (Brazil) to identify patterns, trends, seasonal behavior, and potential climate changes over time.

The analysis combines Python-based exploratory data analysis (EDA) with interactive Power BI dashboards to better understand long-term climate behavior and extreme weather events.

The project focuses on temperature, precipitation, humidity, sunshine hours, and climate anomalies using real-world historical weather data.

---

## 🎯 Objectives

The main objectives of this project are:

* Analyze long-term temperature trends
* Identify seasonal climate patterns
* Evaluate precipitation distribution
* Investigate extreme weather events (heat and rainfall)
* Understand potential climate changes in the region
* Build interactive climate dashboards using Power BI
* Practice real-world data analysis workflows using Python

---

## 🧾 Dataset

The dataset contains historical daily weather observations from Rio Grande do Sul, Brazil.

### Main Variables

* Date
* Precipitation (mm)
* Maximum temperature (°C)
* Minimum temperature (°C)
* Average temperature (°C)
* Relative humidity (%)
* Wind speed
* Sunshine hours

### Additional Calculated Variables

* Extreme Heat Events
* Extreme Rainfall Events
* Year
* Month

---

## ⚙️ Technologies Used

### Python
* Pandas
* Matplotlib
* NumPy
* Jupyter Notebook

### Data Visualization
* Power BI

### Other Tools
* Git
* GitHub
* VS Code

---

## 📁 Project Structure

```bash
climate-analysis-rs-brazil/
│
├── data/
│   └── rs_weather_historical_data.csv
│
├── notebooks/
│   └── rs_weather_analysis.ipynb
│
├── powerbi/
│   └── climate_dashboard.pbix
│
├── images/
│
├── README.md
│
└── requirements.txt
```

---

## 🧹 Data Preparation

The dataset was cleaned and transformed before analysis.

Main preparation steps included:

* Date conversion
* Column renaming to English
* Creation of year and month columns
* Identification of missing values
* Creation of extreme weather indicators
* Data type standardization

---

## 🔍 Exploratory Data Analysis (Python)

The exploratory analysis was developed using Python and Jupyter Notebook.

### Key Analyses

### 1. Temperature Trend Over Time

* Identified a gradual increase in average temperature over recent decades
* Observed fluctuations and anomalies throughout the historical period
* Higher temperatures became more frequent after 2000

---

### 2. Monthly Temperature Pattern

* Clear seasonal climate behavior
* Higher temperatures during summer months (Dec–Feb)
* Lower temperatures during winter months (Jun–Aug)

---

### 3. Monthly Precipitation Distribution

* Rainfall is unevenly distributed throughout the year
* Higher precipitation between June and September
* Lower precipitation during autumn months

---

### 4. Extreme Rainfall Events

* Highly irregular and unpredictable behavior
* Strong year-to-year variability
* No clear long-term upward trend

---

### 5. Extreme Heat Events

* Increasing frequency in recent decades
* Higher peaks observed after 2000
* Suggests a possible warming pattern over time

---

## 📊 Power BI Dashboard

The project also includes an interactive Power BI dashboard divided into three analytical pages.

### 📄 Page 1 — Climate Overview

Executive overview of the climate dataset, including:

* Average temperature over time
* Monthly precipitation distribution
* Total precipitation
* Extreme climate event KPIs

---

### 📄 Page 2 — Extreme Events Analysis

Focused analysis on climate anomalies and extreme events:

* Extreme heat events over time
* Extreme rainfall events over time
* Event frequency comparison
* Long-term climate behavior

---

### 📄 Page 3 — Seasonality Analysis

Seasonal climate behavior analysis:

* Average temperature by month
* Monthly precipitation patterns
* Humidity seasonality
* Sunshine hours distribution

---

## 📈 Key Insights

Some important insights identified during the analysis:

* Average temperatures show a gradual increase over recent decades
* Extreme heat events became more frequent in recent years
* Rainfall events present higher variability over time
* Winter months tend to have higher humidity and precipitation
* Summer months show higher temperatures and sunshine hours
* Seasonal climate behavior is clearly observable across all variables

---

## 📌 Conclusion

The analysis suggests that while climate patterns still follow expected seasonal cycles, there is evidence of gradual warming and increasing frequency of extreme heat events over time.

Precipitation remains highly irregular, indicating that rainfall is influenced by more complex climatic factors.

The combination of Python analysis and Power BI dashboards provided valuable insights into long-term climate behavior in Rio Grande do Sul.

These findings reinforce the importance of continuous climate monitoring and data-driven environmental analysis.

---

## 🚀 Future Improvements

Possible future improvements for this project:

* SQL-based analysis
* Machine learning forecasting models
* Climate anomaly detection
* Geospatial visualizations
* Real-time weather API integration
* Advanced statistical analysis

---

## 📸 Dashboard Preview

### Climate Overview
![Climate Overview](images/climate_overview.png)

### Extreme Events Analysis
![Extreme Events Analysis](images/extreme_events_analysis.png)

### Seasonality Analysis
![Seasonality Analysis](images/seasonality_analysis.png)

---

## ▶️ How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/eduardodallaporta/climate-analysis-rs-brazil.git
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the notebook

```bash
jupyter notebook
```

### 4. Open the Power BI dashboard

Open the `.pbix` file inside the `powerbi/` folder.

---

## 👨‍💻 Author/contact

Eduardo Dalla Porta

LinkedIn: www.linkedin.com/in/eduardo-dalla-porta
GitHub: https://github.com/eduardodallaporta
