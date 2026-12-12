
# Machine Learning for Chronic Kidney Disease Classification

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Machine%20Learning-blue)
![Domain](https://img.shields.io/badge/Domain-AI%20in%20Healthcare-teal)
![Status](https://img.shields.io/badge/Status-Research%20Project-green)

## Project Overview

Chronic kidney disease (CKD) is a major healthcare challenge requiring reliable clinical assessment.

This project investigates the application of machine learning to CKD classification using structured clinical measurements.

Beyond classification performance, the study focuses on model interpretability, robustness, diagnostic feature availability and reproducibility.

The project was developed from a biomedical engineering perspective, combining clinical data analysis with machine learning methodology.

## Research Objectives

- Develop a reproducible machine learning classification pipeline.
- Compare linear and ensemble-based classification algorithms.
- Evaluate model performance using stratified cross-validation.
- Investigate the predictive contribution of clinical measurements.
- Assess sensitivity to potentially questionable laboratory values.
- Evaluate model performance after removing selected renal measurements.
- Investigate the collective importance of physiologically related features.

## Dataset

The dataset was obtained from the UCI Machine Learning Repository.

| Characteristic | Description |
|---|---|
| Total observations | 400 |
| Clinical features | 24 |
| Numerical features | 14 |
| Categorical features | 10 |
| CKD observations | 250 |
| Non-CKD observations | 150 |
| Missing feature values | 10.54% |
| Training set | 320 observations |
| Test set | 80 observations |

Dataset: [UCI Chronic Kidney Disease Dataset](https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease)

The dataset is retrieved programmatically using `ucimlrepo`.

### Class Distribution

![Class Distribution](figures/class_distribution.png)

### Missing Values

![Missing Values](figures/missing_values.png)

## Methodology

The experimental workflow consists of:

1. Data acquisition and exploratory data analysis.
2. Data quality assessment and cleaning.
3. Stratified training and test splitting.
4. Numerical and categorical feature preprocessing.
5. Machine learning model development.
6. Five-fold stratified cross-validation.
7. Model selection and held-out test evaluation.
8. Model interpretability analysis.
9. Robustness and diagnostic feature ablation.
10. Grouped permutation importance analysis.

Preprocessing was implemented using Scikit-learn pipelines to prevent preprocessing-related data leakage during cross-validation.

## Machine Learning Models

Three classification algorithms were investigated:

- Logistic Regression
- Random Forest
- XGBoost

## Experimental Results

### Cross-Validation Performance

| Model | Accuracy | Standard Deviation | ROC-AUC |
|---|---:|---:|---:|
| Logistic Regression | 99.38% | 0.77% | 1.0000 |
| Random Forest | 99.06% | 1.25% | 0.9991 |
| XGBoost | 98.12% | 2.30% | 0.9985 |

Logistic Regression was selected as the primary model based on cross-validation performance, lower variability and interpretability.

### Held-Out Test Performance

| Model | Accuracy | Precision | Sensitivity | Specificity | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 98.75% | 100% | 98% | 100% | 98.99% | 1.0000 |
| Random Forest | 100% | 100% | 100% | 100% | 100% | 1.0000 |
| XGBoost | 100% | 100% | 100% | 100% | 100% | 1.0000 |

### Confusion Matrices

![Confusion Matrices](figures/confusion_matrices.png)

### ROC Curves

![ROC Curves](figures/roc_curves.png)

## Model Interpretability

Multiple complementary interpretation techniques were implemented:

- Logistic Regression coefficient analysis.
- Random Forest impurity-based feature importance.
- Cross-validated individual permutation importance.
- Grouped permutation importance.

Haematological and renal measurements emerged as important contributors to CKD classification.

### Logistic Regression Coefficients

![Logistic Regression Coefficients](figures/lr_coefficients.png)

### Random Forest Feature Importance

![Random Forest Feature Importance](figures/rf_feature_importance.png)

### Individual Permutation Importance

![Permutation Importance](figures/permutation_importance.png)

## Robustness and Sensitivity Analysis

### Laboratory Measurement Sensitivity

Potentially questionable laboratory measurements were investigated to assess their influence on model performance.

The evaluated modification produced minimal changes in cross-validation performance. However, the experiment represents a limited local sensitivity assessment.

![Laboratory Sensitivity](figures/laboratory_sensitivity.png)

### Diagnostic Feature Ablation

Selected renal measurements were progressively excluded to investigate model dependence on conventional diagnostic features:

- Serum creatinine
- Urinary albumin
- Blood urea
- Urine specific gravity

All three classifiers maintained mean cross-validation accuracy above 96% after excluding these four features.

This finding does not establish early detection capability or independence from other disease-related clinical measurements.

![Diagnostic Ablation](figures/diagnostic_ablation.png)

### Grouped Permutation Importance

Clinical features were organised into five exploratory physiological groups:

- Haematological measurements
- Renal measurements
- Metabolic indicators
- Cardiovascular indicators
- Electrolytes

Grouped permutation importance highlighted the collective predictive contribution of related clinical variables and suggested possible redundancy between individual measurements.

![Grouped Permutation Importance](figures/grouped_permutation.png)

## Key Findings

- Logistic Regression achieved the strongest mean cross-validation accuracy.
- All three models demonstrated strong internal classification performance.
- Haematological and renal measurements contributed substantially to classification.
- Grouped feature analysis provided complementary insights beyond individual feature importance.
- Diagnostic feature ablation demonstrated strong classification performance despite reduced renal feature availability.

## Study Limitations

- Relatively small dataset.
- Single data source.
- Missing clinical measurements.
- Potential measurement errors.
- Potential diagnostic circularity.
- Previous exploratory exposure to the dataset.
- Absence of independent external validation.
- Probability calibration and subgroup fairness were not evaluated.

The near-perfect classification performance should therefore be interpreted cautiously.

## Repository Structure

```text
chronic-kidney-disease-classification/
├── README.md
├── CKD_Prediction.ipynb
├── requirements.txt
├── figures/
└── results/
```

The `figures/` directory contains scientific visualisations.

The `results/` directory contains exported numerical results, feature importance scores, robustness experiments and software environment information.

## Installation and Reproducibility

Clone the repository:

```bash
git clone https://github.com/Soukaina-safi/chronic-kidney-disease-classification.git
cd chronic-kidney-disease-classification
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Open `CKD_Prediction.ipynb` using Jupyter Notebook or JupyterLab and execute all cells sequentially.

An internet connection is required to retrieve the dataset from UCI.

Random seeds and software package versions are recorded to support reproducibility.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Jupyter Notebook
- UCI ML Repository

## Future Research

Future work could investigate:

- Independent multicentre validation.
- Probability calibration.
- Clinical subgroup performance.
- Robustness under distribution shifts.
- Longitudinal CKD progression modelling.
- Prospective clinical validation.

## References

- Rubini, L., Soundarapandian, P., & Eswaran, P. (2015). Chronic Kidney Disease. UCI Machine Learning Repository. https://doi.org/10.24432/C5G020
- Breiman, L. (2001). Random Forests. Machine Learning, 45, 5–32.
- Chen, T., & Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting System.
- Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python.

## Author

**Soukaina Safi**

MSc in Biomedical Engineering — Erciyes University

Research interests:
- Artificial Intelligence in Healthcare
- Biomedical Data Analysis
- Machine Learning
- Explainable AI
- Computational Biomedicine

[GitHub Profile](https://github.com/Soukaina-safi)

## Disclaimer

This project is intended for research and educational purposes only.

The developed models are not clinically validated diagnostic tools and should not be used for medical decision-making.
