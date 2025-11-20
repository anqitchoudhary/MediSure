# 🏥 Medical Insurance Cost Estimator  
A Machine Learning project to **predict annual medical insurance charges** using demographic, lifestyle, and regional factors.  
This project implements a complete end-to-end ML workflow including preprocessing, model training, evaluation, and real-world prediction capabilities.

---

## 📌 **Project Overview**
Healthcare companies often estimate insurance premiums using factors such as:

- Age  
- Sex  
- BMI  
- Smoking habits  
- Number of children  
- Region  

Accurate predictions help insurers:
- Price plans correctly  
- Understand high-risk groups  
- Reduce unexpected losses  
- Personalize policy offerings  

This project builds a **Linear Regression model** trained on the popular *insurance.csv* dataset to estimate the expected annual medical charges per individual.

---

## 🎯 **Main Objectives**
- Perform exploratory data analysis and preprocessing  
- Encode categorical variables properly  
- Train and evaluate a regression model  
- Save the model (`model.pkl`) and encoders (`encoders.pkl`)  
- Provide a `predict.py` script to make real-time predictions  
- Produce clean, production-ready code  

---

## 📂 **Dataset Description (`insurance.csv`)**

| Column Name | Description |
|------------|-------------|
| **age** | Age of the individual |
| **sex** | male / female |
| **bmi** | Body Mass Index |
| **children** | Number of dependents |
| **smoker** | yes / no |
| **region** | Southeast, Southwest, Northwest, Northeast |
| **charges** | Actual medical cost (target variable) |

---

## 🧠 **Model Training Summary**
The model used is:

### ✔ **Linear Regression**  
chosen because it is simple, fast, interpretable, and works well on structured datasets.

### 🔄 **Preprocessing Includes:**
- Label Encoding for  
  - `sex`  
  - `smoker`  
  - `region`  
- Train-Test Split: 80/20  
- Model persistence using pickle (`model.pkl`, `encoders.pkl`)

---

## 📈 **Model Performance (Trained on Kaggle)**

| Metric | Score |
|--------|--------|
| **R² Train Score** | **0.7417** |
| **R² Test Score**  | **0.7833** |

### ✔ Interpretation  
- The model explains **~78%** of the variance in medical charges on unseen data.  
- Strong generalization for a Linear Regression model.  
- Indicates a well-fit model without overfitting.
