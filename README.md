# 🚗 Electric Vehicle (EV) Forecast Model

The **EV Forecast Model** predicts future adoption trends of **Electric Vehicles (EVs)** using machine learning and time series forecasting.  
It analyzes historical EV population data to estimate how EV usage will grow in the coming years — helping policymakers, manufacturers, and researchers make data-driven decisions.

---

## 📘 Overview

This project combines **data preprocessing**, **feature engineering**, and **forecasting models** to analyze and predict electric vehicle adoption trends.  
It is built using Python and provides both a **Jupyter Notebook (for analysis)** and a **Flask web app (for deployment)**.

---

## 🧩 Key Files in This Repository

| File Name | Description |
|------------|-------------|
| `EV_Adoption_Forecasting.ipynb` | Jupyter Notebook containing data analysis and forecasting code |
| `Electric_Vehicle_Population_By_County.csv` | Raw dataset of EV registrations |
| `preprocessed_ev_data.csv` | Cleaned dataset used for modeling |
| `forecasting_tev_model.pkl` | Trained machine learning forecasting model |
| `app.py` | Flask web app to interact with the model |
| `requirements.txt` | Required Python libraries |
| `EV Forecast.pdf` | Report or project summary document |
| `ev-car-factory.jpg` | Supporting image for the web interface or documentation |

---

## ⚙️ Technologies Used

| Category | Tools / Libraries |
|-----------|------------------|
| Programming | Python |
| Data Analysis | pandas, numpy |
| Visualization | matplotlib, seaborn |
| Forecasting | scikit-learn, statsmodels, Prophet |
| Web Framework | Flask |
| Deployment | GitHub / Render / Streamlit |

---

## 🚀 How to Run the Project

### 1️⃣ Clone this repository
```bash
git clone https://github.com/urvashivankar/EV_FORECAST_MODEL.git
cd EV_FORECAST_MODEL
2️⃣ Create a virtual environment (optional)
python -m venv venv
venv\Scripts\activate   # For Windows

3️⃣ Install dependencies
pip install -r requirements.txt

4️⃣ Run the Flask app
python app.py


Then open your browser at:
👉 http://127.0.0.1:5000/

📊 Model Insights

Analyzed EV adoption patterns across counties

Cleaned and preprocessed real-world EV population data

Built and trained a forecasting model for predicting future EV counts

Visualized historical trends and model predictions

📈 Example Forecast (2020–2035)
Year	Predicted EV Count
2025	1.2 million
2030	3.8 million
2035	7.6 million

(These are sample values — replace with actual model results.)

💡 Future Enhancements

Integrate live EV registration data APIs

Add interactive dashboard (Streamlit or Dash)

Compare different forecasting models (ARIMA, Prophet, LSTM)

Visualize country/region-wise adoption forecasts

🧠 Learnings

End-to-end machine learning pipeline for forecasting

Feature engineering from time-series data

Deployment-ready Flask application

🤝 Contributing

Contributions are welcome!

Fork this repository

Create your feature branch (feature-name)

Commit your changes

Push and open a Pull Request

👩‍💻 Author

Urvashi Vankar

📍 Vadodara, India
💬 Data Science | Machine Learning | AI | Sustainable Technology

