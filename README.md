# ⚡ Objection Slayer — Sales Training App

A gamified sales objection training platform with flip cards, spaced repetition, leaderboards, and user accounts.

---

## Stack

| Layer    | Tech                                         |
|----------|----------------------------------------------|
| Frontend | React 18, Vite, Zustand, Framer Motion       |
| Backend  | Node.js, Express                             |
| Database | SQLite (via better-sqlite3) — zero config    |
| Auth     | JWT + bcrypt                                 |
| SRS      | SM-2 spaced repetition algorithm             |

---

## Quick Start

### 1. Clone / unzip the project

```
objection-slayer/
  backend/
  frontend/
```

### 2. Start the backend

```bash
cd backend
npm install
npm start
# API running at http://localhost:3001
```

For development with auto-reload:
```bash
npm run dev
```

### 3. Start the frontend

```bash
cd frontend
npm install
npm run dev
# App at http://localhost:5173
```

---

## Environment Variables

Create `backend/.env` for production:

```env
PORT=3001
JWT_SECRET=your-super-secret-key-change-this
```

---

## Features

### 🃏 Flip Card Training
- 5 levels × 6 cards = 30 objection scenarios
- 3D card flip with tilt physics
- Level-based unlocking (XP gated)

### 🧠 Spaced Repetition (SM-2)
- Cards resurface based on your performance
- Ease factor adapts to your difficulty with each card
- Daily review queue with due count badge

### 🎮 Gamification
- XP system with animated progress bar
- Streak tracking with combo bursts
- Particle effects on card rating
- Level complete celebrations
- 11 unlockable achievements

### 🏆 Leaderboards
- All-time XP rankings
- Weekly XP (resets Sunday)
- Best streak hall of fame

### 👤 User Accounts
- Register / login with JWT auth
- Progress saved server-side
- Profile page with stats and achievements

---

## API Endpoints

| Method | Path                    | Auth | Description              |
|--------|-------------------------|------|--------------------------|
| POST   | /auth/register          | No   | Create account           |
| POST   | /auth/login             | No   | Sign in, get JWT         |
| GET    | /auth/me                | Yes  | Current user info        |
| GET    | /progress               | Yes  | Full progress + SRS data |
| POST   | /progress/rate          | Yes  | Rate a card              |
| POST   | /sessions/start         | Yes  | Start a session          |
| POST   | /sessions/end           | Yes  | End a session            |
| GET    | /review/due             | Yes  | Cards due for review     |
| GET    | /leaderboard/alltime    | Yes  | All-time XP board        |
| GET    | /leaderboard/weekly     | Yes  | Weekly XP board          |
| GET    | /leaderboard/streak     | Yes  | Best streak board        |
| GET    | /profile/:username      | Yes  | User profile             |
| PATCH  | /profile                | Yes  | Update avatar            |

---

## Extending the App

### Adding new objection cards
Edit `frontend/src/data/levels.js` — add cards to any level's `cards` array.

### Adding new levels
Add a new entry to the `LEVELS` array in both the frontend data file. Set `unlockAt` to the required XP.

### Adding new achievements
1. Add to `ACHIEVEMENTS` in `frontend/src/data/levels.js`
2. Add check logic in `backend/srs.js` → `checkAchievements()`

### Production deployment
1. Build the frontend: `cd frontend && npm run build`
2. Serve `frontend/dist` as static files from Express (or Nginx)
3. Set `JWT_SECRET` env var to a strong random string
4. SQLite DB is stored as `backend/game.db` — back this up

---

## Database Schema

- **users** — accounts
- **user_stats** — XP, streaks, accuracy, weekly XP
- **card_progress** — per-card SRS state (ease factor, interval, next review)
- **sessions** — session history
- **achievements** — earned achievements per user
