# 💰 SpendWise — Expense Management System

> **A modern, lightweight personal finance and expense management web application engineered with React 18, Vite, Tailwind CSS, LocalStorage persistence, and an independent Node.js Express backend service.**

Designed for academic project assessment, portfolio demonstration, and college viva presentation.

---

## 📌 Architecture & Design Decisions

### 1. Browser LocalStorage Data Architecture
SpendWise utilizes modern **HTML5 LocalStorage** for client-side data persistence:
- **No external database configuration or database account required** (100% MongoDB-free).
- **Instant response times**: Real-time calculations and updates with zero database query latency.
- **Tenant Isolation**: All transaction, category, and budget records are partitioned in storage by the authenticated user's unique `userId`. Multiple user profiles can be created and switched between without data collision.
- **Data Persistence**: Data remains permanently saved in the browser across tab refreshes and browser restarts until explicitly cleared or deleted.
- **Privacy Notice**: LocalStorage data resides inside the user's specific browser. It does not automatically synchronize across different browsers or separate devices.
- **Security Note for Demonstration**: Passwords in LocalStorage are hashed with SHA-256 for academic demonstration. Because this runs entirely client-side, it is designed for university demo and educational evaluation, not for high-risk sensitive banking credentials.

### 2. Standalone Node.js & Express Backend
SpendWise retains an independent **Express REST API backend** configured for **Render**:
- Serves system health probes via `GET /api/health` with process uptime and metadata.
- Configured with environment variable `PORT` (listening dynamically on Render free-tier ports).
- Enforces production CORS whitelisting (`CLIENT_URL`) to allow the Vercel frontend origin.
- Provides standard category schemas and system information endpoints.

---

## 🛠️ Technology Stack & Deployment Targets

| Component | Technology | Deployment Platform |
|---|---|---|
| **Frontend** | React 18, Vite, Tailwind CSS, Lucide React, LocalStorage Engine | **Vercel** |
| **Backend** | Node.js, Express.js (ES Modules, CORS, Dotenv) | **Render** |
| **Source Control** | Git, GitHub | **GitHub (Public/Private)** |

---

## 🌟 Key Application Features

1. **User Authentication & Profiles**:
   - Register, login, edit profile, and logout.
   - User-level data isolation via `userId` scoping.
   - Multi-currency support (₹ INR, $ USD, € EUR, £ GBP).
2. **Interactive Financial Dashboard**:
   - Real-time stat cards: **Total Income**, **Total Expenses**, **Available Balance**, and **Savings Rate %**.
   - Live backend connectivity monitor (Render `/api/health` probe).
   - Timeframe filtering (*All Time*, *This Month*, *Last 30 Days*).
   - Expense category distribution progress bars and recent transactions.
3. **Income & Expense Management**:
   - Full CRUD operations with responsive modals.
   - Standard categories: *Salary, Freelance, Investment, Food, Shopping, Travel, Education, Healthcare, Bills, Entertainment, Other*.
   - Payment method recording: *UPI, Cash, Credit Card, Debit Card, Net Banking*.
4. **Transaction Ledger & Search**:
   - Real-time instant search across notes and categories.
   - Multi-condition filters: Transaction type, category, start date, and end date.
   - Multi-mode sorting (newest first, oldest first, highest amount, lowest amount).
5. **Monthly Budgets & Overrun Warnings**:
   - Set monthly spending targets per category.
   - Dynamic progress tracking against actual spending.
   - **Amber warning** when reaching $\ge 80\%$ of budget limit; **Red alert** when budget is exceeded.
6. **Analytics & Monthly Trends**:
   - 6-month or 12-month historical cashflow comparison.
   - Visual bar chart comparisons of inflows versus outflows.

---

## 📁 Repository Structure
```
SpendWise/
├── client/                     # Frontend Application (React 18 + Vite + Tailwind CSS)
│   ├── dist/                   # Production build artifact (verified)
│   ├── src/
│   │   ├── api/apiClient.js    # Axios instance for Render backend health checks
│   │   ├── components/         # Navbar, ProtectedRoute, TransactionModal, BudgetModal
│   │   ├── context/AuthContext # User session & LocalStorage authentication
│   │   ├── pages/              # Dashboard, Income, Expenses, Transactions, Budgets, Analytics, Profile, Login, Register
│   │   ├── utils/storage.js    # LocalStorage engine, CRUD methods & financial calculation algorithms
│   │   ├── utils/formatters.js # Currency (₹/$/€/£), date, and category badge styling
│   │   ├── App.jsx             # React Router DOM SPA routing
│   │   └── main.jsx & index.css# Tailwind base directives & Plus Jakarta Sans typography
│   ├── .env.example            # Frontend environment variable template (VITE_API_URL)
│   ├── vercel.json             # SPA catch-all rewrite rule for Vercel
│   ├── tailwind.config.js      # Charcoal & emerald green theme configuration
│   └── package.json
├── server/                     # Backend REST API Server (Node.js + Express)
│   ├── src/
│   │   └── server.js           # Express app bootstrap, CORS whitelist, /api/health endpoint
│   ├── .env.example            # Backend environment variable template (PORT, CLIENT_URL)
│   └── package.json
├── render.yaml                 # Infrastructure-as-code blueprint for Render Web Service
├── README.md                   # Project documentation
├── VIVA_QUESTIONS.md           # College assessment viva preparation guide
└── .gitignore                  # Git ignore rules for node_modules, .env, and dist
```

---

## 📐 Mathematical Calculation Engine Rules
1. **Total Income**: Sum of all `income` transactions belonging to the active user within the selected scope:
   $$\text{Total Income} = \sum \text{Income Amounts}$$
2. **Total Expenses**: Sum of all `expense` transactions:
   $$\text{Total Expenses} = \sum \text{Expense Amounts}$$
3. **Available Balance**:
   $$\text{Available Balance} = \text{Total Income} - \text{Total Expenses}$$
4. **Savings Rate**:
   $$\text{Savings Rate (\%)} = \begin{cases} \left(\frac{\text{Total Income} - \text{Total Expenses}}{\text{Total Income}}\right) \times 100, & \text{if Total Income} > 0 \\ 0, & \text{otherwise} \end{cases}$$
5. **Budget Progress**:
   $$\text{Budget Utilization (\%)} = \left(\frac{\text{Actual Category Spent}}{\text{Category Limit}}\right) \times 100$$
   - **Warning state**: When utilization is $\ge 80\%$ and $< 100\%$.
   - **Exceeded state**: When actual spent $>$ limit.

---

## 🚀 Local Setup & Installation (Windows CMD)

### Prerequisites
- **Node.js** (v18 or higher; v22 LTS tested)
- **npm** (v9 or higher)

### 1. Run the Express Backend
Open a Command Prompt (CMD) window:
```cmd
cd C:\Users\punee\OneDrive\Desktop\SpendWise\server
copy .env.example .env
npm install
npm start
```
The server will start on `http://localhost:5000`. You can test health at `http://localhost:5000/api/health`.

### 2. Run the React Frontend
Open a second Command Prompt (CMD) window:
```cmd
cd C:\Users\punee\OneDrive\Desktop\SpendWise\client
copy .env.example .env
npm install
npm run dev
```
Open your browser at `http://localhost:5173`.

---

## 🌐 Deployment Guide

### 1. Push to GitHub
1. Open Command Prompt in the project root:
   ```cmd
   cd C:\Users\punee\OneDrive\Desktop\SpendWise
   git init
   git add .
   git commit -m "feat: complete SpendWise LocalStorage and Express deployment setup"
   ```
2. Create a new repository on [GitHub](https://github.com/new) named `SpendWise`.
3. Push to your repository:
   ```cmd
   git branch -M main
   git remote add origin https://github.com/<your-username>/SpendWise.git
   git push -u origin main
   ```

### 2. Deploy Backend on Render
1. Go to [render.com](https://render.com) and click **New +** → **Web Service**.
2. Select your GitHub `SpendWise` repository.
3. Configure the service:
   - **Root Directory**: `server`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
4. Under **Environment Variables**:
   - `NODE_ENV`: `production`
   - `CLIENT_URL`: `*` (or your deployed Vercel frontend URL once available).
5. Click **Deploy Web Service**.
6. Copy your assigned Render URL (e.g. `https://spendwise-backend.onrender.com`).

### 3. Deploy Frontend on Vercel
1. Go to [vercel.com](https://vercel.com) and click **Add New** → **Project**.
2. Import your GitHub `SpendWise` repository.
3. In Project Configuration:
   - **Root Directory**: Click `Edit` and select `client`.
   - **Framework Preset**: `Vite`.
4. In **Environment Variables**:
   - `VITE_API_URL`: Your deployed Render backend URL followed by `/api` (e.g. `https://spendwise-backend.onrender.com/api`).
5. Click **Deploy**. Vercel will build the frontend and serve it globally on your `.vercel.app` domain.
