# Corporate Bankruptcy Prediction using Machine Learning

## Overview
This project focuses on developing an early warning system to detect corporate default. The primary objective was to build a classification model capable of predicting a company's financial status for the upcoming year, adhering to strict performance constraints: achieving a Recall of at least 60% for bankrupt companies and 70% for healthy ones.

## Repository Structure
This repository contains the following core files:
* `ML-assignment1.pdf`: The comprehensive technical report (in Greek) detailing the theoretical background, methodology, statistical analysis, and final conclusions.
* `ML_code.py `: The source code containing the data preprocessing, model training, and evaluation pipelines.

## The Dataset
* **Scope:** Historical financial data of companies from 2006 to 2009.
* **Features:** 11 independent variables representing critical financial indicators (profitability, liquidity, leverage).
* **Challenge:** The dataset was highly imbalanced, accurately reflecting the real-world rarity of corporate bankruptcies.

## Methodology
To ensure the model's reliability, a structured data processing workflow was implemented:
1. **Data Preprocessing:** Applied Min-Max Scaling to ensure algorithmic stability.
2. **Imbalance Handling:** Utilized 1:1 Under-sampling, allowing the algorithms to appropriately weight the minority class.
3. **Validation:** Applied Stratified 4-Fold Cross-Validation to maintain class proportions across folds.
4. **Model Selection:** Evaluated 7 different classifiers, performing Hyperparameter Optimization via Grid Search.

## Results
Managing the imbalanced data with a 1:1 ratio proved crucial for success.
* **Top Model:** Logistic Regression was selected as the optimal choice for its high predictive power and interpretability.
* **Performance:** The model successfully bypassed the project's strict thresholds, achieving a **77.8% recall** for bankruptcies and **75.6%** for healthy companies.
* **ROC AUC:** Achieved a score of 0.84, demonstrating excellent discriminative ability.

## Technologies Used
* Python
* Scikit-Learn
* Pandas / NumPy
* Matplotlib / Seaborn
