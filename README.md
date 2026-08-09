# 🎓 AI Study Assistant

An all-in-one AI-powered study companion built as a single HTML file. No build step, no server required — just open and study!

![Made with React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Single File](https://img.shields.io/badge/Single%20File-HTML-E34F26?logo=html5&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📇 **Flashcards** | Create decks, study with **SM-2 spaced repetition**, 3D flip animations |
| 🧠 **Quiz Mode** | Auto-generate quizzes from flashcards or use **AI to generate** on any topic |
| ⏱️ **Pomodoro Timer** | Focus/Break cycles with SVG ring animation and sound alerts |
| 📝 **Notes** | Full note-taking with auto-save, search, and Markdown export |
| 💬 **AI Chat** | Chat with GPT to explain concepts, get examples, and study help |
| ⚙️ **Settings** | API key management, timer config, data backup/restore |
| 🌙 **Dark Mode** | Beautiful light/dark theme toggle with system preference detection |

## 🚀 Getting Started

### Option 1: Just open it!
1. Download `index.html`
2. Open it in your browser
3. Start studying!

### Option 2: GitHub Pages
1. Fork this repo
2. Go to **Settings → Pages → Source: main branch**
3. Your study assistant is live!

## 🔑 AI Features Setup (Optional)

AI Chat and AI Quiz generation require an OpenAI API key:

1. Get your key from [platform.openai.com](https://platform.openai.com)
2. Open the app → **Settings** → Paste your API key
3. Your key is stored **locally in your browser only**

> **Note:** All other features work without an API key!

## 💾 Data Storage

All data is stored in your browser's `localStorage`:
- Flashcard decks and cards
- Quiz history and scores
- Notes
- Study streaks and sessions
- Settings and preferences

Use **Settings → Export** to back up your data as JSON.

## 🎨 Design

- Warm, friendly color palette with amber/coral accents
- Glassmorphism card effects
- Smooth micro-animations throughout
- Fully responsive (desktop, tablet, mobile)
- CSS custom properties for easy theming

## 📦 Tech Stack

- **React 18** (via CDN)
- **Vanilla CSS** (embedded)
- **localStorage** for persistence
- **OpenAI API** for AI features
- **Web Audio API** for timer sounds
- **SM-2 Algorithm** for spaced repetition

## 📝 License

MIT License — feel free to use, modify, and share!

---

**Made with ❤️ for students everywhere**
