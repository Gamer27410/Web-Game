# ⚔️ BATTLE ARENA — 1v1 Duel Platform

A real-time multiplayer gaming platform featuring math battles and speed-clicking challenges.

## Features

- 🧮 **Math Battle** — Solve as many math problems as possible within 60 seconds.
- 🎯 **Speed Clicking** — Click on on-screen targets as quickly as possible within 60 seconds.
- ⚔️ **Duel System** — Send and accept duel invitations from online players.
- 🏆 **Leaderboard** — Track win statistics.
- 🔢 **3-2-1 Countdown** — Start the countdown once both players are ready.
- 👥 **Room Codes** — Play with a friend using a shared room code.

## Installation

```bash
# 1. Install dependencies
npm install

# 2. Start the server
npm start

# 3. Open in your browser
# http://localhost:3000
```

## How to Play

1. Enter your **first and last name**, then click **KIRISH** (Log In).
2. Choose a game mode in the **lobby** (Math Battle or Speed Clicking).
3. **Create a room** or **enter a room code**.
4. Once both players click **TAYYOR MAN** (I'm Ready), the countdown begins: 3-2-1 GO!
5. Score as many points as possible within 60 seconds.
6. View the results to see who won.

## Project Structure

```text
battle-arena/
├── server.js          ← Node.js + Express + WebSocket server
├── package.json       ← Dependencies
├── README.md          ← This file
└── public/
    ├── index.html     ← Frontend UI
    └── game.js        ← Frontend game logic
```

## Technology Stack

- **Backend:** Node.js, Express, ws (WebSocket)
- **Frontend:** Vanilla HTML, CSS, and JavaScript
- **Real-time Communication:** WebSocket (ws library)

## Running with Visual Studio Code

1. Open the project folder in VS Code.
2. Open the integrated terminal (Ctrl + backtick).
3. Run `npm install`.
4. Run `npm start`.
5. Open [http://localhost:3000](http://localhost:3000) in your browser.
6. Open two browser tabs to test multiplayer gameplay.
