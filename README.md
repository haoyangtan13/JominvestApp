# JomInvest

**A beginner-friendly investing simulator for Malaysian students, built around Bursa Malaysia (KLSE) stocks.**

[![Live demo](https://img.shields.io/badge/demo-jominvestapp1.vercel.app-000?logo=vercel)](https://jominvestapp1.vercel.app)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tests](https://img.shields.io/badge/tests-Vitest-6E9F18?logo=vitest&logoColor=white)

JomInvest lets first-time investors practise with **RM 10,000 of virtual cash**, learn the vocabulary as they go, and get plain-language guidance from an AI coach — without risking real money.

> 🔗 **Try it:** https://jominvestapp1.vercel.app

<!-- TODO: add 2–3 screenshots or a short GIF here, e.g. docs/dashboard.png -->

## Features

| Area | What it does |
|---|---|
| **Risk-profile quiz** | Short questionnaire that assigns an investor persona and tailors the experience |
| **Trading simulator** | Buy/sell KLSE stocks with virtual cash, track holdings, average cost, realised P&L and simulated dividends |
| **Live market data** | Pulls Bursa Malaysia quotes on load; falls back to a bundled snapshot when offline |
| **Watchlist & stock details** | Charts, key figures and news/sentiment for each stock |
| **AI coach & chatbot** | Gemini-powered explanations and recommendations, proxied through a server so no API key reaches the browser |
| **Learning hub** | Bite-sized lessons with XP and levels, plus inline “learn this term” pop-ups |
| **Wealth projector** | Compound-growth calculator with monthly step-ups and student goal presets |
| **Bilingual** | English and Bahasa Melayu |

## Tech stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind-style utility classes, Radix UI / shadcn components, Recharts
- **Backend:** Vercel serverless functions (`api/`) sharing one request handler with a Cloudflare Worker (`worker/`)
- **AI:** Google Gemini, with automatic model fallback
- **Testing:** Vitest (simulator maths, wealth projector, API routes, market data, AI service)

## Architecture

```
Browser (React SPA)
   │  fetch /api/*
   ▼
Vercel functions  ──or──  Cloudflare Worker      ← same handler code (worker/src/index.ts)
   │                         │
   ├─ /api/stocks    → Bursa quotes (Yahoo Finance)
   ├─ /api/news      → market news
   ├─ /api/sentiment → Gemini sentiment
   └─ /api/ai        → Gemini coach / chatbot
```

Money is stored as integer **sen** in the simulator to avoid floating-point rounding errors. Progress is saved in the browser (`localStorage`), so no account is needed.

## Getting started

```bash
npm install
npm run dev        # http://localhost:5173
npm test           # run the Vitest suite
```

Without a backend the app runs on the bundled KLSE snapshot. To enable live quotes and the AI coach:

| Variable | Where | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | Vercel / Worker env | Google Gemini API key (server-side only) |
| `ALLOWED_ORIGIN` | Vercel / Worker env | CORS origin allowed to call the API |
| `VITE_API_BASE_URL` | `.env` (optional) | Point the frontend at a separate Worker URL |

Refresh the offline snapshot with `node scripts/fetch-klse-snapshot.mjs`.

## Project structure

```
api/        Vercel serverless routes
worker/     Cloudflare Worker (shared API logic)
scripts/    KLSE snapshot generator
src/
  components/   Screens (Dashboard, Portfolio, Watchlist, EducationalHub, …)
  lib/          Simulator + wealth-projector logic (unit tested)
  services/     Market data and AI clients
  data/         Stock snapshot and lessons
```

## Disclaimer

JomInvest is an educational project. Nothing in the app is financial advice, and all trades are simulated.

## Author

**Tan Hao Yang** — [@haoyangtan13](https://github.com/haoyangtan13)

UI originally prototyped in Figma ([design file](https://www.figma.com/design/dco8l60kgNdfe6wQn2ugYt/Fintech-App-UI-Design)).
