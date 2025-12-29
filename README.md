# Predicting Happiness Through Digital Behavior and Mental Health

## Project Summary

* Predicts a person’s **Happiness Index (1–10)** using machine learning
* Uses lifestyle and mental health features such as screen time, sleep, stress, exercise, and social media use
* Focuses on model comparison and understanding human behavior through data

---

## Motivation

* Daily habits strongly influence mental well-being
* Screen usage, sleep quality, stress, and physical activity play an important role in happiness

### Project goals:

* Identify behaviors most related to happiness
* Compare different machine learning models
* Provide insights about digital life and mental well-being

---

## Dataset

* Source: Kaggle
* Size: 500 anonymized records

Dataset link:
[https://www.kaggle.com/datasets/prince7489/mental-health-and-social-media-balance-dataset](https://www.kaggle.com/datasets/prince7489/mental-health-and-social-media-balance-dataset)

### Main features:

* Daily screen time
* Sleep quality
* Stress level
* Exercise frequency
* Days without social media
* Gender
* Social media platform

### Target variable:

* Happiness Index (1–10)

The dataset is clean and suitable for both regression and classification tasks.

---

## Data Analysis and Feature Engineering

Exploratory analysis showed that:

* Better sleep is linked to higher happiness
* Higher stress reduces happiness
* More screen time slightly lowers happiness
* Exercise has a small positive effect

Engineered features include:

* Digital overload index
* Sleep deficit
* Interaction features between screen time, stress, and sleep

---

## Machine Learning Models

### Regression Task

The main task is to predict happiness as a continuous value.

Models used:

* Dummy Regressor
* Linear Regression
* Ridge Regression
* Random Forest
* Support Vector Regression (SVR)

Evaluation metrics:

* MAE
* RMSE
* R²

Best model after tuning:

* Support Vector Regression (SVR)
* MAE ≈ 0.75
* RMSE ≈ 0.92
* R² ≈ 0.64

---

## Classification (Additional Analysis)

Happiness was converted into a binary task:

* High happiness (8–10)
* Not high happiness (1–7)

Models tested:

* Logistic Regression
* Support Vector Classifier
* Random Forest

All models performed well, with Random Forest showing the best overall balance.

---

## Limitations

* Small dataset size
* Happiness values are self-reported
* Data is slightly imbalanced toward high happiness

---

## Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* Google Colab


