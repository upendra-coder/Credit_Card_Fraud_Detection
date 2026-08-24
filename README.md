#  Credit Card Fraud Detection

##  Problem Statement
Credit card fraud detection is a highly imbalanced classification problem where fraudulent transactions are extremely rare compared to normal ones. Traditional accuracy metrics become misleading, making it essential to focus on precision, recall, and F1-score.

---

##  Challenges
- Severe class imbalance (~0.17% fraud cases)
- High cost of false negatives (missed fraud)
- High cost of false positives (customer inconvenience)

---

##  Approach

### 1. Data Preprocessing & EDA
- Checked for missing values and duplicates  
- Analyzed distribution of transaction amounts  
- Observed heavy skewness due to outliers  

---

### 2. Handling Imbalanced Data
- **NearMiss (Under-sampling)** → Improved recall but caused excessive false positives  
- **SMOTE (Over-sampling)** → Generated synthetic fraud samples and improved balance  

---

### 3. Model Building

####  Logistic Regression (Baseline)
- Poor performance on imbalanced data  
- Low recall → missed fraud cases  

---

####  Random Forest
- Captured non-linear relationships  
- Provided balanced precision and recall  
- Reduced false positives significantly  

---

####  XGBoost
- Learned sequentially from errors  
- Achieved high recall  
- Initially produced more false positives  
- Improved after hyperparameter tuning  

---

### 4. Evaluation Metrics
- Precision  
- Recall  
- F1-score  
- ROC-AUC  

---
## 📊 Model Comparison

| Model                | Precision | Recall | F1-score | ROC-AUC |
|---------------------|----------|--------|----------|---------|
| Baseline (LR)       | 0.91     | 0.70   | 0.79     | ~0.985  |
| NearMiss + LR       | 0.02     | 0.97   | 0.04     | -       |
| SMOTE + LR          | 0.16     | 0.93   | 0.27     | ~0.985  |
| SMOTE + RF          | 0.86     | 0.86   | 0.86     | ~0.98   |
| SMOTE + XGB (tuned) | 0.71     | 0.91   | 0.79     | ~0.98   |

---

##  Final Model Selection

Random Forest + SMOTE was selected as the final model.

###  Why Random Forest?
- Balanced precision and recall  
- Very low false positives  
- Strong real-world applicability  

###  Trade-off:
- XGBoost achieved higher recall  
- But produced more false positives  

---

##  Key Learnings
- Accuracy is misleading for imbalanced datasets  
- Precision-recall trade-off is critical  
- SMOTE is more effective than under-sampling  
- Model choice matters as much as data balancing  
- Business context is essential for model selection  

---

##  Future Improvements
- Further optimization of the model using Deep Learning (Neural Networks) to enhance prediction performance and capture more complex patterns in the data. 

---

##  Tech Stack
- Python  
- Scikit-learn  
- XGBoost  
- Pandas, NumPy  
- Matplotlib, Seaborn  

---

##  Conclusion
This project demonstrates a complete machine learning pipeline for fraud detection, highlighting the importance of handling class imbalance and making model decisions based on real-world trade-offs rather than just metrics.