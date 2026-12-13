# Sleep Health & Lifestyle Prediction 😴

**Day 8/100 | 100 Days of Machine Learning Projects**

## Overview

This project explores the relationship between lifestyle habits, sleep health and daytime fatigue using machine learning.

Using a dataset of 10,000 records, this project implements two supervised learning approaches:

- **Classification:** Predict whether a person has a sleep disorder.
- **Regression:** Predict a person's daytime fatigue score.

## Dataset

- Total records: 10,000
- Total columns: 20
- Input features: 17 before encoding
- Training set: 60%
- Validation set: 20%
- Testing set: 20%

The dataset includes factors such as age, occupation, stress levels, BMI, caffeine consumption, screen time, physical activity, sleep duration and sleep quality.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

1. Data loading and inspection
2. Data preprocessing
3. Feature and target separation
4. Stratified train-validation-test split
5. Exploratory Data Analysis (EDA)
6. One-hot encoding
7. Feature standardization
8. Model training and comparison
9. Classification threshold tuning
10. Model evaluation

## Machine Learning Models

| Classification | Regression |
|---|---|
| Dummy Classifier | Dummy Regressor |
| Logistic Regression | Linear Regression |
| Decision Tree | Ridge Regression |
| Random Forest | Decision Tree |
| Gradient Boosting | Random Forest |
| — | Gradient Boosting |

## Model Performance

### Classification

**Best model: Logistic Regression**

**Selected classification threshold: 0.30**

| Evaluation Metric | Test Result |
|---|---:|
| Accuracy | 76.65% |
| Precision | 52.49% |
| Recall | 69.60% |
| F1-score | 0.5985 |
| ROC-AUC | 0.8246 |

### Regression

**Best validation model: Linear Regression**

| Evaluation Metric | Validation Result |
|---|---:|
| MAE | 6.82 |
| RMSE | 8.48 |
| R² Score | 0.6750 |

## Key Insights

- People with the lowest stress level had a median sleep duration of approximately 7.3 hours, compared to 6.3 hours for those with the highest stress level in the training data.
- Higher accuracy does not necessarily indicate better model performance.
- Class imbalance can significantly affect classification results.
- Classification threshold tuning can improve recall and F1-score.
- Simpler models can outperform complex ensemble models.
- Proper data splitting and preprocessing help prevent data leakage.

## What I Learned

Through this project, I gained a deeper understanding of:

- Classification and regression using the same dataset
- Stratified sampling
- Data leakage prevention
- Exploratory data analysis
- One-hot encoding and feature scaling
- Baseline models
- Class imbalance
- Confusion matrices
- Precision, recall and F1-score
- ROC-AUC
- Classification threshold tuning
- MAE, MSE, RMSE and R²

## How to Run

1. Download the project notebook and dataset.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Install the required Python libraries.
4. Upload `sleep_health_lifestyle.csv`.
5. Update the dataset path if necessary.
6. Run the notebook cells sequentially.

## 100 Days of Machine Learning

This project is part of my 100 Days of Machine Learning Projects challenge, where I aim to strengthen my understanding of machine learning by consistently building practical projects.

**8 projects completed, 92 more to go! 🚀**

Follow my journey on X: [@tech_vanshika](https://x.com/tech_vanshika)
