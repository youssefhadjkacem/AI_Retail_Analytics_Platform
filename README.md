<div align="center">

# 💪 FitConnect — AI-Powered Fitness Community

**A social fitness platform combining community matching, personalized AI coaching, and machine learning recommendations**

[![React](https://img.shields.io/badge/React-19.1-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![LightGBM](https://img.shields.io/badge/LightGBM-ML%20Models-9B59B6)](https://lightgbm.readthedocs.io/)
[![Gemini](https://img.shields.io/badge/Google-Gemini%20AI-4285F4?logo=google&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![Vite](https://img.shields.io/badge/Vite-Build%20Tool-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)

[Overview](#-overview) · [Features](#-key-features) · [Demo](#-demo) · [ML System](#-fis-fitness--my-fit-guy) · [Getting Started](#-getting-started) · [Structure](#-project-structure)

</div>

---

## 📌 Overview

**FitConnect** is a full-stack AI-powered web application that creates a vibrant fitness community. Users build profiles, get matched with like-minded members, and receive personalized fitness guidance from an integrated AI assistant.

The platform is powered by **Fis Fitness — My Fit Guy**, an intelligent recommendation engine built on LightGBM models that delivers tailored advice across three key lifestyle pillars: **nutrition**, **sleep**, and **training**.

---

## ✨ Key Features

### 👥 Community & Matching
Connect and get matched with other members based on fitness level, goals, and lifestyle habits — building a motivated support network.

### 🤖 AI Fitness Assistant
Powered by **Google Gemini AI**, the assistant answers fitness questions and provides contextual, personalized guidance in real time.

### 🥗 Personalized Nutrition Recommendations
Calorie targets, macronutrient breakdowns (protein, carbs, fat) adapted to each user's profile and goals.

### 🏃 Adaptive Training Plans
Workout duration, intensity, and frequency tailored to the user's fitness level — Beginner, Active, or Pro.

### 😴 Sleep Optimization
Data-driven sleep duration targets based on activity levels and recovery needs.

### 📊 ML-Powered User Classification
Two LightGBM models classify the user's fitness category and predict their primary goal to drive all recommendations.

---

## 🎬 Demo

| | |
|---|---|
| 🎥 [Demo Video 1](https://drive.google.com/file/d/1kjMbRiK3pJRrTt08RLSsmYURVa9k052v/view?usp=sharing) | Full platform walkthrough |
| 🎥 [Demo Video 2](https://drive.google.com/file/d/1nVFnTD7hEr54X4m0FApzapx8G8oiRlTI/view?usp=sharing) | ML recommendation system demo |

---

## 🖥️ Platform Screenshot

<div align="center">
  <img src="1.png" alt="FitConnect Platform" width="85%" />
  <br/>
  <sub><i>FitConnect — AI-powered fitness community dashboard</i></sub>
</div>

---

## 🧠 Fis Fitness — My Fit Guy

The recommendation engine behind FitConnect. Two LightGBM classifiers work in tandem to generate personalized lifestyle advice:

| Model | File | Purpose |
|---|---|---|
| Category Classifier | `lgb_model.pkl` | Predicts fitness level: **Beginner / Active / Pro** |
| Goal Classifier | `lgb_model_balanced.pkl` | Predicts user goal: **Weight Loss / Muscle Gain / Maintenance** |

### Input Features

```
age · bmi · fitness_level_num · avg_sleep_duration
avg_calories_consumed · avg_calories_burned · avg_steps
avg_workout_duration · avg_workout_intensity
protein_g · carbs_g · fat_g · days_since_joined
```

### Example Output

```
Category : Beginner
Goal     : Weight Loss
Experience: 120 days since joining

🥗 Nutrition
   Calories : 2200 kcal
   Protein  : 100 g  |  Carbs: 250 g  |  Fat: 70 g

🏋️ Workout
   Duration  : 40 min
   Intensity : 2 / 4

😴 Sleep
   Target    : 7.5 hours
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, TypeScript, Tailwind CSS, Vite |
| **AI Assistant** | Google Gemini AI |
| **ML Models** | LightGBM, Python, Joblib |
| **Backend / API** | FastAPI, Python |
| **ML Inference** | `ml_service.py` + `backend_routes.py` |

---

## 🚀 Getting Started

### Prerequisites

- Node.js v18+
- Python 3.8+

### 1 — Clone & Install

```bash
git clone <repo-url>
cd fitconnect
npm install
pip install -r requirements.txt
```

### 2 — Environment Variables

Create a `.env.local` file at the root:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

### 3 — Run the Application

```bash
# Frontend
npm run dev

# ML Service (separate terminal)
python ml_service.py
```

> App available at [http://localhost:5173](http://localhost:5173)

### 4 — Local ML Testing (no frontend needed)

```bash
python test_ml_standalone.py
```

Enter your personal data and receive an instant personalized recommendation.

---

## 📁 Project Structure

```
fitconnect/
├── backend/
│   ├── ml/                      # LightGBM models & inference
│   ├── routes/                  # API route handlers
│   ├── utils/                   # Helper functions
│   ├── ai_model.py              # Gemini AI integration
│   ├── app.py                   # FastAPI application entry
│   ├── config.py                # Configuration & environment
│   ├── models.py                # Data models & schemas
│   ├── seed_data.py             # Database seeding script
│   └── requirements.txt         # Python dependencies
├── frontend/
│   ├── components/              # React UI components
│   ├── services/                # API service layer
│   ├── App.tsx                  # Main application component
│   ├── index.tsx                # Application entry point
│   ├── types.ts                 # TypeScript type definitions
│   ├── vite.config.ts           # Vite build configuration
│   └── package.json             # Node.js dependencies
└── 1.png                        # Platform screenshot
```

---

## 📄 License

This project is intended for academic and research purposes only.

---

<div align="center">
  <sub>Built with 🏋️ machine learning and ❤️ community — because fitness is better together</sub>
</div>
