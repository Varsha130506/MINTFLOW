<div align="center">

# 💰 MINTFLOW

### Take Control of Your Money. Plan With Clarity.

A self-contained, educational 30-day personal finance planning application built with React and TypeScript.

Track spending, manage budgets, monitor savings goals, and explore financial decisions through interactive simulations.

**No bank connections. No unnecessary complexity. Just clearer financial planning.**

</div>

---

## 📌 Overview

MINTFLOW is an interactive personal finance planning application designed to help users understand their day-to-day spending, upcoming financial commitments, and savings progress.

It provides a structured 30-day planning environment where users can record transactions, monitor budgets, manage savings goals, and simulate financial decisions before applying them.

The application works entirely within the browser using local storage.

> MINTFLOW is an educational planning tool, not a financial adviser or banking application.

---

## ✨ Key Features

### 📊 1. Financial Overview
- Available cash and income tracking.
- Expense and savings allocation summaries.
- Reserved financial commitments.
- Daily safe-to-spend estimate.
- Historical cash-flow data and projections.

### 💳 2. Transaction Management
- Record income, expenses, and savings transfers.
- Filter transactions by date and category.
- Maintain an organised financial activity history.

### 📈 3. Budget Management
- Categorised expense tracking.
- Compare actual spending against budget benchmarks.
- Monitor spending patterns throughout the planning period.

### 🎯 4. Savings Goals
- Create and track savings contributions.
- Monitor progress against demo savings goals.
- Maintain accurate cash allocation without artificially changing total cash.

### 📅 5. Financial Commitments
- Reserve cash for upcoming bills.
- Track pending financial obligations.
- Convert paid commitments into recorded expenses without double-counting.

### 🧪 6. Decision Studio
Simulate financial decisions before confirming them.

Supported scenarios include:
- Purchases.
- Subscriptions.
- Unexpected expenses.
- Additional income.
- Savings contributions.

### ❤️ 7. Financial Health Indicator
An educational 0–100 indicator calculated using:
- Financial forecasts.
- Savings progress.
- Spending pace.
- Daily spending allowance.

This is not a credit score or financial prediction.

### 🤖 8. Minti – Financial Companion
An optional, rule-based companion that:
- Answers a limited set of questions.
- Uses information from the current demo plan.
- Directs users to relevant application screens.

Minti does not use external AI services or provide financial advice.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | User interface development |
| TypeScript | Type-safe application development |
| Vite 8 | Development server and production builds |
| Browser localStorage | Client-side data persistence |
| Node.js Test Runner | Automated testing |
| Oxlint | Code linting |
| npm | Dependency management |

---

## 🏗️ Application Architecture

MINTFLOW follows a client-side single-page application architecture.

### Core Components

| File | Responsibility |
|---|---|
| `src/App.tsx` | Navigation, forms and screen composition |
| `src/components/MintiCompanion.tsx` | Minti companion interface |
| `src/lib/finance.ts` | Financial calculations and validated state transitions |
| `src/lib/persistence.ts` | Local storage access and saved-data validation |

### Architecture Flow

```text
             USER
               |
               v
       REACT APPLICATION
               |
               v
          App.tsx
               |
       +-------+-------+
       |       |       |
       v       v       v
    Overview Budget Transactions
       |       |       |
       +-------+-------+
               |
               v
         Finance Logic
         finance.ts
               |
               v
        Persistence Layer
        persistence.ts
               |
               v
       Browser localStorage
```

The application has no backend, external banking integration, or network-based financial service.

---

## 🚀 Getting Started

### Prerequisites

- Node.js 20.19+ or 22.12+
- npm

### Installation

Clone the repository:

```bash
git clone <YOUR_REPOSITORY_URL>
```

Navigate into the project:

```bash
cd MINTFLOW
```

Install dependencies:

```bash
npm ci
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

---

## 🧪 Testing & Quality

MINTFLOW includes automated tests for its core functionality.

Run the test suite:

```bash
npm test
```

Run linting:

```bash
npm run lint
```

Create a production build:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

---

## 🔐 Data & Privacy

MINTFLOW uses browser `localStorage` for persistence.

- Financial data remains within the current browser on the current device.
- Data is not synchronised across devices.
- Data is not encrypted or backed up by the application.
- If browser storage is unavailable, changes remain available for the current session.
- Clearing browser storage removes the locally saved plan.

The application validates saved data before using it.

---

## ⚠️ Limitations

- Uses illustrative INR financial data.
- Includes a fixed 30-day demo calendar beginning October 1, 2026.
- Financial projections assume recent spending patterns continue.
- Does not connect to bank accounts.
- Does not perform real financial transactions.
- Does not provide personalised financial advice.
- Minti is rule-based, not an AI-powered adviser.

---

## 👩‍💻 Author

**Saivarsha H**

GitHub: [@Varsha130506](https://github.com/Varsha130506)

LinkedIn: [Saivarsha H](https://www.linkedin.com/in/saivarsha-h/)

---

<div align="center">

### 💚 Plan Smarter. Spend Mindfully. Save Better.

*Built to make everyday financial planning clearer and more accessible.*

</div>
