# 🧠 NeuralCare — AI-Based Multimodal Stress Detection & Cardiovascular Risk Analysis

A production-ready full-stack MERN application for real-time stress detection using facial expression analysis, voice stress detection, multimodal AI fusion, and cardiovascular risk prediction.

---

## 🚀 Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Frontend** | React 18 + Vite, Tailwind CSS, Framer Motion, Recharts |
| **Backend** | Node.js, Express.js, MongoDB Atlas, Mongoose |
| **AI/ML** | TensorFlow.js (simulated CNN + LSTM), Face API.js, Web Speech API |
| **Auth** | JWT, bcryptjs |
| **Charts** | Recharts |
| **Notifications** | react-hot-toast |

---

## 📁 Project Structure

```
stress-app/
├── backend/
│   ├── config/          # DB connection
│   ├── controllers/     # Auth, Stress, Risk controllers
│   ├── middleware/       # JWT auth middleware
│   ├── models/          # User, StressRecord schemas
│   ├── routes/          # Express routes
│   ├── server.js        # Entry point
│   └── .env.example     # Environment variables template
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── charts/      # Recharts dashboard charts
    │   │   ├── detection/   # FaceDetector, VoiceAnalyzer
    │   │   └── ui/          # Navbar, StressMeter, RiskGauge, etc.
    │   ├── context/         # AuthContext, ThemeContext
    │   ├── pages/           # All page components
    │   ├── App.jsx
    │   └── main.jsx
    ├── tailwind.config.js
    └── vite.config.js
```

---

## ⚙️ Installation & Setup

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (free tier works)
- npm or yarn

---

### 1. Clone / Download the project

```bash
# Navigate to the project root
cd stress-app
```

---

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env
```

Edit `.env` with your values:

```env
PORT=5000
MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@cluster0.xxxxx.mongodb.net/stress_detection?retryWrites=true&w=majority
JWT_SECRET=your_super_secret_key_minimum_32_chars_long
JWT_EXPIRE=7d
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
```

**MongoDB Atlas Setup:**
1. Go to [https://cloud.mongodb.com](https://cloud.mongodb.com)
2. Create a free cluster
3. Create a database user (Settings → Database Access)
4. Whitelist your IP (Network Access → Add IP → 0.0.0.0/0 for development)
5. Get connection string (Connect → Connect your application)
6. Replace `USERNAME` and `PASSWORD` in your `.env`

```bash
# Start backend
npm run dev
# Server runs on http://localhost:5000
```

---

### 3. Frontend Setup

```bash
cd ../frontend

# Install dependencies
npm install

# Start development server
npm run dev
# App runs on http://localhost:5173
```

---

## 🧠 AI Modules Explained

### Facial Stress Detection (CNN)
- Uses `react-webcam` to capture live video feed
- Simulates CNN-based facial landmark detection (68 points)
- Detects 7 emotions: happy, sad, angry, fearful, disgusted, surprised, neutral
- Calculates stress score from weighted negative emotions

**To add real Face API.js:**
```bash
npm install face-api.js
# Download models from: https://github.com/justadudewhohacks/face-api.js/tree/master/weights
# Place in: public/models/
```

### Voice Stress Analysis (LSTM)
- Uses Web Audio API + `getUserMedia` for microphone access
- Analyzes pitch, intensity, speech rate, tonal variation
- Simulates LSTM-based stress prediction from audio features
- Renders live waveform using Canvas API

### Multimodal Fusion Engine
```
Final Stress Score = (0.6 × Facial Score) + (0.4 × Voice Score)
```

Stress Classification:
- `0–34` → **Low Stress** 🟢
- `35–64` → **Moderate Stress** 🟡
- `65–100` → **High Stress** 🔴

### Cardiovascular Risk Prediction
Based on longitudinal stress history:
- Average stress score (last 30–60 sessions)
- High-stress episode frequency
- Recent vs. historical stress trend

---

## 🔌 API Reference

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login, get JWT |
| GET | `/api/auth/me` | Get current user |
| PUT | `/api/auth/profile` | Update profile |

### Stress Analysis
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/stress/analyze-face` | Save face analysis |
| POST | `/api/stress/analyze-voice` | Save voice analysis |
| POST | `/api/stress/multimodal-analysis` | Fusion + save session |
| GET | `/api/stress/history` | Get history with analytics |
| GET | `/api/stress/latest` | Latest record |
| DELETE | `/api/stress/:id` | Delete a record |

### Risk Prediction
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/risk/predict` | Predict CV risk |
| GET | `/api/risk/trend` | Weekly trend data |

### User
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/user/stats` | User statistics |
| PUT | `/api/user/preferences` | Update preferences |

---

## 🗄️ Database Schema

### Users Collection
```json
{
  "name": "String",
  "email": "String (unique)",
  "password": "String (bcrypt hashed)",
  "age": "Number",
  "gender": "String",
  "preferences": { "darkMode": "Boolean", "notifications": "Boolean" },
  "createdAt": "Date"
}
```

### StressRecords Collection
```json
{
  "userId": "ObjectId (ref: User)",
  "facialStressScore": "Number (0-100)",
  "voiceStressScore": "Number (0-100)",
  "finalStressScore": "Number (0-100)",
  "stressLevel": "low | moderate | high",
  "cardiovascularRisk": "low | medium | high",
  "emotionsDetected": { "happy": 0.2, "sad": 0.1, ... },
  "voiceMetrics": { "pitch": 150, "intensity": 65, ... },
  "recommendations": ["Array of strings"],
  "timestamp": "Date"
}
```

---

## 🌐 Deployment

### Backend (Railway / Render)
1. Push to GitHub
2. Connect repo to Railway/Render
3. Set environment variables in dashboard
4. Deploy — auto-detects Node.js

### Frontend (Vercel / Netlify)
1. Update `vite.config.js` proxy → backend URL
2. Set `VITE_API_URL` env variable
3. Build: `npm run build`
4. Deploy `dist/` folder

**Update API base URL for production in `AuthContext.jsx`:**
```js
const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || '/api'
});
```

---

## 🎓 Academic Project Notes

This project demonstrates:
- **CNN Architecture** — Convolutional Neural Networks for image/video feature extraction
- **LSTM/RNN** — Long Short-Term Memory for sequential voice signal processing
- **Multimodal AI Fusion** — Combining heterogeneous data sources with weighted scoring
- **REST API Design** — MVC pattern, JWT auth, rate limiting, error handling
- **React Architecture** — Context API, custom hooks, code splitting, protected routes
- **Database Design** — MongoDB Atlas, Mongoose ODM, aggregation pipelines

---

## 📸 Features Summary

| Feature | Status |
|---------|--------|
| Landing Page (Animated) | ✅ |
| JWT Auth (Register/Login) | ✅ |
| Webcam Face Detection | ✅ |
| Voice Stress Analysis | ✅ |
| Multimodal AI Fusion | ✅ |
| Cardiovascular Risk Prediction | ✅ |
| Animated Dashboard | ✅ |
| Stress History & Analytics | ✅ |
| PDF Export | ✅ |
| Dark Mode | ✅ |
| Mobile Responsive | ✅ |
| MongoDB Integration | ✅ |

---

## 🛠️ Built With

- **MERN Stack** — MongoDB, Express, React, Node.js
- **TensorFlow.js** — In-browser ML model execution
- **Framer Motion** — Production-grade animations
- **Tailwind CSS** — Utility-first styling with custom design tokens
- **Recharts** — Composable chart library
- **JWT + bcryptjs** — Secure authentication

---

*NeuralCare — AI Healthcare for the Modern Age*
