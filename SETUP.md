# NutriSeva Setup Guide

## Prerequisites

1. **Node.js** (v18+)
2. **Python** (v3.9+)
3. **MongoDB Atlas** account (or local MongoDB)
4. **Twilio** account (for WhatsApp)
5. **OpenWeather API** key (optional, for weather)
6. **Firebase** account (for push notifications, optional)

## Step 1: Clone and Install Dependencies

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

## Step 2: Environment Configuration

### Backend (.env)

Copy `backend/env.example` to `backend/.env` and fill in:

```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/nutriseva
JWT_SECRET=your-super-secret-jwt-key
OTP_SECRET=your-otp-secret-key
EMAIL_HOST=smtp.gmail.com
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-gmail-app-password
TWILIO_ACCOUNT_SID=your-twilio-sid
TWILIO_AUTH_TOKEN=your-twilio-token
TWILIO_WHATSAPP_NUMBER=whatsapp:+14155238886
FRONTEND_URL=http://localhost:3000
AI_SERVICE_URL=http://localhost:5001
OPENWEATHER_API_KEY=your-api-key
PORT=5000
```

### Frontend (.env.local)

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_OPENWEATHER_API_KEY=your-api-key
```

### AI Service (.env)

Create `ai-service/.env`:

```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/nutriseva
PORT=5001
```

## Step 3: Database Setup

1. **MongoDB Atlas**:
   - Create a cluster
   - Get connection string
   - Add to `.env` files

2. **Import Sample Data** (optional):
   ```bash
   # Use MongoDB Compass or mongoimport to add sample dishes
   # See datasets/README.md for data structure
   ```

## Step 4: Run the Application

### Terminal 1: Backend
```bash
cd backend
npm run dev
```
Backend runs on `http://localhost:5000`

### Terminal 2: AI Service
```bash
cd ai-service
python app.py
```
AI Service runs on `http://localhost:5001`

### Terminal 3: Frontend
```bash
cd frontend
npm run dev
```
Frontend runs on `http://localhost:3000`

## Step 5: Test the Application

1. Open `http://localhost:3000`
2. Sign up with email
3. Verify OTP
4. Complete onboarding
5. View dashboard with meal recommendations

## Step 6: Adding Sample Dishes

Use MongoDB Compass or create a script to add sample dishes:

```javascript
// Example dish document
{
  "name": "Dal Tadka",
  "nutrition": {
    "calories": 150,
    "protein": 6,
    "carbs": 20,
    "fats": 4
  },
  "dietType": "vegetarian",
  "regionalCuisine": "north-indian",
  "mealType": "lunch",
  "ingredients": ["lentils", "onion", "tomato"]
}
```

## Troubleshooting

### Backend won't start
- Check MongoDB connection string
- Verify all environment variables are set
- Check port 5000 is not in use

### OTP not sending
- Verify email credentials (use Gmail App Password)
- Check Twilio credentials for WhatsApp
- Check rate limits

### AI recommendations failing
- Ensure AI service is running
- Check MongoDB connection from AI service
- Verify dishes exist in database

## Production Deployment

1. **Backend**: Deploy to Render, Railway, or AWS
2. **Frontend**: Deploy to Vercel or Netlify
3. **AI Service**: Deploy to Railway, Heroku, or AWS
4. Update environment variables in production
5. Set up MongoDB Atlas production cluster
6. Configure CORS for production domains

## Next Steps

- Add more dishes to the database
- Configure cron jobs for scheduled emails
- Set up Firebase for push notifications
- Add more regional cuisines
- Implement OCR for medical reports

