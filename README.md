# Fraud Detection Using AI

![Project Banner](https://img.shields.io/badge/AI-Fraud%20Detection-blue)
![Python](https://img.shields.io/badge/Python-3.12-green)
![React](https://img.shields.io/badge/React-18-blue)
![XGBoost](https://img.shields.io/badge/XGBoost-ML-orange)

**BCA UG_AI_GEN_154 Project**  
**Team Tech Alpha**

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Model Performance](#model-performance)
- [API Documentation](#api-documentation)
- [Team Members](#team-members)
- [License](#license)

## 🎯 Overview

This project implements an advanced AI-powered fraud detection system that analyzes financial transactions in real-time to identify potentially fraudulent activities. Using machine learning algorithms, the system achieves **97.98% F1-Score** and **99.80% ROC-AUC**, providing highly accurate fraud predictions.

### Key Highlights
- ✅ Real-time fraud detection
- ✅ 97.98% F1-Score, 99.80% ROC-AUC
- ✅ Modern web interface with React + Vite
- ✅ REST API with Flask
- ✅ XGBoost machine learning model
- ✅ Interactive data visualizations
- ✅ Batch transaction processing

## 🚀 Features

### Machine Learning
- **XGBoost Classifier** - Gradient boosting for high accuracy
- **Feature Engineering** - 16 carefully engineered features
- **SMOTE** - Synthetic Minority Over-sampling for balanced training
- **Real-time Predictions** - Instant fraud risk assessment

### Web Application
- **Dashboard** - Real-time statistics and model metrics
- **Transaction Analysis** - Single transaction fraud checking
- **Batch Processing** - Upload and analyze multiple transactions
- **Data Visualization** - Interactive charts and graphs
- **Model Information** - Detailed model performance metrics

### Backend API
- RESTful API with Flask
- CORS enabled for frontend integration
- Comprehensive error handling
- Model versioning and management

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend (React + Vite)                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  Dashboard   │  │ Transaction  │  │ Batch Upload │     │
│  │              │  │    Form      │  │              │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTP/REST API
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Backend API (Flask)                       │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Fraud Detection Engine                   │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐    │  │
│  │  │Preprocessor│  │   Model    │  │ Predictor  │    │  │
│  │  └────────────┘  └────────────┘  └────────────┘    │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                Machine Learning Pipeline                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Data Loading │→ │ Preprocessing│→ │   Training   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│                          │                                   │
│                          ▼                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  SMOTE       │→ │   XGBoost    │→ │  Evaluation  │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

## 📦 Installation

### Prerequisites
- Python 3.8+
- Node.js 16+
- npm or yarn

### Backend Setup

```bash
# Navigate to project directory
cd fraud-detection-ai

# Install Python dependencies
pip install pandas numpy scikit-learn xgboost imbalanced-learn flask flask-cors matplotlib seaborn

# Generate synthetic dataset
python generate_synthetic_data.py

# Train the model
python train_model.py

# Start backend server
cd backend
python app.py
```

The backend API will be available at `http://localhost:5000`

### Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

The frontend will be available at `http://localhost:3000`

## 💻 Usage

### 1. Dashboard
Access the main dashboard to view:
- Total transactions processed
- Fraud detection statistics
- Model performance metrics
- Quick insights

### 2. Single Transaction Analysis
1. Click on "Predict" tab
2. Enter transaction details
3. Click "Check Transaction"
4. View fraud probability and risk level

### 3. Batch Processing
1. Click on "Batch Upload" tab
2. Download sample JSON template
3. Upload your transactions file
4. View detailed results for all transactions

### 4. Statistics & Analytics
- View transaction distribution charts
- Analyze merchant categories
- Review device and payment method statistics

## 📁 Project Structure

```
fraud-detection-ai/
├── README.md
├── requirements.txt
├── generate_synthetic_data.py      # Dataset generation
├── train_model.py                  # Model training pipeline
├── fraud_dataset.csv               # Generated dataset
├── fraud_detection_model.pkl       # Trained model
├── model_metrics.json              # Performance metrics
├── model_evaluation.png            # Visualization plots
│
├── backend/
│   └── app.py                      # Flask API server
│
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── src/
    │   ├── App.jsx                 # Main application
    │   ├── App.css                 # Styling
    │   └── components/
    │       ├── Dashboard.jsx        # Dashboard view
    │       ├── TransactionForm.jsx  # Single prediction
    │       ├── PredictionResult.jsx # Results display
    │       ├── BatchUpload.jsx      # Batch processing
    │       ├── Statistics.jsx       # Data analytics
    │       └── ModelInfo.jsx        # Model information
    └── public/
```

## 📊 Model Performance

### Metrics

| Metric | Score |
|--------|-------|
| **Precision** | 98.98% |
| **Recall** | 97.00% |
| **F1-Score** | 97.98% |
| **ROC-AUC** | 99.80% |

### Confusion Matrix

```
                Predicted
              Legitimate  Fraud
Actual   Leg    1798        2
         Fraud     6      194
```

### Features Used (16 total)
1. Transaction Amount
2. Amount (Log-transformed)
3. Amount Rounded
4. Distance from Home
5. Hour of Day
6. Day of Week
7. Transactions in Last Hour
8. International Transaction
9. Failed PIN Attempts
10. Account Age (days)
11. Is Weekend
12. Is Night Time
13. Is Business Hours
14. Merchant Category
15. Device Type
16. Payment Method

## 🔌 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Endpoints

#### 1. Health Check
```http
GET /api/health
```

**Response:**
```json
{
  "status": "healthy",
  "model_loaded": true,
  "timestamp": "2025-11-08T10:30:00"
}
```

#### 2. Predict Single Transaction
```http
POST /api/predict
Content-Type: application/json
```

**Request Body:**
```json
{
  "amount": 150.00,
  "merchant_category": "online_retail",
  "distance_from_home": 25.5,
  "hour": 14,
  "day_of_week": 2,
  "transactions_last_hour": 1,
  "device_type": "mobile",
  "payment_method": "credit_card",
  "is_international": 0,
  "failed_pin_attempts": 0,
  "account_age_days": 365
}
```

**Response:**
```json
{
  "success": true,
  "transaction": {...},
  "prediction": {
    "is_fraud": false,
    "fraud_probability": 0.0234,
    "legitimate_probability": 0.9766,
    "risk_level": "LOW",
    "prediction": "LEGITIMATE"
  }
}
```

#### 3. Batch Predict
```http
POST /api/batch-predict
Content-Type: application/json
```

**Request Body:**
```json
{
  "transactions": [
    {...},
    {...}
  ]
}
```

#### 4. Get Statistics
```http
GET /api/stats
```

#### 5. Get Model Information
```http
GET /api/model-info
```

## 👥 Team Members

**Team Name:** Tech Alpha

1. **Khushi** (Team Lead)  
   ID: 2103559  
   Email: khushi892006@gmail.com

2. **Esther Nketia**  
   ID: 2103895  
   Email: esten7115@gmail.com

3. **Saumya Dubey**  
   ID: 2103743  
   Email: dubeysaumya58@gmail.com

## 📚 References

1. **Kaggle Credit Card Fraud Dataset**  
   https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

2. **Scikit-learn Documentation**  
   https://scikit-learn.org

3. **XGBoost Documentation**  
   https://xgboost.readthedocs.io

4. **Pandas & NumPy**  
   https://pandas.pydata.org

5. **Streamlit & Flask**  
   https://streamlit.io

6. **Data Visualization**  
   https://seaborn.pydata.org  
   https://matplotlib.org

## 🎓 Project Goals Achieved

✅ Developed a functional AI-based fraud detection system  
✅ Achieved high accuracy (97.98% F1-Score)  
✅ Created user-friendly web interface  
✅ Implemented real-time prediction capability  
✅ Designed scalable system architecture  
✅ Comprehensive documentation and testing  

## 🔮 Future Improvements

- [ ] Real-time data streaming integration
- [ ] Advanced ensemble models
- [ ] Explainable AI features
- [ ] Mobile application
- [ ] Multi-language support
- [ ] Advanced analytics dashboard
- [ ] Integration with payment gateways

## 📄 License

This project is created for educational purposes as part of BCA UG_AI_GEN_154 course.

---

**Built with ❤️ by Team Tech Alpha**

For questions or support, please contact the team members listed above.
