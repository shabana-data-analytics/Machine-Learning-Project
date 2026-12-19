Bank Marketing – Machine Learning Project

Project Overview

A Machine Learning classification project to predict whether a customer will subscribe to a bank term deposit based on bank marketing campaign data.

Dataset

* 41,188 customer records
* 21 attributes
* Target variable: Subscribed (Yes/No)

Technologies & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* SMOTE
* Jupyter Notebook

Data Preprocessing

* Checked missing values
* Removed 12 duplicate records
* Encoded categorical features using LabelEncoder
* Split data into 80% training and 20% testing
* Applied SMOTE to handle class imbalance
* Used StandardScaler for selected models

Machine Learning Algorithms

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. K-Nearest Neighbors (KNN)
5. Support Vector Machine (SVM)

Model Evaluation

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score

Best Model

Random Forest Classifier achieved the best performance.

* Accuracy: 90.66%
* Precision: 59.49%
* Recall: 65.19%
* F1-Score: 62.21%

Conclusion

The project compares five classification algorithms to predict customer subscription behavior. Random Forest achieved the best overall performance among the evaluated models.

Future Scope

* Hyperparameter Tuning
* Advanced Imbalance Handling
* Model Deployment
* Feature Engineering
