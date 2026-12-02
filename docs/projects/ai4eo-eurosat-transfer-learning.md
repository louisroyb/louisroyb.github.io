# Transfer Learning for Land-Cover Classification with ResNet-18

![Sample EuroSAT RGB tiles from all ten land-cover classes](../assets/images/ai4eo/eurosat-transfer.jpg)

## Overview

Fine-tuned an ImageNet-pretrained ResNet-18 from torchvision on EuroSAT, with preprocessing and augmentation transforms. Graded assignment for *AI4EO Platforms and Best Practices* (AI for Earth Observation) at the Technical University of Munich.

**Study Area:** Europe (EuroSAT)  
**Duration:** January 2025  
**Role:** Solo assignment  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- EuroSAT RGB: 27,000 Sentinel-2 tiles, 10 land-cover classes

**Processing Steps**

1. Built preprocessing transforms (applied to all data) and augmentation transforms (training only).
2. Loaded a ResNet-18 pre-trained on ImageNet and replaced the final layer for 10 classes.
3. Fine-tuned for 25 epochs.
4. Evaluated on the test set.

**Tools Used**

| Tool | Purpose |
|------|---------|
| PyTorch, torchvision | Pre-trained ResNet-18, transforms, EuroSAT loader |

---

## Key Findings

- Test accuracy 97.7%, up from 50.8% with the multilayer perceptron.
- Training accuracy reached 99.3–99.9%; the small gap to test accuracy shows mild overfitting kept in check by augmentation.
- Features learned on everyday photos transfer well to RGB satellite tiles.

---

[← Back to all projects](index.md){ .md-button }
