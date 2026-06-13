# Diabetes Risk Analysis System

## Project Overview

The Diabetes Risk Analysis System is a Machine Learning project that predicts whether a patient is diabetic or non-diabetic based on medical attributes.

This project includes:

- Exploratory Data Analysis (EDA)
- Data Visualization
- Feature Scaling
- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Hyperparameter Tuning
- Model Comparison
- Feature Importance Analysis
- ROC Curve Analysis
- Model Saving and Prediction System

---

## Dataset

Dataset: Pima Indians Diabetes Dataset

Features:

- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age

Target:

- 0 = Non-Diabetic
- 1 = Diabetic

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Joblib

---

## Project Workflow

1. Data Collection
2. Data Exploration
3. Data Visualization
4. Feature Scaling
5. Model Training
6. Model Evaluation
7. Hyperparameter Tuning
8. Model Comparison
9. Model Saving
10. Prediction System

---

## Machine Learning Models

| Model | Purpose |
|---------|---------|
| Logistic Regression | Baseline Classification |
| Decision Tree | Tree-Based Classification |
| Random Forest | Ensemble Learning |
| KNN | Distance-Based Classification |

---

## Evaluation Metrics

- Accuracy Score
- Confusion Matrix
- Classification Report
- ROC Curve
- AUC Score

---

## Results

The project compares multiple machine learning algorithms and selects the best-performing model using GridSearchCV.

Typical accuracy ranges between:

- Logistic Regression: 75%–80%
- Decision Tree: 70%–75%
- KNN: 75%–82%
- Random Forest: 80%–85%

---

## Project Structure

```text
Diabetes-Risk-Analysis-System/
│
├── data/
│   └── diabetes.csv
│
├── notebooks/
│   └── diabetes_analysis.ipynb
│
├── models/
│   ├── logistic_model.pkl
│   ├── scaler.pkl
│   └── best_model.pkl
│
├── images/
│   ├── correlation_heatmap.png
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   ├── roc_curve.png
│   └── model_comparison.png
│
├── src/
│   └── prediction.py
│
├── requirements.txt
└── README.md
```

---

## Future Improvements

- Streamlit Web Application
- Real-Time Prediction Dashboard
- Model Deployment
- Cloud Integration
- Advanced Feature Engineering

---

## Author

Md Kamreaj Alam

B.Tech Computer Science (Artificial Intelligence)

Machine Learning & Data Science Enthusiast