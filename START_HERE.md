# 🚀 START HERE - NutriSeva Quick Start

## ⚡ Fast Setup (5 Minutes)

### Step 1: Install Dependencies

```powershell
# Backend
cd backend
npm install

# Frontend  
cd ..\frontend
npm install

# AI Service
cd ..\ai-service
pip install -r requirements.txt
```

### Step 2: Configure Environment

**Backend** - Create `backend/.env`:
```env
MONGODB_URI=your-mongodb-connection-string
JWT_SECRET=any-random-secret-key
OTP_SECRET=any-random-secret-key
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-gmail-app-password
WHATSAPP_PROVIDER=webjs
```

**Generate VAPID Keys:**
```powershell
cd backend
node scripts/generateVapidKeys.js
# Copy the keys to .env
```

**Frontend** - Create `frontend/.env.local`:
```env
NEXT_PUBLIC_API_URL=http://localhost:5000
```

**AI Service** - Create `ai-service/.env`:
```env
MONGODB_URI=your-mongodb-connection-string
PORT=5001
```

### Step 3: Seed Sample Data

```powershell
cd backend
node scripts/seedDishes.js
```

### Step 4: Run All Services

**Terminal 1 - Backend:**
```powershell
cd backend
npm run dev
```

**Terminal 2 - AI Service:**
```powershell
cd ai-service
python app.py
```

**Terminal 3 - Frontend:**
```powershell
cd frontend
npm run dev
```

### Step 5: Open Browser

🌐 **http://localhost:3000**

## 📋 Complete Guide

For detailed instructions, see: **`RUN_PROJECT.md`**

## ✅ Verification Checklist

- [ ] All services running
- [ ] Can access http://localhost:3000
- [ ] Can register user
- [ ] Can receive OTP email
- [ ] Can complete onboarding
- [ ] Can see meal recommendations

## 🆘 Need Help?

- **Full Setup Guide:** `RUN_PROJECT.md`
- **WhatsApp Setup:** `WHATSAPP_SETUP.md`
- **Push Notifications:** `PUSH_NOTIFICATIONS_SETUP.md`
- **Excel Import:** `datasets/EXCEL_TEMPLATE.md`
- **Bugs Fixed:** `BUGS_FIXED.md`

---

**🎉 You're ready to go!**

