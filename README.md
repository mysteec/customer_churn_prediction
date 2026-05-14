````markdown
# Customer Churn Prediction

# Project Description
This project predicts whether a telecom customer is likely to leave the company or stay using machine learning techniques. The project includes data cleaning, preprocessing, visualization, model training, and evaluation.


# Problem Statement

Customer churn affects the growth and revenue of telecom companies. The aim of this project is to predict customer churn based on customer details such as services, contract type, and billing information.

Target Variable:
- Churn

# Dataset Source and Description

Dataset:
- Telco Customer Churn Dataset

Source:
- https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv


# Tools and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

# Project Folder Structure

```plaintext
Customer-Churn-Prediction/
│
├── churn_prediction.ipynb
├── customer_churn_model.pkl
├── README.md
└── requirements.txt
````

# Steps Followed

1. Loaded the dataset
2. Cleaned missing values and removed unnecessary columns
3. Encoded categorical features
4. Performed exploratory data analysis using graphs
5. Split the dataset into training and testing sets
6. Trained Logistic Regression and Random Forest models
7. Compared model performance using evaluation metrics
8. Applied hyperparameter tuning for improvement


# Model Performance Summary

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | ~80%     |
| Random Forest       | ~85%     |

Best Model:

* Random Forest Classifier

# How to Run the Project

Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Open Jupyter Notebook and run all cells.

# Key Learnings

* Learned the complete ML workflow
* Improved understanding of preprocessing and EDA
* Learned model evaluation and comparison
* Understood hyperparameter tuning

# Limitations and Future Improvements

* Model accuracy can be improved further
* More advanced models like XGBoost can be used
* More feature engineering can improve performance

```
```
