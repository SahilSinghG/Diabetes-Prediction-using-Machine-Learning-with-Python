# Diabetes Prediction using Machine Learning

This project implements a Machine Learning model to predict whether a patient has diabetes based on specific diagnostic measurements. It uses a **Support Vector Machine (SVM)** classifier to achieve high predictive accuracy.



## 📋 Project Overview
Diabetes is a chronic medical condition that affects how the body turns food into energy. Early detection is crucial for effective management. This project analyzes health metrics such as Glucose levels, Blood Pressure, and BMI to provide a classification.

- **Dataset:** Pima Indians Diabetes Dataset.
- **Goal:** Binary Classification (0: Non-Diabetic, 1: Diabetic).
- **Algorithm:** Support Vector Machine (SVM) with a Linear Kernel.

## 📊 Dataset Features
The dataset contains the following medical predictor variables:
1. **Pregnancies:** Number of times pregnant.
2. **Glucose:** Plasma glucose concentration.
3. **BloodPressure:** Diastolic blood pressure (mm Hg).
4. **SkinThickness:** Triceps skin fold thickness (mm).
5. **Insulin:** 2-hour serum insulin (mu U/ml).
6. **BMI:** Body mass index (weight in kg/(height in m)^2).
7. **DiabetesPedigreeFunction:** A function that scores likelihood of diabetes based on family history.
8. **Age:** Age in years.



## 🛠️ Technologies Used
- **Python**
- **Pandas & NumPy** (Data cleaning and analysis)
- **Scikit-Learn** (Model building and scaling)
- **StandardScaler** (Feature standardization)

## 📁 Project Structure
```text
├── diabetes.csv              # Raw medical dataset
├── Diabetes_Prediction.ipynb  # Jupyter Notebook with full implementation
├── .gitignore                # Files to be ignored by Git
└── README.md                 # Project documentation

📈 Model Performance
To ensure the model is not biased by the scale of the data (e.g., comparing Age to Insulin), Standardization was applied to all features.

Training Accuracy: ~78%

Test Accuracy: ~77%