🏥 Healthcare Predictive Analytics – Diabetes Risk Prediction
📌 Project Overview

This project focuses on predicting the risk of diabetes using machine learning techniques on clinical health data.
The goal is to build an interpretable and ethically responsible classification model that can support early risk identification.

⚠️ This model is intended for decision support only and not for medical diagnosis.

🎯 Objectives

Understand and analyze medical health records

Clean and preprocess healthcare data responsibly

Build classification models for diabetes risk prediction

Evaluate models using healthcare-relevant metrics

Interpret model behavior using feature importance

Highlight ethical considerations and limitations

📂 Dataset

Dataset Name: Pima Indians Diabetes Dataset

Source: Kaggle / UCI Machine Learning Repository

Records: 768 patients

Features: 8 medical attributes (e.g., Glucose, BMI, Age)

Target: Outcome (0 = Non-Diabetic, 1 = Diabetic)

🧠 Project Workflow
1️⃣ Exploratory Data Analysis (EDA)

Dataset structure and data types analysis

Target class distribution and imbalance detection

Identification of invalid zero values in medical features

Feature distribution analysis

Correlation analysis between predictors and outcome

Key Insight:
Glucose level is the strongest indicator of diabetes risk.

2️⃣ Data Preprocessing

Replaced medically invalid zero values with NaN

Median imputation to preserve medical realism

Stratified train-test split

Feature scaling using StandardScaler

Prevented data leakage by fitting scaler only on training data

3️⃣ Model Building

Models Used:

Logistic Regression (baseline, interpretable)

Random Forest Classifier (non-linear, robust)

Evaluation Metrics:

Accuracy

Precision

Recall (critical in healthcare)

ROC-AUC

Model Selection:
Random Forest selected based on higher recall and ROC-AUC.

4️⃣ Feature Importance & Interpretability

Extracted feature importance from Random Forest

Compared with Logistic Regression coefficients

Validated alignment with known medical risk factors

Top Predictive Features:

Glucose

BMI

Age

⚖️ Ethical Considerations

Dataset is anonymized with no personal identifiers

Model is not a substitute for professional medical advice

False negatives can delay treatment and must be minimized

Dataset represents limited demographics → potential bias

Responsible deployment requires clinical validation

⚠️ Limitations

Small dataset size

Limited demographic diversity

No longitudinal or time-series medical data

Performance depends on data quality and representativeness

🛠️ Technologies Used

Python

Pandas, NumPy

Matplotlib, Seaborn

🚀 Future Improvements

Use larger and more diverse healthcare datasets

Apply advanced models (XGBoost, SHAP for explainability)

Handle class imbalance using resampling techniques

Deploy as a clinical decision-support dashboard

👤 Author

Jenil
MSc Data Science
Aspiring Data Analyst / Data Scientist

Scikit-learn

Jupyter Notebook
