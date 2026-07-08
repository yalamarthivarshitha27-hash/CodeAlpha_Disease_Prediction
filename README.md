# CodeAlpha_Disease_Prediction

## Project Overview
This project was developed as part of the **CodeAlpha Machine Learning Internship**.  
The aim of this project is to predict the possibility of disease using medical data and machine learning algorithms.

## Objective
To build a disease prediction system using patient medical records and classification algorithms.

## Dataset Used
- **Dataset Name:** Pima Indians Diabetes Dataset
- **Description:** This dataset contains diagnostic medical data used to predict whether a patient has diabetes.
- **Target Column:** Outcome
  - `0` = No Diabetes
  - `1` = Diabetes

## Features Used
The dataset includes medical attributes such as:
- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Machine Learning Models Used
- Logistic Regression
- Random Forest Classifier
- Support Vector Machine (SVM)

## Project Workflow
1. Imported required libraries
2. Loaded the diabetes dataset
3. Performed data exploration and visualization
4. Split the data into features and target
5. Applied train-test split
6. Standardized the input features
7. Trained multiple machine learning models
8. Compared model accuracies
9. Selected the best-performing model
10. Generated confusion matrix
11. Saved the trained model and scaler

## Output
The project produces:
- Accuracy scores of different models
- Best model selection
- Classification performance
- Confusion matrix
- Saved trained model file (`disease_prediction_model.pkl`)
- Saved scaler file (`scaler.pkl`)

## Files in Repository
- `CodeAlpha_Disease_Prediction.ipynb` → Main notebook
- `disease_prediction_model.pkl` → Saved trained model
- `scaler.pkl` → Saved scaler
- `README.md` → Project documentation

## Conclusion
This project demonstrates how machine learning can be used in the healthcare domain to predict disease based on patient medical data. It compares multiple classification models and selects the best one for prediction.
