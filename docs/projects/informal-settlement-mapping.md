# Mapping Informal Settlements with Deep Learning: Mumbai, Kabul and Kampala

![Mumbai slum tile: satellite image, ground-truth mask and DeepLabV3+ predicted mask](../assets/images/slums-mumbai-prediction.jpg)

## Overview

Team project for *AI for Earth Observation* at the Technical University of Munich, with [Esmat Fahim](https://esmat-fahim-portfolio-gamma.vercel.app/). We trained semantic segmentation models on a manually annotated very-high-resolution dataset of Mumbai and tested whether they could map informal settlements in Kabul, a city with no labelled data, and later in Kampala. Informal settlement maps support urban planning and service delivery, but ground surveys are slow and costly, so transferable remote-sensing models matter.

**Study Area:** Mumbai (training), Kabul and Kampala (transfer)  
**Duration:** December 2024 – March 2025  
**Role:** Team project (two members)  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- Manually Annotated High-Resolution Satellite Image Dataset of Mumbai (Dabra & Upadhyay, 2023, CC BY 4.0): 7 classes, 120 × 120 px tiles, 7,128 training / 891 validation / 891 test images
- Our own manually annotated subset of Kabul imagery (informal settlements class), split 80/20 geographically
- LandCover.ai and EuroSAT RGB, used as pre-training stages via TorchGeo
- Satellite scenes of Kabul and Kampala for full-city inference

**Processing Steps**

1. Built a Random Forest baseline for the seven land-cover classes.
2. Trained DeepLabV3+ with ResNet-18, ResNet-50 and ResNet-101 backbones and compared them on the Mumbai test set.
3. Built a multi-stage transfer learning pipeline: LandCover.ai → EuroSAT RGB (as pseudo-segmentation) → Mumbai → Kabul.
4. Ran full-city inference by splitting scenes into overlapping 256 × 256 tiles and stitching the predictions back into one map.
5. Assessed results with per-class user's and producer's accuracy, F1 scores and confusion matrices, plus visual checks on Kabul and Kampala.

**Tools Used**

| Tool | Purpose |
|------|---------|
| Python, PyTorch | Model training and inference |
| TorchGeo | Access to LandCover.ai and EuroSAT for pre-training |
| DeepLabV3+ (ResNet backbones) | Semantic segmentation of informal settlements |
| Random Forest | Baseline classifier |

---

## Key Findings

| Model | Overall accuracy | F1 (informal settlements) | User's / Producer's accuracy |
|---|---|---|---|
| Random Forest | — | — | 76% / 68% |
| DeepLabV3+ ResNet-18 | 73% | 78% | 69% / 89% |
| DeepLabV3+ ResNet-101 | 75% | 82% | 83% / 81% |
| **DeepLabV3+ ResNet-50** | **78%** | **91%** | **92% / 89%** |

- **ResNet-50 was the best fit for Mumbai.** ResNet-101 was too deep for the dataset size, and ResNet-18 tended to classify whole tiles rather than segment them.
- **The Mumbai model did not transfer to Kabul.** Kabul's informal areas have consolidated into concrete buildings with clear internal roads, unlike Mumbai's dense, temporary slum fabric. Adding our small Kabul dataset made the model overfit and label almost everything as informal.
- **The multi-stage pipeline** reached 76.25% pixel accuracy, 72.05% mean F1 and 81.84% F1 on informal settlements before the Kabul fine-tuning stage.
- **It generalised better to Kampala**, a city it had never seen, most likely because Kampala's slums look more like Mumbai's.
- **Takeaway:** transfer learning for slum mapping needs training data from many visually different cities, and 4–5 m imagery is too coarse; 0.3–0.5 m would separate dense formal areas from informal ones far better.

![Full-city segmentation of Kabul with class legend](../assets/images/slums-kabul-prediction.jpg)

*Full-city prediction for Kabul. Most informal areas were misread as vegetation or barren land, showing the domain gap between Mumbai and Kabul.*

---

## Ethics

Mapping informal settlements can expose residents without their consent, and model errors get amplified at city scale. Maps like these should guide service provision and community-led upgrading, never evictions.

---

## Links

[View Code on GitHub](https://github.com/esmat-fahim/Slums-Mapping---AI4EO){ .md-button }
[Mumbai Dataset (Mendeley Data)](https://data.mendeley.com/datasets/xj2v49zt26/1){ .md-button }
