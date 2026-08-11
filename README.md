# 🏥 Hospital Readmission Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/basharfkhan/Hospital_Readmission_Prediciton/blob/main/Hospital_Readmission.ipynb)

---

## 📖 Overview
This project investigates the problem of **predicting hospital patient readmissions** using machine learning techniques. Readmission after discharge places a significant burden on the U.S. healthcare system (estimated at $40B in 2011).  
We use the **UCI Diabetic Readmission Dataset** to explore factors influencing readmissions and build predictive models to support better healthcare outcomes.


---

## 📂 Files
```
├── Hospital_Readmission.ipynb   # Main Jupyter Notebook with analysis and results
├── diabetic_data.csv         # UCI Diabetic Readmission dataset
└── IDS_mapping.csv           # Mapping file for feature descriptions
```

---

## 📊 Workflow
1. **Data Exploration**  
   - Loaded and examined patient data (`diabetic_data.csv`) and feature mappings (`IDS_mapping.csv`).  
   - Generated descriptive statistics and visualizations.

2. **Data Cleaning**  
   - Dropped columns with ≥40% missing values.  
   - Imputed missing data using most frequent values.  
   - Encoded categorical variables.

3. **Modeling**  
   Implemented and compared:  
   - Decision Tree  
   - Random Forest  
   - K-Nearest Neighbors (KNN)  
   - Naive Bayes  
   - XGBoost  

4. **Evaluation**  
   - Metrics: Accuracy, Precision, Recall, F1 Score  
   - Train-test split for validation  
   - Feature importance visualizations  

---

## 📈 Results
- **XGBoost** and **Random Forest** performed best overall.  
- Identified key predictors of patient readmission.  
- Insights can inform hospital practices to reduce costly readmissions.

![Model Evaluation](model-eval.png)

![Feature Importance of XGBoost](feature-importance-xgb.png)

---

## 🚀 Usage
1. Click the **Colab badge** at the top to run the notebook online.  
2. Upload `diabetic_data.csv` and `IDS_mapping.csv` when prompted.  
3. Run all cells to reproduce the workflow and results.  

---

## 👩‍💻 Author
**Bashar Farooq Khan**  
  
