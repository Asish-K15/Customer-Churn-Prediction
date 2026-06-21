<<<<<<< HEAD
# Customer Churn Prediction using Machine Learning

## Project Overview

Customer churn is one of the biggest challenges faced by telecom companies. Predicting which customers are likely to leave helps companies take preventive actions and improve customer retention.

This project applies multiple Machine Learning classification algorithms to predict customer churn using the Telco Customer Churn dataset. Different models are trained and compared to identify the best-performing model.

---

## Objectives

* Perform data preprocessing and cleaning.
* Analyze customer churn patterns.
* Train multiple Machine Learning models.
* Compare model performance.
* Identify the best model for prediction.
* Save the trained model for future use.

---

## Dataset

**Dataset:** Telco Customer Churn Dataset

The dataset contains information about telecom customers including:

* Gender
* Senior Citizen
* Partner
* Dependents
* Tenure
* Phone Service
* Internet Service
* Contract Type
* Monthly Charges
* Total Charges
* Payment Method
* Churn Status

Dataset Size:

* Rows: 7043
* Columns: 21

---

## Technologies Used

* Python
* Jupyter Notebook
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib

---

## Machine Learning Models

The following classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. K-Nearest Neighbors (KNN)
5. Support Vector Machine (SVM)

---

## Model Performance

| Model                  | Accuracy   |
| ---------------------- | ---------- |
| Logistic Regression    | 78.54%     |
| Decision Tree          | 72.49%     |
| Random Forest          | **79.25%** |
| KNN                    | ~77%       |
| Support Vector Machine | 73.42%     |

### Best Model

Random Forest Classifier achieved the highest accuracy of **79.25%**.

---

## Feature Importance

The most important features affecting customer churn are:

* TotalCharges
* MonthlyCharges
* Tenure
* Contract
* PaymentMethod
* OnlineSecurity
* TechSupport

---

## Project Structure

```
Customer-Churn-Prediction/

│
├── dataset/
│     └── customer_churn.csv
│
├── images/
│     ├── churn_distribution.png
│     ├── accuracy_comparison.png
│     ├── feature_importance.png
│     └── confusion_matrix_rf.png
│
├── models/
│     └── best_model.pkl
│
├── notebooks/
│     └── Customer_Churn_Prediction.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/your-username/Customer-Churn-Prediction.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

Open the notebook

```
notebooks/Customer_Churn_Prediction.ipynb
```

Run all cells to:

* Load dataset
* Preprocess data
* Train models
* Compare accuracies
* Save the best model

---

## Results

* Data successfully cleaned and preprocessed.
* Five Machine Learning models trained.
* Random Forest achieved the highest accuracy (79.25%).
* Best model saved using Joblib.
* Feature importance analyzed.
* Multiple visualizations generated.

---

## Future Improvements

* Hyperparameter tuning using GridSearchCV
* Cross-validation
* Deep Learning model implementation
* Web application deployment using Flask or Streamlit
* Real-time customer churn prediction

---

## Author

**Ashish Tumula**

B.Tech Computer Science Engineering

Centurion University of Technology and Management
=======
# Customer-Churn-Prediction
AVA intern major project 
>>>>>>> 16d5b3531c0a1c16d210efecd094f7f2bea95ee8
