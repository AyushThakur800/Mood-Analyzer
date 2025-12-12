# 🌈 Mood Analyzer

A **full-stack web application** that predicts the *mood/emotion* from user-entered text using **CatBoostClassifier**, **Natural Language Processing (NLP)**, a **FastAPI backend**, and a **React.js frontend**.

👉 **Live Demo:** https://mood-analyzer-liart.vercel.app/

---

## 🚀 Features

- 🎯 **Emotion / Mood Detection** using CatBoostClassifier  
- ⚡ **FastAPI Backend** with high-performance endpoints  
- 🖥️ **React.js Frontend** (React + Tailwind inspired components)  
- 🌐 **Fully deployed** and easy to access  
- 💡 Use cases: sentiment analysis, mood tracking, chat emotion detection  

---

## 📁 Project Structure

```
Mood-Analyzer/
│
├── emo_backend/ # FastAPI backend
│ ├── model/ # CatBoost model + preprocessing
│ ├── main.py # API routes
│ ├── requirements.txt
│ └── ...
│
├── emo_frontend/ # React.js frontend
│ ├── src/
│ ├── public/
│ ├── package.json
│ └── ...
│
└── README.md
```

---

## 🛠️ Tech Stack

| Part | Technology |
|------|-------------|
| Machine Learning | CatBoostClassifier |
| NLP Processing | Custom preprocessing + CatBoost text features |
| Backend | FastAPI |
| Frontend | React.js (React) |
| Deployment | Vercel |

---

## 🧠 How It Works

1. User enters text  
2. Frontend sends text to FastAPI API  
3. Text is processed & analyzed using CatBoost model  
4. API returns predicted mood + confidence  
5. Frontend displays the result  

---

## 🛠️ Installation Guide

### 1️⃣ Clone Repository

```bash
git clone https://github.com/HarshKumar79/Mood-Analyzer.git
cd Mood-Analyzer```

▶️ Backend Setup (FastAPI)
```cd emo_backend
python -m venv .venv
```

**Activate environment**:
```
Windows

.\.venv\Scripts\activate
```

**Install requirements:**

```pip install -r requirements.txt```

**Run backend server:**

```uvicorn main:app --reload --port 8000```

**Visit API docs:**
👉 ```http://localhost:8000/docs```

**💻 Frontend Setup (react.js)**
```cd ../emo_frontend
npm install
npm run dev
```

**Open frontend:**
```👉 http://localhost:3000```

📦 API Endpoints
POST /predict

Predict mood from text.

Example request:
```
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"text": "I am feeling great today!"}'
```

Example response:
```
{
  "mood": "Happy",
  "confidence": 0.92
}```
```
## 🤝 Contributing
1. Fork the repo  
2. Create new branch  
3. Add your update  
4. Submit Pull Request

**👨‍💻 Developer**

Made with ❤️ by Ayush Thakur
