
# SHAP-Guided Multi-Target Machine Learning and SELFIES-Based De Novo Design of PDE5 Inhibitors

## Overview

This repository contains the code and workflow developed for the study:

**"SHAP-Guided Multi-Target Machine Learning and SELFIES-Based De Novo Design of PDE5 Inhibitors for Female Sexual Dysfunction"**

The project presents an integrated in silico pipeline combining:
- Multi-target machine learning (PDE5, PDE1, PDE11)
- Toxicity prediction (Tox21 endpoints)
- Explainable AI (SHAP)
- Generative molecular design using SELFIES

The goal is to identify and design novel compounds with predicted activity toward PDE5 while minimizing off-target effects and toxicity risks.

---

## Scientific Background

Phosphodiesterase type 5 (PDE5) plays a central role in regulating cGMP signaling and vascular smooth muscle relaxation. While PDE5 inhibitors are widely used for male erectile dysfunction, their application in female sexual dysfunction remains underexplored.

This study leverages cheminformatics and artificial intelligence to:
- Model structure–activity relationships
- Interpret molecular features influencing activity
- Generate novel candidate molecules guided by interpretable insights

---

## Pipeline Overview

The workflow consists of the following steps:

1. **Data Acquisition**
   - ChEMBL API for PDE targets (PDE5, PDE1, PDE11)
   - Tox21 dataset integration

2. **Data Curation**
   - Cleaning and filtering activity data
   - Conversion to pIC50 / pChEMBL values
   - Aggregation of multiple measurements per molecule

3. **Feature Engineering**
   - Morgan fingerprints (ECFP)

4. **Modeling**
   - XGBoost regression models
   - Artificial Neural Networks (ANN)
   - Ensemble learning

5. **Interpretability**
   - SHAP analysis
   - Identification of activity-enhancing fragments

6. **Generative Modeling**
   - SELFIES-based molecular generation
   - SHAP-guided constraints

7. **Post-processing**
   - Applicability domain analysis (Tanimoto similarity)
   - Filtering by physicochemical properties
   - Activity thresholding (pIC50 ≥ 7)

---

## Repository Structure


.
├── abordagem_periferica_estimulante.ipynb # Main notebook
├── data/ # (optional) datasets
├── results/ # (optional) outputs
└── README.md


---

## Requirements

The code was developed using Python (Google Colab environment).

Main dependencies:


numpy
pandas
scikit-learn
xgboost
rdkit
shap
selfies
matplotlib
seaborn


You can install them via:

```bash
pip install numpy pandas scikit-learn xgboost rdkit shap selfies matplotlib seaborn
How to Run
Open the notebook in Google Colab:
https://colab.research.google.com/
Upload or open the .ipynb file.
Run all cells sequentially.

The notebook performs:

Data acquisition via APIs
Model training and evaluation
SHAP analysis
Molecular generation
Candidate filtering
Reproducibility
All steps are explicitly described in the notebook.
Random seed is fixed (random_state = 42) for reproducibility.
Data is obtained directly from public databases (ChEMBL, Tox21).
Results

The pipeline produces:

Predictive models with high performance (R² ≈ 0.80 for PDE5)
Interpretable molecular features via SHAP
Thousands of generated candidate molecules
A subset of high-confidence candidates within the applicability domain
Code Availability

The full code used in this study is available in this repository.

Data Availability

All data used in this study were obtained from publicly available databases:

ChEMBL (https://www.ebi.ac.uk/chembl/
)
Tox21 (https://tripod.nih.gov/tox21/
)
Author

Daniella L. Vale
Department of Analytical Chemistry
Institute of Chemistry
Federal University of Rio de Janeiro (UFRJ)
Brazil

License

This project is provided for academic and research purposes.

Citation

If you use this code, please cite:

Vale, D. L., et al. SHAP-Guided Multi-Target Machine Learning and SELFIES-Based De Novo Design of PDE5 Inhibitors for Female Sexual Dysfunction.
