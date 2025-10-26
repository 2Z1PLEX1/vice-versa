# vice-versa

Automated Twitter/X engagement system for crypto communities.

## Features
- Multi-account management
- Automated posting (templates, bytes, smart comments)
- Comment & follow automation
- Proxy rotation
- Browser fingerprinting
- Rate limiting & health monitoring

## Tech Stack
- **Backend**: Python 3.11+, FastAPI, Playwright, Celery
- **Frontend**: React, Vite
- **Database**: SQLite (PostgreSQL ready)
- **Queue**: Redis

## Setup

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## Project Status
🚧 In development