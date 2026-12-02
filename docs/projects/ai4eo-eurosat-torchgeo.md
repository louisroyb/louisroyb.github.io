# Multispectral Land-Cover Classification with TorchGeo

![Sample EuroSAT tiles from all ten land-cover classes (RGB view of the 13-band data)](../assets/images/ai4eo/eurosat-torchgeo.jpg)

## Overview

Moved from RGB to the full 13-band Sentinel-2 version of EuroSAT using TorchGeo, and replaced ImageNet weights with a ResNet-18 pre-trained on Sentinel-2 imagery itself. Graded assignment for *AI4EO Platforms and Best Practices* (AI for Earth Observation) at the Technical University of Munich.

**Study Area:** Europe (EuroSAT)  
**Duration:** February 2025  
**Role:** Solo assignment  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- EuroSAT multispectral: 27,000 Sentinel-2 tiles with all 13 spectral bands, 10 land-cover classes, loaded through TorchGeo's EuroSAT DataModule

**Processing Steps**

1. Swapped the torchvision RGB loader for TorchGeo's EuroSAT DataModule, keeping all 13 Sentinel-2 bands.
2. Loaded a ResNet-18 with `SENTINEL2_ALL_MOCO` weights: self-supervised (MoCo) pre-training on Sentinel-2 imagery, with a 13-channel input layer.
3. Fine-tuned with TorchGeo's classification trainer on GPU for 15 epochs (batch size 64), with Kornia augmentations.
4. Evaluated on the test split with overall and average accuracy, F1 and Jaccard index (IoU).

**Tools Used**

| Tool | Purpose |
|------|---------|
| TorchGeo | EuroSAT DataModule, Sentinel-2 pre-trained weights, classification trainer |
| PyTorch Lightning | Training loop, logging, checkpointing |
| Kornia | GPU data augmentation |

---

## Key Findings

- Test overall accuracy 96.5%, average accuracy 96.4%, F1 96.5%, Jaccard index 93.1%, test loss 0.133.
- Using all 13 bands with weights learned from Sentinel-2 itself reached accuracy on par with the RGB ImageNet model, and the near-equal overall and average accuracy shows balanced performance across classes.
- Domain-specific pre-trained weights are the natural route for Earth Observation tasks where infrared and SWIR bands carry most of the signal, such as vegetation, water and crop mapping.

---

[← Back to all projects](index.md){ .md-button }
