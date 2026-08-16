# 🫀 Heart Disease Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-orange?style=for-the-badge&logo=scikit-learn)
![Keras](https://img.shields.io/badge/Keras-red?style=for-the-badge&logo=keras)
![Accuracy](https://img.shields.io/badge/Best%20Accuracy-95%25-brightgreen?style=for-the-badge)

> Preventing heart diseases has become more than necessary. Good data-driven systems for predicting heart diseases can improve the entire research and prevention process, making sure that more people can live healthy lives. This is where Machine Learning comes into play.

---

## 📌 Overview

This project involves a comprehensive analysis of the **Heart Disease Patient Dataset** with proper data preprocessing, feature engineering, and model training. Multiple machine learning algorithms are compared to predict the presence of heart disease in a patient.

- 📊 **Binary Classification** problem — predicts whether heart disease is present or not
- 🧪 **8 ML Algorithms** compared side-by-side
- ✅ **95% Accuracy** achieved with Random Forest

---

## 🤖 Machine Learning Algorithms Used

| # | Algorithm | Library |
|---|-----------|---------|
| 1 | Logistic Regression | Scikit-learn |
| 2 | Naive Bayes | Scikit-learn |
| 3 | Support Vector Machine (Linear) | Scikit-learn |
| 4 | K-Nearest Neighbours | Scikit-learn |
| 5 | Decision Tree | Scikit-learn |
| 6 | Random Forest | Scikit-learn |
| 7 | XGBoost | Scikit-learn |
| 8 | Artificial Neural Network (1 Hidden Layer) | Keras |

---

## 📁 Project Structure

```
Heart-Disease-Prediction/
│
├── Heart_disease_prediction.ipynb   # Main Jupyter Notebook with full analysis
├── heart.csv                        # Dataset (UCI Heart Disease)
└── README.md
```

---

## 📊 Dataset

- **Source**: [UCI Heart Disease Dataset on Kaggle](https://www.kaggle.com/ronitf/heart-disease-uci)
- **Features**: Age, Sex, Chest Pain Type, Resting Blood Pressure, Cholesterol, Fasting Blood Sugar, and more
- **Target**: Binary variable — `1` = Heart Disease Present, `0` = No Heart Disease

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost keras tensorflow jupyter
```

### Run the Notebook

```bash
git clone https://github.com/oberoi1033/Heart-disease-prediction.git
cd Heart-disease-prediction
jupyter notebook Heart_disease_prediction.ipynb
```

---

## 📈 Results

| Algorithm | Accuracy |
|-----------|----------|
| Random Forest | **95%** |
| XGBoost | ~93% |
| SVM (Linear) | ~89% |
| Logistic Regression | ~87% |
| KNN | ~87% |
| Decision Tree | ~79% |
| Naive Bayes | ~85% |
| ANN | ~91% |

---

## 🙌 Acknowledgements

- Dataset from [Kaggle - Heart Disease UCI](https://www.kaggle.com/ronitf/heart-disease-uci)
- Inspired by Kaggle kernel: *Binary Classification with Sklearn and Keras*
