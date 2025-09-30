# WindTurbine_EDA

This repository contains **detailed cleaning, exploration, and visualization** of the [Wind Turbine SCADA dataset](https://www.kaggle.com/datasets/berkerisen/wind-turbine-scada-dataset).
It demonstrates data wrangling, time-series analysis, and feature relationships using Python libraries such as **numpy**, **pandas**, **matplotlib**, and **seaborn**.

## 🎯 Objectives
* Inspect and clean SCADA sensor data collected from wind turbines.
* Explore **power curve characteristics**, **wind speed distribution**,  
  and environmental effects on power output.
* Identify anomalies such as negative power, unrealistic wind speeds,  
  and missing timestamps.
* Create visualizations to highlight patterns over **time**, **season**, and **operating conditions**.

## 🗂️ Dataset
The dataset is publicly available on Kaggle and contains:
* `Date/Time`: 10-minute interval timestamp.
* `Wind Speed (m/s)`: Average wind speed.
* `Theoretical_Power_Curve (KWh)`: Expected power for a given wind speed.
* `LV ActivePower (kW)`: Actual power output.
* `Wind Direction (°)`: Measured wind direction.

## 🔎 Exploratory Analysis Highlights
* The power curve follows a typical S-shape with cut-in and rated speeds.
* Seasonal trends show higher wind speeds and power generation in winter months.
* Anomaly detection can flag turbine downtime or sensor failures.

