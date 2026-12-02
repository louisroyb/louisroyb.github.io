# Unsupervised Clustering of Landsat 9 and Sentinel-2 Imagery

![True-colour satellite patch beside its k-means clustered version](../assets/images/ai4eo/landsat-clustering.jpg)

## Overview

Downloaded surface-reflectance scenes, built true-colour composites, and used k-means and hierarchical clustering to quantise pixels and group image patches. Graded assignment for *AI4EO Platforms and Best Practices* (AI for Earth Observation) at the Technical University of Munich.

**Study Area:** Paraguay (Landsat 9) and Egypt (Sentinel-2)  
**Duration:** November 2024  
**Role:** Solo assignment  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- Landsat 9 Collection 2 Level-2 surface reflectance, Paraguay, September 2024 (< 20% cloud)
- Sentinel-2 Level-2A, tile T36RTV, Egypt, November 2024

**Processing Steps**

1. Downloaded the scenes, merged blue, green and red bands into one raster, and checked the composite in QGIS.
2. Cut a 1024 × 1024 px patch and reshaped it from bands × pixels to pixels × bands.
3. Ran k-means at several values of k to quantise pixel colours, using the elbow method to choose k.
4. Split the patch into 32 × 32 px tiles and grouped them with k-means and agglomerative (hierarchical) clustering, visualised as a dendrogram.

**Tools Used**

| Tool | Purpose |
|------|---------|
| rasterio | Reading, merging and windowing rasters |
| scikit-learn | K-means and agglomerative clustering |
| SciPy | Dendrogram |
| QGIS | Visual checks of composites |

---

## Key Findings

- K-means separates field, settlement and road patterns without any labels, giving a quick first look at land-cover structure.
- The elbow curve flattened at about k = 5, a reasonable trade-off between detail and simplicity for this scene.
- Patch-level clustering grouped similar-looking tiles, a useful step towards unsupervised mapping or picking samples for labelling.

![Elbow method: sum of squared errors against number of clusters](../assets/images/ai4eo/landsat-elbow.jpg)

*Elbow method: sum of squared errors against number of clusters.*

---

[← Back to all projects](index.md){ .md-button }
