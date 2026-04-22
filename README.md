# 🎓 University Complaint Management System
## Complete Beginner's Guide — Setup, Run & Deploy

---

## 📁 Folder Structure

```
complaint-system/
│
├── ml_model/                          # Python ML service
│   ├── train_model.py                 # Step-by-step training pipeline
│   ├── flask_api.py                   # Flask server that serves predictions
│   ├── university_complaint_triage_dataset.csv
│   └── saved_model/                   # Created after training
│       ├── severity_model.pkl
│       └── label_map.pkl
│
├── backend/                           # Node.js + Express API
│   ├── server.js                      # Entry point
│   ├── package.json
│   ├── .env.example                   # Copy to .env and fill in
│   ├── models/
│   │   ├── User.js                    # MongoDB User schema
│   │   └── Complaint.js               # MongoDB Complaint schema
│   ├── routes/
│   │   ├── auth.js                    # Login / Signup / Me
│   │   └── complaints.js              # CRUD + ML integration
│   └── middleware/
│       └── auth.js                    # JWT verification
│
└── frontend/                          # React app
    ├── package.json
    ├── public/
    │   └── index.html
    └── src/
        ├── index.js
        ├── App.js                     # Routing
        ├── styles.css                 # Global styles
        ├── context/
        │   └── AuthContext.js         # Login state shared globally
        ├── components/
        │   ├── Navbar.js
        │   └── Badges.js
        └── pages/
            ├── LoginPage.js
            ├── SignupPage.js
            ├── SubmitComplaint.js
            ├── StudentDashboard.js
            └── AdminPanel.js
```

---

## 🤖 ML Model Results (your dataset)

| Metric    | Low  | Medium | High |
|-----------|------|--------|------|
| Precision | 0.78 | 0.64   | 0.81 |
| Recall    | 0.87 | 0.64   | 0.67 |
| F1-Score  | 0.82 | 0.64   | 0.73 |
| **Overall Accuracy** | | **73.75%** | |

**Why 73.75%?** Medium-severity complaints are inherently ambiguous — they share
language with both Low and High. This is normal. See "Improvements" at the bottom
for ways to push accuracy higher.

---

## 🚀 How to Run Locally (Step by Step)

### Prerequisites
- Node.js ≥ 18  →  https://nodejs.org
- Python ≥ 3.10 →  https://python.org
- MongoDB       →  https://www.mongodb.com/try/download/community  (or use Atlas free tier)

---

### Step 1 — Train the ML model (do this once)

```bash
cd ml_model

# Install Python dependencies
pip install pandas scikit-learn flask flask-cors joblib

# Train the model — takes ~5 seconds
python train_model.py

# You should see: "Overall Accuracy: 73.75%"
# Two files will be created in saved_model/
```

---

### Step 2 — Start the ML Flask API

```bash
# Still in ml_model/
python flask_api.py

# → Running on http://localhost:5001
# Leave this terminal open!
```

Test it works:
```bash
curl -X POST http://localhost:5001/predict \
  -H "Content-Type: application/json" \
  -d '{"text": "Wi-Fi is down in the hostel and my exam is tomorrow!", "department": "Hostels"}'

# Expected: {"severity": "High", "confidence": 0.87, ...}
```

---

### Step 3 — Set up and start the Node.js backend

```bash
cd backend

# Install Node dependencies
npm install

# Create your .env file
cp .env.example .env

# Edit .env — set your MongoDB URI and a JWT secret
# Example for local MongoDB:
#   MONGO_URI=mongodb://localhost:27017/complaint_db
#   JWT_SECRET=pick_any_long_random_string_here

# Start the server
npm run dev    # uses nodemon for auto-reload on file save

# → Server running on http://localhost:5000
```

---

### Step 4 — Start the React frontend

```bash
cd frontend

# Install React dependencies
npm install

# Start development server
npm start

# → React app running on http://localhost:3000
# Browser opens automatically
```

---

### Step 5 — Create your first admin account

Option A — via signup page (easiest for beginners):
1. Go to http://localhost:3000/signup
2. Fill in your details
3. Change "Account type" dropdown to **Admin**
4. Sign up

Option B — via MongoDB directly (more secure in production):
```javascript
// In MongoDB shell or Compass:
db.users.updateOne(
  { email: "your@email.com" },
  { $set: { role: "admin" } }
)
```

---

## 🔄 How the Full Flow Works

```
Student submits form
        │
        ▼
POST /api/complaints  (Node.js)
        │
        ├─→ Validates input (express-validator)
        │
        ├─→ POST http://localhost:5001/predict  (Flask ML)
        │        │
        │        └─→ TF-IDF + Logistic Regression
        │             Returns: { severity: "High", confidence: 0.87 }
        │
        ├─→ Saves complaint + severity to MongoDB
        │
        └─→ Returns complaint to frontend
                │
                ▼
        Student sees: "Your complaint is classified as High severity"
        Admin sees:   New complaint with severity badge in their panel
```

---

## 🌐 Deployment Guide

### Deploy ML Model (Render — free tier)

1. Push `ml_model/` folder to a GitHub repo
2. Go to https://render.com → New → Web Service
3. Connect your repo
4. Settings:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `python flask_api.py`
   - **Environment:** Python 3
5. Create `ml_model/requirements.txt`:
   ```
   flask==3.0.0
   flask-cors==4.0.0
   scikit-learn==1.3.2
   joblib==1.3.2
   pandas==2.1.3
   ```
   **Important:** Run `train_model.py` locally, commit `saved_model/*.pkl` to git
   (or train in the build step — see note below)
6. Copy the Render URL, e.g. `https://complaint-ml.onrender.com`

> **Tip:** Add this to `render.yaml` to train on deploy if pkl files are too large:
> ```yaml
> buildCommand: pip install -r requirements.txt && python train_model.py
> ```

---

### Deploy Backend (Render or Railway)

**Render:**
1. New → Web Service → Connect backend folder
2. **Build:** `npm install`
3. **Start:** `node server.js`
4. Environment variables (add in Render dashboard):
   ```
   MONGO_URI      = mongodb+srv://user:pass@cluster.mongodb.net/complaint_db
   JWT_SECRET     = your_production_secret_here
   ML_SERVICE_URL = https://complaint-ml.onrender.com
   PORT           = 5000
   ```
5. Your backend URL: `https://complaint-api.onrender.com`

**MongoDB Atlas (free 512MB):**
1. https://cloud.mongodb.com → Create free cluster
2. Database Access → Add user with password
3. Network Access → Allow from anywhere (0.0.0.0/0)
4. Connect → Get your connection string

---

### Deploy Frontend (Vercel — easiest)

1. `npm run build` inside `frontend/` — creates `build/` folder
2. Install Vercel CLI: `npm i -g vercel`
3. Run `vercel` from `frontend/` and follow prompts
   OR drag the `build/` folder to https://vercel.com/new

4. Set environment variable in Vercel:
   ```
   REACT_APP_API_URL = https://complaint-api.onrender.com
   ```

5. Update `frontend/src/` — replace `/api/...` axios calls:
   ```javascript
   // In each page file, change:
   axios.get('/api/complaints')
   // To:
   axios.get(`${process.env.REACT_APP_API_URL}/api/complaints`)
   ```

6. Update backend CORS in `server.js`:
   ```javascript
   app.use(cors({ origin: 'https://your-app.vercel.app' }))
   ```

---

## 🔐 Security Best Practices

| Practice | Why it matters |
|----------|----------------|
| Never commit `.env` to Git | Your DB password and JWT secret must stay secret |
| Add `.env` to `.gitignore` | Prevents accidental exposure |
| Use bcrypt for passwords | One-way hash — even DB admins can't see passwords |
| JWT expires in 7 days | Limits damage if a token is stolen |
| Input validation everywhere | Prevents malformed data and injection attacks |
| Role-based route guards | Students can't access admin endpoints |

---

## 💡 Improvements to Try Next

### Accuracy improvements
1. **Try Random Forest** — often beats Logistic Regression on tabular/text data:
   ```python
   from sklearn.ensemble import RandomForestClassifier
   # Replace LogisticRegression with RandomForestClassifier(n_estimators=200)
   ```

2. **Try SVM** — excellent for text classification:
   ```python
   from sklearn.svm import LinearSVC
   ```

3. **Use BERT / sentence-transformers** — state-of-the-art NLP (harder, but powerful):
   ```bash
   pip install sentence-transformers
   ```

4. **Collect more training data** — 800 rows is small; 5,000+ would push accuracy above 85%

### Feature improvements
- Email notifications when complaint status changes (use Nodemailer)
- File upload attachments with complaints (use Multer + Cloudinary)
- Export complaints to Excel/CSV (use ExcelJS)
- Pagination for the admin table (large volumes)
- Search complaints by keyword

### Code quality
- Add unit tests with Jest (frontend) and Mocha/Chai (backend)
- Add API rate limiting (`express-rate-limit`)
- Add request logging (`morgan`)
- Use TypeScript for better code reliability

---

## 🐛 Common Errors & Fixes

| Error | Fix |
|-------|-----|
| `Cannot connect to MongoDB` | Check `MONGO_URI` in `.env`, ensure Mongo is running |
| `JWT secret missing` | Add `JWT_SECRET` to `.env` |
| `ML service unavailable` | Start `flask_api.py` before the Node server |
| `CORS error in browser` | Check the `origin` value in `server.js` cors config |
| `Module not found` | Run `npm install` in the correct folder |
| `Port already in use` | Kill the process: `lsof -ti:5000 | xargs kill` |
| `Model not found` | Run `python train_model.py` first |
