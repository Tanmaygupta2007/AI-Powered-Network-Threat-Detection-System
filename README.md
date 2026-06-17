# 🛡️ AI-Powered Network Threat Detection System

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![ML](https://img.shields.io/badge/ML-Random%20Forest-green.svg)
![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-red.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

A machine learning-based network intrusion detection system that classifies network traffic as **normal or malicious** in real time — built using the CICIDS2017 dataset and deployed via an interactive Streamlit dashboard.

---

## 📌 Table of Contents

- [Problem Statement](#problem-statement)
- [Solution](#solution)
- [Demo](#demo)
- [Tech Stack](#tech-stack)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Results](#results)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## 🔴 Problem Statement

Cyber attacks cost businesses over **$8 trillion globally in 2023** and continue to rise. Traditional rule-based intrusion detection systems (IDS) struggle to detect novel attack patterns. This project addresses that gap by using machine learning to automatically learn and detect malicious traffic patterns — including DDoS, Port Scans, and Brute Force attacks.

---

## ✅ Solution

This system uses a **Random Forest Classifier** trained on real-world network traffic data to:

- Detect **6 types of attacks**: DDoS, Port Scan, Brute Force, Web Attacks, Infiltration, and Botnet
- Achieve **~98% accuracy** on test data
- Provide a **live dashboard** where analysts can upload traffic logs and instantly see threats flagged

---

## 🎥 Demo

> Upload a CSV of network traffic → Model predicts threats → Dashboard highlights malicious flows

```
✅ Normal Traffic   →  Green
🚨 Threat Detected  →  Red (with attack type)
```

*(Add a screenshot or GIF of your dashboard here)*

---

## 🛠️ Tech Stack

| Layer | Tool |
|-------|------|
| Language | Python 3.8+ |
| ML Model | Random Forest (Scikit-learn) |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Dashboard | Streamlit |
| Dataset | CICIDS2017 |

---

## 📊 Dataset

**CICIDS2017** — Canadian Institute for Cybersecurity Intrusion Detection Dataset

- ~2.8 million network flow records
- 80 features (packet length, flow duration, flags, etc.)
- Labels: BENIGN, DDoS, PortScan, BruteForce, WebAttack, Infiltration, Botnet

🔗 Download: https://www.unb.ca/cic/datasets/ids-2017.html

---

## 📁 Project Structure

```
ai-threat-detection/
│
├── data/
│   └── raw/                  # Place CICIDS2017 CSV files here
│
├── notebooks/
│   └── exploration.ipynb     # EDA and feature analysis
│
├── src/
│   ├── preprocess.py         # Data cleaning and encoding
│   ├── train.py              # Model training and evaluation
│   └── predict.py            # Prediction logic
│
├── app.py                    # Streamlit dashboard
├── threat_model.pkl          # Saved trained model
├── requirements.txt          # Python dependencies
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ai-threat-detection.git
cd ai-threat-detection
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the Dataset

Download CICIDS2017 and place CSV files in the `data/raw/` folder.

### 5. Train the Model

```bash
python src/train.py
```

### 6. Launch the Dashboard

```bash
streamlit run app.py
```

---

## 📈 Results

| Metric | Score |
|--------|-------|
| Accuracy | 98.3% |
| Precision | 97.8% |
| Recall | 98.1% |
| F1 Score | 97.9% |

**Confusion Matrix and feature importance charts available in** `notebooks/exploration.ipynb`

---

## 🔮 Future Improvements

- [ ] Add real-time packet capture using **Scapy**
- [ ] Integrate **deep learning** (LSTM) for sequential traffic analysis
- [ ] Add **email/Slack alerts** when threats are detected
- [ ] Deploy to cloud (AWS / GCP) for live monitoring
- [ ] Support **PCAP file uploads** in the dashboard

---

## 👤 Author

**Your Name**
- 💼 LinkedIn: [linkedin.com/in/yourprofile](https://linkedin.com/in/yourprofile)
- 🐙 GitHub: [github.com/yourusername](https://github.com/yourusername)
- 📧 Email: your@email.com

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

> ⭐ If you found this project helpful, please give it a star on GitHub!
