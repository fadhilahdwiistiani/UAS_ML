# 🚀 UAS Machine Learning & Deep Learning
### Hands-On End-to-End Models: Classification & Regression

![Python](https://img.shields.io/badge/Python-3.10-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange)
![Optuna](https://img.shields.io/badge/Optuna-Hyperparameter%20Tuning-green)
![MLflow](https://img.shields.io/badge/MLflow-Experiment%20Tracking-purple)
![LIME](https://img.shields.io/badge/LIME-Explainable%20AI-red)

---

## 👨‍🎓 Student Information

| Information | Details |
|------------|---------|
| Name | Your Name |
| NIM | Your NIM |
| Class | Your Class |
| Course | Machine Learning |
| Assignment | Final Examination (UAS) |

---

# 📌 Project Overview

This repository contains two end-to-end Machine Learning and Deep Learning projects developed as part of the Final Examination (UAS) for the Machine Learning course.

The projects follow a complete machine learning workflow, including:

✅ Data Cleaning  
✅ Data Preprocessing  
✅ Feature Engineering / Feature Selection  
✅ Deep Learning Model Development  
✅ Hyperparameter Tuning using Optuna  
✅ Model Evaluation  
✅ Explainable AI using LIME  
✅ Experiment Tracking using MLflow  

---

# 📂 Repository Structure

```text
UAS_ML/

├── Fraud_Detection.ipynb
├── Song_Year_Prediction.ipynb
├── train_transaction.csv
├── midterm-regresi-dataset.csv
├── README.md
└── requirements.txt
```

---

# 🔍 Project 1 — Fraud Detection

## 🎯 Objective

Develop an end-to-end deep learning pipeline capable of predicting whether an online transaction is fraudulent.

### Dataset

**train_transaction.csv**

Target Variable:

```text
isFraud
```

- 0 → Legitimate Transaction
- 1 → Fraudulent Transaction

### Workflow

- Missing Value Analysis & Handling
- Class Imbalance Handling
- Feature Selection
- Data Scaling
- Deep Learning Classification Model
- Hyperparameter Tuning (Optuna)
- Evaluation Metrics
- MLflow Tracking

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

---

# 🎵 Project 2 — Song Release Year Prediction

## 🎯 Objective

Develop an end-to-end deep learning regression model capable of predicting the release year of a song using audio features.

### Dataset

**midterm-regresi-dataset.csv**

Target Variable:

```text
Release Year
```

Features consist of numerical audio descriptors extracted from music signals.

### Workflow

- Missing Value Analysis & Handling
- Outlier Detection & Removal
- Feature Selection
- Data Scaling
- Deep Learning Regression Model
- Hyperparameter Tuning (Optuna)
- LIME Explainability
- MLflow Tracking

### Evaluation Metrics

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score

---

# 🧠 Deep Learning Technologies

This project utilizes:

- TensorFlow / Keras
- Scikit-Learn
- Pandas
- NumPy
- Optuna
- MLflow
- LIME
- Matplotlib
- Seaborn

---

# 📊 Machine Learning Pipeline

```text
Raw Dataset
     │
     ▼
Data Cleaning
     │
     ▼
Preprocessing
     │
     ▼
Feature Selection
     │
     ▼
Deep Learning Model
     │
     ▼
Optuna Tuning
     │
     ▼
Evaluation
     │
     ▼
LIME Interpretation
     │
     ▼
MLflow Tracking
```

---

# ⚙️ Installation

```bash
pip install optuna mlflow lime
```

---

# ▶️ Running the Project

### Mount Google Drive

```python
from google.colab import drive
drive.mount('/content/drive')
```

### Dataset Location

```text
MyDrive/
└── UAS_ML/
    ├── train_transaction.csv
    └── midterm-regresi-dataset.csv
```

### Run Notebooks

```text
Fraud_Detection.ipynb
Song_Year_Prediction.ipynb
```

---

# 🏆 Key Learning Outcomes

Through these projects, the following concepts were implemented:

- End-to-End Machine Learning Pipeline
- Deep Learning for Classification
- Deep Learning for Regression
- Hyperparameter Optimization
- Explainable Artificial Intelligence (XAI)
- Experiment Tracking & Reproducibility

---

# 📖 Conclusion

This repository demonstrates the implementation of complete machine learning workflows for both classification and regression tasks using deep learning approaches. The projects integrate data preprocessing, feature selection, hyperparameter tuning, model evaluation, explainable AI, and experiment tracking, following the requirements of the Machine Learning Final Examination.

---

⭐ Developed for the Machine Learning Final Examination (UAS)
