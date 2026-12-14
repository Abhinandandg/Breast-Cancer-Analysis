Breast Cancer Survival Analysis

Project summary

What this project does

This project looks at which factors decide whether a breast cancer patient survives, and whether machine learning can predict it.

It is based on my stream project at IIT (BHU), Computational Analysis of Breast Cancer Using AI & Machine Learning Models (PH-392S). The original hospital data is private, so here I use METABRIC, a public dataset of 1,902 breast cancer patients from the UK and Canada with about 10 years of follow-up.

The data
Patient details: age, menopausal status
Tumour details: size, grade, lymph nodes, ER / PR / HER2 status, molecular subtype
Treatment: surgery type, chemotherapy, radiotherapy, hormone therapy
Outcome: whether the patient died of breast cancer, and when
What I did
Cleaned the data: fixed labels, filled missing values, checked outliers
Explored it with charts: age, subtypes, surgery types, HER2 vs outcome
Ran statistical tests: chi-square tests for each risk factor
Drew survival curves: Kaplan–Meier curves and log-rank tests by subtype and surgery type
Built a Cox model: to see each factor's effect while holding the others equal
Trained ML models: to predict which patients die of breast cancer within 5 years
What I found

1. Molecular subtype matters the most.

Subtype	Survival after 5 years	Survival after 10 years
Luminal A	93%	83%
Normal-like	84%	72%
Claudin-low	82%	75%
Luminal B	81%	64%
HER2-enriched	67%	53%
Basal-like	64%	60%

2. HER2-positive patients are at higher risk. 49% of them died of breast cancer, compared with 30% of HER2-negative patients. Their risk stays about 49% higher even after accounting for tumour size, nodes and grade.

3. Surgery type is not the real cause. Mastectomy patients seemed to do worse at first, but they also had bigger tumours and more affected lymph nodes. Once that is accounted for, the type of surgery makes no significant difference.

4. Pre-menopausal patients are at higher risk (about 37% higher) when compared with patients of the same age and tumour profile.

5. Tumour size, lymph nodes and grade all raise the risk on their own.

Machine learning results

Predicting death from breast cancer within 5 years:

Model	Score (ROC-AUC)
Logistic Regression	0.78
Random Forest (best)	0.79
Gradient Boosting	0.77

On patients the model had never seen, the Random Forest flagged 75% of the patients who died within 5 years, and correctly cleared 71% of those who survived. The most useful features were the number of positive lymph nodes and tumour size.

Limitations
The patients are from the UK and Canada, and older (median age 62) than typical Indian patients, so the results may not apply directly to India.
The dataset has no recurrence information, so I used death from breast cancer as the outcome.
This is observational data. For example, chemotherapy looks linked to higher risk only because it was given to the sickest patients.
How to run it
Download METABRIC_RNA_Mutation.csv from Kaggle and put it in this folder
Run pip install pandas numpy scipy scikit-learn lifelines matplotlib seaborn
Open breast_cancer_analysis.ipynb and run all cells

Tools used: Python, pandas, scikit-learn, lifelines, matplotlib, seaborn
