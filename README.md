# Bank Marketing Campaign – Classifier Comparison

## Project Overview

This project analyzes the effectiveness of different machine learning classifiers in predicting whether a client will subscribe to a bank term deposit based on telemarketing campaign data.

The dataset comes from the **UCI Machine Learning Repository** and contains customer demographic, financial, and campaign-related information.

---

## Business Problem

Banks conduct large-scale telemarketing campaigns, but contacting every customer is costly and inefficient.

 **Goal:**  
Build a predictive model to identify customers who are most likely to subscribe to a term deposit.

 **Business Impact:**  
- Reduce unnecessary calls  
- Improve conversion rate  
- Optimize marketing resources  

---

## Dataset

- Source: UCI Bank Marketing Dataset  
- Target variable: `y` (yes/no subscription)  
- Features include:
  - Demographics (age, job, marital status)
  - Financial info (balance, loans)
  - Campaign details (contact type, duration, previous outcomes)

---

## Exploratory Data Analysis (EDA)

Key observations:

- The dataset is **highly imbalanced** (far fewer “yes” than “no”)
- Call duration is strongly correlated with subscription outcome
- Certain job types and contact methods show higher conversion rates

---

## ️ Modeling Approach

We trained and compared four classifiers:

- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Decision Tree  
- Support Vector Machine (SVM)  

### Techniques Used:
- Train/test split
- Feature preprocessing (encoding + scaling)
- Cross-validation
- GridSearchCV for hyperparameter tuning

---

## Evaluation Metrics

Due to class imbalance, we focused on:

- **ROC-AUC** → overall model discrimination ability  
- **Recall** → ability to capture potential subscribers  
- **Precision** → efficiency of targeting  
- **F1 Score** → balance between precision and recall  

---

## Model Performance

| Model                | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---------------------|---------|----------|--------|----------|---------|
| Logistic Regression | 0.826   | 0.349    | 0.610  | 0.444    | **0.782** |
| SVM                 | 0.830   | 0.353    | 0.598  | 0.444    | 0.770 |
| Decision Tree       | 0.839   | 0.368    | 0.581  | **0.450** | 0.769 |
| KNN                 | **0.894** | **0.583** | 0.221  | 0.321    | 0.764 |

---

## Key Findings

### 1. Accuracy is misleading
- KNN achieved the highest accuracy (0.89)
- But very low recall (0.22) → misses most potential customers

 Accuracy alone is not suitable due to **class imbalance**

---

### 2. Logistic Regression performs best overall
- Highest ROC-AUC (0.78)
- Highest recall (0.61)

 Best model for identifying potential subscribers

---

### 3. Decision Tree offers balanced performance
- Highest F1 score (0.45)
- Good trade-off between precision and recall

---

### 4. KNN is not suitable
- Misses ~78% of actual subscribers  
- Poor for marketing use-case

---

## Business Insights

- It is more important to **capture potential customers (high recall)** than to minimize false positives  
- Missing a customer is more costly than making an extra call  
- Models should prioritize **recall over accuracy**

---

## Recommendations

### 1. Use Logistic Regression
- Best overall performance
- Interpretable and easy to deploy

---

### 2. Target High-Probability Customers
- Rank customers by predicted probability
- Focus marketing efforts on top segments

---

### 3. Accept Lower Precision
- Some unnecessary calls are acceptable
- Better than missing potential conversions

---

## Next Steps

- Handle class imbalance:
  - SMOTE or oversampling
  - class_weight adjustments
- Optimize decision threshold (not just 0.5)
- Explore advanced models:
  - Random Forest
  - Gradient Boosting (XGBoost)
- Perform feature importance analysis

---

## ️ How to Run

1. Place dataset (`bank-additional-full.csv`) in the project directory  
2. Open the notebook:
   ```
   comparing_classifiers.ipynb
   ```
3. Run all cells

---

## Project Structure

```
├── data/
│   └── bank-additional-full.csv
├── comparing_classifiers.ipynb
├── README.md
```

---

## Final Summary

> Logistic Regression is the most effective model for this problem, achieving the best balance of recall and ROC-AUC, making it the most suitable choice for maximizing customer acquisition in a bank marketing campaign.
