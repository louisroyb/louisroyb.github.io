# Forest Cover Type Classification

![Confusion matrix for seven forest cover classes](../assets/images/ai4eo/forest-cover-confusion.jpg)

## Overview

Classified forest cover type from cartographic variables using the USGS / US Forest Service Covertype dataset, and reported class-by-class results. Graded assignment for *AI4EO Platforms and Best Practices* (AI for Earth Observation) at the Technical University of Munich.

**Study Area:** Roosevelt National Forest, Colorado  
**Duration:** November 2024  
**Role:** Solo assignment  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- UCI Covertype dataset: 581,012 samples, 54 features, 7 forest cover classes

**Processing Steps**

1. Split the data into training, validation (116,202) and test (116,203) sets.
2. Checked class imbalance: two classes dominate the training data.
3. Tuned a one-vs-rest logistic regression with grid search (best: L1 penalty, C = 10, liblinear solver).
4. Evaluated on the test set with overall and average accuracy, precision, recall, F1 and a confusion matrix.

**Tools Used**

| Tool | Purpose |
|------|---------|
| scikit-learn | Logistic regression, grid search, metrics |
| pandas | Data handling |

---

## Key Findings

- Overall accuracy 71.7%, weighted F1 70.3%, precision 70.5%, recall 71.7%.
- Average (per-class) accuracy only 46.7%: the model does well on the two dominant classes and poorly on rare ones.
- The gap between overall and average accuracy shows why class-balanced metrics matter for land-cover work.

---

[← Back to all projects](index.md){ .md-button }
