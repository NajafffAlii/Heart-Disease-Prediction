Clinical Heart Disease Prediction (Binary Classification)
Objective
The primary goal of this project is to develop a machine learning model capable of predicting whether a patient is at risk for heart disease based on clinical health metrics. This is a binary classification task where we categorize individuals into "Healthy" (0) or "Heart Disease Present" (1).

Dataset
This project utilizes the UCI Heart Disease Dataset, which includes 303 patient records and 14 clinical features.

Medical Features: Age, Sex, Chest Pain Type (cp), Resting Blood Pressure (trestbps), Serum Cholesterol (chol), Maximum Heart Rate (thalach), and more.

Data Integrity: The project features a robust loading pipeline that automatically detects and handles missing values (marked as ? in original UCI data) and standardizes the target variable to a binary format.

Technologies Used
Python: Core programming language.

Pandas & NumPy: For data cleaning, feature engineering, and matrix operations.

Scikit-learn: For data scaling (StandardScaler), model training (LogisticRegression), and evaluation metrics.

Matplotlib & Seaborn: For Exploratory Data Analysis (EDA) and performance visualization.

Models & Methodology
Preprocessing: * Imputation: Filling missing values with column medians.

Scaling: Applying StandardScaler to ensure features like blood pressure and heart rate are on the same scale, preventing model bias.

Algorithm: Logistic Regression was chosen for its high interpretability and efficiency in medical diagnostic applications.

Splitting: The data is split into an 80% Training Set and a 20% Testing Set to validate performance on unseen data.

Key Results and Findings
Accuracy: The model typically achieves an accuracy between 85% and 89%.

ROC-AUC Score: The model shows high discriminative power (Area Under the Curve > 0.90), meaning it effectively distinguishes between healthy and diseased patients.

Feature Importance: Analysis of model coefficients reveals that Chest Pain Type (cp) and Maximum Heart Rate (thalach) are among the strongest positive predictors, while certain ECG results act as strong negative predictors.

Confusion Matrix: The model is optimized to maintain a low "False Negative" rate, which is essential in medical screenings to ensure patients aren't incorrectly cleared of risk.

Installation
Ensure you have Python 3.x installed.

Install the required libraries:

Bash
pip install pandas numpy scikit-learn seaborn matplotlib
Open the Jupyter Notebook (.ipynb) in VS Code and run the cells sequentially.

Project by: Najaf Ali

Undergraduate AI Student | University of Sargodha
