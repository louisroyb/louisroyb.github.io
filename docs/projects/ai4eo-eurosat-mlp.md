# Land-Cover Classification with a Multilayer Perceptron

![Sample EuroSAT RGB tiles from all ten land-cover classes](../assets/images/ai4eo/eurosat-mlp.jpg)

## Overview

Implemented a multilayer perceptron in plain PyTorch, with no higher-level libraries, to classify EuroSAT RGB tiles into ten land-cover classes. Graded assignment for *AI4EO Platforms and Best Practices* (AI for Earth Observation) at the Technical University of Munich.

**Study Area:** Europe (EuroSAT)  
**Duration:** January 2025  
**Role:** Solo assignment  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- EuroSAT RGB: 27,000 Sentinel-2 tiles of 64 × 64 px, 10 land-cover classes

**Processing Steps**

1. Wrote a custom PyTorch Dataset and DataLoader for the image folders.
2. Flattened each tile and built a fully connected network.
3. Trained for 25 epochs and tracked loss and accuracy.
4. Evaluated on a held-out test set.

**Tools Used**

| Tool | Purpose |
|------|---------|
| PyTorch | Dataset, model and training loop written by hand |
| einops | Tensor reshaping |

---

## Key Findings

- Test accuracy 50.8%, well above random (10%) but far below convolutional models.
- Training accuracy plateaued around 44–45%: flattening the image discards the spatial structure that separates classes such as Highway, River and Industrial.
- This baseline sets up the jump to convolutional networks and transfer learning in the following assignments.

---

[← Back to all projects](index.md){ .md-button }
