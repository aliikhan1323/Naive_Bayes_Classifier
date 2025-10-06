# 🚢 Titanic Survival Prediction using Naive Bayes Classifier

This project applies the **Naive Bayes Classification algorithm** to predict passenger survival from the **Titanic dataset**.  
The dataset contains information about passengers such as age, gender, ticket class, fare, and embarkation port.  
The goal is to determine whether a passenger survived based on these features.

## 🧭 Project Overview

The **Titanic Survival Prediction** problem is one of the most well-known machine learning exercises.  
It challenges you to predict whether a passenger survived or not using historical data.  
Here, a **Naive Bayes classifier** is implemented for this binary classification task.

---

## 🧾 Dataset Description

The dataset used is the **Titanic dataset** (commonly available on Kaggle).  
It contains the following key features:

| Feature | Description |
|----------|--------------|
| `Survived` | Survival (0 = No, 1 = Yes) |
| `Pclass` | Ticket class (1 = 1st, 2 = 2nd, 3 = 3rd) |
| `Sex` | Gender of the passenger |
| `Age` | Age of the passenger |
| `SibSp` | Number of siblings/spouses aboard |
| `Parch` | Number of parents/children aboard |
| `Fare` | Passenger fare |
| `Embarked` | Port of Embarkation (C = Cherbourg, Q = Queenstown, S = Southampton) |

---

## 🛠️ Tech Stack

- **Language:** Python  
- **Libraries:**  
  - `pandas` – Data manipulation  
  - `numpy` – Numerical computations  
  - `matplotlib`, `seaborn` – Visualization  
  - `scikit-learn` – Machine Learning models and metrics  

---

## 🧹 Data Preprocessing

Key data cleaning and preprocessing steps:
- Dropped irrelevant columns like `PassengerId`, `Name`, `Ticket`, and `Cabin`
- Filled missing values in:
  - `Age` → with **median**
  - `Fare` → with **median**
  - `Embarked` → with **mode**
- Encoded categorical columns (`Sex` and `Embarked`) into numerical values  
- Ensured no missing data remained after preprocessing  

---

## 🤖 Model Training

A **Gaussian Naive Bayes** model was trained using the processed dataset.  
The data was split into:
- **Training Set:** 80%
- **Test Set:** 20%

The model learns conditional probabilities for survival given each feature and uses Bayes’ theorem for prediction.

---

## 📈 Evaluation Metrics

The model performance was evaluated using:
- **Accuracy Score**
- **Precision, Recall, and F1-score**
- **Classification Report**

---

## 🧩 Results

| Metric | Score |
|---------|--------|
| **Accuracy** | 0.7821 |
| **Precision (Survived)** | 0.73 |
| **Recall (Survived)** | 0.70 |
| **F1-Score (Survived)** | 0.71 |

The Naive Bayes model achieves **~78% accuracy**, showing reliable baseline performance for this dataset.

---

## 🏁 Conclusion

The **Naive Bayes Classifier** provides a simple yet effective approach for binary classification problems like Titanic survival prediction.  
It performs well on independent and categorical features with minimal preprocessing effort.

---

## 🚀 Future Improvements

- Perform **feature engineering** (e.g., extract titles from passenger names)
- Apply **hyperparameter tuning**
- Compare performance with other models (e.g., Logistic Regression, Random Forest, XGBoost)
- Visualize feature importance and survival probabilities

---

## 🧩 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/titanic-naive-bayes.git
