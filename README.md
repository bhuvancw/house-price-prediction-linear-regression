# 🏠 House Price Prediction using Linear Regression

## 📌 Project Overview

This project focuses on predicting house prices using **Linear Regression** and its regularized variants (**Lasso** and **Ridge**).
The workflow covers **data cleaning, preprocessing, feature scaling, model training, and evaluation**, following a structured machine learning pipeline.

---

## 📂 Dataset

* **Source:** `HousePricePrediction.csv`
* **Target Variable:** `SalePrice`
* **Features:** Numerical housing attributes (after preprocessing)
* **Initial Cleaning:**

  * Duplicate records removed
  * Irrelevant identifier column (`Id`) dropped

---

## 🔍 Data Preprocessing

### 1️⃣ Missing Value Treatment

* Used **Mean Imputation** for `SalePrice` using `SimpleImputer`
* Remaining missing values filled with `0` for modeling simplicity

### 2️⃣ Outlier Handling

* Identified outliers in `LotArea` using the **Interquartile Range (IQR)** method
* Removed extreme values to reduce skewness and improve model stability

### 3️⃣ Feature Scaling

* Applied **Min-Max Scaling** to normalize feature values
* Ensures uniform feature contribution during model training

---

## 🧠 Model Development

### Models Implemented

* **Linear Regression**
* **Lasso Regression (L1 Regularization)**
* **Ridge Regression (L2 Regularization)**

### Train–Test Split

* 80% Training
* 20% Testing
* `random_state = 42` for reproducibility

---

## 📈 Model Evaluation

### Evaluation Metric

* **Mean Absolute Error (MAE)**
  Chosen for interpretability and robustness to outliers.

| Model             | MAE (Lower is Better) |
| ----------------- | --------------------- |
| Linear Regression | Evaluated             |
| Lasso Regression  | Evaluated             |
| Ridge Regression  | Evaluated             |

> Regularization models help control overfitting and improve generalization by penalizing large coefficients.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas & NumPy** – Data manipulation
* **Matplotlib & Seaborn** – Exploratory analysis
* **Scikit-learn** – Modeling & evaluation

---

## 📌 Key Learnings

* Importance of data cleaning before modeling
* Impact of feature scaling on regression models
* Role of regularization in reducing overfitting
* Practical comparison of Linear, Lasso, and Ridge regression


