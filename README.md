# 🥦 AI Food Spoilage Detection System
### FreshGuard — Intelligent Food Quality Monitoring & Prediction

A machine learning-powered web application that predicts food spoilage in real time using environmental sensor data. Built to help reduce food waste in supply chains and logistics.

---

## 🚀 Features

- **Real-time spoilage prediction** using an ensemble of Random Forest + XGBoost models
- **Food Quality Score (FQS)** — a 0–100 score showing how fresh the food is
- **Remaining Shelf Life estimation** using an Arrhenius-based decay model
- **AI Counselor** powered by Google Gemini — gives smart advice on what to do with at-risk food
- **Gas sensor analysis** — CO₂, Ethylene, NH₃, H₂S levels factored into prediction
- **9 food categories** — Fruits, Vegetables, Dairy, Meat, Seafood, Poultry, Bakery, Grain, Processed
- **Season-aware predictions** — Summer, Winter, Monsoon, Spring

---

## 🧠 ML Models

| Model | Accuracy |
|-------|----------|
| XGBoost | 86.88% |
| Random Forest | 82.50% |
| **Ensemble (RF + XGBoost)** | **86.09%** |

- **3 output classes:** Safe ✅ / Warning ⚠️ / Spoiled 🚨
- **10 input features:** Temperature, Humidity, Transit Hours, Optimal Ranges, Shelf Life, Category, Season

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python, Flask |
| ML Models | Scikit-learn (Random Forest), XGBoost |
| AI Counselor | Google Gemini 1.5 Flash |
| Frontend | HTML, CSS, JavaScript |
| Data | Pandas, NumPy |
| Model Storage | Joblib (.pkl files) |

---

## 📁 Project Structure

```
AI-FOOD-SPOILAGE-DETECTION/
│
├── app.py                  # Flask backend API
├── trainmodel.py           # Model training script
├── generate_figures.py     # Chart generation
├── generate_metadata.py    # Metadata generation
├── food_metadata.json      # Food thresholds & categories
│
├── models/
│   ├── rf_model.pkl        # Trained Random Forest model
│   ├── xgb_model.pkl       # Trained XGBoost model
│   ├── scaler.pkl          # Feature scaler
│   ├── label_encoder_*.pkl # Label encoders
│   ├── features.pkl        # Feature list
│   └── metadata.json       # Model metadata & accuracy
│
├── templates/
│   └── index.html          # Frontend UI
│
└── figures/                # Model performance charts
```

---

## ⚙️ How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/abhilash854/AI-FOOD-SPOILAGE-DETECTION.git
cd AI-FOOD-SPOILAGE-DETECTION
```

### 2. Install dependencies
```bash
pip install flask flask-cors joblib numpy scikit-learn xgboost google-generativeai
```

### 3. Set Gemini API Key (optional)
```bash
set GEMINI_API_KEY=your_api_key_here   # Windows
export GEMINI_API_KEY=your_api_key_here  # Mac/Linux
```

### 4. Run the app
```bash
python app.py
```

### 5. Open in browser
```
http://localhost:5000
```

---

## 📊 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Main UI |
| `/api/health` | GET | Check if models are loaded |
| `/api/categories` | GET | Get all food categories |
| `/api/predict` | POST | Predict food spoilage |

### Sample `/api/predict` Request
```json
{
  "category": "Vegetable",
  "food_name": "Spinach",
  "temp": 20.0,
  "humidity": 60.0,
  "co2_ppm": 400.0,
  "ethylene_ppm": 0.0,
  "nh3_ppm": 0.0,
  "h2s_ppm": 0.0,
  "transit_hours": 8.0,
  "season": "Summer"
}
```

### Sample Response
```json
{
  "status": "WARNING",
  "fqs": 63.5,
  "rsl_hours": 142.3,
  "confidence": 78.4,
  "spoilage_risk": 21.6,
  "counselor_advice": "Prioritize this batch for local markets."
}
```

---

## 👨‍💻 Developer

**Abhilash**
- GitHub: [@abhilash854](https://github.com/abhilash854)
- Email: abhilash6078678@gmail.com

---

## 📄 License

This project is for educational purposes.
