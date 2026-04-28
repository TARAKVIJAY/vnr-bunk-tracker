# 🎯 BunkMeter — VNR VJIET Attendance Tracker

A production-ready, full-stack attendance calculator for VNR VJIET students.
Scrapes live data from `automation.vnrvjiet.ac.in` using Puppeteer and displays
attendance stats, bunk allowance, and a leave planner.

**Credentials are NEVER stored.** They exist only in the Puppeteer session scope.

---

## 📁 Project Structure

```
vnr-bunk-tracker/
├── src/
│   ├── server.js          ← Express app (entry point)
│   ├── scraper.js         ← Puppeteer automation
│   ├── portalConfig.js    ← All URLs + selectors (update here if portal changes)
│   └── logger.js          ← Winston structured logger
├── public/
│   └── index.html         ← Complete frontend (HTML/CSS/JS)
├── scripts/
│   └── postinstall.js     ← Post-npm-install setup
├── logs/                  ← Auto-created at runtime
├── package.json
├── render.yaml            ← 1-click Render deployment config
├── .env.example           ← Copy to .env for local dev
├── .gitignore
└── README.md
```

---

## 🚀 Deploy to Render (1-click)

### Method A: Blueprint (Recommended)

1. Push this project to a GitHub repository
2. Go to [render.com](https://render.com) → **New** → **Blueprint**
3. Connect your GitHub account and select the repository
4. Render reads `render.yaml` and auto-configures everything
5. Click **Apply** → deployment starts automatically

**Total time: ~5 minutes**

### Method B: Manual Web Service

1. Push to GitHub
2. Go to [render.com](https://render.com) → **New** → **Web Service**
3. Connect your GitHub repo
4. Configure:
   - **Name:** `vnr-bunk-tracker`
   - **Runtime:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Plan:** Free
5. Add Environment Variables:
   | Key | Value |
   |-----|-------|
   | `NODE_ENV` | `production` |
   | `PORT` | `10000` |
   | `LOG_LEVEL` | `info` |
   | `PUPPETEER_SKIP_CHROMIUM_DOWNLOAD` | `false` |
6. Click **Create Web Service**

---

## 💻 Run Locally

```bash
# 1. Clone / download the project
cd vnr-bunk-tracker

# 2. Install dependencies (downloads ~170MB Chromium on first run)
npm install

# 3. Copy env file
cp .env.example .env

# 4. Start
npm start
# → http://localhost:3000

# Development (auto-reload)
npm run dev
```

**Requirements:** Node.js ≥ 18

---

## ⚙️ How It Works

```
Browser → POST /attendance → Express → Puppeteer
                                           │
                               ┌───────────┴───────────────┐
                               │  Headless Chromium         │
                               │  1. Open login page        │
                               │  2. Fill credentials       │
                               │  3. Navigate → Attendance  │
                               │  4. Parse table rows       │
                               │  5. Navigate → Holidays    │
                               │  6. Count holiday rows     │
                               │  7. Close browser          │
                               └───────────────────────────┘
                                           │
                                    Return JSON
                                           │
                               Frontend renders dashboard
```

---

## 🔧 Updating Portal Selectors

If the college portal's HTML changes, edit **`src/portalConfig.js`** only:

```js
// Column indices (zero-based) for the attendance table
cols: {
  subjectName: 1,    // ← adjust if columns shift
  conducted:   3,    // ← "Periods Conducted" column
  attended:    4,    // ← "Periods Attended" column
},

// Login field selectors
LOGIN: {
  usernameField: '#txtUserName',  // ← update if id changes
  passwordField: '#txtPassword',
  submitButton:  '#btnLogin',
}
```

---

## 📐 Calculations

| Metric | Formula |
|--------|---------|
| Attendance % | `(attended / conducted) × 100` |
| Max bunks | Increment until `(attended / (conducted + n)) < 75%` |
| Classes to 75% | Increment until `((att + n) / (con + n)) ≥ 75%` |
| Leave simulation | `(attended / (conducted + leave)) × 100` |

---

## 🔒 Security

- Credentials used **only** within the Puppeteer session — discarded on `browser.close()`
- No database, no credential logging
- Rate limited: **10 requests / 15 min** per IP
- `helmet.js` security headers
- `trust proxy` enabled for Render's reverse proxy
- Input length validation and type checking

---

## 🐛 Troubleshooting

| Problem | Fix |
|---------|-----|
| "Login failed: Invalid credentials" | Verify login works directly on the portal |
| Attendance shows 0 subjects | Portal HTML changed — update `SELECTORS` in `portalConfig.js` |
| Timeout errors | Portal is slow; retry after a minute |
| Puppeteer launch fails on Linux | See Linux deps below |
| Render deploy fails | Check build logs; ensure Node ≥ 18 in `engines` |

### Linux dependencies (if self-hosting)
```bash
sudo apt-get install -y \
  libnss3 libatk1.0-0 libatk-bridge2.0-0 libcups2 \
  libdrm2 libxkbcommon0 libxcomposite1 libxdamage1 \
  libxfixes3 libxrandr2 libgbm1 libasound2
```

---

## 📝 API Reference

### `POST /attendance`
**Body:**
```json
{ "username": "22071A0501", "password": "yourpassword" }
```
**Response:**
```json
{
  "attended": 320,
  "conducted": 400,
  "holidays": 12,
  "percentage": 80.0,
  "maxBunks": 20,
  "periodsNeeded": 0,
  "subjects": [
    { "name": "Cloud Computing", "attended": 42, "conducted": 50, "percentage": 84 }
  ]
}
```

### `GET /health`
```json
{ "status": "ok", "uptime": 3600, "node": "v20.0.0" }
```

---

Built for VNR VJIET students. Use responsibly 🎓
