# XpenceX — AI-Powered Expense Tracker

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_%7C_Firestore-FFCA28?logo=firebase&logoColor=black)
![Gemini](https://img.shields.io/badge/Google_Gemini-API-8E75B2?logo=googlegemini&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

XpenceX lets you record expenses the way you'd tell a friend: type or say *"spent 250 taka on lunch"*, or snap a photo of a receipt, and a Gemini-powered assistant turns it into a categorised expense. Budgets, reports, Excel import/export and daily reminders cover the rest.

**🔗 Live demo:** [xpence-x-ai-powered-expense-tracker.vercel.app](https://xpence-x-ai-powered-expense-tracker.vercel.app)
<sub>The public demo runs without a Gemini key, so AI features show a "not enabled" message there. Run it locally with your own key to try them (see [Getting started](#getting-started)).</sub>

---

## Features

| | Feature | How it works |
|---|---|---|
| 💬 | **AI assistant** | Chat in English, Bangla or a mix. The assistant decides whether you're logging an expense or asking for advice, fixes misheard words, and maps the expense to one of your categories. |
| 🎙️ | **Voice input** | Record a short voice note in the chat; Gemini transcribes it and extracts the expense. |
| 🧾 | **Receipt scanning** | Take or upload a photo of a receipt; Gemini reads the title, amount, date and category. |
| ✍️ | **Manual entry** | A classic form for adding expenses. |
| 📊 | **Dashboard & reports** | Spending by category (pie chart) and month-by-month totals (bar chart). |
| 🎯 | **Monthly budget** | Set a budget and get a warning when an expense would push you over it. |
| 📁 | **Excel import / export** | Export all expenses to `.xlsx`, or import a spreadsheet with a review step before saving. |
| 🔔 | **Daily reminder** | Optional browser notification if you haven't logged anything today. |
| 🌍 | **Multi-currency** | BDT by default; USD, EUR, GBP, INR and more. |
| 🌙 | **Dark mode** | Works in light and dark themes. |
| 🔐 | **Private by design** | Username + password sign-in (Firebase Auth). Firestore security rules make every expense readable and writable only by its owner. |

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite 6 |
| Styling & UI | Tailwind CSS 4, Motion (animations), Lucide icons |
| Charts | Recharts |
| Auth & database | Firebase Authentication, Cloud Firestore |
| AI | Google Gemini via `@google/genai` (text, audio and image input) |
| Files | SheetJS (`xlsx`) for Excel import/export |
| Hosting | Vercel |

## How it works

```
 Text / voice / receipt photo
             │
             ▼
   Gemini (structured JSON)  ──►  { title, amount, category, date }
             │                         │
             ▼                         ▼
     Advice / answer            Saved to Firestore (per-user, rule-protected)
                                       │
                                       ▼
                     Dashboard · Reports · Budget warnings · Excel export
```

## Project structure

```
src/
├── App.tsx                  # Auth gate, tab navigation, reminders
├── firebase.ts              # Firebase app, Auth and Firestore setup
├── constants.tsx            # Currencies and default categories
├── types.ts                 # Shared TypeScript types
├── components/
│   ├── AIChat.tsx           # Chat, voice recording and receipt upload
│   ├── AddExpense.tsx       # Manual entry + receipt scan
│   ├── Dashboard.tsx        # Overview, budget progress, category chart
│   ├── Expenses.tsx         # Expense list with search, category filter and delete
│   ├── Reports.tsx          # Monthly and category charts
│   ├── Profile.tsx          # Budget, currency, reminders, Excel import/export
│   ├── ExcelImportReview.tsx
│   ├── BudgetWarningModal.tsx
│   ├── Auth.tsx
│   └── Layout.tsx
└── services/
    ├── geminiService.ts     # Gemini prompts for text, audio and receipts
    ├── excelService.ts      # XLSX export and parsing
    └── notificationService.ts
firestore.rules              # Per-user security rules
```

## Getting started

**Prerequisites:** Node.js 20+ and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/Ishmam0Ahmed/XpenceX-AI-Powered-Expense-Tracker.git
cd XpenceX-AI-Powered-Expense-Tracker
npm install
cp .env.example .env.local      # then set GEMINI_API_KEY in .env.local
npm run dev                     # http://localhost:3000
```

The app connects to the Firebase project in `firebase-applet-config.json`. To use your own, create a Firebase project with Email/Password sign-in and Firestore enabled, replace that file with your web-app config, and deploy `firestore.rules`.

| Script | What it does |
|---|---|
| `npm run dev` | Start the dev server on port 3000 |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Type-check with `tsc --noEmit` |

## Security notes

- The Firebase web config is public by design; access to data is controlled by `firestore.rules`.
- The Gemini key is read on the client, which is fine for local use. For a public deployment with AI enabled, move the Gemini calls behind a small server or serverless function so the key never reaches the browser.

## Author

**Ishmam Ahmed** — B.Sc. in Computer Science and Engineering (Data Science), East West University, Dhaka

## License

Released under the [MIT License](LICENSE).
