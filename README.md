<div align="center">

# ❌⭕✨ Tic-Tac-Toe v6 with AI ✨⭕❌

### *Play against an unbeatable Minimax AI — or with a friend. On Impossible mode, the AI never loses.*

![Tic-Tac-Toe](https://img.shields.io/badge/❌⭕_Tic--Tac--Toe-v6-0B1220?style=for-the-badge)
![Project 02](https://img.shields.io/badge/100+_AI_Projects-Project_#02-0B1220?style=for-the-badge)
![Minimax](https://img.shields.io/badge/AI-Minimax_Unbeatable-16A67A?style=for-the-badge)
![Boards](https://img.shields.io/badge/Boards-3×3_to_15×15-8B5CF6?style=for-the-badge)
![No Login](https://img.shields.io/badge/No_Login-✅-16A67A?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

**On Impossible mode the AI never loses — the best you can do is draw.** 🤖

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-aryancodes--dev.github.io-0B1220?style=for-the-badge)](https://aryancodes-dev.github.io/tic-tac-toe-ai/)
[![GitHub](https://img.shields.io/badge/GitHub-aryancodes--dev-181717?style=for-the-badge&logo=github)](https://github.com/aryancodes-dev/tic-tac-toe-ai)
[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-aryancodes--dev.github.io-0B1220?style=for-the-badge)](https://aryancodes-dev.github.io/)

</div>

---

## 📑 Table of Contents

- [✨ What is Tic-Tac-Toe v6?](#-what-is-tic-tac-toe-v6)
- [🎯 What v6 Does — Everything Included](#-what-v6-does--everything-included)
- [🆕 Added in v6 — Board Sizes](#-added-in-v6--board-sizes)
- [🤖 The AI — How It Thinks](#-the-ai--how-it-thinks)
- [🚀 How to Use](#-how-to-use)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [🔒 Privacy & Honest Limits](#-privacy--honest-limits)
- [🤝 Contributing](#-contributing)
- [💜 Credits](#-credits)

---

## ✨ What is Tic-Tac-Toe v6?

<div align="center">

| ❌ | ⭕ | 🤖 | 👥 |
|:---:|:---:|:---:|:---:|
| **You (X)** | **AI / Friend (O)** | **Minimax AI** | **2-Player Mode** |

</div>

**Play Tic-Tac-Toe against an unbeatable Minimax AI, or with a friend — with difficulty levels, scoreboard, and a clean modern UI.**

```
❌ | ⭕ | ❌
---------
⭕ | ❌ | ⭕
---------
❌ | ⭕ | ❌    →  Draw! The AI never loses on Impossible. 🤖
```

> **No login needed. Works as a website AND as an installable app (PWA).** 📱

---

## 🎯 What v6 Does — Everything Included

<div align="center">

| Feature | What it does |
|:---|:---|
| 🤖 **Vs AI mode** | Easy, Medium, **Impossible (Minimax)** |
| 👥 **Vs Friend mode** | 2 players on one phone |
| 📏 **Board sizes** | 3×3, 4×4, 5×5, 6×6, 9×9, 12×12, **15×15** — change anytime, a new game starts |
| 🏆 **Win length** | 3 in a row on 3×3, 4 on 4×4, 5 on 5×5 and bigger (15×15 is Gomoku-style, 5 in a row) |
| 💡 **Hint** | Ask the AI for its best move |
| ↩️ **Undo** | Take back your last move |
| 🔥 **Streaks** | Win streaks, tracked live |
| 📊 **Scoreboard** | X wins, Draws, O wins — with **winning-line highlight** |
| 📜 **History** | Your past games, saved on your phone |
| ⌨️ **Keyboard 1–9** | Works on 3×3 only (on bigger boards, tap the square) |
| 📱 **PWA** | Installable app, works offline |
| 🐍 **Python version** | Included, with the same Minimax brain |

</div>

---

## 🆕 Added in v6 — Board Sizes

| Board | Win length | AI |
|:---:|:---:|:---|
| **3×3** | 3 in a row | Perfect Minimax — **unbeatable** 🤖 |
| **4×4** | 4 in a row | Strong heuristic |
| **5×5** | 5 in a row | Strong heuristic |
| **6×6** | 5 in a row | Strong heuristic |
| **9×9** | 5 in a row | Strong heuristic |
| **12×12** | 5 in a row | Strong heuristic |
| **15×15** | 5 in a row | Strong heuristic — Gomoku-style |

> Cells shrink automatically so **15×15 still fits on a phone screen** with no sideways scroll. 📱

---

## 🤖 The AI — How It Thinks

<div align="center">

| Difficulty | How it plays |
|:---|:---|
| 😊 **Easy** | Random moves |
| 🙂 **Medium** | 50% best Minimax move |
| 😤 **Hard** | 85% best Minimax move, 15% mistake |
| 💀 **Impossible** | **100% best Minimax move — never loses** |

</div>

### Big-Board AI (4×4 and bigger)

Perfect Minimax on 15×15 would hang a phone — so on bigger boards the AI uses a **strong heuristic** instead:

```
1. Win      →  take the winning move
2. Block    →  block your win
3. Open 4   →  build an open four
4. Open 3   →  build an open three
5. Centre   →  take the centre
```

> **Honest limit:** on 3×3, Impossible is perfect Minimax. On 4×4 and bigger, it's the heuristic above — strong, but not mathematically perfect. That's the honest limit, so the game never hangs your phone. 🤖

### Kept from v5 (nothing removed)
- ✅ Vs AI: Easy, Medium, Impossible (Minimax)
- ✅ Vs Friend: 2 players on one phone
- ✅ Scoreboard: X wins, Draws, O wins, with winning-line highlight
- ✅ Website AND installable app (PWA)
- ✅ Python version with the same Minimax brain
- ✅ Custom favicon (`favicon.svg`)

---

## 🚀 How to Use

| Step | What to do |
|:---:|---|
| **1** | 🌐 Open the [live demo](https://aryancodes-dev.github.io/tic-tac-toe-ai/) |
| **2** | 🤖 Pick a mode — **Vs AI** or **Vs Friend** |
| **3** | 😤 Pick a difficulty — Easy, Medium, Hard, or **Impossible** |
| **4** | 📏 Pick a board size — 3×3 to 15×15 |
| **5** | ❌ Tap a square — you are **X**, you go first |
| **6** | 🏆 Win, draw, or lose — check the scoreboard, try again |

### Run It Locally

```bash
# Open index.html in any browser, or:
python3 -m http.server 8000
# then open http://localhost:8000

# Python version
python tic_tac_toe.py
```

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|:---:|:---|
| 🌐 **Web** | HTML5, CSS3, JavaScript |
| 🤖 **AI** | Minimax algorithm (3×3) + heuristic engine (bigger boards) |
| 📱 **PWA** | Manifest (`manifest.json`) + Service Worker (`sw.js`) |
| 🐍 **Python** | `tic_tac_toe.py` — same Minimax brain, in Python |
| 🌐 **Hosting** | GitHub Pages |

</div>

---

## 📁 Project Structure

```
❌⭕ tic-tac-toe-ai/
│
├── 🏠 index.html            # Main site — board, modes, scoreboard
├── 🎨 style.css             # All styling — clean modern UI
├── ⚙️ app.js                # All logic — Minimax, heuristic, boards, scores
├── 🐍 tic_tac_toe.py        # Python version — same Minimax brain
├── 🖼️ favicon.svg           # Custom favicon
├── 📱 manifest.json         # PWA manifest
├── ⚙️ sw.js                 # Service worker (offline + install)
├── 📣 POSTING_KIT.md        # Posting kit for the 100+ AI Projects series
└── 📖 README.md             # You are here ✨
```

---

## 🔒 Privacy & Honest Limits

- 🔑 **No login, no server** — everything runs on your device
- 📵 **Works offline** — play anywhere, no internet needed
- 💾 **Scores stay on your phone** — nothing is uploaded

> **Honest limit:** on 3×3, Impossible is perfect Minimax and never loses. On 4×4 and bigger, the AI uses a strong heuristic (win → block → open 4 → open 3 → centre) because perfect Minimax on 15×15 would hang a phone. That's the honest limit — strong, fast, and fair.

---

## 🤝 Contributing

Found a smarter heuristic for big boards? A better UI idea?

> Open an issue or a pull request — **real improvements only, no fake features.** ❌⭕

---

## 💜 Credits

<div align="center">

### Built with 💜 by

## **[Aryan Kumar Shah](https://github.com/aryancodes-dev)**
### *Aspiring Software Developer*

### Project #02 of the 100+ AI Projects Series

[![GitHub](https://img.shields.io/badge/GitHub-aryancodes--dev-181717?style=for-the-badge&logo=github)](https://github.com/aryancodes-dev)
[![YouTube](https://img.shields.io/badge/YouTube-@aryancodes__dev-FF0000?style=for-the-badge&logo=youtube)](https://www.youtube.com/@aryancodes_dev)
[![Portfolio](https://img.shields.io/badge/Portfolio-aryancodes--dev.github.io-0B1220?style=for-the-badge)](https://aryancodes-dev.github.io/)

📧 **Email:** arynkmrshh@gmail.com

---

❌⭕ *On Impossible, the best you can do is draw. Can you?* 🤖

**⭐ If you beat the AI on Medium, star this repo! ⭐**

</div>
