# Retail — Customer Segmentation & Churn Intelligence

An enterprise-style Retail & Ecommerce analytics platform inspired by the uploaded AuditTrail project structure. It provides customer analytics, RFM segmentation, churn-risk scoring, actionable marketing recommendations, and an interactive dashboard.

## Features
- Dashboard KPIs and customer segment distribution
- Customer directory with search and segment filters
- RFM analysis (Recency, Frequency, Monetary)
- Churn risk scoring and risk bands
- Marketing recommendations by segment
- CSV export
- Express REST API with demo data
- Python machine-learning pipeline (Random Forest, ROC-AUC evaluation)

## Architecture
- `client/`: React + Vite dashboard
- `server/`: Node.js + Express REST API
- `ml/`: Python data cleaning, RFM feature engineering and churn model

## Requirements
Node.js 18+ and Python 3.10+.

## Run backend
```bash
cd server
npm install
npm run dev
```
API: http://localhost:5000

## Run frontend (new terminal)
```bash
cd client
npm install
npm run dev
```
Vite prints the local frontend URL.

## Run machine-learning pipeline (optional)
```bash
cd ml
python -m pip install -r requirements.txt
python clean_and_segment.py
python train_model.py
```

## Demo data
The included CSV is synthetic demonstration data, not real Axlero or retailer customer information. Churn label means no purchase in the 30-day target window following the feature snapshot. Do not claim the 0.75 ROC-AUC target is achieved until the actual test score is measured.
