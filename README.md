The Ransomware Menace: A Statistical Approach in Protecting U.S. Healthcare Organizations from Cyber Threats

This repository contains the full analytical codebase supporting my doctoral research at the George Washington University School of Engineering and Applied Science. The study investigates ransomware breach patterns in the U.S. healthcare sector by merging cybersecurity incident data with federal health system performance indicators.

📊 Overview

The project integrates three primary datasets:

HHS Office for Civil Rights (OCR) Breach Portal – Records of healthcare data breaches (2010–2024).

CMS Hospital General Information (HGI) – Facility attributes such as ownership, rating, and operational capacity.

CMS Timely & Effective Care (TEC) – Performance and coordination indicators reflecting care quality and system readiness.

Combined, these datasets produce a unified analytical framework of 9,871 breach observations and 43 variables, enabling multi-level modeling of cybersecurity risk, hospital coordination, and breach impact.

⚙️ Core Features

Data Integration: Automated merging of HHS OCR and CMS data using fuzzy matching and state-based blocking.

Preprocessing: Cleaning, encoding, and log transformation of skewed features with full leakage prevention.

Feature Engineering: Creation of composite variables (vendor complexity, threat exposure, coordination index).

Modeling Framework:

RQ1 – Temporal forecasting (Fourier, SARIMA, Prophet)

RQ2 – Recurrence risk (Cox Proportional Hazards)

RQ3 – Breach classification (Random Forest, XGBoost, Logistic Regression)

RQ4 – Severity prediction (Ordinal Regression, SHAP explainability)

Validation: Cross-validation, SMOTE resampling, bootstrap inference, and AUPRC/ROC evaluation.

🧩 Folder Structure
/data
    /raw              # OCR + CMS datasets
    /processed        # Cleaned, merged, feature-engineered files
/models
    /RQ1_Trend        # Time series forecasting models
    /RQ2_Survival     # Recurrence and hazard analysis
    /RQ3_Classification # Breach type models
    /RQ4_Severity     # Impact severity models
/visuals              # Heatmaps, residual diagnostics, SHAP plots

🧪 Tech Stack

Languages: Python (Pandas, NumPy, Scikit-Learn, Lifelines, XGBoost, Statsmodels, Prophet, SHAP)

Environment: Google Colab / Jupyter

Version Control: Git & GitHub

🚀 How to Run

Clone the repository:

git clone https://github.com/<your-username>/ransomware-menace.git
cd ransomware-menace


Install dependencies:

pip install -r requirements.txt


Open the main notebook:

jupyter notebook RQ1_Modeling.ipynb

🎯 Objective

To build predictive models that help U.S. healthcare organizations anticipate ransomware threats, quantify operational vulnerabilities, and guide cybersecurity investment through evidence-based analytics.

© 2025 Achebe Sam | George Washington University | Doctor of Engineering (Cybersecurity Analytics)
