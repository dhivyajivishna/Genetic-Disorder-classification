Leakage-Free Hierarchical Genetic Disorder Classification Framework

This repository contains the complete implementation of the proposed biologically informed hierarchical genetic disorder prediction framework integrating:

GAFE-FE (Genetic Attribute Feature Engineering)
CASF-FS (Consensus Attribution-SHAP-Frequency Feature Selection)
Leakage-free hierarchical XGBoost classification
Out-of-Fold (OOF) subclass probability integration

The repository includes:

Dataset preprocessing scripts
Feature engineering modules
Feature selection implementation
Hierarchical classification pipeline
Calibration and statistical evaluation scripts
Reproducibility configuration files
Repository Structure
├── data/
│   ├── raw/
│   ├── processed/
│
├── preprocessing/
│   ├── missing_value_handling.py
│   ├── inheritance_encoding.py
│   ├── symptom_embedding.py
│   ├── physiological_ratios.py
│   ├── normalization.py
│
├── feature_selection/
│   ├── casf_fs.py
│   ├── shap_importance.py
│   ├── permutation_importance.py
│   ├── stability_frequency.py
│
├── models/
│   ├── stage1_xgboost.py
│   ├── stage2_xgboost.py
│   ├── oof_generation.py
│
├── evaluation/
│   ├── confusion_matrix.py
│   ├── calibration_metrics.py
│   ├── statistical_tests.py
│
├── configs/
│   ├── hyperparameters.yaml
│
├── results/
│
├── README.md
Dataset Description

The dataset contains clinical and hereditary attributes related to genetic disorder prediction.

Total Samples
Original dataset: 22,083 samples
Final usable samples after preprocessing: 18,962 samples
Feature Categories
Demographic attributes
Hereditary attributes
Symptom features
Physiological measurements
Blood-related measurements
Missingness indicators
Engineered physiological ratios
Preprocessing Pipeline
1. Missing Value Handling
Numerical features:
Median imputation (training set only)
Categorical features:
Mode imputation (training set only)
2. Duplicate Removal

Duplicate samples were removed before dataset splitting.

3. Outlier Filtering

Interquartile Range (IQR) filtering was applied.

4. Feature Encoding
Demographic Features
Numerical scaling
Binary encoding
Hereditary Features
Ordinal inheritance encoding
Symptom Features
Multi-hot binary encoding
Symptom Embedding

A PCA-like unsupervised symptom co-occurrence embedding was applied.

IMPORTANT:

Covariance matrices and eigenvectors were computed ONLY on training data.
Validation and test sets used the training-derived projection matrix.
No information leakage occurred from evaluation partitions.
Physiological Ratio Features

The following engineered physiological interaction ratios were used:

Ratio Feature	Formula
Heart rate / Respiratory rate	HR / RR
Total blood cell / WBC count	TBC / WBC
Symptom burden ratio	Positive symptoms / Total symptoms

NOTE:
These ratios are computational normalization descriptors and NOT clinically validated standalone biomarkers.

Feature Selection: CASF-FS

The proposed feature selection framework combines:

SHAP attribution importance
Permutation importance
Stability frequency across folds
Consensus Weights
α = 0.40
β = 0.35
γ = 0.25
Feature Selection Threshold
τ = 0.62

Final selected features:

38 optimized features
Dataset Splitting

A fixed stratified split was used:

Partition	Percentage
Training	70%
Validation	15%
Test	15%

Random seed:

42
Leakage Prevention Strategy

The following safeguards were enforced:

Test set completely isolated
Training-only normalization
Training-only imputation
Training-only symptom embedding fitting
Training-only CASF-FS fitting
OOF probability generation for Stage-2
No test-set oversampling
Hierarchical Classification Pipeline
Stage-1

Subclass prediction using XGBoost.

Stage-2

Final disorder classification using:

CASF-FS selected features
OOF subclass probabilities
Hyperparameter Configuration

Final optimized XGBoost parameters:

learning_rate = 0.05
max_depth = 8
min_child_weight = 3
subsample = 0.85
colsample_bytree = 0.80
gamma = 0.15
lambda = 1.0
max_boost_rounds = 300
early_stopping_rounds = 20
Evaluation Metrics

The framework reports:

Accuracy
Macro Precision
Macro Recall
Macro F1-score
Weighted F1-score
Micro F1-score
MCC
Brier Score
Expected Calibration Error (ECE)
Validation Protocols

The following evaluation strategies were used:

Stratified 5-Fold Cross-Validation
Nested Cross-Validation
Repeated Holdout Evaluation
Independent Holdout Testing
Statistical Testing

Statistical significance analysis includes:

Wilcoxon Signed-Rank Test
Friedman Test
Holm–Bonferroni Correction
Environment
Framework
Python 3.10
XGBoost
Scikit-learn
SHAP
NumPy
Pandas
Hardware
NVIDIA RTX 3090
64 GB RAM
Intel Core i9 CPU
Reproducibility

All experiments were conducted using:

Fixed random seed = 42
Identical dataset partitions
Leakage-free preprocessing
Consistent hyperparameter settings
