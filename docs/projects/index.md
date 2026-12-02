---
hide:
  - toc
---

# Projects

A selection of my geospatial projects. Click any card to see the full write-up.

<div class="grid" markdown>

<div class="project-card" markdown>

![](../assets/images/SAR.png)

**[Large-Scale Forest Height Estimation Using UAVSAR PolInSAR Data](uavsar-polinsar-forest-height.md)**

PolInSAR-based forest canopy height retrieval over Pongara National Park, Gabon using NASA UAVSAR data and the Kapok Python library. Coursework project for *Synthetic Aperture Radar in Forest Application* at TUM.

`Python` `Kapok` `PolInSAR`

[View Project →](uavsar-polinsar-forest-height.md){ .md-button }

</div>

<div class="project-card" markdown>

![](../assets/images/slums-mumbai-prediction.jpg)

**[Mapping Informal Settlements with Deep Learning](informal-settlement-mapping.md)**

DeepLabV3+ segmentation of slums trained on Mumbai and transferred to Kabul and Kampala, with a multi-stage transfer learning pipeline. TUM *AI for Earth Observation* team project.

`PyTorch` `TorchGeo` `DeepLabV3+`

[View Project →](informal-settlement-mapping.md){ .md-button }

</div>

</div>

## AI for Earth Observation coursework

Graded assignments from the TUM course *AI4EO Platforms and Best Practices*, from classical machine learning to deep learning pipelines.

<div class="grid" markdown>

<div class="project-card" markdown>

![](../assets/images/ai4eo/co2-regression.jpg)

**[Forecasting Atmospheric CO₂ with Regression](ai4eo-co2-regression.md)**

Fitted regression models to the Keeling Curve, the Mauna Loa record of atmospheric CO₂, and used them to estimate today's concentration.

[View Project →](ai4eo-co2-regression.md){ .md-button }

</div>

<div class="project-card" markdown>

![](../assets/images/ai4eo/landsat-clustering.jpg)

**[Unsupervised Clustering of Landsat 9 and Sentinel-2 Imagery](ai4eo-landsat-clustering.md)**

Downloaded surface-reflectance scenes, built true-colour composites, and used k-means and hierarchical clustering to quantise pixels and group image patches.

[View Project →](ai4eo-landsat-clustering.md){ .md-button }

</div>

<div class="project-card" markdown>

![](../assets/images/ai4eo/forest-cover-confusion.jpg)

**[Forest Cover Type Classification](ai4eo-forest-cover-classification.md)**

Classified forest cover type from cartographic variables using the USGS / US Forest Service Covertype dataset, and reported class-by-class results.

[View Project →](ai4eo-forest-cover-classification.md){ .md-button }

</div>

<div class="project-card" markdown>

![](../assets/images/ai4eo/crop-type-latvia.jpg)

**[Crop Type Mapping in Latvia with EuroCrops and Sentinel-2](ai4eo-crop-type-latvia.md)**

Built a crop-type mapping pipeline from scratch: harmonised EuroCrops field declarations, a multi-band Sentinel-2 scene, rasterised labels and a pixel classifier.

[View Project →](ai4eo-crop-type-latvia.md){ .md-button }

</div>

<div class="project-card" markdown>

![](../assets/images/ai4eo/nighttime-lights-europe.jpg)

**[Nighttime Light Trends Across Europe](ai4eo-nighttime-lights-europe.md)**

Used Google Earth Engine to analyse the DMSP-OLS nighttime lights time series and map where light intensity across Europe is rising, falling or stable.

[View Project →](ai4eo-nighttime-lights-europe.md){ .md-button }

</div>

<div class="project-card" markdown>

![](../assets/images/ai4eo/eurosat-mlp.jpg)

**[Land-Cover Classification with a Multilayer Perceptron](ai4eo-eurosat-mlp.md)**

Implemented a multilayer perceptron in plain PyTorch, with no higher-level libraries, to classify EuroSAT RGB tiles into ten land-cover classes.

[View Project →](ai4eo-eurosat-mlp.md){ .md-button }

</div>

<div class="project-card" markdown>

![](../assets/images/ai4eo/air-quality-nox.jpg)

**[Forecasting Urban Air Pollution with an LSTM](ai4eo-air-quality-lstm.md)**

Explored a year of hourly air-quality and weather sensor data from an Italian city and trained an LSTM to forecast pollutant concentrations.

[View Project →](ai4eo-air-quality-lstm.md){ .md-button }

</div>

<div class="project-card" markdown>

![](../assets/images/ai4eo/eurosat-transfer.jpg)

**[Transfer Learning for Land-Cover Classification with ResNet-18](ai4eo-eurosat-transfer-learning.md)**

Fine-tuned an ImageNet-pretrained ResNet-18 from torchvision on EuroSAT, with preprocessing and augmentation transforms.

[View Project →](ai4eo-eurosat-transfer-learning.md){ .md-button }

</div>

<div class="project-card" markdown>

![](../assets/images/ai4eo/eurosat-lightning.jpg)

**[Reproducible Training Pipelines with PyTorch Lightning](ai4eo-eurosat-lightning.md)**

Restructured the EuroSAT ResNet-18 workflow into a clean, reproducible PyTorch Lightning pipeline with logging, checkpointing and early stopping.

[View Project →](ai4eo-eurosat-lightning.md){ .md-button }

</div>

<div class="project-card" markdown>

![](../assets/images/ai4eo/eurosat-torchgeo.jpg)

**[Multispectral Land-Cover Classification with TorchGeo](ai4eo-eurosat-torchgeo.md)**

Moved from RGB to the full 13-band Sentinel-2 version of EuroSAT using TorchGeo, with a ResNet-18 pre-trained on Sentinel-2 imagery.

[View Project →](ai4eo-eurosat-torchgeo.md){ .md-button }

</div>

</div>
