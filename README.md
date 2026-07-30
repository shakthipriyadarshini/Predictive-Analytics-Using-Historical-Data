# 📈 Predictive Analytics Using Historical Data

## 📌 Project Overview

This project demonstrates predictive analytics using historical stock market data. A Random Forest Regression model is trained to predict stock closing prices based on historical trading information.

The project covers the complete machine learning workflow including data preprocessing, feature engineering, model training, evaluation, visualization, and forecasting.

---

## 🎯 Objective

- Clean and preprocess historical stock market data
- Build a regression model for prediction
- Forecast stock closing prices
- Evaluate prediction accuracy
- Visualize trends and feature importance

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📂 Dataset

The dataset contains historical stock market records with features including:

- Date
- Open Price
- High Price
- Low Price
- Last (Closing) Price
- Previous Close Percentage Change
- Turnover

---

## ⚙ Data Preprocessing

The following preprocessing steps were performed:

- Removed missing values
- Removed duplicate rows
- Converted date column to datetime format
- Sorted data chronologically
- Extracted Year, Month and Day features
- Removed unnecessary categorical columns

---

## 🤖 Machine Learning Model

**Algorithm Used**

Random Forest Regressor

Reasons for choosing Random Forest:

- Handles nonlinear relationships
- High prediction accuracy
- Robust against overfitting
- Requires minimal feature scaling

---

## 📊 Evaluation Metrics

The model is evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📈 Visualizations

- Correlation Heatmap
- Actual vs Predicted Scatter Plot
- Forecast Trend
- Feature Importance

---

## 📁 Project Structure

```
Predictive-Analytics-Using-Historical-Data/
│
├── Predictive_Analytics.ipynb
├── data (2)(2).csv
├── Predicted_Stock_Prices.csv
├── images/
├── README.md
├── requirements.txt
└── report.md
```

---

## 🚀 How to Run

```bash
git clone https://github.com/yourusername/Predictive-Analytics-Using-Historical-Data.git

cd Predictive-Analytics-Using-Historical-Data

pip install -r requirements.txt

jupyter notebook
```

---

## 📷 Results

### Correlation Heatmap

(Add image here)

### Forecast

(Add image here)

### Feature Importance

(Add image here)

---

## 📚 Learning Outcomes

- Data Cleaning
- Feature Engineering
- Regression Modeling
- Predictive Analytics
- Trend Analysis
- Model Evaluation
- Data Visualization

---

## 👤 Author

Shakthi Priyadarshini R

## Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

## Actual vs Predicted

![Actual vs Predicted](images/actual_vs_predicted.png)

## Forecast

![Forecast](images/forecast.png)

## Feature Importance

![Feature Importance](images/feature_importance.png)