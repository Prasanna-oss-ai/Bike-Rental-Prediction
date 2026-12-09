# 🚲 Bike Rental Prediction

## 📌 Project Overview

Bike Rental Prediction is a Machine Learning project that analyzes historical bike-sharing data and predicts daily bike rental demand based on environmental and seasonal factors.

The main goal is to understand rental patterns and build a model that can help bike-sharing services estimate future demand.

## 🎯 Problem Statement

To analyze historical bike rental data and predict the daily number of rented bikes using features such as temperature, humidity, weather conditions, season, and working days.

## 📂 Project Structure

```text
Bike-Rental-Prediction/
│
├── Bike_Rental_Prediction.ipynb
│
├── data/
│   ├── day.csv
│   └── Readme.txt
│
├── models/
│   └── random_forest_model.pkl
│
└── README.md
```

## 📊 Dataset Description

The project uses the Bike Sharing Dataset.

- **Dataset:** day.csv
- **Total Records:** 731
- **Total Attributes:** 16
- **Target Variable:** cnt (Total daily bike rentals)

Important features include:

- Season
- Year
- Month
- Holiday
- Weekday
- Working day
- Weather situation
- Temperature
- Feeling temperature
- Humidity
- Windspeed

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib
- Git and GitHub

## 🔍 Project Workflow

1. Data Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Data Visualization
5. Outlier Analysis
6. Feature Selection
7. Model Building
8. Model Evaluation
9. Cross-Validation
10. Time-Based Model Evaluation
11. Hyperparameter Tuning
12. Model Saving and Loading

## 🤖 Machine Learning Models

Three regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regression
3. Random Forest Regression

## 📈 Model Performance Comparison

The models were evaluated using the original random train-test split.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 617.39 | 831.29 | 0.8277 |
| Decision Tree | 660.86 | 983.37 | 0.7588 |
| Random Forest | 429.79 | 677.37 | 0.8856 |

Random Forest achieved the best performance among the three models on the original random test split.

### Cross-Validation

Five-fold shuffled cross-validation produced an average Random Forest R² score of **0.8731**.

### Time-Based Evaluation

The selected time-based Random Forest model achieved:

- MAE: 888.19
- RMSE: 1093.78
- R² Score: 0.6596

This evaluation uses historical data for training and later dates for testing, providing a more realistic estimate of future prediction performance.

## 💡 Key Insights

- Summer recorded the highest average daily bike rentals.
- Winter recorded the lowest average daily bike rentals.
- Bike rental demand increased in 2012 compared with 2011.
- Temperature was the most important feature in the Random Forest model.
- Year and apparent temperature were also important predictors.
- Registered users contributed more rentals than casual users.

## 💾 Saved Model

The final time-based Random Forest model was saved using Joblib.

Model file:

`models/random_forest_model.pkl`

## 🚀 Future Improvements

- Experiment with additional regression algorithms.
- Improve future demand prediction.
- Incorporate more historical rental data.
- Develop a simple web application for bike rental predictions.
- Retrain the model periodically with updated data.

## 🏁 Conclusion

This project demonstrates how Exploratory Data Analysis and Machine Learning can be used to understand bike rental patterns and predict daily rental demand.

Random Forest Regression performed best on the original random test split. However, its performance decreased during time-based evaluation, highlighting the challenges of predicting future demand.

The project provided practical experience in data preprocessing, visualization, regression modeling, model evaluation, and deployment preparation.

---

**Project Type:** Machine Learning | Regression | Data Analysis

**Author:** Prasanna Gummalla
