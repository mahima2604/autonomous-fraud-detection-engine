# 🛡️ SecureCart – Autonomous Fraud Detection and Prevention Engine

An intelligent e-commerce fraud detection and prevention system powered by Graph Neural Networks (GNNs), designed to identify suspicious transactions and improve checkout security through relationship-based fraud analysis and multi-layer verification.

## 📌 Project Overview

Traditional fraud detection systems primarily analyse individual transaction features and may overlook relationships between suspicious transactions.

SecureCart addresses this challenge by using GraphSAGE, a Graph Neural Network architecture, to analyse transaction relationships and identify potential fraud patterns.

The system integrates fraud risk prediction, email OTP verification, location-based address selection, and an administrative fraud monitoring dashboard within a functional e-commerce platform.

## 🎯 Objectives

- Detect suspicious and potentially fraudulent e-commerce transactions.
- Identify relationship-based fraud patterns using Graph Neural Networks.
- Implement multi-layer verification during checkout.
- Generate transaction-level fraud risk scores.
- Support administrative monitoring and fraud investigation.
- Compare graph-based fraud detection with traditional machine learning.

## ✨ Key Features

### E-Commerce Platform

- User registration and authentication
- Dynamic product catalogue
- Product search and browsing
- Shopping cart management
- Secure checkout workflow
- Simulated payment processing
- Order history

### Fraud Detection Engine

- GraphSAGE-based fraud prediction
- Logistic Regression baseline model
- Transaction risk scoring
- Relationship-based fraud analysis
- Suspicious transaction identification
- Risk-based transaction classification

### Security and Verification

- Email OTP verification using SMTP
- Browser-based geolocation
- Interactive delivery-location selection
- Token-based authentication
- Risk-based fraud prevention
- Administrative transaction review

### Admin Fraud Dashboard

- Transaction monitoring
- Fraud risk score visualization
- Suspicious transaction tracking
- Fraud investigation
- Administrative approval and rejection workflows

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript, HTML, CSS |
| Backend | Python, FastAPI, Uvicorn |
| Database | PostgreSQL, SQLite |
| ORM | SQLAlchemy |
| Deep Learning | PyTorch |
| Graph Neural Networks | PyTorch Geometric, GraphSAGE |
| Machine Learning | Scikit-learn, Logistic Regression |
| Graph Processing | NetworkX |
| Data Processing | Pandas, NumPy |
| Email Verification | SMTP |
| Location Services | Browser Geolocation API, Leaflet |
| Product Integration | Fake Store API |
| Version Control | Git, GitHub |
| Deployment Platform | Render (in progress) |

## 🧠 Machine Learning Architecture

### GraphSAGE

GraphSAGE (Graph Sample and Aggregate) is a Graph Neural Network architecture that learns node representations by aggregating information from neighbouring nodes.

Unlike traditional machine learning models that primarily analyse individual transaction features, GraphSAGE incorporates information from connected nodes to identify relationship-based fraud patterns.

### Logistic Regression

Logistic Regression is used as a traditional machine learning baseline to compare transaction-level fraud prediction with graph-based fraud detection.

## 📊 Dataset

**IEEE-CIS Fraud Detection Dataset**

The dataset contains anonymized e-commerce transaction records and identity-related information used for fraud detection.

Key attributes include:

- Transaction amount
- Transaction ID
- Product code
- Card-related attributes
- Address-related attributes
- Email-domain information
- Device information
- Fraud classification labels

The dataset supports supervised model training, graph construction, preprocessing, and performance evaluation.

Dataset source: [IEEE-CIS Fraud Detection – Kaggle](https://www.kaggle.com/competitions/ieee-fraud-detection/data)

## 🏗️ System Workflow

1. The customer registers or logs into the platform.
2. Products are displayed through the e-commerce interface.
3. The customer adds products to the cart and proceeds to checkout.
4. Transaction and verification information is collected.
5. The fraud detection engine processes relevant transaction features and graph relationships.
6. The machine learning model generates a fraud risk score.
7. The transaction is classified based on configured risk thresholds.
8. Verification or administrative review is performed where required.
9. The final transaction decision is recorded in the system.

## 🚦 Fraud Risk Classification

| Risk Level | Risk Score | Decision |
|---|---|---|
| Low Risk | Below 0.30 | Eligible to proceed |
| Medium Risk | 0.30 to below 0.70 | Additional verification or review |
| High Risk | 0.70 and above | Block or flag for investigation |

Risk thresholds are configurable. Final transaction decisions also depend on verification requirements and administrative review rules.

## 🔌 APIs and External Services

| API / Service | Purpose |
|---|---|
| Fake Store API | Retrieves sample product information |
| Browser Geolocation API | Obtains customer coordinates with permission |
| SMTP | Sends email OTP verification codes |
| FastAPI REST endpoints | Connects frontend, backend, database, and fraud prediction services |

## ⚙️ Installation and Setup

### Prerequisites

- Node.js and npm
- Python
- Git
- PostgreSQL (for PostgreSQL-based configuration)

### Clone the Repository

```bash
git clone https://github.com/mahima2604/autonomous-fraud-detection-engine.git
cd autonomous-fraud-detection-engine
```

### Frontend Setup

```bash
npm install
npm run dev
```

The frontend runs at:

```text
http://localhost:5173
```

### Backend Setup

Open a separate terminal:

```bash
cd backend
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Start the backend server after configuring the required environment variables:

```bash
uvicorn app.main:app --reload
```

Backend URL:

```text
http://localhost:8000
```

API Documentation:

```text
http://localhost:8000/docs
```

## 🔐 Environment Variables

Configure the required environment variables using the project's `.env.example` file as a reference.

```env
VITE_API_BASE_URL=http://127.0.0.1:8000/api

AUTH_TOKEN_SECRET=
DATABASE_URL=
ENABLE_DEMO_ADMIN=false

CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173

FRAUD_REVIEW_THRESHOLD=0.30
FRAUD_BLOCK_THRESHOLD=0.70

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_FROM_EMAIL=
```

Set `AUTH_TOKEN_SECRET` to a secure secret of at least 32 characters. Configure `DATABASE_URL` when using PostgreSQL, or omit it to use the application's default SQLite configuration.

Never commit actual credentials, passwords, authentication secrets, or private environment files to GitHub.

## 📈 Project Highlights

- Full-stack e-commerce application integrated with machine learning.
- Graph-based fraud detection using GraphSAGE.
- Multi-layer transaction verification.
- Configurable fraud risk classification.
- Administrative fraud monitoring and investigation.
- Integration of external APIs and browser services.

## 🚧 Future Enhancements

- Real-time payment gateway integration
- Advanced device fingerprinting
- Explainable AI for fraud predictions
- Continuous model retraining
- Large-scale transaction graph processing
- Automated fraud alerts
- Production-scale cloud deployment

## ⚠️ Disclaimer

This project is developed for academic and demonstration purposes. Payment processing is simulated, and fraud predictions should not be treated as definitive evidence of fraudulent activity.

## 👩‍💻 Developer

**Mahima N**

B.Tech – Information Technology

GitHub: [mahima2604](https://github.com/mahima2604)

---

*Building safer e-commerce experiences through intelligent fraud detection.*
