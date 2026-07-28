# GOCAF-Credit-Risk-Governance

GOCAF implementation for responsible AI-assisted credit-risk assessment, integrating predictive modelling, fairness, explainability and human-review designation.

## Dissertation

**Title:** Governance-Oriented AI Credit Assessment Framework (GOCAF): Integrating Responsible AI Mechanisms into Machine Learning-Based Credit Risk Assessment

**Author:** Alekya Rani Seerapu  
**Programme:** MS Data Science and Artificial Intelligence  
**Institutions:** Liverpool John Moores University and upGrad  
**Submission:** July 2026

## Project Overview

This repository contains the experimental implementation of the Governance-Oriented AI Credit Assessment Framework (GOCAF) using the Statlog German Credit Data.

The project compares three machine learning models:

- Logistic Regression
- Random Forest
- XGBoost

The framework integrates:

- Predictive-performance evaluation
- Confusion-matrix and error analysis
- Fairness evaluation
- Statistical Parity Difference (SPD)
- Disparate Impact Ratio (DIR)
- Random Forest Feature Importance
- Global and local SHAP explanations
- Prediction-confidence assessment
- Confidence-based human-review designation
- Confidence-threshold sensitivity analysis
- Prototype governance audit records
- Governance-oriented reporting

GOCAF does not introduce a new machine learning algorithm. Its contribution lies in integrating prediction, fairness, explainability, confidence-based review, auditability and human oversight within one governance-oriented credit-assessment lifecycle.

## Dataset

**Dataset:** Statlog German Credit Data  
**Source:** UCI Machine Learning Repository  
**Dataset Link:**  
https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data

The dataset contains:

- 1,000 credit records
- 20 applicant and financial predictor attributes
- A binary credit-risk classification

A derived age-group attribute was created for fairness evaluation and excluded as a separate model-training feature. However, the original numerical age variable remained within the predictive dataset.

## Repository Structure

```text
GOCAF-Credit-Risk-Governance/
├── GOCAF_Credit_Risk_Assessment.ipynb
├── README.md
└── requirements.txt

The notebook generates an output directory named:

```text
gocaf_final_outputs/

This directory contains generated metrics, charts and prototype governance-audit files.

Software Environment

The notebook was executed using:

Python 3.10.20

The package dependencies are listed in requirements.txt.

Installation

Clone the repository:

git clone https://github.com/YOUR_GITHUB_USERNAME/GOCAF-Credit-Risk-Governance.git

Open the repository directory:

cd GOCAF-Credit-Risk-Governance

Install the required Python packages:

pip install -r requirements.txt

Start Jupyter Notebook:

jupyter notebook

Open the following notebook:

GOCAF_Credit_Risk_Assessment.ipynb

Run all notebook cells in sequence from the beginning.

Main Libraries and Methods
pandas for data loading, manipulation and preprocessing
NumPy for numerical computation
scikit-learn for preprocessing, model development and performance evaluation
XGBoost for gradient-boosting model implementation
SHAP for global and local explainability analysis
Matplotlib for data and results visualisation
Python-based fairness calculations for SPD and DIR evaluation

Statistical Parity Difference and Disparate Impact Ratio were calculated directly from the favourable prediction rates of the privileged and unprivileged groups using Python and pandas.

Experimental Configuration
Train-test split: 80:20
Stratification: target class
Random seed: 42
Logistic Regression: max_iter=1000
Random Forest: n_estimators=200
XGBoost: n_estimators=200
XGBoost learning rate: 0.05
XGBoost maximum depth: 3
Experimental confidence threshold: 0.60

Model Performance

Random Forest was selected as the predictive foundation for GOCAF.
| Metric    | Result |
| --------- | -----: |
| Accuracy  | 75.00% |
| Precision | 78.13% |
| Recall    | 89.29% |
| F1 Score  | 83.33% |
| ROC-AUC   | 0.7949 |

Confusion Matrix
| Outcome         | Count |
| --------------- | ----: |
| True Negatives  |    25 |
| False Positives |    35 |
| False Negatives |    15 |
| True Positives  |   125 |

Fairness Evaluation
Fairness was evaluated using a derived age-group audit attribute.
| Metric                        |  Result |
| ----------------------------- | ------: |
| Statistical Parity Difference | -0.0581 |
| Disparate Impact Ratio        |  0.9281 |

These results indicate limited observed disparity for the evaluated age-group attribute within this dataset and experimental configuration.

The results do not establish fairness across all protected attributes, intersectional groups or real-world populations.

Confidence-Based Human Review

A confidence threshold of 0.60 was used as an experimental governance parameter.
| Governance Designation                  | Predictions |
| --------------------------------------- | ----------: |
| Eligible for automated decision support |         156 |
| Designated for human review             |          44 |

he threshold was used to demonstrate selective review routing. It was not calibrated as a universally optimal operational threshold.

Human review was designated experimentally but was not performed by actual credit officers.

Explainability

The notebook includes:

Random Forest Feature Importance for global model understanding
SHAP summary analysis for global explanation
SHAP-based individual prediction explanations
Feature-level contribution analysis for selected predictions
Interpretation Boundaries

This repository demonstrates an experimental credit-risk classification and governance workflow.

It does not represent:

A live lending system
Actual loan approval or rejection
Calibrated default probabilities
Regulatory certification
Universal fairness
Production deployment
Completed human credit-officer review

The findings are limited by the use of one historical public dataset, one derived fairness attribute, a single train-test split and fixed model configurations.

Reproducibility Notes
Run the notebook from the first cell.
Internet access is required when the dataset is not available locally.
Generated outputs are stored in gocaf_final_outputs/.
No passwords, API keys or confidential banking data are required.
The dataset is downloaded from the public UCI Machine Learning Repository.
Academic and Ethical Use

This repository is provided for dissertation evaluation, academic research and reproducibility.

The outputs must not be used for real lending or credit decisions without appropriate institutional validation, legal and regulatory review, continuous monitoring and meaningful human oversight.

