# 💧 Water Quality & Potability Prediction

## Objective
Predict whether water is safe for drinking using 9 chemical/physical parameters.

##  Dataset
- 3,276 water samples | 9 features | Binary target (Potable / Not Potable)
- Features: pH, Hardness, Solids, Chloramines, Sulfate, Conductivity, Organic Carbon, Trihalomethanes, Turbidity

## Methodology
1. EDA — distributions, box plots, correlation heatmap
2. Preprocessing — median imputation, RobustScaler, SMOTE for class imbalance
3. Feature Engineering — 5 WHO threshold flags + composite safety score (9 → 15 features)
4. Models — Logistic Regression, Decision Tree, Random Forest, XGBoost
5. Evaluation — Accuracy, Precision, Recall, F1, ROC-AUC

##  Best Model
Random Forest / XGBoost (compare results in notebook)

## 🛠️ Libraries
`pandas`, `numpy`, `scikit-learn`, `xgboost`, `imbalanced-learn`, `matplotlib`, `seaborn`
