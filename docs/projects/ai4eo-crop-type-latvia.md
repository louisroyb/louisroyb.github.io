# Crop Type Mapping in Latvia with EuroCrops and Sentinel-2

![Sentinel-2 farmland patch, ground-truth crop mask and predicted mask](../assets/images/ai4eo/crop-type-latvia.jpg)

## Overview

Built a crop-type mapping pipeline from scratch: harmonised EuroCrops field declarations, a multi-band Sentinel-2 scene, rasterised labels and a pixel classifier. Graded assignment for *AI4EO Platforms and Best Practices* (AI for Earth Observation) at the Technical University of Munich.

**Study Area:** Latvia  
**Duration:** December 2024  
**Role:** Solo assignment  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- EuroCrops Latvia 2021 field polygons (harmonised crop declarations)
- Sentinel-2B Level-2A, tile T35VMD, 25 July 2021

**Processing Steps**

1. Resampled all Sentinel-2 bands to 10 m and stacked them into one multi-band raster, checking the result in QGIS.
2. Cropped a 1024 × 1024 px area that is mostly farmland.
3. Reprojected the EuroCrops polygons, encoded the crop classes, and rasterised them onto the image grid.
4. Split the area spatially into training, validation and test rasters.
5. Trained an SGD classifier (log loss, α = 0.001 after tuning) on per-pixel band values and mapped the predictions.

**Tools Used**

| Tool | Purpose |
|------|---------|
| rasterio, fiona | Raster and vector processing, rasterisation |
| scikit-learn | SGD classifier, tuning and metrics |
| QGIS | Checking reprojection and rasterisation |

---

## Key Findings

- Overall accuracy 31.4%, average accuracy 21.5%, macro F1 14.4%.
- Single-date spectral values cannot reliably separate crop types: many crops look alike in one July image.
- The exercise showed why crop mapping needs multi-temporal data and spatial context, the approach I later used for coffee and tea mapping in my M.Sc. thesis.

![Rasterised EuroCrops classes for the study area](../assets/images/ai4eo/crop-type-latvia-labels.jpg)

*Rasterised EuroCrops classes for the study area.*

---

[← Back to all projects](index.md){ .md-button }
