# FinLens — Finance Dashboard v2

A clean, interactive finance dashboard built as a **single-file HTML/React application** — no build tools, no npm install.

## 🚀 Setup

```bash
# Just open directly:
open index.html

# Or serve locally (recommended for localStorage):
npx serve .
# then visit http://localhost:3000
```

---

## 📐 Tech Stack

| Layer | Choice | Why |
|---|---|---|
| UI | React 18 (CDN) | Component model, hooks, no build step |
| Charts | Recharts 2.8 | Area, Bar, Pie with custom tooltips |
| Styling | Vanilla CSS + custom properties | Full dark/light theme, zero dependencies |
| State | React hooks (useState, useMemo, useCallback) | Clean, no overkill |
| Persistence | localStorage | Data survives page refresh |
| Fonts | DM Serif Display + DM Sans | Premium editorial feel |

---

## ✅ Features — Mapped to Requirements

### 1. Dashboard Overview
- **4 Summary cards**: Net Balance, Income, Expenses, Savings Rate — each with % change vs previous month
- **6-month area chart**: Income / Expenses / Savings trend with gradient fills and custom tooltip
- **Pie chart**: Current month spending by category with legend
- **Quick Insights strip**: Top spending category, savings rate health check, transaction count

### 2. Transactions Section
- ~90 realistic mock transactions across 6 months (Indian context — Zomato, Ola, BigBasket, etc.)
- **Search**: live filter by description or category
- **Type filter**: All / Income / Expense toggle group
- **Category filter**: dropdown across all 10 categories
- **Column sort**: click any column header (Date, Description, Category, Amount) — toggles asc/desc with arrow indicator
- **Pagination**: 10 per page with smart page buttons
- **Add transaction**: full form with validation (required fields, positive amount check, error messages)
- **Delete**: with toast confirmation
- **CSV Export**: exports currently filtered view

### 3. Role-Based UI (Frontend Simulated)

| Feature | Admin | Viewer |
|---|---|---|
| View all data | ✅ | ✅ |
| Add transaction | ✅ | ❌ hidden |
| Delete transaction | ✅ | ❌ hidden |
| Export CSV | ✅ | ✅ |
| Role notice banner | ⚡ Admin | 👁 Viewer |

Switch role via the sidebar dropdown — UI updates instantly.

### 4. Insights Section
- **Bar chart**: 6-month side-by-side Income / Expense / Savings comparison
- **Category breakdown**: progress bars with % share for all-time expenses
- **Month-by-month table**: Income, Expenses, Savings, Savings Rate with health indicator (green ≥20%, red <20%)
- **Insight cards**: Biggest expense category, Average monthly savings, Best savings month

### 5. State Management
```
transactions    ← source of truth, persisted to localStorage
role            ← 'admin' | 'viewer', persisted
dark            ← boolean, persisted
activeTab       ← navigation state
search          ← transaction filter
filterType      ← 'all' | 'income' | 'expense'
filterCat       ← category filter
sortCol/sortDir ← table sort state
page            ← current pagination page
showForm        ← add-transaction panel toggle
form            ← controlled form inputs
formErrors      ← validation state
toast           ← notification state
```
`useMemo` used for all derived/computed values so nothing recalculates unnecessarily.

### 6. UI / UX
- **Dark mode** toggle with smooth CSS transition (default: dark)
- **Light mode** fully themed via CSS custom properties
- **Responsive**: collapses to mobile at 768px with hamburger + overlay sidebar
- **Animations**: card entrance stagger, row fade-in, form slide-down, toast slide-up
- **Toast notifications**: success/info/error for add and delete actions
- **Empty state**: shown when filters return no results
- **Form validation**: inline error messages, field highlighting

---

## 🎨 Design Decisions
- **4-card grid** instead of 3 — adds Savings Rate as a dedicated metric
- **Sortable columns** — clicking any table header sorts; arrow shows direction
- **localStorage persistence** — added/deleted transactions survive refresh
- **CSV export** — exports the currently filtered view (not just all data)
- **Reset to demo data** button — lets evaluators restore the full mock dataset
- **Indian context** — ₹ formatting with `en-IN` locale, Lakhs notation on chart axes, realistic Indian vendor names

---

## 📁 Structure

```
finance-dashboard-v2/
├── index.html   # Complete app (HTML + CSS + JSX in one file)
└── README.md    # This file
```

---

## 💡 Assumptions
1. "Current month" = April 2026 (matches assignment date)
2. Savings = Income − Expenses
3. Savings rate ≥ 20% is considered healthy (standard financial planning benchmark)
4. Mock data uses Indian salary ranges (₹85K–₹90K/month base) and Indian vendor names

---

*Zorvyn FinTech Pvt. Ltd. — Reference ID: TEPU309G*
