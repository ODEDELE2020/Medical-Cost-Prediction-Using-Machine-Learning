# Project 3: Medical Cost Prediction Using Machine Learning

This project focuses on **predicting medical insurance charges** based on demographic and behavioral factors such as age, BMI, smoking habits, gender, region, and dependents. It applies **exploratory data analysis (EDA)**, feature engineering, multiple regression models, hyperparameter optimization, and model interpretation using SHAP values to produce a **robust, interpretable prediction model**.

---

## Visuals & Demo

* **EDA & SHAP Visuals:** ![EDA & SHAP](assets/image.png)  
* **Documentation Notebook:** [Download PDF](assets/documentation.pdf)

---

## Features
- Comprehensive **Exploratory Data Analysis (EDA)** to understand patterns and relationships
- **Data preprocessing and feature engineering**
- **Handling missing values and outliers**
- **Machine learning regression models:** Linear Regression, Decision Tree, Random Forest, Gradient Boosting, XGBoost, CatBoost
- **Hyperparameter tuning** using Optuna
- **Feature importance and model interpretation** using SHAP values
- Prediction and evaluation of medical insurance costs

---

## Dataset
The dataset is available on [Kaggle](https://www.kaggle.com/datasets/mirichoi0218/insurance) and contains medical insurance cost data for individuals, including age, sex, BMI, children, smoker, region, and charges (target variable).

---

## Folder Structure

```

Project-03-Medical-Cost-Prediction-ML/
├── README.md                          # This file
├── requirements.txt                   # Python dependencies
├── Medical_Cost_Prediction.ipynb      # Full analysis & ML pipeline
├── final_model.pkl                     # Saved optimized model
├── images/                             # EDA & SHAP visualizations
│   └── eda_shap.png
├── assets/
│   ├── demo.mp4                        # Video demonstration
│   └── documentation.pdf               # Notebook/documentation

````

---

## How to Run

1. **Install Dependencies:**
```bash
pip install -r requirements.txt
````

2. **Run Notebook:**

```bash
jupyter notebook Medical_Cost_Prediction.ipynb
```

3. **Use Saved Model:**

```python
import joblib
model = joblib.load("final_model.pkl")
```

---

## Tech Stack

Python | Pandas | NumPy | Matplotlib | Seaborn | Scikit-Learn | CatBoost | XGBoost | LightGBM | Optuna | SHAP

---

## Key Insights

* **Smoking** dramatically increases medical costs
* Higher **BMI** significantly increases charges
* **Age** has a proportional effect on insurance cost
* **Region** has minimal effect on prediction
* **GradientBoostingRegressor** delivered the best prediction performance

---

## Summary

This project demonstrates a complete machine learning workflow:

* Data cleaning and EDA
* Feature engineering
* Model training and evaluation
* Hyperparameter tuning with Optuna
* Model interpretation using SHAP
* Saving the final optimized model

The GradientBoostingRegressor provides **accurate, interpretable predictions** of medical insurance costs for individuals.

---

## Author

**Emmanuel Odedele**
Machine Learning | AI | Data Science

```

