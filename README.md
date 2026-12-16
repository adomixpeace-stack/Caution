<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SpendWise — Interactive Budget Tracker</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Plus+Jakarta+Sans:wght@600;700&display=swap"
    rel="stylesheet"
  />
  <link rel="stylesheet" href="style.css" />
  <script defer src="script.js"></script>
</head>
<body>
  <div class="dashboard-shell">
    <aside class="sidebar" aria-label="Primary Navigation">
      <div class="brand-block">
        <span class="brand-mark" aria-hidden="true">SW</span>
        <span class="brand-name">SpendWise</span>
      </div>

      <nav class="nav-list">
        <a href="#overview" class="nav-item is-active" aria-current="page">
          <span class="nav-dot" aria-hidden="true"></span>
          <span>Overview</span>
        </a>
        <a href="#controls" class="nav-item">
          <span class="nav-dot" aria-hidden="true"></span>
          <span>Add Expense</span>
        </a>
        <a href="#categories" class="nav-item">
          <span class="nav-dot" aria-hidden="true"></span>
          <span>Categories</span>
        </a>
        <a href="#expenses-log" class="nav-item">
          <span class="nav-dot" aria-hidden="true"></span>
          <span>Expense Log</span>
        </a>
      </nav>
    </aside>

    <div class="workspace">
      <header class="topbar" id="overview">
        <div class="header-titles">
          <h1 class="page-title">SpendWise Dashboard</h1>
          <p class="page-subtitle">Interactive Monthly Budget &amp; Expense Tracker</p>
        </div>

        <div class="header-summary">
          <div class="summary-pill">
            <span class="summary-label">Monthly Budget</span>
            <strong class="summary-value" id="total-budget-display">$2,400.00</strong>
          </div>
          <div class="summary-pill">
            <span class="summary-label">Total Spent</span>
            <strong class="summary-value" id="total-spent-display">$1,565.00</strong>
          </div>
          <div class="summary-pill">
            <span class="summary-label">Remaining</span>
            <strong class="summary-value" id="remaining-balance-display">$835.00</strong>
          </div>
        </div>
      </header>

      <main class="main-content">
        <div id="budget-alert" class="status-banner is-healthy" role="status" aria-live="polite">
          Budget is healthy: $835.00 remaining (65.2% used).
        </div>

        <section class="controls-grid" id="controls" aria-label="Budget and Expense Controls">
          <form id="budget-form" class="panel-card">
            <h2 class="panel-title">Update Monthly Budget</h2>
            <div class="field-group">
              <label for="monthly-budget-input">Total Budget ($)</label>
              <input
                type="number"
                id="monthly-budget-input"
                name="monthlyBudget"
                min="1"
                step="0.01"
                value="2400"
                required
              />
            </div>
            <button type="submit" class="btn btn-secondary">Save Budget</button>
          </form>

          <form id="expense-form" class="panel-card">
            <h2 class="panel-title">Log New Expense</h2>
            <div class="form-row">
              <div class="field-group">
                <label for="expense-title-input">Description</label>
                <input
                  type="text"
                  id="expense-title-input"
                  name="expenseTitle"
                  placeholder="e.g., Weekly groceries"
                  required
                />
              </div>
              <div class="field-group">
                <label for="expense-category-select">Category</label>
                <select id="expense-category-select" name="expenseCategory">
                  <option value="Food">Food</option>
                  <option value="Transport">Transport</option>
                  <option value="Rent">Rent</option>
                  <option value="Entertainment">Entertainment</option>
                  <option value="Savings">Savings</option>
                  <option value="Utilities">Utilities</option>
                </select>
              </div>
              <div class="field-group">
                <label for="expense-amount-input">Amount ($)</label>
                <input
                  type="number"
                  id="expense-amount-input"
                  name="expenseAmount"
                  min="0.01"
                  step="0.01"
                  placeholder="0.00"
                  required
                />
              </div>
            </div>
            <div class="button-row">
              <button type="submit" class="btn btn-primary">Add Expense</button>
              <button type="button" id="reset-demo-btn" class="btn btn-ghost">Reset Sample Data</button>
            </div>
          </form>
        </section>

        <section class="cards-section" id="categories" aria-label="Spending Categories">
          <h2 class="section-heading">Category Breakdown</h2>
          <div id="cards-grid" class="cards-grid"></div>
        </section>

        <section class="log-section" id="expenses-log" aria-label="Recorded Expenses">
          <div class="log-header">
            <h2 class="section-heading">Recorded Expenses</h2>
            <div class="filter-group">
              <label for="filter-category-select" class="visually-hidden">Filter by category</label>
              <select id="filter-category-select">
                <option value="All">All Categories</option>
                <option value="Food">Food</option>
                <option value="Transport">Transport</option>
                <option value="Rent">Rent</option>
                <option value="Entertainment">Entertainment</option>
                <option value="Savings">Savings</option>
                <option value="Utilities">Utilities</option>
              </select>
              <button type="button" id="clear-expenses-btn" class="btn btn-danger-outline">
                Clear All
              </button>
            </div>
          </div>

          <ul id="expense-list" class="expense-list"></ul>
        </section>
      </main>
    </div>
  </div>
</body>
</html>
:root {
  --brand: #0f766e;
  --accent: #d97706;
  --danger: #dc2626;
  --bg-surface: #f1f5f9;
  --bg-card: #ffffff;
  --bg-subtle: #f8fafc;
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --border-color: #cbd5e1;
  --shadow-card: 0 2px 6px rgba(15, 23, 42, 0.06);
  --shadow-card-hover: 0 10px 20px rgba(15, 23, 42, 0.12);
  --font-heading: "Plus Jakarta Sans", Arial, sans-serif;
  --font-body: "Inter", Arial, sans-serif;
}

@media (prefers-color-scheme: dark) {
  :root {
    --brand: #2dd4bf;
    --accent: #fbbf24;
    --danger: #f87171;
    --bg-surface: #0b1120;
    --bg-card: #111827;
    --bg-subtle: #1e293b;
    --text-primary: #f8fafc;
    --text-secondary: #94a3b8;
    --border-color: #334155;
    --shadow-card: 0 2px 6px rgba(0, 0, 0, 0.35);
    --shadow-card-hover: 0 10px 22px rgba(0, 0, 0, 0.55);
  }
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--font-body);
  background-color: var(--bg-surface);
  color: var(--text-primary);
  line-height: 1.5;
}

.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
}

/* Overall page layout using CSS Grid */
.dashboard-shell {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 240px 1fr;
}

/* Sidebar */
.sidebar {
  background-color: var(--bg-card);
  border-right: 1px solid var(--border-color);
  padding: 24px 16px;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.brand-block {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 4px 8px;
}

.brand-mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border-radius: 8px;
  background-color: var(--brand);
  color: var(--bg-surface);
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 0.95rem;
}

.brand-name {
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 1.15rem;
}

.nav-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 8px;
  text-decoration: none;
  color: var(--text-secondary);
  font-weight: 500;
  font-size: 0.95rem;
  transition: background-color 180ms ease, color 180ms ease;
}

.nav-item:hover,
.nav-item:focus-visible {
  background-color: var(--bg-subtle);
  color: var(--text-primary);
  outline: 2px solid var(--brand);
  outline-offset: -2px;
}

.nav-item.is-active {
  background-color: var(--bg-subtle);
  color: var(--brand);
  font-weight: 600;
}

.nav-dot {
  width: 8px;
  height: 8px;
  border-radius: 999px;
  background-color: var(--accent);
  flex-shrink: 0;
}

/* Workspace */
.workspace {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.topbar {
  background-color: var(--bg-card);
  border-bottom: 1px solid var(--border-color);
  padding: 20px 28px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
}

.page-title {
  margin: 0;
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 700;
}

.page-subtitle {
  margin: 4px 0 0;
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.header-summary {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.summary-pill {
  background-color: var(--bg-subtle);
  border: 1px solid var(--border-color);
  border-radius: 10px;
  padding: 8px 14px;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.summary-label {
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.summary-value {
  font-family: var(--font-heading);
  font-size: 1rem;
  color: var(--brand);
}

.summary-value.is-over {
  color: var(--danger);
}

.main-content {
  padding: 24px 28px 36px;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.status-banner {
  padding: 12px 16px;
  border-radius: 10px;
  border: 1px solid var(--border-color);
  background-color: var(--bg-card);
  font-weight: 500;
  font-size: 0.925rem;
}

.status-banner.is-healthy {
  border-left: 4px solid var(--brand);
}

.status-banner.is-caution {
  border-left: 4px solid var(--accent);
}

.status-banner.is-over {
  border-left: 4px solid var(--danger);
  color: var(--danger);
}

/* Forms & controls */
.controls-grid {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 20px;
}

.panel-card {
  background-color: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 20px;
  box-shadow: var(--shadow-card);
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.panel-title,
.section-heading {
  margin: 0;
  font-family: var(--font-heading);
  font-size: 1.05rem;
  font-weight: 600;
}

.form-row {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
}

.field-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.field-group label {
  font-size: 0.825rem;
  font-weight: 500;
  color: var(--text-secondary);
}

input,
select {
  width: 100%;
  padding: 9px 11px;
  border-radius: 8px;
  border: 1px solid var(--border-color);
  background-color: var(--bg-subtle);
  color: var(--text-primary);
  font-family: var(--font-body);
  font-size: 0.9rem;
}

input:focus-visible,
select:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 1px;
}

.button-row,
.filter-group {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.btn {
  padding: 9px 14px;
  border-radius: 8px;
  border: 1px solid transparent;
  font-family: var(--font-body);
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 160ms ease, opacity 160ms ease, background-color 160ms ease;
}

.btn:hover,
.btn:focus-visible {
  transform: translateY(-1px);
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

.btn-primary {
  background-color: var(--brand);
  color: var(--bg-surface);
}

.btn-secondary {
  background-color: var(--bg-subtle);
  color: var(--text-primary);
  border-color: var(--border-color);
}

.btn-ghost {
  background-color: transparent;
  color: var(--text-secondary);
  border-color: var(--border-color);
}

.btn-danger-outline {
  background-color: transparent;
  color: var(--danger);
  border-color: var(--danger);
}

/* Category cards */
.cards-section {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}

.category-card {
  background-color: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 20px;
  box-shadow: var(--shadow-card);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 14px;
  transition: transform 200ms ease, box-shadow 200ms ease, border-color 200ms ease;
}

.category-card:hover,
.category-card:focus-visible {
  transform: translateY(-4px);
  box-shadow: var(--shadow-card-hover);
  border-color: var(--brand);
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

.card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.card-title {
  margin: 0;
  font-family: var(--font-heading);
  font-size: 1.05rem;
  font-weight: 600;
}

.card-badge {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--accent);
  background-color: var(--bg-subtle);
  border: 1px solid var(--border-color);
  padding: 3px 8px;
  border-radius: 999px;
  white-space: nowrap;
}

.card-badge.is-over {
  color: var(--danger);
  border-color: var(--danger);
}

.card-metric {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 8px;
}

.amount-spent {
  font-family: var(--font-heading);
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--brand);
}

.amount-limit {
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.card-footer {
  padding-top: 12px;
  border-top: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  font-size: 0.825rem;
  color: var(--text-secondary);
}

/* Expense history list */
.log-section {
  background-color: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 20px;
  box-shadow: var(--shadow-card);
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.log-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
}

.expense-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.expense-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 14px;
  border-radius: 10px;
  background-color: var(--bg-subtle);
  border: 1px solid var(--border-color);
  flex-wrap: wrap;
}

.expense-meta {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.expense-title {
  font-weight: 600;
}

.expense-tag {
  font-size: 0.75rem;
  padding: 2px 8px;
  border-radius: 999px;
  background-color: var(--bg-card);
  border: 1px solid var(--border-color);
  color: var(--text-secondary);
}

.expense-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.expense-amount {
  font-family: var(--font-heading);
  font-weight: 700;
  color: var(--brand);
}

.delete-btn {
  padding: 5px 10px;
  font-size: 0.78rem;
}

.empty-state {
  color: var(--text-secondary);
  font-size: 0.9rem;
  margin: 0;
}

/* Collapse into a single-column layout below 768px */
@media (max-width: 767.98px) {
  .dashboard-shell {
    grid-template-columns: 1fr;
  }

  .sidebar {
    border-right: none;
    border-bottom: 1px solid var(--border-color);
    padding: 16px;
    gap: 14px;
  }

  .nav-list {
    flex-direction: row;
    flex-wrap: wrap;
  }

  .topbar,
  .main-content {
    padding: 16px;
  }

  .controls-grid,
  .form-row,
  .cards-grid {
    grid-template-columns: 1fr;
  }
}
// SpendWise — Interactive Budgeting Logic

const CURRENCY = "$";

const categories = [
  { name: "Food", budget: 500, note: "Groceries & dining" },
  { name: "Transport", budget: 200, note: "Transit pass & fuel" },
  { name: "Rent", budget: 750, note: "Monthly housing" },
  { name: "Entertainment", budget: 200, note: "Movies & hobbies" },
  { name: "Savings", budget: 400, note: "Emergency reserve" },
  { name: "Utilities", budget: 350, note: "Electricity, water & data" },
];

const initialExpenses = [
  { id: 1, title: "Supermarket restock", category: "Food", amount: 340 },
  { id: 2, title: "Monthly commuter pass", category: "Transport", amount: 110 },
  { id: 3, title: "Apartment rent", category: "Rent", amount: 750 },
  { id: 4, title: "Cinema & books", category: "Entertainment", amount: 90 },
  { id: 5, title: "Emergency fund transfer", category: "Savings", amount: 320 },
  { id: 6, title: "Power, water & internet", category: "Utilities", amount: 195 },
];

let monthlyBudget = 2400;
let expenses = [...initialExpenses];
let activeFilter = "All";
let nextExpenseId = 7;

// DOM references
const totalBudgetEl = document.getElementById("total-budget-display");
const totalSpentEl = document.getElementById("total-spent-display");
const remainingBalanceEl = document.getElementById("remaining-balance-display");
const budgetAlertEl = document.getElementById("budget-alert");
const monthlyBudgetInput = document.getElementById("monthly-budget-input");
const budgetForm = document.getElementById("budget-form");
const expenseForm = document.getElementById("expense-form");
const expenseTitleInput = document.getElementById("expense-title-input");
const expenseCategorySelect = document.getElementById("expense-category-select");
const expenseAmountInput = document.getElementById("expense-amount-input");
const cardsGridEl = document.getElementById("cards-grid");
const expenseListEl = document.getElementById("expense-list");
const filterCategorySelect = document.getElementById("filter-category-select");
const resetDemoBtn = document.getElementById("reset-demo-btn");
const clearExpensesBtn = document.getElementById("clear-expenses-btn");

function formatCurrency(amount) {
  return `${CURRENCY}${amount.toFixed(2)}`;
}

// Loop through expenses array to compute total spent
function calculateTotalSpent(records) {
  let total = 0;
  for (const item of records) {
    total += item.amount;
  }
  return total;
}

// Loop through expenses array to sum spending for a single category
function calculateCategorySpent(records, categoryName) {
  let sum = 0;
  for (let i = 0; i < records.length; i += 1) {
    if (records[i].category === categoryName) {
      sum += records[i].amount;
    }
  }
  return sum;
}

// Conditionals to evaluate overall budget status
function evaluateBudgetStatus(budget, spent) {
  const remaining = budget - spent;
  const usagePercent = budget > 0 ? (spent / budget) * 100 : 0;

  if (remaining < 0) {
    return {
      remaining,
      usagePercent,
      tone: "is-over",
      message: `Over budget by ${formatCurrency(Math.abs(remaining))} (${usagePercent.toFixed(1)}% of ${formatCurrency(budget)} used).`,
    };
  }

  if (usagePercent >= 80) {
    return {
      remaining,
      usagePercent,
      tone: "is-caution",
      message: `Caution: ${usagePercent.toFixed(1)}% of budget used (${formatCurrency(remaining)} remaining).`,
    };
  }

  return {
    remaining,
    usagePercent,
    tone: "is-healthy",
    message: `Budget is healthy: ${formatCurrency(remaining)} remaining (${usagePercent.toFixed(1)}% used).`,
  };
}

// Conditionals for individual category card status
function getCategoryStatus(spent, limit) {
  if (spent > limit) {
    return { badge: "Over limit", isOver: true, footerRight: `${formatCurrency(spent - limit)} over` };
  }
  const pct = limit > 0 ? Math.round((spent / limit) * 100) : 0;
  if (pct >= 80) {
    return { badge: `${pct}% near limit`, isOver: false, footerRight: `${formatCurrency(limit - spent)} left` };
  }
  return { badge: `${pct}% used`, isOver: false, footerRight: `${formatCurrency(limit - spent)} left` };
}

function renderSummaryAndAlert() {
  const totalSpent = calculateTotalSpent(expenses);
  const status = evaluateBudgetStatus(monthlyBudget, totalSpent);

  totalBudgetEl.textContent = formatCurrency(monthlyBudget);
  totalSpentEl.textContent = formatCurrency(totalSpent);
  remainingBalanceEl.textContent = formatCurrency(status.remaining);

  remainingBalanceEl.classList.toggle("is-over", status.remaining < 0);
  budgetAlertEl.textContent = status.message;
  budgetAlertEl.className = `status-banner ${status.tone}`;
}

function renderCategoryCards() {
  cardsGridEl.innerHTML = "";

  for (const cat of categories) {
    const spent = calculateCategorySpent(expenses, cat.name);
    const info = getCategoryStatus(spent, cat.budget);

    const card = document.createElement("article");
    card.className = "category-card";
    card.tabIndex = 0;

    const top = document.createElement("div");
    top.className = "card-top";

    const title = document.createElement("h3");
    title.className = "card-title";
    title.textContent = cat.name;

    const badge = document.createElement("span");
    badge.className = info.isOver ? "card-badge is-over" : "card-badge";
    badge.textContent = info.badge;

    top.append(title, badge);

    const metric = document.createElement("div");
    metric.className = "card-metric";

    const spentEl = document.createElement("span");
    spentEl.className = "amount-spent";
    spentEl.textContent = formatCurrency(spent);

    const limitEl = document.createElement("span");
    limitEl.className = "amount-limit";
    limitEl.textContent = `of ${formatCurrency(cat.budget)}`;

    metric.append(spentEl, limitEl);

    const footer = document.createElement("div");
    footer.className = "card-footer";

    const noteEl = document.createElement("span");
    noteEl.textContent = cat.note;

    const rightEl = document.createElement("span");
    rightEl.textContent = info.footerRight;

    footer.append(noteEl, rightEl);
    card.append(top, metric, footer);
    cardsGridEl.appendChild(card);
  }
}

function renderExpenseList() {
  expenseListEl.innerHTML = "";

  const visibleExpenses = [];
  for (const item of expenses) {
    if (activeFilter === "All" || item.category === activeFilter) {
      visibleExpenses.push(item);
    }
  }

  if (visibleExpenses.length === 0) {
    const emptyMsg = document.createElement("p");
    emptyMsg.className = "empty-state";
    emptyMsg.textContent =
      activeFilter === "All"
        ? "No expenses recorded yet. Add an expense above to get started."
        : `No expenses recorded in ${activeFilter}.`;
    expenseListEl.appendChild(emptyMsg);
    return;
  }

  for (const item of visibleExpenses) {
    const li = document.createElement("li");
    li.className = "expense-item";

    const meta = document.createElement("div");
    meta.className = "expense-meta";

    const titleEl = document.createElement("span");
    titleEl.className = "expense-title";
    titleEl.textContent = item.title;

    const catTag = document.createElement("span");
    catTag.className = "expense-tag";
    catTag.textContent = item.category;

    meta.append(titleEl, catTag);

    const actions = document.createElement("div");
    actions.className = "expense-actions";

    const amountEl = document.createElement("span");
    amountEl.className = "expense-amount";
    amountEl.textContent = formatCurrency(item.amount);

    const deleteBtn = document.createElement("button");
    deleteBtn.type = "button";
    deleteBtn.className = "btn btn-danger-outline delete-btn";
    deleteBtn.textContent = "Delete";
    deleteBtn.dataset.id = String(item.id);

    actions.append(amountEl, deleteBtn);
    li.append(meta, actions);
    expenseListEl.appendChild(li);
  }
}

function renderDashboard() {
  renderSummaryAndAlert();
  renderCategoryCards();
  renderExpenseList();
}

// Event listeners
budgetForm.addEventListener("submit", (event) => {
  event.preventDefault();
  const nextBudget = Number(monthlyBudgetInput.value);
  if (!Number.isFinite(nextBudget) || nextBudget <= 0) {
    return;
  }
  monthlyBudget = nextBudget;
  renderDashboard();
});

expenseForm.addEventListener("submit", (event) => {
  event.preventDefault();
  const title = expenseTitleInput.value.trim();
  const category = expenseCategorySelect.value;
  const amount = Number(expenseAmountInput.value);

  if (!title || !Number.isFinite(amount) || amount <= 0) {
    return;
  }

  expenses.push({
    id: nextExpenseId,
    title,
    category,
    amount,
  });
  nextExpenseId += 1;

  expenseTitleInput.value = "";
  expenseAmountInput.value = "";
  renderDashboard();
});

expenseListEl.addEventListener("click", (event) => {
  const target = event.target;
  if (!(target instanceof HTMLElement) || !target.matches(".delete-btn")) {
    return;
  }
  const idToRemove = Number(target.dataset.id);
  const updated = [];
  for (const item of expenses) {
    if (item.id !== idToRemove) {
      updated.push(item);
    }
  }
  expenses = updated;
  renderDashboard();
});

filterCategorySelect.addEventListener("change", (event) => {
  activeFilter = event.target.value;
  renderExpenseList();
});

resetDemoBtn.addEventListener("click", () => {
  monthlyBudget = 2400;
  monthlyBudgetInput.value = "2400";
  expenses = [...initialExpenses];
  activeFilter = "All";
  filterCategorySelect.value = "All";
  nextExpenseId = 7;
  renderDashboard();
});

clearExpensesBtn.addEventListener("click", () => {
  expenses = [];
  renderDashboard();
});

// Initial render
renderDashboard();
