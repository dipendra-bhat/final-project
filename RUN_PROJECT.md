# 🚀 NutriSeva - Complete Project Run Guide

## Prerequisites Check

Before starting, ensure you have:

- ✅ **Node.js** v18+ installed (`node --version`)
- ✅ **Python** 3.9+ installed (`python --version`)
- ✅ **MongoDB Atlas** account or local MongoDB
- ✅ **Git** installed (optional, for cloning)

## Step 1: Project Setup

### 1.1 Navigate to Project Directory

```powershell
cd "D:\Projects\2025_Proper Project\Nutriseva"
```

### 1.2 Install Backend Dependencies

```powershell
cd backend
npm install
```

**Expected output:** Should see packages being installed without errors.

### 1.3 Install Frontend Dependencies

```powershell
cd ..\frontend
npm install
```

### 1.4 Install AI Service Dependencies

```powershell
cd ..\ai-service
pip install -r requirements.txt
```

## Step 2: Environment Configuration

### 2.1 Backend Environment Setup

1. **Copy environment template:**
   ```powershell
   cd ..\backend
   copy .env.example .env
   ```

2. **Edit `.env` file** with your actual values:

   **Required:**
   ```env
   MONGODB_URI=your-mongodb-connection-string
   JWT_SECRET=your-random-secret-key
   OTP_SECRET=your-random-otp-secret
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASS=your-gmail-app-password
   ```

   **Optional but Recommended:**
   ```env
   OPENWEATHER_API_KEY=your-openweather-key
   WHATSAPP_PROVIDER=webjs
   VAPID_PUBLIC_KEY=your-vapid-public-key
   VAPID_PRIVATE_KEY=your-vapid-private-key
   ```

### 2.2 Generate VAPID Keys (for Push Notifications)

```powershell
cd backend
node scripts/generateVapidKeys.js
```

Copy the generated keys to your `.env` file.

### 2.3 Frontend Environment Setup

```powershell
cd ..\frontend
```

Create `.env.local` file:
```env
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_OPENWEATHER_API_KEY=your-openweather-key
```

### 2.4 AI Service Environment Setup

```powershell
cd ..\ai-service
```

Create `.env` file:
```env
MONGODB_URI=your-mongodb-connection-string
PORT=5001
```

## Step 3: Database Setup

### 3.1 MongoDB Atlas Setup

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a cluster (Free tier is fine)
3. Get connection string
4. Add your IP to whitelist
5. Update `MONGODB_URI` in `.env` files

### 3.2 Seed Sample Data (Optional)

```powershell
cd backend
node scripts/seedDishes.js
```

This will add sample Indian dishes to your database.

**Or import from Excel:**
```powershell
node scripts/importExcelData.js import ..\datasets\your_dishes.xlsx
```

### 3.3 Auto‑Generate Datasets (Optional)

```powershell
# Generate ~2000 synthetic Indian dishes into datasets/indian_dishes.xlsx/.csv/.json
node backend/scripts/generateDishesDataset.js --count=2000 --out=datasets/indian_dishes.xlsx

# Generate human nutrient requirements (ages 1..100, both genders)
node backend/scripts/generateNutrientRequirements.js --out=datasets/nutrient_requirements.xlsx
```

## Step 4: Run the Application

### 4.1 Start Backend Server

**Open Terminal 1 (PowerShell):**
```powershell
cd "D:\Projects\2025_Proper Project\Nutriseva\backend"
npm run dev
```

**Expected output:**
```
✅ MongoDB connected
🚀 Server running on port 5000
```

**If you see WhatsApp QR code:**
- Scan it with WhatsApp on your phone
- Wait for "✅ WhatsApp Client is ready!"

### 4.2 Start AI Service

**Open Terminal 2 (PowerShell):**
```powershell
cd "D:\Projects\2025_Proper Project\Nutriseva\ai-service"
python app.py
```

**Expected output:**
```
 * Running on http://0.0.0.0:5001
```

### 4.3 Start Frontend

**Open Terminal 3 (PowerShell):**
```powershell
cd "D:\Projects\2025_Proper Project\Nutriseva\frontend"
npm run dev
```

**Expected output:**
```
  ▲ Next.js 14.0.4
  - Local:        http://localhost:3000
```

## Step 5: Access the Application

### 5.1 Open in Browser

Navigate to: **http://localhost:3000**

### 5.2 Test the Flow

1. **Sign Up:**
   - Click "Get Started"
   - Enter name, email, password
   - Check email for OTP
   - Enter OTP to verify

2. **Complete Onboarding:**
   - Personal details (name, gender, DOB, height, weight)
   - Medical information (conditions, allergies)
   - Preferences (diet type, cuisine, meal frequency)

3. **View Dashboard:**
   - See AI-generated meal recommendations
   - Mark meals as eaten/skipped
   - View health overview

## Step 6: Verify Everything Works

### 6.1 Backend Health Check

Open: **http://localhost:5000/api/health**

Should return: `{"status":"healthy"}`

### 6.2 AI Service Health Check

Open: **http://localhost:5001/api/health**

Should return: `{"status":"healthy"}`

### 6.3 Test API Endpoints

```powershell
# Test backend
curl http://localhost:5000/api

# Test AI service
curl http://localhost:5001/api/health
```

## Common Issues & Solutions

### Issue 1: MongoDB Connection Error

**Error:** `MongoDB connection error`

**Solution:**
- Check `MONGODB_URI` in `.env`
- Verify IP is whitelisted in MongoDB Atlas
- Check internet connection

### Issue 2: Port Already in Use

**Error:** `Port 5000 is already in use`

**Solution:**
```powershell
# Find process using port 5000
netstat -ano | findstr :5000

# Kill the process (replace PID)
taskkill /PID <PID> /F

# Or change PORT in .env
```

### Issue 3: WhatsApp QR Code Not Showing

**Error:** No QR code appears

**Solution:**
- Wait a few seconds (Puppeteer needs time to start)
- Check console for errors
- Install Puppeteer: `npm install puppeteer`
- Try: `npm install puppeteer --save`

### Issue 4: Module Not Found Errors

**Error:** `Cannot find module 'xxx'`

**Solution:**
```powershell
# Reinstall dependencies
cd backend
rm -r node_modules
npm install

# Or for frontend
cd ..\frontend
rm -r node_modules
npm install
```

### Issue 5: AI Recommendations Not Working

**Error:** 503 Service Unavailable

**Solution:**
- Ensure AI service is running on port 5001
- Check `AI_SERVICE_URL` in backend `.env`
- Verify dishes exist in database (run seed script)
- Check AI service logs for errors

### Issue 6: Email Not Sending

**Error:** Email OTP not received

**Solution:**
- Verify Gmail App Password (not regular password)
- Enable "Less secure app access" or use App Password
- Check `EMAIL_USER` and `EMAIL_PASS` in `.env`
- Check spam folder

### Issue 7: Frontend Build Errors

**Error:** TypeScript or build errors

**Solution:**
```powershell
cd frontend
npm run build
# Check error messages
npm install --save-dev @types/node
```

## Development Workflow

### Making Changes

1. **Backend changes:** Auto-reloads with nodemon
2. **Frontend changes:** Hot reload in browser
3. **AI service changes:** Restart manually

### Stopping Services

Press `Ctrl + C` in each terminal to stop services.

## Production Deployment

### Backend (Render/Railway/AWS)

1. Set environment variables
2. Deploy: `npm start`
3. Ensure MongoDB Atlas is accessible

### Frontend (Vercel/Netlify)

1. Set `NEXT_PUBLIC_API_URL` to production backend
2. Deploy via Git or CLI

### AI Service (Railway/Heroku)

1. Set environment variables
2. Deploy Python service
3. Update `AI_SERVICE_URL` in backend

## Project Structure

```
NutriSeva/
├── backend/          # Node.js API (Port 5000)
│   ├── .env          # Environment variables
│   ├── server.js     # Main server file
│   └── routes/       # API routes
├── frontend/         # Next.js App (Port 3000)
│   ├── .env.local    # Frontend env vars
│   └── app/          # Next.js pages
├── ai-service/       # Python Flask (Port 5001)
│   ├── .env          # AI service env vars
│   └── app.py        # Flask app
└── datasets/         # Excel/CSV data files
```

## Quick Commands Reference

```powershell
# Backend
cd backend
npm run dev          # Start development server
npm start            # Start production server
node scripts/seedDishes.js  # Seed sample data

# Frontend
cd frontend
npm run dev          # Start dev server
npm run build        # Build for production
npm start            # Start production server

# AI Service
cd ai-service
python app.py        # Start AI service

# Generate Keys
node backend/scripts/generateVapidKeys.js
```

## Next Steps

1. ✅ All services running
2. ✅ Test user registration
3. ✅ Complete onboarding
4. ✅ View dashboard
5. ✅ Test meal recommendations
6. ✅ Add more dishes via Excel
7. ✅ Configure WhatsApp (optional)
8. ✅ Set up push notifications (optional)

## Getting Help

- **WhatsApp Setup:** See `WHATSAPP_SETUP.md`
- **Push Notifications:** See `PUSH_NOTIFICATIONS_SETUP.md`
- **Excel Import:** See `datasets/EXCEL_TEMPLATE.md`
- **Full Documentation:** See `README.md`

## Success Checklist

- [ ] All dependencies installed
- [ ] Environment variables configured
- [ ] MongoDB connected
- [ ] Backend running on port 5000
- [ ] AI service running on port 5001
- [ ] Frontend running on port 3000
- [ ] Can access http://localhost:3000
- [ ] Can register new user
- [ ] Can receive OTP email
- [ ] Can complete onboarding
- [ ] Can see meal recommendations

**🎉 You're all set! Happy coding!**

