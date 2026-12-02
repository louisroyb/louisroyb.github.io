# Reproducible Training Pipelines with PyTorch Lightning

![Sample EuroSAT RGB tiles from all ten land-cover classes](../assets/images/ai4eo/eurosat-lightning.jpg)

## Overview

Restructured the EuroSAT ResNet-18 workflow into a clean, reproducible PyTorch Lightning pipeline with logging, checkpointing and early stopping. Graded assignment for *AI4EO Platforms and Best Practices* (AI for Earth Observation) at the Technical University of Munich.

**Study Area:** Europe (EuroSAT)  
**Duration:** February 2025  
**Role:** Solo assignment  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- EuroSAT RGB, downloaded automatically by the DataModule, split 60/20/20

**Processing Steps**

1. Wrote a LightningDataModule that downloads, splits and loads EuroSAT.
2. Wrote a LightningModule around an ImageNet-pretrained ResNet-18, logging accuracy, precision, recall and F1 with TorchMetrics.
3. Added early stopping on validation accuracy, best-model checkpointing and TensorBoard logging.
4. Trained for up to 25 epochs on GPU and tested the best checkpoint.

**Tools Used**

| Tool | Purpose |
|------|---------|
| PyTorch Lightning | DataModule, LightningModule, Trainer, callbacks |
| TorchMetrics | Multiclass accuracy, precision, recall, F1 |
| TensorBoard | Training curves |

---

## Key Findings

- Test accuracy 96.4%, F1 96.4%, precision 96.5%, recall 96.4%.
- Early stopping and checkpointing kept the best model without hand-tuning the number of epochs.
- Moving to Lightning separated the science (model and data) from the engineering (loops, devices, logging), making experiments easier to repeat and extend.

---

[← Back to all projects](index.md){ .md-button }
