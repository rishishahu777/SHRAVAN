# 🧓 SHRAVAN — AI Powered Fall Detection & Elderly Monitoring System

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Flask](https://img.shields.io/badge/Flask-Backend-black)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Enabled-green)
![IoT](https://img.shields.io/badge/IoT-Arduino-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📖 Overview

SHRAVAN is an intelligent fall detection and elderly safety monitoring platform that combines:

- 📡 Real-time sensor monitoring
- 🤖 Machine Learning based fall prediction
- 🚨 Instant emergency alerts
- 📊 Interactive analytics dashboard
- 📱 Smartphone sensor integration
- 🔍 Anomaly detection system
- 🧠 Activity classification engine

The system continuously analyzes accelerometer and gyroscope data to identify dangerous falls, abnormal movement patterns, and potential risks.

Designed to help elderly individuals maintain independence while ensuring immediate assistance during emergencies.

---

## ✨ Features

### 🩺 Fall Detection
- Real-time fall detection
- Impact recognition
- Free-fall detection
- Emergency alert generation

### 🤖 Machine Learning
- Decision Tree based prediction model
- Motion pattern analysis
- Activity classification
- Risk assessment

### 📱 Sensor Integration
- Arduino sensor support
- Smartphone sensor support (Phyphox)
- Accelerometer tracking
- Gyroscope tracking

### 📊 Dashboard
- Live sensor visualization
- Real-time status monitoring
- Historical event tracking
- Alert management
- Activity analytics

### 🔍 Anomaly Detection
- Statistical Z-score analysis
- Motion anomaly identification
- Risk monitoring

### 💾 Data Storage
- SQLite database
- Sensor history logging
- Event tracking
- Alert records

---

## 🏗️ System Architecture

```text
+-------------------+
| Smartphone Sensor |
|    (Phyphox)      |
+---------+---------+
          |
          v
+-------------------+
| Flask Backend API |
+---------+---------+
          |
          v
+-------------------+
| Activity Analysis |
| Fall Detection AI |
| Anomaly Detection |
+---------+---------+
          |
          v
+-------------------+
| SQLite Database   |
+---------+---------+
          |
          v
+-------------------+
| Web Dashboard UI  |
+-------------------+
```

---

## 📂 Project Structure

```text
SHRAVAN/
│
├── app.py                # Streamlit monitoring dashboard
├── server.py             # Main Flask backend
├── model.py              # ML prediction model
├── alert.py              # Alert handler
│
├── index.html            # Advanced monitoring dashboard
├── collision_code.ino    # Arduino sensor firmware
│
├── sensor.db             # SQLite database
│
├── README.md
│
└── requirements.txt
```

---

## ⚙️ Technologies Used

### Backend
- Python
- Flask
- SQLAlchemy
- REST API

### Frontend
- HTML
- CSS
- JavaScript
- Streamlit

### Machine Learning
- Scikit-Learn
- Decision Trees
- NumPy

### IoT
- Arduino
- Accelerometer
- Gyroscope
- Phyphox Mobile Sensors

### Database
- SQLite

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/SHRAVAN-AI-Fall-Detection-System.git

cd SHRAVAN-AI-Fall-Detection-System
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows

```bash
venv\Scripts\activate
```

Linux / Mac

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

### Start Flask Backend

```bash
python server.py
```

Runs on:

```text
http://localhost:5000
```

---

### Start Dashboard

```bash
streamlit run app.py
```

---

## 📱 Using Smartphone Sensors

Install:

- Phyphox App

Enable:

```text
Remote Access
```

Update your phone IP inside:

```python
PHONE_IP = "YOUR_PHONE_IP:8080"
```

Run the backend and the dashboard will automatically start receiving live sensor data.

---

## 🧠 Machine Learning Model

Current implementation uses:

```text
Decision Tree Classifier
```

Input:

- Accelerometer magnitude

Output:

- Fall Detected
- Safe

Future upgrades:

- Random Forest
- XGBoost
- LSTM Networks
- TinyML Deployment

---

## 📈 Dashboard Features

### Live Monitoring

- Accelerometer Values
- Gyroscope Values
- Current Activity
- Fall Status

### Analytics

- Activity Distribution
- Historical Events
- Alert Trends
- Anomaly Detection

### Alerts

- Fall Alerts
- Impact Alerts
- Anomaly Alerts

---

## 🎯 Future Improvements

- SMS Emergency Alerts
- WhatsApp Integration
- GPS Tracking
- Caregiver Mobile App
- Cloud Database
- AI Predictive Risk Scoring
- Smartwatch Integration
- Voice Emergency Assistant

---

## 👨‍💻 Authors

Developed with ❤️ for elderly safety and independent living.

### Team SHRAVAN

AI • IoT • Healthcare • Safety Technology

---

## 📜 License

MIT License

Feel free to use, modify, and contribute to this project.

---

## ⭐ Support

If you found this project useful:

⭐ Star the repository

🍴 Fork the repository

🛠️ Contribute improvements

📢 Share with others

Together we can make elderly care smarter and safer.
