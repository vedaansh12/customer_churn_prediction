# ⚡ ChurnPredictor Pro

A production‑ready **Customer Churn Prediction** web application built with **Streamlit**,  
**Random Forest** & **XGBoost**, complete with user authentication, interactive model training,  
and real‑time churn predictions.

---

## 🚀 Features

- 🔐 **User Authentication** – Login / Sign Up system (credentials hashed & stored locally).
- 📂 **Data Upload** – Replace the default Telco dataset with your own CSV.
- 📊 **Exploratory Data Analysis** – View data samples, statistics, and EDA plots.
- ⚙️ **One‑Click Pipeline** – Cleaning → Feature Engineering → Preprocessing → Train/Test Split.
- 🤖 **Model Training** – Train Random Forest and XGBoost with optional hyperparameter tuning (GridSearchCV).
- 📈 **Model Comparison** – Interactive ROC curves, confusion matrices, and downloadable PDF reports.
- 🔮 **Churn Predictions** – Predict single customers via form or batch‑upload a CSV; includes SHAP explanations.
- 🌙 **Dark‑Mode UI** – Sleek, responsive interface with hamburger navigation and user‑menu for sign‑out.

---

## 📁 Project Structure

Customer-Churn-Prediction/
├── app.py # Main Streamlit application
├── requirements.txt # Python dependencies
├── README.md # Project documentation
├── .gitignore # Ignored files (venv, generated CSVs, auth config)
├── data/
│ └── telco_data.csv # Raw dataset (not tracked after generation)
├── src/
│ ├── data_exploration.py
│ ├── data_cleaning.py
│ ├── feature_engineering.py
│ ├── data_preprocessing.py
│ ├── random_forest.py
│ ├── train_xgboost.py
│ ├── model_comparison.py
│ └── hyperparameter_tuning.py
└── auth_config.yaml # Local only (ignored by Git)

text

---

## 🛠️ Installation & Running

1. **Clone the repository**
   ```bash
   git clone https://github.com/vedaansh12/customer_churn_prediction.git
   cd customer_churn_prediction
Create & activate a virtual environment (recommended)

bash
python -m venv venv
venv\Scripts\activate    # Windows
source venv/bin/activate # macOS/Linux
Install dependencies

bash
pip install -r requirements.txt
Place the dataset

Download WA_Fn-UseC_-Telco-Customer-Churn.csv from Kaggle.

Rename it to telco_data.csv and place it in the data/ folder.

Launch the app

bash
streamlit run app.py
Login

Default credentials: admin / admin

New users can sign up via the Sign Up tab.

Use the pipeline

Open the hamburger menu → Run Pipeline → Start Pipeline

Then Train Models → Predict Churn.

📊 Models & Performance
Model	Accuracy	ROC AUC
Random Forest	0.7939	0.8319
XGBoost	0.7967	0.8354
Hyperparameter tuning can further improve these metrics.

👤 Author
Vedaansh Vishwakarma
LinkedIn
