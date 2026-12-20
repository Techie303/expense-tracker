# LedgerLeaf — Personal Expense Tracker

A clean, beginner-friendly full-stack web application for tracking personal income, expenses, budgets, and reports.

## Live Preview

- **Live App (Vercel):** https://expense-tracker-frontend-six-chi.vercel.app
- **Backend API Health Check (Render):** https://expense-tracker-uitx.onrender.com/api/health
- **Source Code:** https://github.com/Techie303/expense-tracker
- **Database:** MongoDB Atlas (`expense-tracker-cluster`)

## Tech Stack

- **Frontend:** React + Vite + Tailwind CSS + Lucide Icons + Recharts
- **Backend:** Node.js + Express + Mongoose + bcryptjs + JWT (HTTP-only cookies) + Helmet + Rate Limiting
- **Database:** MongoDB Atlas

## Features

- Secure user registration, login, logout, and HTTP-only cookie sessions
- Financial dashboard with Total Balance, Total Income, Total Expenses, Expense Overview chart, Monthly Spending chart, and Recent Transactions
- Full transaction history with add, edit, delete, search, date range, category, and type filters
- Built-in and custom per-user categories with monthly budget progress tracking
- Reports with 3M / 6M / 12M summaries, savings rate, category breakdown, and monthly summary table
- Settings persisted in MongoDB (name, currency, monthly budget goal)
- Responsive layout across desktop, tablet, and mobile

## Running Locally

### 1. Start the Backend

```bash
cd backend
cp .env.example .env
# Add your real MongoDB Atlas MONGODB_URI and a strong JWT_SECRET to .env
npm install
npm run dev
```

The backend runs at `http://localhost:5001`. Check `http://localhost:5001/api/health` to confirm it is running.

### 2. Start the Frontend

In a second terminal window:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

The frontend runs at `http://localhost:5173`.
