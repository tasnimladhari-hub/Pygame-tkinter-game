# Pygame-tkinter-game
<<<<<<< HEAD
# Pygame-tkinter-game
=======
# 💄 GlamQuiz v2 — KIKO Stealth Shopping Game

A Python desktop quiz game where you play as a girl sneaking makeup into her basket
at KIKO Milano while the store worker isn't looking! 🛍️✨


| Feature | Details |
|---|---|
| 🔐 Authentication | Register & login with username/password |
| 📊 Player Dashboard | Stats: best score, rank, games played, recent history |
| 🎮 3 Difficulty Levels | Easy / Medium / Hard — worker gets faster each level |
| 🛍️ KIKO Stealth Game | Answer questions to grab products before worker catches you |
| 🎨 Cartoon Characters | Hand-drawn style girl + worker patrol character |
| ✨ Animations | Sparkles, confetti, shake effects, vision cone, screen fades |
| ✅ Input Validation | Full validation on all auth fields |

---

## Project Structure

```
glamquiz_v2/
├── main.py           ← Admin Panel (CustomTkinter)
├── run_game.py       ← Launch the game
├── config.py         ← DB connection
├── auth.py           ← Login, register, validation, stats
├── glamquiz_v2.sql   ← Full database schema + sample data
├── pages/
│   ├── products.py   ← Admin: CRUD products
│   ├── questions.py  ← Admin: CRUD questions (now with level!)
│   └── scores.py     ← Admin: view scores (level + products won)
    ── users.py   
|
|── game.py       ← Full KIKO stealth game
```

---

## Installation

### Step 1 — Install dependencies
```bash
pip install customtkinter mysql-connector-python pygame
```

### Step 2 — Start XAMPP
- Open XAMPP Control Panel
- Start **Apache** and **MySQL**

### Step 3 — Setup database
- Go to `http://localhost/phpmyadmin`
- Click **SQL** tab
- Paste the entire contents of `glamquiz_v2.sql`
- Click **Go**

### Step 4 — Run

**Admin Panel:**
```bash
python main.py
```

**Game:**
```bash
python run_game.py
```

---

## How to Play

### 🔐 Login / Register
- Create an account with username, display name and password
- All fields are validated (length, format, duplicates)

### 📊 Dashboard
- See your stats: best score, rank, games played, products won
- View global leaderboard
- Choose to play or logout

### 🎮 Level Select
- **Level 1 — Easy:** Slow worker, 5 seconds per question
- **Level 2 — Medium:** Faster worker, 3.5 seconds
- **Level 3 — Hard:** Fast worker, 2.3 seconds

### 🛍️ In the KIKO Store
- **Arrow keys** — move your girl around the store
- **SPACE** — grab a product (opens quiz question)
- **Answer A/B/C/D** — click the correct answer fast!
- **Worker vision cone** — if she's looking at you while you're answering = CAUGHT 💔
- **P** — pause
- **Q** — quit to dashboard

### 🏆 Win Condition
- Grab ALL products on the shelf before losing all 3 lives
- Win a level → advance to next level
- Complete all 3 levels for the ultimate KIKO haul! 🛍️

---

## Controls Summary

| Key | Action |
|---|---|
| ← → ↑ ↓ | Move girl |
| SPACE | Grab nearest product |
| Click A/B/C/D | Answer quiz question |
| P | Pause / Resume |
| Q | Quit to Dashboard |

---

## Database Tables

| Table | Purpose |
|---|---|
| `users` | Player accounts (username, password hash, avatar) |
| `products` | Makeup products |
| `questions` | Quiz questions with difficulty level (1/2/3) |
| `scores` | Game results (score, level reached, products won) |
