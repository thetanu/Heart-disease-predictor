🫀 Heart Stroke Prediction App
A machine learning web application built with Streamlit that predicts the risk of heart disease based on patient health data.

📌 Overview
This app uses a K-Nearest Neighbors (KNN) classification model trained on heart disease data. Users input their health details through an interactive UI, and the app predicts whether they are at high or low risk of heart disease.

🗂️ Project Structure
├── app.py               # Streamlit web application
├── KNN_heart.pkl        # Trained KNN classification model
├── scaler.pkl           # StandardScaler used for feature normalization
├── columns.pkl          # Expected input columns (post one-hot encoding)
├── EDA_heart_.ipynb     # Exploratory Data Analysis notebook
└── README.md            # Project documentation

🚀 Getting Started
Prerequisites-
bashpip install streamlit pandas scikit-learn joblib
Running the App-
bashstreamlit run app.py

The app will open in your browser at http://localhost:8501.

🧾 Input Features
Age — Patient's age (18–100)
Sex — Male (M) or Female (F)
Chest Pain Type — ATA, NAP, TA, or ASY
Resting Blood Pressure — In mm Hg (80–200)
Cholesterol — In mg/dL (100–600)
Fasting Blood Sugar — 1 if > 120 mg/dL, else 0
Resting ECG — Normal, ST, or LVH
Max Heart Rate — Achieved max HR (60–220)
Exercise-Induced Angina — Yes (Y) or No (N)
Oldpeak — ST depression value (0.0–6.0)
ST Slope — Up, Flat, or Down

🤖 Model Details

Algorithm: K-Nearest Neighbors (KNN)
Preprocessing: One-hot encoding for categorical features, StandardScaler for numerical features
Output: Binary classification — 1 (High Risk) or 0 (Low Risk)


📊 Exploratory Data Analysis
The EDA_heart_.ipynb notebook contains data exploration including distribution plots, correlation analysis, and feature insights used to inform model building.

📈 Prediction Output

⚠️ High Risk of Heart Disease — displayed as a red error alert
✅ Low Risk of Heart Disease — displayed as a green success alert
