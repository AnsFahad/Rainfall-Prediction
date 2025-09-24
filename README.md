
# Rainfall Prediction - Kaggle Playground Series S5E3

This project builds a binary classifier to predict the occurrence of rainfall using the dataset from Kaggle’s Playground Series S5E3. The dataset is slightly imbalanced and includes a mix of environmental and sensor-based features.

---

## 📊 Dataset

- **Source:** [Kaggle - Playground Series S5E3](https://www.kaggle.com/competitions/playground-series-s5e3)
- **Target variable:** `rainfall` (binary: 0 = no rainfall, 1 = rainfall)
- **Challenge:** Class imbalance and multi-feature relationships

---

## 🚀 Project Highlights

- Performed initial EDA and class distribution checks
- Addressed class imbalance using **Random Undersampling**
- Built a classification model using **XGBoostClassifier**
- Evaluated model performance using accuracy and full classification report

---

## 🧠 Model Overview

- **Model:** XGBoost Classifier  
- **Learning Rate:** 0.01  
- **Training/Test Split:** 70/30  
- **Resampling:** RandomUnderSampler from `imblearn`

---

## 🔍 Results

📌 Binary classification metrics (Rainfall = Class 1):

Precision: 0.85  
Recall: 0.59  
F1-score: 0.70  
Accuracy: ~80%

- **Focus:** Recall for rainfall detection
- **Next steps:** Try SMOTE, ensemble stacking, or feature importance analysis

---

## 🛠️ Tech Stack

- **Language:** Python  
- **Libraries:**  
  - Pandas, NumPy, Matplotlib  
  - Scikit-learn, Imbalanced-learn  
  - XGBoost

---

## 📁 Files

- `rainfall_prediction.ipynb` — Full training, EDA, modeling code  
- `README.md` — This file  

---

## 📌 Author

**Abu Fahad Ansari**  
📫 [abufahad.sts@gmail.com](mailto:abufahad.sts@gmail.com)  
🔗 [LinkedIn](https://www.linkedin.com/in/abu-fahad-ansari-2a3a91278)

---

## 🧾 License

This project is licensed under the MIT License.
