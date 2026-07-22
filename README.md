IBM HR Employee Analytics

Project Overview

This project applies multiple machine learning techniques to the IBM HR Employee Attrition dataset to explore whether education level has a significant relationship with performance rating and other workplace factors. I evaluated the null hypothesis that there is no significant relationship or difference among the groups, using both statistical testing and predictive modeling. The workflow includes data preprocessing, exploratory analysis, visualization, hypothesis testing, and two supervised learning models: Multiple Linear Regression and Logistic Regression (Shmueli, Galit, et al. 2020).

My written report explains that the goal was to determine whether education meaningfully influences performance or workplace outcomes, noting that some employers hire based on education while others rely more heavily on performance ratings after onboarding.

Dataset Used

WA_Fn-UseC_-HR-Employee-Attrition.csv

•	35 variables, 1470 observations

•	Includes demographic, job satisfaction, compensation, performance, and employment history fields

•	Target variable: Education (converted to categorical levels: Below College, College, Bachelor, Master, Doctor)

•	Predictors selected: Performance Rating, Gender, Age, Total Working Years, Work-Life Balance, Years at Company

Methods & Models Used

1. Data Preprocessing

•	Converted Education to categorical

•	Removed missing values (none present)

•	Encoded categorical variables using LabelEncoder

•	Normalized numerical features

•	Generated descriptive statistics and correlation matrices

•	Visualized relationships using scatterplots, parallel coordinates, and heatmaps

    o	Scatterplot showed no visible correlation between Education and Performance Rating

    o	Heatmap revealed stronger correlations among workplace tenure variables (Years With Current Manager, Years in Current Role, Work-Life Balance)

2. Hypothesis Testing

A two sample t test compared Gender and Performance Rating.

•	P value: 3.15e 154, greater than 0.05

•	Result: Failed to reject the null hypothesis — no significant difference between groups

3. Multiple Linear Regression

•	Outcome: Education

•	RMSE ≈ 0.99, MAE ≈ 0.80

•	Coefficients showed mixed direct and inverse relationships

•	OLS summary:

    o	R² = 0.045 (very low explanatory power)
    o	Adj. R² = 0.039
    o	Age showed a statistically significant positive relationship with Education (p < 0.001)

4. Logistic Regression

•	Education recoded into five ordered categories

•	Accuracy:

    o	Training: 42.4%
    o	Validation: 37.76%

•	Precision: 25.6%, Recall: 37.75%, F1: 0.29

•	Confusion matrices showed frequent misclassification across education levels

Skills Demonstrated

•	Data cleaning & preprocessing

•	Exploratory data analysis (EDA)

•	Statistical hypothesis testing

•	Feature engineering

•	Multiple Linear Regression modeling

•	Logistic Regression modeling

•	Model evaluation (RMSE, MAE, confusion matrix, precision, recall, F1)

•	Interpretation of coefficients, skew, kurtosis, and residuals

•	Visualization using Seaborn & Matplotlib

•	Use of statsmodels, scikit learn, and DMBA metrics (AIC, classificationSummary)

Key Findings

•	No statistical evidence supports a significant relationship between education level and performance rating.

•	Linear Regression showed minimal predictive power (R² ≈ 0.045).

•	Logistic Regression struggled to classify education levels accurately.

•	In conclusion while real world intuition suggests education may influence performance, this dataset does not provide strong evidence of such a relationship.







 









References

Shmueli, Galit, et al. (2020). Data Mining for Business Analytics: Concepts, Techniques and Applications in Python. John Wiley & Sons, Inc. 
