# Mental Health Prediction Using Machine Learning

## 1. Project Overview

Project Title: Mental Health Prediction
Domain: Artificial Intelligence and Machine Learning
Programming Language: Python
Development Platform: Google Colab

[Explain how your project studies the relationship
between student lifestyle, social media usage,
and mental health using machine learning.]

## 2. Problem Statement

[Describe the problem of predicting student mental
health categories based on social media usage,
stress levels, sleeping patterns, physical activity
and other lifestyle factors.]

## 3. Objectives

- Analyse the student mental health dataset.
- Perform data cleaning and preprocessing.
- Perform exploratory data analysis.
- Identify important factors associated with mental health.
- Train machine learning classification models.
- Evaluate and compare model performance.
- Predict student mental health categories.

## 4. Dataset Description

Dataset: Student Social Media And Mental Health Impact.csv

Total Records: 5000
Total Columns: 13
Missing Values: 0
Duplicate Records: 2

### Dataset Features

- Age
- Gender
- Country
- Academic Level
- Most Used Platform
- Purpose of Use
- Average Daily Usage Hours
- Daily Unlocks
- Study Hours
- Physical Activity Hours
- Sleep Hours Per Night
- Stress Level
- Mental Health Score

## 5. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- GitHub

## 6. Data Preprocessing

Preprocessing techniques:

- Checking missing values
- Removing duplicate records
- Checking invalid values
- Creating the target variable
- Encoding categorical variables
- Standardizing numerical features
- Splitting the dataset into training and testing sets

Training Dataset: 80%
Testing Dataset: 20%
Random State: 42

### Target Variable

Mental_Health_Risk

| Mental Health Score | Category |
|---|---|
| Below 5 | High Risk |
| 5 to below 7 | Moderate Risk |
| 7 and above | Low Risk |

These thresholds are defined for academic purposes
and are not clinically validated.

[Explain why Mental_Health_Score was removed
from the input features.]

## 7. Exploratory Data Analysis

Visualizations:

- Mental health score distribution
- Correlation heatmap
- Social media usage vs mental health score
- Sleep duration vs mental health score
- Stress level analysis
- Mental health category distribution

### Key Findings

[Write your observations from the graphs generated
in your notebook.]

## 8. Machine Learning Models

Models considered:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. K-Nearest Neighbors

[Describe the models you actually trained and
explain how each model works.]

## 9. Model Evaluation

Evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 10. Model Accuracy and Results

| Model | Accuracy | F1-Score |
|---|---|---|
| Logistic Regression | [Result] | [Result] |
| Decision Tree | [Result] | [Result] |
| Random Forest | [Result] | [Result] |
| K-Nearest Neighbors | [Result] | [Result] |

Best Performing Model: [Model Name]

Best Model Accuracy: [Actual Accuracy]%

[Explain the performance of your best model.
Remove any models that you did not train.]

## 11. Project Workflow

Dataset Collection
        |
Data Cleaning
        |
Exploratory Data Analysis
        |
Data Preprocessing
        |
Training and Testing Split
        |
Model Training
        |
Model Evaluation
        |
Mental Health Risk Prediction

## 12. How to Run the Project

1. Download or clone the GitHub repository.
2. Open Google Colab.
3. Upload the Jupyter Notebook.
4. Upload the CSV dataset.
5. Install the required libraries if necessary.
6. Run all notebook cells sequentially.
7. View the model evaluation and prediction results.

## 13. Repository Structure

Mental-Health-Prediction/
    Mental_Health_Prediction.ipynb
    Mental_Health_Prediction.py
    Student Social Media And Mental Health Impact.csv
    README.md
    requirements.txt

## 14. Limitations

- The dataset focuses on students.
- The prediction depends on the quality of the dataset.
- The risk categories are not medically validated.
- Correlation does not establish causation.
- The model cannot replace professional mental
  health assessment.

## 15. Future Scope

- Collecting larger and more diverse datasets.
- Experimenting with additional classification models.
- Improving model performance through hyperparameter tuning.
- Developing an educational web-based interface.
- Evaluating model fairness across different groups.

## 16. Conclusion

[Summarize what you learned, which factors were
important, which model performed best and what
limitations you identified.]

## 17. Author

Name: [Your Name]
Registration Number: [Your Registration Number]
Department: [Your Department]
Project: AIML Minor Project
Year: 2026
Submission Date: 15 December 2026