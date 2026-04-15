# 🎓 CGPA vs Salary Prediction using Linear Regression

A beginner machine learning project that predicts student salary packages based on their CGPA using a Simple Linear Regression model.

---

## 📌 Project Overview

Many students wonder: *"Does my CGPA really affect my salary?"*  
This project answers that question using real placement data and machine learning.

By analyzing the relationship between CGPA and salary packages, we build a regression model that can predict expected salary for any given CGPA value.

---

## 📂 Dataset

| Column  | Description                        |
|---------|------------------------------------|
| `cgpa`  | Student's CGPA (input feature)     |
| `package` | Salary package in LPA (target)  |

---

## 🔧 Tools & Libraries

- **Python**
- **Pandas** — data loading and manipulation
- **NumPy** — numerical operations
- **Matplotlib** — data visualization
- **Scikit-learn** — machine learning model

---

## 🚀 Project Workflow

1. **Load Data** — Import the placement dataset using Pandas
2. **Exploratory Data Analysis (EDA)**
   - Check shape, columns, null values
   - Statistical summary
   - Scatter plot of CGPA vs Salary
3. **Data Preparation** — Separate features (X) and target (y), then split into train/test sets
4. **Model Training** — Train a Linear Regression model on the training data
5. **Prediction & Evaluation** — Predict salaries and compare with actual values including % error
6. **Visualization** — Plot the regression line over the scatter plot

---

## 📈 Key Findings

- There is a **strong positive correlation** between CGPA and Salary Package
- As CGPA increases, salary package increases proportionally
- The final regression equation: **Y = [0.57633] × X + [-1.029607]**

> **Note:** CGPA is just one factor affecting salary. Other factors like certifications, experience, research, and skills also play a major role.

---

## 📊 Sample Predictions

| CGPA | Predicted Salary (LPA) |
|------|------------------------|
| 8.5  | Run `model.predict([[8.5]])` |
| 9.0  | Run `model.predict([[9.0]])` |

---

## 📁 Files

```
📦 cgpa-salary-prediction
 ┣ 📓 cgpa_vs_salary_ML_01.ipynb   # Main notebook
 ┣ 📄 cgpa_salary.csv                          # Dataset
 ┗ 📄 README.md                                # Project documentation
```

---

## 🙋 Author

**Jahangir Amiri**  
Aspiring Data Scientist | Learning Machine Learning  

---

## 📚 What I Learned

- How to perform Exploratory Data Analysis (EDA)
- How to train and evaluate a Linear Regression model
- How to interpret slope and intercept in a real-world context
- How to visualize a regression line using Matplotlib
