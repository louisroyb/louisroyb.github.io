# Forecasting Urban Air Pollution with an LSTM

![Box plots of NOx concentration by hour of day](../assets/images/ai4eo/air-quality-nox.jpg)

## Overview

Explored a year of hourly air-quality and weather sensor data from an Italian city and trained an LSTM to forecast pollutant concentrations. Graded assignment for *AI4EO Platforms and Best Practices* (AI for Earth Observation) at the Technical University of Munich.

**Study Area:** Italian city (UCI Air Quality dataset)  
**Duration:** January 2025  
**Role:** Solo assignment  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- UCI Air Quality dataset: hourly gas-sensor and reference readings (CO, C₆H₆, NOx, NO₂) with temperature and humidity

**Processing Steps**

1. Parsed the semicolon-delimited file with European decimal commas and treated −200 as missing.
2. Explored daily and seasonal cycles with time-series plots, box plots by hour and month, and a correlation matrix.
3. Split the data in time order (earlier data for training, later for testing) so the model never sees the future.
4. Trained an LSTM for 60 epochs and evaluated RMSE for each pollutant.

**Tools Used**

| Tool | Purpose |
|------|---------|
| PyTorch | LSTM model and training |
| pandas | Time-series cleaning |
| scikit-learn | Evaluation metrics |

---

## Key Findings

- Test RMSE below the standard deviation for every pollutant: CO 1.18 (std 1.43), benzene 6.23 (7.50), NOx 149.1 (204.3) and NO₂ 35.1 (46.5).
- NOx and NO₂ peak at the morning and evening rush hours and are higher in autumn and winter, consistent with traffic and heating.
- A random split would have leaked future data into training; a sequential split gives an honest forecast score.

![Correlation between weather and pollutant variables](../assets/images/ai4eo/air-quality-correlation.jpg)

*Correlation between weather and pollutant variables.*

---

[← Back to all projects](index.md){ .md-button }
