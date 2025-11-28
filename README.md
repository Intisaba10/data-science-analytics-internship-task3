# Task 3: Customer Churn Prediction

## Objective
Identify customers likely to leave (churn) using machine learning and analyze key factors influencing churn.

## Dataset
- **Dataset:** Telco Customer Churn (or Bank Churn Modelling dataset)
- **Features:** Customer demographics, account info, services subscribed
- **Target:** Churn (`Yes` = 1, `No` = 0)

## Steps Performed
1. **Data Cleaning**:
   - Converted `TotalCharges` to numeric.
   - Removed missing values and irrelevant columns (`customerID`).
2. **Encoding Categorical Data**:
   - Binary columns (`Yes`/`No`) mapped to 1/0.
   - Service columns normalized (`No phone/internet service` → 0/1).
   - Remaining categorical variables one-hot encoded.
3. **Train/Test Split**:
   - 80/20 split, ensured alignment of categorical columns.
4. **Model Training**:
   - Random Forest Classifier (200 trees)
5. **Evaluation**:
   - Accuracy (~78%), confusion matrix, classification report, ROC-AUC score.
6. **Feature Importance Analysis**:
   - Identified top drivers of churn: `Contract_Month-to-month`, `Tenure`, `PaperlessBilling`, `TechSupport`, `OnlineSecurity`.
   - Insights used for business decisions (retention strategies).

## Key Insights
- Short-term contracts and paperless billing increase churn risk.
- Customer tenure reduces likelihood of churn.
- Service features like tech support significantly influence customer retention.

## Libraries Used
- pandas
- numpy
- matplotlib
- scikit-learn
