💳 Credit Card Fraud Detection System

📌 Project Overview

Credit card fraud has become a significant concern in the financial sector due to the rapid growth of online and digital transactions. This project focuses on building a machine learning–based classification system to accurately detect fraudulent credit card transactions while minimizing false positives.
The system addresses the challenge of highly imbalanced datasets and compares the performance of multiple machine learning models using industry-standard evaluation metrics.

🎯 Objectives

Detect fraudulent credit card transactions using supervised learning
Handle class imbalance effectively using resampling techniques
Compare the performance of different classification models
Evaluate models using accuracy, precision, recall, and F1-score

🗂 Dataset Information

Dataset Name : Credit Card Fraud Detection Dataset
Source: Kaggle (Provided by ULB – Université Libre de Bruxelles)

Dataset Description

Total Transactions: 284,807
Fraudulent Transactions: 492
Legitimate Transactions: 284,315
Class Imbalance Ratio: 0.17% fraud cases

Features

V1 to V28: PCA-transformed numerical features
Time: Time elapsed between transactions
Amount: Transaction amount
Class: Target variable
0 → Legitimate transaction
1 → Fraudulent transaction

⚙️ Technology Stack

Programming Language: Python

Libraries & Frameworks:
NumPy
Pandas
Scikit-learn
Imbalanced-learn (SMOTE)
Matplotlib / Seaborn (optional for visualization)

🔍 Methodology

1. Data Preprocessing
Loaded dataset using Pandas
Scaled the Amount feature using StandardScaler
Separated features and target variable
Split data into training and testing sets

2. Handling Imbalanced Data
Used SMOTE (Synthetic Minority Oversampling Technique) to generate synthetic fraud samples
Balanced the dataset before model training to improve fraud detection performance

3. Model Implementation
The following machine learning models were implemented and compared:
Logistic Regression
Random Forest Classifier

4. Model Evaluation
Models were evaluated using:
Accuracy
Precision
Recall
F1-Score

These metrics are crucial in fraud detection where false negatives are more costly than false positives.

📊 Results & Performance Comparison

Model	Accuracy	Precision	Recall	F1-Score
Logistic Regression	High	Moderate	High	High
Random Forest	Very High	High	Very High	Very High

📌 Random Forest outperformed Logistic Regression, especially in detecting fraudulent transactions with higher recall and F1-score.

✅ Key Outcomes
Successfully handled a highly imbalanced dataset
Achieved improved fraud detection using SMOTE
Demonstrated the effectiveness of ensemble learning models
Built a real-world applicable fraud detection system
