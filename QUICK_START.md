# NutriSeva Quick Start Guide

## 🚀 Get Started in 5 Minutes

### Step 1: Install Dependencies

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install

# AI Service
cd ../ai-service
pip install -r requirements.txt
```

### Step 2: Configure Environment

**Backend** (`backend/.env`):
```env
MONGODB_URI=your-mongodb-connection-string
JWT_SECRET=your-jwt-secret
OTP_SECRET=your-otp-secret
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-gmail-app-password
WHATSAPP_PROVIDER=webjs
```

**Frontend** (`frontend/.env.local`):
```env
NEXT_PUBLIC_API_URL=http://localhost:5000
```

### Step 3: Generate Push Notification Keys (Optional)

```bash
node backend/scripts/generateVapidKeys.js
```

Copy the keys to `backend/.env`:
```env
VAPID_PUBLIC_KEY=your-public-key
VAPID_PRIVATE_KEY=your-private-key
```

### Step 4: Import Excel Data (Optional)

If you have dishes in Excel format:

1. **Prepare Excel file** following `datasets/EXCEL_TEMPLATE.md`
2. **Import to MongoDB**:
   ```bash
   node backend/scripts/importExcelData.js import datasets/your_dishes.xlsx
   ```

Or use the sample CSV:
```bash
# Convert CSV to Excel first, or use the seed script
node backend/scripts/seedDishes.js
```

### Step 5: Start Services

**Terminal 1 - Backend**:
```bash
cd backend
npm run dev
```

**Terminal 2 - AI Service**:
```bash
cd ai-service
python app.py
```

**Terminal 3 - Frontend**:
```bash
cd frontend
npm run dev
```

### Step 6: Setup WhatsApp (Optional)

**For Development (Free)**:
1. Start backend server
2. Scan QR code shown in terminal
3. WhatsApp connected!

See `WHATSAPP_SETUP.md` for detailed options.

### Step 7: Access Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **AI Service**: http://localhost:5001

## 📊 Excel Data Format

### Quick Example

Create `datasets/dishes.xlsx` with these columns:

| Dish Name | Calories | Protein | Carbs | Fats | Ingredients | Diet Type | Regional Cuisine | Meal Type |
|-----------|----------|---------|-------|------|-------------|-----------|------------------|------------|
| Dal Tadka | 150 | 6 | 20 | 4 | lentils, onion, tomato | vegetarian | north-indian | lunch |
| Poha | 200 | 4 | 35 | 5 | flattened-rice, onion | vegetarian | maharastrian | breakfast |

See `datasets/EXCEL_TEMPLATE.md` for complete column list.

### Import Excel

```bash
node backend/scripts/importExcelData.js import datasets/dishes.xlsx
```

### Export to Excel

```bash
node backend/scripts/importExcelData.js export datasets/dishes_export.xlsx
```

## 🔧 Common Issues

### MongoDB Connection Error
- Check your `MONGODB_URI` in `.env`
- Ensure MongoDB Atlas IP whitelist includes your IP

### WhatsApp QR Code Not Showing
- Install puppeteer: `npm install puppeteer`
- Check console for errors

### Excel Import Fails
- Verify column names match template
- Check file format is `.xlsx`
- Ensure first row contains headers

### Push Notifications Not Working
- Generate VAPID keys: `node backend/scripts/generateVapidKeys.js`
- Add keys to `.env` file
- See `PUSH_NOTIFICATIONS_SETUP.md` for frontend setup

### AI Recommendations Not Working
- Ensure AI service is running on port 5001
- Check `AI_SERVICE_URL` in backend `.env`
- Verify dishes exist in database

## 📚 Next Steps

1. **Add More Dishes**: Import your Excel dataset
2. **Configure WhatsApp**: Choose provider (webjs for dev, API for production)
3. **Setup Push Notifications**: See `PUSH_NOTIFICATIONS_SETUP.md`
4. **Customize**: Update colors, branding in frontend
5. **Deploy**: See `SETUP.md` for production deployment

## 🆘 Need Help?

- **WhatsApp Setup**: See `WHATSAPP_SETUP.md`
- **Push Notifications**: See `PUSH_NOTIFICATIONS_SETUP.md`
- **Excel Format**: See `datasets/EXCEL_TEMPLATE.md`
- **Full Setup**: See `SETUP.md`
- **Project Structure**: See `PROJECT_STRUCTURE.md`
