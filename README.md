

# 🩺 Diabetes Prediction Project

## 📊 1. Data Preprocessing

We started with the raw Pima Indians Diabetes dataset and applied the following steps:

1. **Handling Missing / Invalid Values**

   * Replaced zeros in medical columns (`Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`) with the **median** of each column.
   * This prevents the model from learning from unrealistic values.



2. **Feature Scaling**

   * Standardized numerical features with **StandardScaler** to make all variables on the same scale (important for SVM & Logistic Regression).

4. **Train-Test Split**

   * Split data into **80% training** and **20% testing** using `train_test_split(random_state=42)`.

---

## 🤖 2. Models Trained

We trained and compared the following models:

* **SVM (Support Vector Machine)** with GridSearchCV for hyperparameter tuning.
* **Logistic Regression** with default + tuned parameters.
* **Random Forest Classifier** with 100 trees.

---

## 📈 3. Evaluation Metrics

For each model, we calculated:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC
* Confusion Matrix

---

## 🏆 4. Results

| Model                   | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| ----------------------- | -------- | --------- | ------ | -------- | ------- |
| **Logistic Regression** | \~76%    | \~74%     | \~70%  | \~72%    | \~79%   |
| **SVM (Linear Kernel)** | \~72%    | \~71%     | \~65%  | \~68%    | \~76%   |
| **Random Forest**       | \~78%    | \~77%     | \~75%  | \~76%    | \~82%   |

*(Values are approximate from testing runs)*

---

## 🥇 5. Best Model

The **Random Forest Classifier** performed best overall with:

* **Highest Accuracy (\~78%)**.
* **Balanced Precision & Recall** (important in medical diagnosis to reduce false negatives).
* **Highest ROC-AUC (\~82%)**, meaning it has the best overall discrimination power between diabetic vs non-diabetic cases.
* Robust to outliers and feature scaling, unlike SVM/LogReg.

---

## ✅ 6. Conclusion

* **Random Forest** is the best choice for this dataset due to its higher accuracy, recall, and robustness.
* **Future Improvements**:

  * Feature Engineering (BMI/Age ratio, Age groups, Polynomial features).
  * More advanced models (XGBoost, LightGBM).
  * Cross-validation with more folds for stability.

---
