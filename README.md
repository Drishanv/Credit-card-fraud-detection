# Credit Card Fraud Detection

Build and evaluate machine-learning models to detect fraudulent credit card transactions with a production-ready workflow for data handling, model training, evaluation, and real-time scoring. :contentReference[oaicite:0]{index=0}

---

## 📘 Project Overview
- **Objective:** Develop a model to flag suspicious transactions in (near) real time.  
- **Dataset:** Credit Card Fraud Detection (typical structure includes `Time`, `Amount`, PCA-like features, and `Class` label).  
- **Key Challenges:** Severe class imbalance, data privacy, operational latency. :contentReference[oaicite:1]{index=1}

---

## ⚙️ Setup
```bash
# Create environment
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

---

# Install dependencies
pip install -r requirements.txt

## **libraries**

pandas
numpy
scikit-learn
imbalanced-learn
matplotlib
seaborn
fastapi
uvicorn
joblib

---

## **Data Preprocessing**

- Address imbalance with SMOTE (Synthetic Minority Oversampling Technique).

- Normalize numeric features such as Amount and Time.

- Use train/validation/test splits ensuring stratified sampling

---

📊 ## **Exploratory Data Analysis (EDA)**

Use histograms, boxplots, and correlation heatmaps to visualize feature relationships and outliers.
EDA helps identify fraud patterns and supports feature selection.

---

## **Credit Card Fraud Detection**

🧠 **Feature Selection**

Apply feature importance (e.g., Random Forest importance or SHAP values) to rank influential attributes contributing to fraud detection.
This reduces noise and improves interpretability. 

---

## **Credit Card Fraud Detection**

🤖 **Model Development**

Train models such as:

- Logistic Regression (baseline)

- Random Forest / XGBoost / LightGBM (ensemble models)

- Isolation Forest / Autoencoders (optional anomaly detection)

Evaluate models using:

- Precision, Recall, F1-score

- ROC-AUC and PR-AUC

- Confusion Matrix
