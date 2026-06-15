# Employee Attrition Prediction using Machine Learning

## 📌 Project Overview

Employee attrition is a major challenge for organizations as it impacts productivity, increases hiring costs, and affects business performance.

This project analyzes employee data, identifies key factors influencing attrition, and builds a Machine Learning model to predict whether an employee is likely to leave the company.

---

## 🎯 Business Problem

Organizations lose valuable talent due to employee attrition.

The goal of this project is to:

- Analyze employee behavior and satisfaction
- Identify major reasons behind attrition
- Build a predictive model for early attrition detection
- Help HR teams improve employee retention strategies

---

# 📊 Exploratory Data Analysis (EDA)

## 1. Employee Attrition Distribution

![Attrition Distribution](images/attrition_distribution.png)

### Business Insight
- Most employees stay with the company, while a smaller percentage leave.
- Reducing attrition can significantly improve workforce stability and reduce hiring costs.

---

## 2. Department-wise Attrition Analysis

![Department Attrition](images/department_attrition.png)

### Business Insight
- Attrition is not evenly distributed across departments.
- Departments with higher turnover should be prioritized for retention programs.

---

## 3. Job Role-wise Attrition Analysis

![Job Role Attrition](images/jobrole_attrition.png)

### Business Insight
- Certain job roles experience higher attrition than others.
- Targeted retention strategies should focus on critical roles with high turnover.

---

## 4. Monthly Income Distribution

![Income Distribution](images/monthly_income_distribution.png)

### Business Insight
- Most employees fall within lower to mid-income ranges.
- Competitive compensation can improve employee retention.

---

## 5. Monthly Income vs Attrition

![Income vs Attrition](images/monthly_income_attrition.png)

### Business Insight
- Employees who left the company generally earned lower salaries.
- Compensation may influence employee retention decisions.

---

## 6. Overtime vs Attrition

![Overtime Attrition](images/overtime_attrition.png)

### Business Insight
- Employees working overtime show a higher tendency to leave.
- Excessive workload may contribute to employee burnout and turnover.

---

## 7. Marital Status vs Attrition

![Marital Status Attrition](images/maritalstatus_vs_attrition.png)

### Business Insight
- Attrition behavior varies across different marital status groups.
- Employee engagement strategies should consider workforce demographics.

---

## 8. Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

### Business Insight
- Multiple employee attributes influence attrition behavior.
- These factors can be leveraged for predictive workforce analytics.

---

# 🤖 Machine Learning Model

## Model Used

✅ Random Forest Classifier

---

## ML Workflow

```text
Data Cleaning
      ↓
Feature Encoding
      ↓
Train-Test Split
      ↓
Random Forest
      ↓
Cross Validation
      ↓
RandomizedSearchCV
      ↓
GridSearchCV
      ↓
Pipeline
```

---

# 📈 Model Evaluation

## Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

## Feature Importance

![Feature Importance](images/feature_importance.png)

---

## 📊 Model Comparison

| Model              | Accuracy | Recall | F1 Score |
| ------------------ | -------- | ------ | -------- |
| Baseline RF        | 83%      | 13%    | 20%      |
| RandomizedSearchCV | 83%      | 9%     | 14%      |
| GridSearchCV       | 83%      | 11%    | 17%      |
| Pipeline RF        | 84%      | 15%    | 23%      |


## Conclusion
- Pipeline Random Forest achieved the best overall performance.
- Recall improved from 13% to 15%.
- F1 Score improved from 20% to 23%.
- Hyperparameter tuning improved model robustness.
- Employee attrition remains an imbalanced classification problem.


---

## Final Pipeline Performance

| Metric | Score |
|----------|--------|
| Accuracy | 84% |
| Precision | 47% |
| Recall | 15% |
| F1-Score | 23% |

---

# ⭐ Top Factors Influencing Attrition

1. Monthly Income
2. Age
3. Total Working Years
4. Daily Rate
5. Overtime
6. Distance From Home
7. Years At Company
8. Hourly Rate
9. Monthly Rate
10. Employee Number

---

# 💼 Business Recommendations

### 1. Reduce Excessive Overtime
High overtime is associated with increased attrition risk.

### 2. Improve Compensation Strategy
Employees with lower income levels show higher attrition tendencies.

### 3. Focus on High-Risk Job Roles
Role-specific retention plans can improve employee satisfaction.

### 4. Strengthen Employee Engagement
Career growth opportunities and recognition programs can improve retention.

### 5. Use Predictive Analytics
Machine learning models can help HR teams identify employees at risk of leaving.

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Random Forest
- Cross Validation
- RandomizedSearchCV
- GridSearchCV
- Pipeline

---

# 🏆 Project Outcome

This project combines Data Analytics and Machine Learning to identify the key drivers of employee attrition and build a predictive model that supports data-driven HR decision-making.

---

# 👨‍💻 Author

**Shubhanshu Boyat**

- GitHub: https://github.com/shubhanshuboyat
- LinkedIn: https://linkedin.com/in/shubhanshu-boyat
