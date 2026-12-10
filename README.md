<div align="center">

# ⚡ LivePoll

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen?style=for-the-badge&logo=github)](https://alfredang.github.io/livepoll/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2024-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

**Real-time interactive polling for audiences, classrooms & events.**

[Live Demo](https://alfredang.github.io/livepoll/) · [Report Bug](https://github.com/alfredang/livepoll/issues) · [Request Feature](https://github.com/alfredang/livepoll/issues)

</div>

---

## Screenshot

![Home](screenshots/home.png)

| Create Poll | Join Poll | Mobile |
|:-----------:|:---------:|:------:|
| ![Create](screenshots/create.png) | ![Join](screenshots/join.png) | ![Mobile](screenshots/home_mobile.png) |

> 🌐 **[Try it live →](https://alfredang.github.io/livepoll/)**

---

## About

**LivePoll** is a Mentimeter-inspired live polling platform that lets hosts create interactive polls and audiences respond in real-time. Watch bar charts animate live as votes come in. Join with a 6-digit room code or QR scan. Zero setup for participants — just open the link.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎯 **Live Voting** | Real-time results update as participants vote |
| 🔢 **Room Codes** | Join with a 6-digit code or scan QR |
| 📊 **Animated Charts** | Smooth bar chart animations on every vote |
| 📱 **Mobile-First** | Fully responsive — works on any device |
| 🎨 **Bold Design** | Editorial dark theme with electric lime accent |
| 🔗 **URL Join** | Share a direct link `?join=123456` |
| 🧭 **Multi-Question** | Create polls with multiple questions |
| ↕️ **Drag to Reorder** | Reorder questions and options by dragging their handles |
| ☑️ **Multiple Answers** | Per-question setting — let voters pick more than one option |
| ➕ **Add Options Live** | Host adds an option (e.g. Team C) to the running question; votes cast so far are kept |
| 👥 **Live Presence** | See participant count in real-time |
| ✅ **Answer Highlight** | Your choice highlighted in results |
| 🔐 **Google Sign-In** | Optional login to save polls to your account |
| 📋 **My Polls Dashboard** | View all your past polls, results & vote data |

---

## 🕹️ How to Use

### As a Host
1. Click **"Create a Poll"**
2. Enter your poll title and add questions with options
3. Drag the **⠿** handle on a question card to reorder questions, or the handle on an option row to reorder that question's options
4. Tick **"Multiple answers"** on any question to let voters select more than one option
5. Click **"Launch Poll"** — get a room code + QR
6. Share the code with your audience
7. Click **"Start Poll"** when ready
8. Click **"Show Results"** to reveal votes, **"Next →"** for the next question

Use **Copy results link** during a poll to open the live chart in a browser or on a projector. Anyone with the link can view aggregate results as votes arrive, including before you reveal results on the voting screen. The voting QR still opens the participant view. After the poll ends, the results link shows the final question.

Use **+ Add option** (top right of the host screen and the results link) when another team or choice turns up mid-session: it suggests the next name (Team A, Team B → Team C), adds it to the current question, and every voter's screen shows it at once. Votes already cast are kept.

Use **↺ Reset poll** (top right of the host screen and the results link) to clear every vote before the next class. It asks you to confirm, keeps the room code, QR code and questions, and reopens an ended poll on its first question. People already in the room can vote again straight away.

### As a Participant
1. Go to the live URL or enter the room code
2. Wait for the host to start
3. Tap your answer — see live results after the host reveals them
4. On a **multiple-answer** question, tap every option that applies, then press **Submit**

> On multiple-answer questions each bar shows the share of **voters** who picked that option, so the percentages can add up to more than 100%.

---

## 📁 File Structure

```
livepoll/
├── index.html                  # Single-page app shell (all screens)
├── css/
│   └── style.css               # DM Sans + DM Serif Text, dark editorial theme
├── js/
│   ├── config.js               # Firebase configuration
│   ├── sync.js                 # Firebase real-time wrapper + auth
│   ├── poll.js                 # Poll CRUD, vote logic & user polls
│   ├── charts.js               # Animated bar chart renderer
│   └── app.js                  # Screen management & event handling
├── tests/
│   └── test_livepoll.py        # Playwright E2E test suite (24 tests)
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Actions → GitHub Pages
├── CLAUDE.md                   # AI agent project commands
└── README.md
```

---

## 🚀 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| **Auth** | Firebase Authentication (Google Sign-In) |
| **Real-time** | Firebase Realtime Database |
| **Typography** | DM Serif Text + DM Sans (Google Fonts) |
| **QR Codes** | QRCode.js (CDN) |
| **Testing** | Playwright (Python) |
| **CI/CD** | GitHub Actions |
| **Hosting** | GitHub Pages |

---

## 🛠️ Local Development

```bash
git clone https://github.com/alfredang/livepoll.git
cd livepoll

# Serve locally
python3 -m http.server 8080
# or: npx serve -l 8080

# Open http://localhost:8080
```

### Running Tests

```bash
pip install playwright
playwright install chromium

python3 .claude/test-app/scripts/with_server.py \
  --server "python3 -m http.server 8080" --port 8080 \
  -- python3 tests/test_livepoll.py
```

---

## 🔥 Firebase Setup

1. Create a project at [Firebase Console](https://console.firebase.google.com)
2. Add a Web App → copy the config into `js/config.js`
3. Enable **Realtime Database** → Start in test mode
4. Enable **Authentication** → Sign-in method → Enable **Google**
5. Add your domain to **Authorized domains** (e.g. `yourdomain.github.io`)
6. Deploy and you're live!

---

## 🤖 Acknowledgements

Built with [OpenClaw](https://openclaw.ai) — AI-powered personal agent platform.

Inspired by [Mentimeter](https://mentimeter.com).

---

## 📄 License

MIT

### Projector view for participants

When a participant screen (`?join=<code>`: waiting, vote, voted, results) is shown on a screen 1100 px or wider, a **Scan to join** panel on the right shows the QR code, the room code and the join link, so the room can scan straight from the projector. Phones do not show the panel.

### Trainer link

`?results=<code>` is the trainer link: live bar chart, **+ Add option** (for example Team C, Team D; votes already cast are kept; in a multi-question poll it offers to add the option to every question), **← Prev / Next question →** for a multi-question poll (every phone follows), and **↺ Reset poll** (clears every vote and returns to question 1; keeps the code and QR).

A participant who has answered stays on *Answer submitted* while others join or vote; the vote screen redraws only when the question or its options change.
