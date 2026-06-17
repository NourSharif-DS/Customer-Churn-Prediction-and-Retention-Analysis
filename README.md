Customer Churn Prediction

Overview

This project focuses on predicting customer churn using Machine Learning techniques. The objective is to identify customers who are likely to leave a business, enabling organizations to take proactive retention measures.

The project includes data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and visualization of key business insights.



Dataset

The dataset contains customer demographic information, engagement metrics, transaction behavior, membership details, and customer feedback.

Key Features

 Age
 Gender
 Region Category
 Membership Category
 Average Time Spent
 Average Transaction Value
 Points in Wallet
 Login Frequency
 Referral Information
 Customer Feedback
 Complaint Status

Target Variable

 Churn Risk Score (Customer likely to churn or not)



Project Workflow

1. Data Preprocessing

 Removed missing values
 Converted date columns into useful features
 Handled categorical variables using One-Hot Encoding
 Converted numerical features into machine-learning-ready format
 Standardized numerical variables

2. Exploratory Data Analysis (EDA)

Performed:

 Distribution analysis
 Correlation analysis
 Membership category analysis
 Churn risk distribution
 Average transaction value analysis
 Customer behavior visualization

3. Feature Engineering

 Extracted joining month and day of week
 Processed login frequency values
 Encoded categorical variables
 Selected numerical features for model training

4. Machine Learning Models

Implemented and compared:

Logistic Regression

 Baseline classification model
 Fast and interpretable

Random Forest Classifier

 Ensemble learning method
 Captures complex feature relationships
 Provides feature importance analysis



Model Evaluation

Evaluation metrics used:

 Accuracy
 Precision
 Recall
 F1 Score
 Confusion Matrix

Results

 Logistic Regression Accuracy: ~85%
 Random Forest Accuracy: ~88%

The Random Forest model achieved the best overall performance and was selected as the final model.



Visualizations

The project includes:

 Correlation Heatmap
 Feature Importance Plot
 Churn Risk Distribution
 Membership Category Analysis
 Transaction Value Boxplots
 Confusion Matrices



Technologies Used

 Python
 Pandas
 NumPy
 Matplotlib
 Seaborn
 Scikit-Learn
 Jupyter Notebook



Business Impact

This model helps businesses:

 Identify high-risk customers
 Improve customer retention strategies
 Reduce churn-related revenue loss
 Support data-driven decision making



Future Improvements

 Hyperparameter tuning
 Cross-validation
 XGBoost implementation
 Deployment using Streamlit or Flask
 Real-time churn prediction dashboard
