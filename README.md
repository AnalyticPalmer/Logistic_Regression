# Logistic Regression – Airline Customer Satisfaction Prediction

## Project Overview

This project builds a **Logistic Regression classification model** to predict airline passenger satisfaction based on survey data. The goal is to identify key factors that influence customer satisfaction and provide actionable business insights to improve airline services and retention.

The model classifies passengers into:

- Satisfied (1)  
- Dissatisfied (0)

---

## Dataset

The dataset contains airline passenger information including:

- Travel type (Business / Personal)  
- Class (Economy, Business, Eco Plus)  
- Service ratings (WiFi, Seat comfort, Food, Entertainment, etc.)  
- Customer demographics and experience factors  

**Target variable:**
- `satisfaction`

---

## Project Workflow

### 1. Data Loading & Inspection
- Loaded dataset using `pandas`
- Checked structure and target distribution

### 2. Data Preprocessing
- Handled missing values using median imputation
- Encoded categorical variables using one-hot encoding
- Converted target variable into binary format

### 3. Feature Engineering
- Transformed categorical features for model compatibility
- Separated predictors (X) and target (y)

### 4. Train-Test Split
- 80% training data  
- 20% testing data  
- Stratified split to maintain class balance  

### 5. Model Building
- Applied Logistic Regression using Scikit-learn
- Trained model on processed dataset

### 6. Model Evaluation
- Confusion Matrix  
- Accuracy Score  
- Precision Score  
- Recall Score  

### 7. Feature Interpretation
- Analyzed coefficients to identify key drivers of satisfaction  

---

## Model Performance

- **Accuracy:** ~83%  
- **Precision:** ~85%  
- **Recall:** ~85%  

---

## Confusion Matrix

- **True Positives:** Correctly predicted satisfied passengers  
- **True Negatives:** Correctly predicted dissatisfied passengers  
- **False Positives:** Incorrectly predicted satisfaction  
- **False Negatives:** Missed satisfied passengers  

Overall, the model shows balanced and reliable performance.

---

## Key Insights

### Factors Increasing Satisfaction
- Inflight Entertainment  
- Seat Comfort  
- On-board Service  
- Check-in Service  
- Online Booking Experience  

### Factors Reducing Satisfaction
- Economy Class Travel  
- Disloyal Customers  
- Personal Travel Purpose  
- Poor WiFi Service  

---

## Business Recommendations

- Improve inflight entertainment systems  
- Enhance economy class comfort and service  
- Strengthen customer loyalty programs  
- Optimize online booking and support systems  
- Train staff for consistent service delivery  

---

## Limitations

- Logistic Regression assumes linear relationships between features and target  
- External factors not captured in dataset  
- Results show correlation, not causation  

---

## Future Improvements

- Implement advanced models (Random Forest, XGBoost)  
- Perform hyperparameter tuning  
- Deploy model using Flask or Streamlit  
- Apply feature scaling and selection techniques  

---

## Tech Stack

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Jupyter Notebook  

---

## Author

**Palmer Ogiriki**