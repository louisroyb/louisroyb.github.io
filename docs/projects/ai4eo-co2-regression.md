# Forecasting Atmospheric CO₂ with Regression

![Observed Mauna Loa CO2 record with three regression fits](../assets/images/ai4eo/co2-regression.jpg)

## Overview

Fitted regression models to the Keeling Curve, the Mauna Loa record of atmospheric CO₂, and used them to estimate today's concentration. Graded assignment for *AI4EO Platforms and Best Practices* (AI for Earth Observation) at the Technical University of Munich.

**Study Area:** Mauna Loa Observatory, Hawaii  
**Duration:** November 2024  
**Role:** Solo assignment  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- Keeling Curve monthly CO₂ record (scikit-learn / OpenML copy)

**Processing Steps**

1. Loaded and cleaned the CO₂ time series and converted dates to usable features.
2. Fitted linear regression on three feature sets: the raw date; year plus day of year; and log(year) with sin/cos of day of year to capture the seasonal cycle.
3. Compared the fits visually against the observed record.
4. Extrapolated each model to the assignment date.

**Tools Used**

| Tool | Purpose |
|------|---------|
| Python, pandas | Data handling |
| scikit-learn | Linear regression |
| Matplotlib | Plotting fits |

---

## Key Findings

- All three models track the long-term rise; adding sin/cos seasonal terms captures the annual cycle that a straight line misses.
- Predicted concentrations for the assignment date: 397.4 ppm (date only), 395.8 ppm (year + day of year) and 393.8 ppm (log year + seasonal terms).
- Linear models cannot represent the accelerating growth rate, so extrapolations far beyond the training period should be treated with caution.

---

[← Back to all projects](index.md){ .md-button }
