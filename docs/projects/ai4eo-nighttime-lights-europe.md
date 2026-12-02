# Nighttime Light Trends Across Europe

![Map of Europe showing increasing, decreasing and stable nighttime light trends](../assets/images/ai4eo/nighttime-lights-europe.jpg)

## Overview

Used Google Earth Engine to analyse the DMSP-OLS nighttime lights time series and map where light intensity across Europe is rising, falling or stable. Graded assignment for *AI4EO Platforms and Best Practices* (AI for Earth Observation) at the Technical University of Munich.

**Study Area:** Europe  
**Duration:** December 2024  
**Role:** Solo assignment  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- DMSP-OLS Nighttime Lights Time Series, Version 4 (stable_lights band)

**Processing Steps**

1. Chose stable_lights, the band with the most persistent lighting, removing short-lived sources such as fires.
2. Plotted raw intensity over time for sample locations.
3. Fitted a per-pixel linear trend across the time series.
4. Mapped the trend as increasing, decreasing or stable.

**Tools Used**

| Tool | Purpose |
|------|---------|
| Google Earth Engine | Time-series processing and linear fit |
| Python API / JavaScript Code Editor | Compared the two Earth Engine interfaces |

---

## Key Findings

- Increasing light: Warsaw, Prague, Kraków, Berlin, Hamburg, Munich and Frankfurt.
- Decreasing light: scattered rural areas in eastern Germany, parts of the UK and France.
- Stable light: established capitals such as Paris, London and Brussels.
- Earth Engine handles cloud and noise masking, reprojection, harmonisation and temporal aggregation automatically, which is what makes continent-scale trend analysis practical.

![Stable nighttime lights over Europe before trend fitting](../assets/images/ai4eo/nighttime-lights-raw.jpg)

*Stable nighttime lights over Europe before trend fitting.*

---

[← Back to all projects](index.md){ .md-button }
