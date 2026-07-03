# IntelHub - OSINT Investigation Platform

> **Full-stack intelligence gathering and analysis platform with multi-source data fusion.**

## 🚀 Quick Start

### 1. Clone & Install
```bash
# Clone the repository
git clone https://github.com/AhmadHasssan9181/intelhub.git
cd intelhub

# Install frontend dependencies
cd frontendweb
npm install
cd ..

# Install backend dependencies
cd python-backend
pip install -r requirements.txt
```

### 2. Start All Services
```bash
cd frontendweb
start-all.bat
```

This single script automatically:
- ✅ Checks port availability (5000, 8080, 5173)
- ✅ Starts Python OSINT backend
- ✅ Starts Node proxy + Vite dev server
- ✅ Displays service status summary

### 3. Access Applications
| Service | URL |
|---------|-----|
| **Main Application** | http://localhost:8080 |
| **Vite Dev Server** | http://localhost:5173 |
| **Python API** | http://localhost:5000 |
| **OSINT Health Check** | http://localhost:5000/api/health |

### 4. Stop All Services
```bash
cd frontendweb
stop-all.bat
```

---

## 📁 Project Structure

```
intelhub/
├── frontendweb/                    # React + Vite Frontend
│   ├── server.js                   # Express proxy (port 8080)
│   ├── vite.config.js              # Vite configuration
│   ├── start-all.bat               # Unified startup script
│   ├── stop-all.bat                # Unified stop script
│   ├── README.md                   # Frontend documentation
│   ├── package.json
│   └── src/
│       └── components/
│           ├── App.jsx              # Main layout (sidebar, header)
│           ├── Dashboard.jsx        # Dashboard + OSINT panel (merged)
│           ├── CommandPalette.jsx   # Global search (Ctrl+K)
│           ├── MainLayout.jsx       # Route definitions
│           ├── XInvestigationScreen.jsx
│           ├── ScrapingPanels.jsx
│           └── SecondaryScreens.jsx
│
├── python-backend/                 # Python FastAPI Backend
│   ├── main.py                     # FastAPI entry point
│   ├── api/routes.py               # API endpoint definitions
│   ├── services/
│   │   ├── osint_executor.py       # OSINT tool orchestration
│   │   └── aggregator.py           # Result aggregation
│   ├── DEVELOPER_GUIDE.md          # Comprehensive dev docs
│   ├── INTEGRATION_GUIDE.md        # Integration docs
│   ├── setup_windows.bat           # Windows setup
│   ├── start-all.bat               # Backend startup
│   └── requirements.txt            # Python dependencies
│
├── PakistanMixedData20142018/      # Pakistan data source files
├── app/                           # Android app (future)
├── gradle/                        # Gradle wrapper
├── package-lock.json              # Root package lock
└── README.md                      # This file
```

---

## 🔧 Features

### 1. Unified Command Palette (Ctrl+K)
- **Auto-detects search types**: Email, Phone, Username, CNIC
- **Multi-source search**: Pakistan DB + Python OSINT backend
- **Recent searches**: Persisted to localStorage
- **Keyboard navigation**: Arrow keys, Enter, Escape

### 2. OSINT Investigation Panel (merged into Dashboard)
- **Email OSINT**: holehe, h8mail, breach.vip, ghunt
- **Phone OSINT**: phoneinfoga, truecaller, phone_parser
- **Username OSINT**: maigret, socialscan, blackbird, whatsmyname
- **CNIC Analysis**: CNIC decoding + Google dorking

### 3. Pakistan Database Integration
- Local PostgreSQL database for phone/CNIC lookups
- Real-time search via Express proxy
- Export results to CSV

### 4. Scraping Panels
- X (Twitter) scraping & investigation
- TikTok scraping
- Facebook scraping

### 5. Multi-Theme Support
- Dark mode (default)
- Light mode
- Midnight mode

---

## 🛠️ API Reference

### Pakistan DB API (via frontend proxy)
```
POST /api/search
Body: { "query": "search_term" }
Response: { "data": [{ phone, name, cnic, address }] }
```

### OSINT API (proxied to Python backend)
```
POST /api/osint/email
Body: { "email": "test@example.com" }

POST /api/osint/phone
Body: { "phone": "+923001234567" }

POST /api/osint/username
Body: { "username": "testuser" }

POST /api/osint/cnic
Body: { "cnic": "42101-1234567-1" }

GET /api/health
Response: { status, tools{}, cookies{}, redis }
```

---

## 🗄️ Database Setup

### PostgreSQL
```sql
-- Create database
CREATE DATABASE pakistan_mobile_db;

-- Connect
\c pakistan_mobile_db

-- Table: pakistan_mobile_data
-- Columns: col_1 (phone), col_3 (address), col_5 (name), col_7 (CNIC)
```

### Connection Config (frontendweb/server.js)
```javascript
const pool = new Pool({
  user: 'postgres',
  host: 'localhost',
  database: 'pakistan_mobile_db',
  password: 'admin',
  port: 5432,
});
```

---

## 🔍 Troubleshooting

### Port Already in Use
```bash
# Check what's using the port
netstat -ano | findstr :8080
netstat -ano | findstr :5000

# Kill the process
taskkill /PID <PID> /F

# Then restart
cd frontendweb
start-all.bat
```

### Python Backend Not Connecting
```bash
cd python-backend
python -m uvicorn main:app --reload --port 5000
```

### Database Connection Failed
- Ensure PostgreSQL service is running
- Verify `pakistan_mobile_db` database exists
- Check credentials in `frontendweb/server.js`

### Missing Dependencies
```bash
# Frontend
cd frontendweb
npm install

# Backend
cd python-backend
pip install -r requirements.txt
```

---

## 👥 Team Handoff Notes

### File Locations by Role

**Frontend Developers:**
- Main layout: `frontendweb/src/components/App.jsx`
- Dashboard + OSINT: `frontendweb/src/components/Dashboard.jsx`
- Command Palette: `frontendweb/src/components/CommandPalette.jsx`
- Routes: `frontendweb/src/components/MainLayout.jsx`
- Scraping: `frontendweb/src/components/ScrapingPanels.jsx`

**Backend Developers:**
- API routes: `python-backend/api/routes.py`
- OSINT executor: `python-backend/services/osint_executor.py`
- Aggregator: `python-backend/services/aggregator.py`
- Config: `python-backend/core/config.py`
- Models: `python-backend/models/schemas.py`

**DevOps:**
- Startup scripts: `frontendweb/start-all.bat`
- Stop scripts: `frontendweb/stop-all.bat`
- Env config: See `frontendweb/README.md`

### Key Architecture Decisions

1. **Unified Startup Scripts** - Prevents multiple terminal chaos
2. **Port Checking** - Prevents EADDRINUSE errors
3. **Merged OSINT Panel** - Single panel instead of duplicate
4. **Auto-Detect Search Types** - CommandPalette detects query patterns
5. **Express Proxy** - Bridges frontend to Python backend, handles CORS

---

## 📚 Documentation

- [Frontend README](frontendweb/README.md)
- [Developer Guide](python-backend/DEVELOPER_GUIDE.md)
- [Integration Guide](python-backend/INTEGRATION_GUIDE.md)

---

## 📝 License

Private - IntelHub Project

---

## 🤝 Contributing

This project is ready for team handover. All team members should:
1. Read `python-backend/DEVELOPER_GUIDE.md` first
2. Use `start-all.bat` for consistent startup
3. Report issues via GitHub issues