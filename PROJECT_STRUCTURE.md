# NutriSeva Project Structure

```
NutriSeva/
├── backend/                    # Node.js + Express API
│   ├── models/                # MongoDB models
│   │   ├── User.js
│   │   ├── OTPToken.js
│   │   ├── Dish.js
│   │   └── MealPlan.js
│   ├── routes/                # API routes
│   │   ├── auth.js           # Authentication
│   │   ├── users.js          # User management
│   │   ├── meals.js          # Meal plans
│   │   ├── recommendations.js # AI recommendations
│   │   ├── notifications.js  # Notifications & cron jobs
│   │   ├── reports.js        # Health reports
│   │   └── health.js         # Health check
│   ├── services/             # Business logic
│   │   ├── notificationService.js
│   │   └── nutrientCalculator.js
│   ├── middleware/           # Express middleware
│   │   ├── auth.js
│   │   └── rateLimiter.js
│   ├── utils/                # Utility functions
│   │   └── validation.js
│   ├── scripts/              # Seed scripts
│   │   └── seedDishes.js
│   ├── server.js             # Express app entry point
│   ├── package.json
│   └── .env                   # Environment variables
│
├── frontend/                  # Next.js frontend
│   ├── app/                   # Next.js App Router
│   │   ├── layout.tsx
│   │   ├── page.tsx          # Home page
│   │   ├── globals.css
│   │   ├── auth/              # Auth pages
│   │   │   ├── login/
│   │   │   └── signup/
│   │   ├── dashboard/         # Main dashboard
│   │   └── onboarding/        # Onboarding flow
│   ├── lib/                   # Utilities
│   │   └── api.ts            # API client
│   ├── components/            # React components (to be created)
│   ├── package.json
│   ├── next.config.js
│   ├── tailwind.config.js
│   └── tsconfig.json
│
├── ai-service/                # Python Flask AI service
│   ├── app.py                # Flask app
│   ├── requirements.txt
│   └── .env
│
├── datasets/                  # Data files
│   └── README.md
│
├── docs/                      # Documentation (optional)
│
├── README.md                  # Main README
├── SETUP.md                   # Setup instructions
├── CONTRIBUTING.md            # Contribution guidelines
└── .gitignore
```

## Key Components

### Backend (Node.js)
- **Authentication**: JWT-based with OTP verification
- **Database**: MongoDB with Mongoose ODM
- **Notifications**: Email (Nodemailer) + WhatsApp (Twilio)
- **Scheduling**: Node-Cron for automated emails/reports
- **API**: RESTful API with Express

### Frontend (Next.js)
- **Framework**: Next.js 14 with App Router
- **Styling**: TailwindCSS
- **State**: React hooks (can add Zustand/Redux later)
- **Charts**: Recharts for nutrition visualization
- **Forms**: React Hook Form

### AI Service (Python)
- **Framework**: Flask
- **Optimization**: OR-Tools for meal planning
- **Data**: NumPy/Pandas for calculations
- **Database**: PyMongo for MongoDB access

## Data Flow

1. **User Registration** → Backend → MongoDB → Email OTP
2. **Onboarding** → Frontend → Backend API → MongoDB
3. **Meal Recommendation** → Frontend → Backend → AI Service → MongoDB → Backend → Frontend
4. **Meal Tracking** → Frontend → Backend → MongoDB
5. **Notifications** → Cron Job → Backend → Email/WhatsApp
6. **Reports** → Cron Job → Backend → Generate PDF → Email

## API Endpoints

### Auth
- `POST /api/auth/register` - Register user
- `POST /api/auth/login` - Login
- `POST /api/auth/send-otp` - Send OTP
- `POST /api/auth/verify-otp` - Verify OTP
- `GET /api/auth/me` - Get current user

### Users
- `PUT /api/users/profile` - Update profile
- `PUT /api/users/medical` - Update medical info
- `PUT /api/users/preferences` - Update preferences
- `PUT /api/users/onboarding` - Update onboarding progress

### Meals
- `GET /api/meals/plan/:date` - Get meal plan
- `POST /api/meals/plan` - Create meal plan
- `PUT /api/meals/mark-eaten` - Mark meal as eaten
- `PUT /api/meals/mark-skipped` - Mark meal as skipped

### Recommendations
- `POST /api/recommendations/generate` - Generate meal plan
- `POST /api/recommendations/regenerate-meal` - Regenerate specific meal

### Reports
- `GET /api/reports/weekly` - Get weekly report
- `GET /api/reports/monthly` - Get monthly report
- `GET /api/reports/download/:type` - Download PDF report

## Environment Variables

See `SETUP.md` for detailed environment variable configuration.

