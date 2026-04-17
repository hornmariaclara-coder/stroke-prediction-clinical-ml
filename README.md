# stroke-prediction-clinical-ml
Clinical ML pipeline for stroke prediction | EDA, feature engineering &amp; classification models with focus on Recall optimization for medical screening contexts.
# Stroke Prediction — Clinical ML Pipeline

**Author:** María Clara Horn  
**Background:** MD | Health Informatics Resident @ Hospital Italiano de Buenos Aires  
---

## Overview

End-to-end machine learning pipeline for stroke prediction using clinical and 
demographic data. The project combines domain expertise in clinical medicine with 
data science techniques to build a screening tool oriented toward early detection.

Dataset: 5.110 patients (18+), 11 features, binary target (stroke: 0/1).  
Class imbalance: ~4% positive cases — a realistic prevalence for cerebrovascular events.

---

## Technical Stack

- **Language:** Python
- **Libraries:** pandas, scikit-learn, matplotlib, seaborn
- **Models:** Logistic Regression, Random Forest, Nearest Centroid
- **Techniques:** EDA, feature engineering, StandardScaler, one-hot encoding, 
  GridSearchCV, HalvingGridSearchCV, stratified k-fold cross-validation

---

## Project Structure

### 1. EDA & Data Wrangling
- Plausibility filtering based on clinical criteria (age ≥18, glucose 40–200 mg/dL, 
  BMI 15–50)
- Missing value imputation (BMI → median)
- Outlier analysis with clinical interpretation: elevated glucose and BMI values 
  were retained as clinically valid

### 2. Feature Engineering
- Age grouped into clinical ranges (19–40, 41–60, 61+)
- `glucose_high`: binary flag for glucose ≥126 mg/dL (diabetes diagnostic threshold)
- BMI categorized following WHO classification
- `cardio_risk`: composite variable (hypertension and/or heart disease)

### 3. Modeling & Evaluation
Primary metric: **Recall** — in a clinical screening context, missing a true positive 
(false negative) carries a much higher cost than a false alarm.

| Model | Recall | Balanced Accuracy | Precision | PR-AUC |
|---|---|---|---|---|
| Nearest Centroid (opt.) | **0.79** | 0.73 | 0.10 | 0.09 |
| Logistic Regression (opt.) | 0.73 | 0.72 | 0.10 | 0.16 |
| Random Forest (opt.) | 0.35 | 0.64 | 0.19 | 0.16 |

**Selected model: Logistic Regression** — best balance between sensitivity, 
interpretability, and clinical applicability.

---

## Key Findings

- Age is the strongest predictor of stroke in this dataset
- Glucose level shows meaningful association with positive cases
- BMI showed no significant discriminative power
- Gender and residence type showed marginal effect on the outcome
- The age × glucose interaction concentrates the majority of stroke cases

---

## Clinical Note

Low precision (~0.10) is expected and acceptable in screening models where 
the goal is to maximize case detection, not confirmatory diagnosis. 
This pipeline is designed as a first-filter alert tool, not a standalone 
diagnostic system.

---

## Files

- `Proyecto_Final_Horn.ipynb` — full pipeline (EDA, preprocessing, modeling)
- `Proyecto_Final_Data_Science_II_Horn.pdf` — detailed technical report
