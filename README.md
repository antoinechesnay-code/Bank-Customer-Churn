
# Bank Customer Churn Prediction Model

## Overview

This project develops machine learning models to predict customer churn in the banking industry. Using customer demographic data, account information, and service interactions, the system identifies customers at risk of leaving the bank, enabling proactive retention strategies and improved customer relationship management.

## Project Description

This comprehensive data science project tackles the critical business challenge of customer churn in banking through advanced machine learning techniques. The analysis encompasses the complete data science pipeline from exploratory data analysis to model deployment, with a focus on identifying patterns and predictive features that indicate customer departure likelihood.

### Methodology

The project implements a systematic approach to customer churn prediction:

1. **Data Preprocessing and Cleaning**
   - Handled missing values through appropriate imputation strategies
   - Removed irrelevant features (RowNumber, CustomerId, Surname) 
   - Eliminated highly correlated variables to prevent overfitting
   - Applied one-hot encoding for categorical variables (Geography, Gender, Card Type)

2. **Exploratory Data Analysis**
   - Comprehensive univariate and bivariate analysis of customer characteristics
   - Correlation analysis revealing relationships between features and churn
   - Distribution analysis showing customer demographics and account patterns
   - Class imbalance identification (79.6% retained vs 20.4% churned)

3. **Feature Engineering**
   - Standardization of numerical features using StandardScaler
   - Strategic feature selection based on correlation with target variable
   - Data balancing using SMOTE (Synthetic Minority Oversampling Technique)

4. **Model Development and Optimization**
   - Implementation of four distinct machine learning algorithms
   - Hyperparameter optimization using Grid Search, Random Search, and Bayesian methods
   - Cross-validation for robust performance evaluation

## Dataset Information

- **Total Records**: 10,000 customer entries
- **Features**: 18 attributes including demographics, account details, and service metrics
- **Target Variable**: Binary churn indicator (Exited: 0=Retained, 1=Churned)
- **Class Distribution**: 79.62% retained customers, 20.38% churned customers

### Key Features:
- **Demographics**: Age, Gender, Geography
- **Account Information**: Credit Score, Balance, Tenure, Number of Products
- **Service Metrics**: Activity Status, Credit Card Ownership, Satisfaction Score
- **Financial Data**: Estimated Salary, Points Earned, Card Type

## Key Deliverables

### 1. Comprehensive EDA Insights

**Customer Demographics:**
- France dominates the customer base, followed by Spain and Germany
- Gender distribution is relatively balanced
- Age range spans 18-92 years with concentration in 30-50 age group

**Churn Patterns:**
- Higher churn rates among older customers (50+ years)
- Inactive members show significantly higher churn rates
- Customers with higher account balances more likely to churn
- Geographic variations in churn rates with Germany showing higher churn

### 2. Machine Learning Models Performance

| Model | Accuracy | Precision | Recall | F1 Score | AUC-ROC |
|-------|----------|-----------|---------|-----------|---------|
| **XGBoost** | **85.87%** | **85.26%** | **85.87%** | **85.48%** | **0.864** |
| Random Forest | 84.67% | 84.20% | 84.67% | 84.40% | N/A |
| Decision Tree | 82.73% | 83.48% | 82.73% | 83.06% | N/A |
| Logistic Regression | 71.93% | 80.41% | 71.93% | 74.41% | N/A |

### 3. Feature Importance Analysis

**Top Predictive Features (XGBoost):**
1. **Number of Products** (23.41%) - Primary churn indicator
2. **Active Member Status** (16.45%) - Critical retention factor  
3. **Age** (13.31%) - Strong demographic predictor
4. **Satisfaction Score** (8.69%) - Service quality indicator
5. **Geography** (6.19%) - Location-based patterns

### 4. Business Intelligence Visualizations

- **Correlation Heatmaps**: Revealing feature relationships and multicollinearity
- **Distribution Plots**: Showing customer demographic patterns
- **Churn Analysis Charts**: Comparing retained vs churned customer characteristics
- **Feature Importance Charts**: Highlighting key predictive variables
- **Confusion Matrices**: Visualizing model performance across all algorithms

## Results and Conclusions

### Best Performing Model: XGBoost Classifier

**Performance Metrics:**
- **85.87% Accuracy**: Correctly predicts customer churn 86% of the time
- **0.864 AUC-ROC Score**: Excellent discriminative ability between classes
- **Balanced Performance**: High precision and recall across both customer segments

### Key Business Insights

1. **Product Diversification Impact**: Customers with multiple products show different churn patterns, indicating the importance of cross-selling strategies.

2. **Customer Engagement Critical**: Active membership status is the second most important predictor, emphasizing the need for customer engagement programs.

3. **Age-Based Risk Segmentation**: Older customers require specialized retention approaches due to higher churn propensity.

4. **Geographic Strategy Needs**: Regional differences in churn rates suggest location-specific retention strategies.

5. **Satisfaction-Churn Correlation**: Direct relationship between satisfaction scores and retention rates validates customer experience investments.

### Business Value Delivered

**Predictive Capability:**
- Identify 85.87% of potential churners accurately
- Enable proactive intervention before customer departure
- Reduce customer acquisition costs through improved retention

**Strategic Insights:**
- Data-driven customer segmentation for targeted marketing
- Feature importance guides resource allocation for retention efforts
- Geographic and demographic insights inform regional strategies

**Operational Benefits:**
- Automated risk scoring for customer accounts
- Early warning system for customer relationship managers
- Performance benchmarking across different model approaches

### Technical Achievements

1. **Robust Model Pipeline**: Comprehensive preprocessing and validation framework
2. **Class Imbalance Handling**: Effective SMOTE implementation for balanced learning
3. **Hyperparameter Optimization**: Systematic tuning across multiple algorithms
4. **Feature Engineering**: Strategic selection and transformation of predictive variables
5. **Model Comparison**: Thorough evaluation of multiple machine learning approaches

### Recommendations for Implementation

**Immediate Actions:**
- Deploy XGBoost model for real-time churn risk assessment
- Implement customer engagement programs targeting inactive members
- Develop age-specific retention strategies for senior customers

**Strategic Initiatives:**
- Product bundling strategies to increase customer stickiness
- Geographic-specific service improvements in high-churn regions
- Satisfaction tracking and improvement programs

**Future Enhancements:**
- Real-time model updates with streaming data
- Integration with CRM systems for automated alerts
- A/B testing framework for retention strategy optimization

The Bank Customer Churn Prediction Model provides a robust foundation for data-driven customer retention strategies, offering both immediate predictive capabilities and strategic business insights for long-term customer relationship management improvement.
