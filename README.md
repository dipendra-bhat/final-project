# NutriSeva - AI-Based Personalized Nutrition & Health Web App

A full-stack, production-ready web application that delivers AI-driven, personalized meal recommendations for Indian users.

## 🚀 Features

- **AI-Powered Meal Recommendations** - Personalized meal plans based on health data, preferences, and regional cuisine
- **Multi-Channel Authentication** - Email/Password, Google OAuth, Phone OTP (Email & WhatsApp)
- **Smart Notifications** - Web Push, Email, and WhatsApp reminders
- **Automated Reports** - Weekly and monthly health progress reports
- **Health Tracking** - BMI, nutrition targets, water intake, and more
- **Medical Report Integration** - OCR-based extraction of health data from reports

## 🏗️ Project Structure

```
NutriSeva/
├── frontend/          # Next.js frontend application
├── backend/           # Node.js + Express backend API
├── ai-service/        # Python Flask/FastAPI recommendation engine
├── datasets/          # Nutrient and dish datasets
└── docs/              # Documentation
```

## 🛠️ Tech Stack

### Frontend
- Next.js 14+ (App Router)
- React 18+
- TailwindCSS
- Chart.js / Recharts
- Web Push API (free, open source)

### Backend
- Node.js + Express
- MongoDB Atlas
- JWT Authentication
- Nodemailer
- Twilio API
- Node-Cron

### AI Service
- Python Flask/FastAPI
- NumPy / Pandas
- OR-Tools / PuLP (for optimization)

## 📦 Installation

### Prerequisites
- Node.js 18+
- Python 3.9+
- MongoDB Atlas account
- WhatsApp setup (see WHATSAPP_SETUP.md for options)
- Web Push setup (see PUSH_NOTIFICATIONS_SETUP.md)

### Setup

1. **Clone the repository**
```bash
git clone <repo-url>
cd NutriSeva
```

2. **Backend Setup**
```bash
cd backend
npm install
cp .env.example .env
# Configure .env with your API keys
npm run dev
```

3. **Frontend Setup**
```bash
cd frontend
npm install
cp .env.local.example .env.local
# Configure .env.local
npm run dev
```

4. **AI Service Setup**
```bash
cd ai-service
pip install -r requirements.txt
python app.py
```

## 🔐 Environment Variables

### Backend (.env)
```
MONGODB_URI=mongodb+srv://...
JWT_SECRET=your-secret-key
# WhatsApp (see WHATSAPP_SETUP.md for setup)
WHATSAPP_PROVIDER=webjs
WHATSAPP_API_KEY=your-api-key (if using API service)
EMAIL_HOST=smtp.gmail.com
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password
OPENWEATHER_API_KEY=your-api-key
FIREBASE_SERVER_KEY=your-firebase-key
```

### Frontend (.env.local)
```
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_FIREBASE_CONFIG=your-firebase-config
```

## 📱 Usage

1. Sign up with email/password or Google OAuth
2. Complete onboarding (personal details, medical history, preferences)
3. Receive AI-generated meal recommendations
4. Track nutrition, water intake, and health metrics
5. Get automated weekly/monthly reports

## 📄 License

MIT

## 🤝 Contributing

Contributions welcome! Please read the contributing guidelines first.

