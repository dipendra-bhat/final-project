# 🚀 How to Run NutriSeva Project

## Quick Start (3 Steps)

### Step 1: Configure Environment Files

**Backend** - Create `backend/.env`:
```env
MONGODB_URI=your-mongodb-connection-string
JWT_SECRET=any-random-secret-key
OTP_SECRET=any-random-secret-key
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-gmail-app-password
WHATSAPP_PROVIDER=webjs
FRONTEND_URL=http://localhost:3000
AI_SERVICE_URL=http://localhost:5001
PORT=5000
```

**Generate VAPID Keys** (for push notifications):
```powershell
cd backend
node scripts/generateVapidKeys.js
# Copy the keys to .env file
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

### Step 2: Seed Sample Data (Optional but Recommended)

```powershell
cd backend
node scripts/seedDishes.js
```

### Step 3: Start All Services

Open **3 separate PowerShell terminals**:

#### Terminal 1 - Backend Server
```powershell
cd "D:\Projects\2025_Proper Project\Nutriseva\backend"
npm run dev
```

**Expected output:**
```
✅ MongoDB connected
🚀 Server running on port 5000
📱 WhatsApp QR Code - Scan with your phone: (if WhatsApp enabled)
```

#### Terminal 2 - AI Service
```powershell
cd "D:\Projects\2025_Proper Project\Nutriseva\ai-service"
python app.py
```

**Expected output:**
```
⚠️  OR-Tools not available. Using fallback optimization. (normal, safe to ignore)
 * Running on http://0.0.0.0:5001
```

#### Terminal 3 - Frontend
```powershell
cd "D:\Projects\2025_ Proper Project\Nutriseva\frontend"
npm run dev
```

**Expected output:**
```
  ▲ Next.js 14.0.4
  - Local:        http://localhost:3000
```

### Step 4: Open in Browser

🌐 **Navigate to: http://localhost:3000**

## Verification Checklist

✅ **Check all services are running:**

1. **Backend Health:** http://localhost:5000/api/health
   - Should return: `{"status":"healthy"}`

2. **AI Service Health:** http://localhost:5001/api/health
   - Should return: `{"status":"healthy"}`

3. **Frontend:** http://localhost:3000
   - Should show NutriSeva homepage

## Complete Workflow

1. ✅ **Sign Up**
   - Click "Get Started"
   - Enter name, email, password
   - Check email for OTP
   - Enter OTP to verify

2. ✅ **Complete Onboarding**
   - Personal details (name, gender, DOB, height, weight)
   - Medical information (conditions, allergies)
   - Preferences (diet type, cuisine, meal frequency)

3. ✅ **View Dashboard**
   - See AI-generated meal recommendations
   - Mark meals as eaten/skipped
   - View health overview

## Troubleshooting

### Port Already in Use
```powershell
# Find and kill process on port 5000
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

### MongoDB Connection Error
- Check `MONGODB_URI` in `.env`
- Verify IP is whitelisted in MongoDB Atlas
- Check internet connection

### AI Service Not Responding
- Ensure AI service is running on port 5001
- Check `AI_SERVICE_URL` in backend `.env`
- Verify MongoDB connection in AI service `.env`

### Frontend Can't Connect to Backend
- Verify `NEXT_PUBLIC_API_URL=http://localhost:5000` in `frontend/.env.local`
- Check backend is running
- Check CORS settings in backend

### No Meal Recommendations
- Ensure AI service is running
- Check dishes exist in database (run seed script)
- Check browser console for errors

## Quick Commands Reference

```powershell
# Backend
cd backend
npm run dev          # Start development server
node scripts/seedDishes.js  # Seed sample data

# AI Service
cd ai-service
python app.py        # Start AI service

# Frontend
cd frontend
npm run dev          # Start frontend
```

## Stopping Services

Press `Ctrl + C` in each terminal to stop the services.

---

**🎉 You're all set! Happy coding!**

