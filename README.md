# customer-churn-prediction

\# Customer Churn Prediction



\## Overview



Customer churn is one of the most important business challenges for subscription-based companies. This project predicts whether a telecom customer is likely to cancel their service using machine learning classification models.



The project covers the complete machine learning workflow, including data cleaning, preprocessing, feature engineering, model training, evaluation, hyperparameter tuning, and cross-validation.



\---



\## Dataset



\*\*Dataset:\*\* IBM Telco Customer Churn Dataset



\* 7,043 customer records

\* 21 features

\* Binary target variable: \*\*Churn (Yes/No)\*\*



The dataset contains customer demographics, account information, contract details, billing information, and service usage data.



\---



\## Project Workflow



\### 1. Data Cleaning



\* Converted `TotalCharges` to numeric format

\* Handled invalid values using median imputation

\* Checked for missing values and inconsistencies



\### 2. Data Preprocessing



\* Encoded categorical variables

\* Removed unnecessary columns

\* Prepared data for machine learning models



\### 3. Exploratory Data Analysis



\* Analyzed churn distribution

\* Studied feature relationships

\* Examined class imbalance



Dataset distribution:



\* Non-Churn Customers: \~73.5%

\* Churn Customers: \~26.5%



\### 4. Feature Engineering



Created additional features:



\* Average Monthly Charges

\* Charges per Service



These features were designed to capture customer spending behavior more effectively.



\### 5. Feature Selection \& Scaling



\* Correlation analysis

\* Train-test split

\* StandardScaler for feature normalization



\---



\## Models Trained



The following classification algorithms were trained and compared:



\* Logistic Regression

\* Decision Tree

\* Random Forest

\* K-Nearest Neighbors (KNN)

\* Support Vector Machine (SVM)

\* Naive Bayes



\---



\## Evaluation Metrics



Models were evaluated using:



\* Accuracy Score

\* F1 Score

\* Confusion Matrix

\* ROC Curve



Since the dataset is imbalanced, F1 Score was considered an important evaluation metric alongside accuracy.



\---



\## Model Performance



| Model               | Accuracy | F1 Score |

| ------------------- | -------- | -------- |

| Logistic Regression | 0.81     | 0.59     |

| Decision Tree       | 0.78     | 0.57     |

| Random Forest       | 0.78     | 0.54     |

| KNN                 | 0.77     | 0.55     |

| SVM                 | 0.80     | 0.56     |

| Naive Bayes         | 0.66     | 0.58     |



\### Best Model



\*\*Logistic Regression\*\* achieved the best overall performance:



\* Accuracy: 81%

\* F1 Score: 0.59



\---



\## Hyperparameter Tuning



GridSearchCV was used to optimize Logistic Regression parameters.



\### Best Parameters



\* C = 1

\* max\_iter = 100



\---



\## Cross Validation



5-Fold Cross Validation was performed to evaluate model stability.



Results:



\* Mean F1 Score: 0.60

\* Train-Test F1 Difference: 0.03



The small train-test gap indicates that the model generalizes reasonably well and does not show significant overfitting.



\---



\## Sample Prediction



The project includes a churn prediction module that accepts customer information and predicts:



\* Whether the customer is likely to churn

\* Probability of churn



\---



\## Technologies Used



\* Python

\* Pandas

\* NumPy

\* Matplotlib

\* Seaborn

\* Scikit-learn



\---



\## Key Learnings



This project provided hands-on experience with:



\* Data Cleaning

\* Feature Engineering

\* Classification Models

\* Model Evaluation

\* Hyperparameter Tuning

\* Cross Validation

\* Customer Analytics



\---



\## Future Improvements



Potential improvements include:



\* Handling class imbalance using SMOTE

\* Using class-weighted models

\* Threshold optimization

\* XGBoost and LightGBM implementation

\* Model deployment using Streamlit or FastAPI



