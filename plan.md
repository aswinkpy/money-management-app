# My Money Tracker (v1.0) — Implementation Plan

> **Stack:** Laravel 12 (PHP 8.2+) · MySQL · Laravel Sanctum (Mobile API) · Laravel Breeze (Web Auth) · Spatie Laravel Permission · Flutter (Mobile)

---

## 1. Review of Current Setup & Plan Improvements

### What Is Already Configured in This Repo
- **Laravel 12** (`laravel/framework ^12.0`) with MySQL configured in `.env` (`DB_DATABASE=money_management_app`).
- **Laravel Breeze** (`laravel/breeze ^2.4`) for web authentication (`routes/auth.php`).
- **Spatie Laravel Permission** (`spatie/laravel-permission ^6.25`) with `HasRoles` trait on `App\Models\User` and permission tables migration already present.

### Key Gaps & Improvements Added to This Plan
1. **Install Laravel Sanctum for Flutter API:** `laravel/sanctum` is not yet in `composer.json`. Run `php artisan install:api` to install Sanctum, publish `personal_access_tokens` migration, and enable `routes/api.php`, then add `HasApiTokens` to `User`.
2. **Auto-Initialize on Registration:** Creating a user must atomically (inside `DB::transaction`) create:
   - Default `user_settings` (`opening_balance = 0.00`, `currency = 'INR'`)
   - 7 default `categories` (Salary, Freelance, Bonus, Food, Transportation, Shopping, Bills)
   - Default Spatie role (`user`) if roles are seeded.
3. **Category ↔ Transaction Type Match:** Always validate that `transaction.type === category.type` and that `category.user_id === auth()->id()`. On new transactions, require `category.status === true`.
4. **Profile Endpoints:** Added `GET /api/v1/profile` and `PUT /api/v1/profile` (and `PUT /api/v1/profile/password` or combined) so Flutter can display/edit account details.
5. **Pagination & Filtering:** `GET /api/v1/transactions` should return paginated results (`15` or `20` per page) alongside filter parameters (`type`, `month`, `year`, `category_id`, `search`).
6. **Consistent JSON Envelope:** Every API endpoint returns a uniform structure (`success`, `message`, `data`, and `meta` for pagination) using Laravel API Resources.

---

## Part 1: Backend Plan (Laravel API + MySQL)

### 2.1 Database Tables

> Note: Existing framework/package tables (`users`, `cache`, `jobs`, `permissions`, `roles`, `model_has_permissions`, `model_has_roles`, `role_has_permissions`, and `personal_access_tokens` after Sanctum install) remain as-is. Below are the **5 core application tables**.

#### Table 1: `users` *(already exists)*
| Column | Type | Constraints / Notes | Purpose |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK, Auto Increment | Primary ID |
| `name` | `VARCHAR(255)` | Required | User name |
| `email` | `VARCHAR(255)` | Unique, Required | Login email |
| `email_verified_at` | `TIMESTAMP` | Nullable | Email verification |
| `password` | `VARCHAR(255)` | Hashed | Password |
| `remember_token` | `VARCHAR(100)` | Nullable | Web remember token |
| `created_at` / `updated_at` | `TIMESTAMP` | Nullable | Timestamps |

#### Table 2: `categories`
| Column | Type | Constraints / Notes | Purpose |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK, Auto Increment | Primary ID |
| `user_id` | `BIGINT UNSIGNED` | FK → `users.id` (`cascadeOnDelete`), Indexed | Category owner |
| `name` | `VARCHAR(100)` | Required | Category name |
| `type` | `ENUM('income','expense')` | Required, Indexed | Income or expense |
| `icon` | `VARCHAR(50)` | Nullable (e.g. `utensils`, `wallet`) | Icon identifier |
| `color` | `VARCHAR(20)` | Nullable (e.g. `#4CAF50`) | Hex display color |
| `status` | `BOOLEAN` | Default `true` | `true` = active, `false` = inactive |
| `created_at` / `updated_at` | `TIMESTAMP` | Nullable | Timestamps |

**Recommended Indexes:** `(user_id, type, status)`  
**Default Categories (created on user registration):**
- **Income:** `Salary`, `Freelance`, `Bonus`
- **Expense:** `Food`, `Transportation`, `Shopping`, `Bills`

#### Table 3: `transactions`
| Column | Type | Constraints / Notes | Purpose |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK, Auto Increment | Primary ID |
| `user_id` | `BIGINT UNSIGNED` | FK → `users.id` (`cascadeOnDelete`), Indexed | Transaction owner |
| `category_id` | `BIGINT UNSIGNED` | FK → `categories.id` (`restrictOnDelete`), Indexed | Selected category |
| `type` | `ENUM('income','expense')` | Required, Indexed | Determines add vs deduct |
| `title` | `VARCHAR(150)` | Required | Transaction title |
| `amount` | `DECIMAL(12,2)` | Required (`> 0`) | Transaction amount |
| `description` | `TEXT` | Nullable | Optional notes |
| `transaction_date` | `DATE` | Required, Indexed | Actual transaction date |
| `created_at` / `updated_at` | `TIMESTAMP` | Nullable | Timestamps |

**Recommended Indexes:** `(user_id, transaction_date)`, `(user_id, type)`, `(user_id, category_id)`

#### Table 4: `monthly_budgets`
| Column | Type | Constraints / Notes | Purpose |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK, Auto Increment | Primary ID |
| `user_id` | `BIGINT UNSIGNED` | FK → `users.id` (`cascadeOnDelete`) | Budget owner |
| `month` | `TINYINT UNSIGNED` | Required (`1` to `12`) | Month number |
| `year` | `SMALLINT UNSIGNED` | Required (e.g. `2026`) | Year |
| `amount` | `DECIMAL(12,2)` | Required (`> 0`) | Monthly spending limit |
| `created_at` / `updated_at` | `TIMESTAMP` | Nullable | Timestamps |

**Unique Constraint:** `UNIQUE(user_id, month, year)` — prevents duplicate budgets for the same user & month.

#### Table 5: `user_settings`
| Column | Type | Constraints / Notes | Purpose |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK, Auto Increment | Primary ID |
| `user_id` | `BIGINT UNSIGNED` | Unique FK → `users.id` (`cascadeOnDelete`) | User |
| `opening_balance` | `DECIMAL(12,2)` | Default `0.00` | Initial balance |
| `currency` | `VARCHAR(10)` | Default `'INR'` | Currency code (e.g. `INR`, `USD`) |
| `created_at` / `updated_at` | `TIMESTAMP` | Nullable | Timestamps |

---

### 2.2 Backend Modules & Menus

| Module | Responsibilities |
|---|---|
| **Auth & Profile** | Register (Sanctum token + default categories + settings + Spatie `user` role), Login (Sanctum token), Logout (revoke current token), View/Update Profile |
| **Dashboard** | Overall available balance, selected/current month income & expense totals, active monthly budget progress, recent 5 transactions |
| **Transactions** | List (paginated + filtered), Create, View, Update, Delete |
| **Categories** | List (filter by `type` / `status`), Create, Update, Deactivate/Delete |
| **Monthly Budgets** | List/View by month & year, Create, Update (with spent & remaining calculations) |
| **Reports** | Monthly summary (income vs expense + net savings) and category-wise breakdown |
| **Settings** | View & update `opening_balance` and `currency` |

*(Optional Spatie Permission Usage: Seed `admin` and `user` roles. Regular mobile users get `user` role on registration; `admin` role can be used later if you add a web admin panel via Breeze.)*

---

### 2.3 Business Logic, Conditions & Equations

1. **Overall Available Balance (All-Time):**
   $$\text{Available Balance} = \text{opening\_balance} + \sum \text{all income} - \sum \text{all expense}$$
   - Always recalculate from the database totals (never add/subtract incremental deltas on edit/delete).

2. **Monthly Totals (for a given `month` and `year`):**
   $$\text{Monthly Income} = \sum (\text{amount where } \text{type} = \text{'income'} \text{ and MONTH(transaction\_date)} = m \text{ and YEAR(transaction\_date)} = y)$$
   $$\text{Monthly Expense} = \sum (\text{amount where } \text{type} = \text{'expense'} \text{ and MONTH(transaction\_date)} = m \text{ and YEAR(transaction\_date)} = y)$$
   $$\text{Monthly Net Savings} = \text{Monthly Income} - \text{Monthly Expense}$$
   - **Condition:** Always filter by `transaction_date`, **never** `created_at`.

3. **Monthly Budget Progress:**
   $$\text{Remaining Budget} = \text{Budget Amount} - \text{Monthly Expense}$$
   $$\text{Usage \%} = \begin{cases} \text{round}\left(\frac{\text{Monthly Expense}}{\text{Budget Amount}} \times 100, 2\right) & \text{if Budget Amount} > 0 \\ 0 & \text{otherwise} \end{cases}$$
   $$\text{Is Over Budget} = (\text{Monthly Expense} > \text{Budget Amount})$$

4. **Edit & Delete Transaction Rules:**
   - Wrap create/update/delete in `DB::transaction(...)`.
   - Ownership check: `transaction.user_id === auth()->id()` (return `403` or `404` otherwise).
   - Because balance and reports are computed dynamically from `transactions` + `user_settings`, editing an amount from `500` to `300` or deleting a transaction automatically reflects everywhere.

5. **Category Rules & Conditions:**
   - Ownership check: `category.user_id === auth()->id()`.
   - **On Transaction Create:** Selected `category_id` must belong to the user, have `status = true`, and `category.type === request.type`.
   - **On Category Update:** If the category already has transactions (`$category->transactions()->exists()`), **block changing `type`** (`422 Unprocessable Entity`).
   - **On Category Delete:**
     - If `$category->transactions()->exists()` → set `status = false` (soft-deactivate) and return `200` with message `"Category deactivated because it has existing transactions."`
     - If unused → permanently delete from `categories`.

6. **Validation Rules Summary:**
   - `amount`: `required|numeric|min:0.01|max:999999999.99`
   - `opening_balance`: `required|numeric|min:-999999999.99|max:999999999.99`
   - `type`: `required|in:income,expense`
   - `transaction_date`: `required|date`
   - `month`: `required|integer|between:1,12`
   - `year`: `required|integer|between:2000,2100`
   - `currency`: `required|string|size:3` (uppercase, e.g. `INR`)

---

### 2.4 Complete API List (Total: 21 Endpoints)

Base URL: `/api/v1`  
Auth: Bearer Token (`Authorization: Bearer <sanctum_token>`) for all endpoints except **Register** and **Login**.

| # | Group | Method | Endpoint | Auth | Purpose |
|---|---|---|---|---|---|
| 1 | Auth | `POST` | `/register` | Public | Register user, init settings & default categories, return token |
| 2 | Auth | `POST` | `/login` | Public | Authenticate user & return Sanctum token |
| 3 | Auth | `POST` | `/logout` | Sanctum | Revoke current access token |
| 4 | Profile | `GET` | `/profile` | Sanctum | Get logged-in user profile & settings |
| 5 | Profile | `PUT` | `/profile` | Sanctum | Update user name/email (and optionally password) |
| 6 | Dashboard | `GET` | `/dashboard` | Sanctum | Balance, current month income/expense, budget summary, recent 5 txns |
| 7 | Transactions | `GET` | `/transactions` | Sanctum | Paginated list with filters (`type`, `month`, `year`, `category_id`, `search`) |
| 8 | Transactions | `POST` | `/transactions` | Sanctum | Create income/expense transaction |
| 9 | Transactions | `GET` | `/transactions/{id}` | Sanctum | View single transaction details |
| 10 | Transactions | `PUT` | `/transactions/{id}` | Sanctum | Update transaction |
| 11 | Transactions | `DELETE` | `/transactions/{id}` | Sanctum | Delete transaction |
| 12 | Categories | `GET` | `/categories` | Sanctum | List user categories (optional `?type=income\|expense&status=1\|0`) |
| 13 | Categories | `POST` | `/categories` | Sanctum | Create custom category |
| 14 | Categories | `PUT` | `/categories/{id}` | Sanctum | Update category (blocks `type` change if used) |
| 15 | Categories | `DELETE` | `/categories/{id}` | Sanctum | Delete if unused, or deactivate (`status = false`) if used |
| 16 | Budgets | `GET` | `/budgets` | Sanctum | List all monthly budgets (or filter `?month=&year=`) with spent stats |
| 17 | Budgets | `POST` | `/budgets` | Sanctum | Create monthly budget (unique `user_id + month + year`) |
| 18 | Budgets | `PUT` | `/budgets/{id}` | Sanctum | Update monthly budget amount |
| 19 | Reports | `GET` | `/reports/monthly` | Sanctum | Monthly income vs expense + category breakdown (`?month=&year=`) |
| 20 | Settings | `GET` | `/settings` | Sanctum | Get `opening_balance` and `currency` |
| 21 | Settings | `PUT` | `/settings` | Sanctum | Update `opening_balance` and `currency` |

---

## Part 2: Frontend Plan (Flutter Mobile App)

### 3.1 Mobile Navigation & Screens

- **Auth Flow:** Login Screen, Register Screen, Initial Setup Prompt (optional Opening Balance & Currency dialog right after first login/register).
- **Bottom Navigation Bar (4 Tabs):**
  1. **Home (Dashboard):** Balance card, Income & Expense summary cards, Quick Actions (`+ Income`, `+ Expense`, `Budget`), Monthly Budget mini-bar, Recent Transactions list.
  2. **History (Transactions):** Filterable & searchable transaction list (by type, month/year, category), swipe/tap to view, edit, or delete.
  3. **Budget:** Current/selected month budget limit, spent amount, remaining amount, progress bar (warning color if `>= 80%`, red if `is_over_budget`), Create/Edit Budget form.
  4. **Reports:** Month/year selector, Income vs Expense comparison card, Category-wise breakdown chart & list.
- **Secondary Screens / Modals:**
  - Add / Edit Transaction Screen
  - Manage Categories Screen (Income tab & Expense tab, Add/Edit/Deactivate)
  - Settings & Profile Screen (Edit name/email, Opening Balance, Currency, Logout)

---

### 3.2 API Responses & How Flutter Uses Each Endpoint

#### 1. `POST /api/v1/register` & `POST /api/v1/login`
- **Response (`201` / `200`):**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "1|laravel_sanctum_token_here...",
    "user": { "id": 1, "name": "Ajith", "email": "ajith@example.com" },
    "settings": { "opening_balance": "0.00", "currency": "INR" }
  }
}
```
- **Flutter Purpose:** Save `token` in `flutter_secure_storage`, store `currency` globally for formatting (`₹` / `$`), and navigate to **Home**.

#### 2. `POST /api/v1/logout`
- **Response (`200`):** `{ "success": true, "message": "Logged out successfully", "data": null }`
- **Flutter Purpose:** Clear token from secure storage and reset navigation stack to **Login Screen**.

#### 3. `GET /api/v1/profile` & `PUT /api/v1/profile`
- **Response (`200`):**
```json
{
  "success": true,
  "message": "Profile fetched",
  "data": { "id": 1, "name": "Ajith", "email": "ajith@example.com" }
}
```
- **Flutter Purpose:** Populate **Profile / Settings Screen** and update local user state after editing name/email.

#### 4. `GET /api/v1/dashboard` *(Optional query: `?month=12&year=2026`)*
- **Response (`200`):**
```json
{
  "success": true,
  "message": "Dashboard data fetched",
  "data": {
    "currency": "INR",
    "opening_balance": "5000.00",
    "available_balance": "18500.00",
    "current_month": {
      "month": 12,
      "year": 2026,
      "total_income": "25000.00",
      "total_expense": "6500.00"
    },
    "budget": {
      "id": 3,
      "amount": "15000.00",
      "spent": "6500.00",
      "remaining": "8500.00",
      "usage_percentage": 43.33,
      "is_over_budget": false
    },
    "recent_transactions": [
      {
        "id": 12,
        "title": "Salary",
        "type": "income",
        "amount": "15000.00",
        "transaction_date": "2026-12-01",
        "category": { "id": 1, "name": "Salary", "icon": "wallet", "color": "#4CAF50" }
      }
    ]
  }
}
```
- **Flutter Purpose:** Powers the entire **Home Tab** in a single API call: Available Balance hero card, Income/Expense cards, Budget progress bar (`budget` is `null` if not set yet → show "Set Budget" prompt), and Recent Transactions list.

#### 5. `GET /api/v1/transactions`
- **Query Params:** `?type=expense&month=12&year=2026&category_id=4&search=lunch&page=1`
- **Response (`200`):**
```json
{
  "success": true,
  "message": "Transactions fetched",
  "data": [
    {
      "id": 15,
      "title": "Lunch",
      "type": "expense",
      "amount": "150.00",
      "description": "Office canteen",
      "transaction_date": "2026-12-02",
      "category": { "id": 4, "name": "Food", "icon": "utensils", "color": "#FF5722" }
    }
  ],
  "meta": { "current_page": 1, "last_page": 3, "per_page": 15, "total": 42 }
}
```
- **Flutter Purpose:** Powers the **History Tab** with infinite scroll (`meta.current_page < meta.last_page`) and filter chips (Type, Month/Year, Category).

#### 6. `POST /api/v1/transactions`, `GET /api/v1/transactions/{id}`, `PUT /api/v1/transactions/{id}`
- **Response (`201` / `200`):** Returns the single transaction object (same shape as an item in `data` above).
- **Flutter Purpose:**
  - `GET /{id}`: Pre-fills the **Edit Transaction Screen**.
  - `POST` / `PUT`: On success, close form and trigger refresh of **Dashboard**, **History**, **Budget**, and **Reports**.

#### 7. `DELETE /api/v1/transactions/{id}`
- **Response (`200`):** `{ "success": true, "message": "Transaction deleted", "data": null }`
- **Flutter Purpose:** Remove item from **History** list and trigger refresh of **Dashboard**, **Budget**, and **Reports**.

#### 8. `GET /api/v1/categories`, `POST /api/v1/categories`, `PUT /api/v1/categories/{id}`, `DELETE /api/v1/categories/{id}`
- **Response (`GET` `200`):**
```json
{
  "success": true,
  "message": "Categories fetched",
  "data": [
    { "id": 1, "name": "Salary", "type": "income", "icon": "wallet", "color": "#4CAF50", "status": true },
    { "id": 4, "name": "Food", "type": "expense", "icon": "utensils", "color": "#FF5722", "status": true }
  ]
}
```
- **Flutter Purpose:**
  - `GET ?type=expense&status=1`: Populates the category picker in **Add/Edit Transaction Screen** (only active categories).
  - `GET` (all): Populates **Manage Categories Screen** (shows active & inactive badges).
  - `DELETE`: If deactivated instead of deleted, update the badge to "Inactive" and show the backend message in a Snackbar.

#### 9. `GET /api/v1/budgets`, `POST /api/v1/budgets`, `PUT /api/v1/budgets/{id}`
- **Response (`GET` `200`):**
```json
{
  "success": true,
  "message": "Budgets fetched",
  "data": [
    {
      "id": 3,
      "month": 12,
      "year": 2026,
      "amount": "15000.00",
      "spent": "6500.00",
      "remaining": "8500.00",
      "usage_percentage": 43.33,
      "is_over_budget": false
    }
  ]
}
```
- **Flutter Purpose:** Powers the **Budget Tab** (progress bar, spent vs remaining text, over-budget warning). `POST` creates a budget for a new month; `PUT` updates the existing budget amount.

#### 10. `GET /api/v1/reports/monthly?month=12&year=2026`
- **Response (`200`):**
```json
{
  "success": true,
  "message": "Monthly report fetched",
  "data": {
    "month": 12,
    "year": 2026,
    "summary": {
      "total_income": "25000.00",
      "total_expense": "6500.00",
      "net_savings": "18500.00"
    },
    "expense_by_category": [
      { "category_id": 4, "name": "Food", "color": "#FF5722", "total": "4000.00", "percentage": 61.54 },
      { "category_id": 5, "name": "Transportation", "color": "#2196F3", "total": "2500.00", "percentage": 38.46 }
    ],
    "income_by_category": [
      { "category_id": 1, "name": "Salary", "color": "#4CAF50", "total": "25000.00", "percentage": 100.00 }
    ]
  }
}
```
- **Flutter Purpose:** Powers the **Reports Tab** — summary cards (`total_income`, `total_expense`, `net_savings`) and pie/bar charts using `expense_by_category` and `income_by_category`.

#### 11. `GET /api/v1/settings` & `PUT /api/v1/settings`
- **Response (`200`):**
```json
{
  "success": true,
  "message": "Settings updated",
  "data": { "opening_balance": "5000.00", "currency": "INR" }
}
```
- **Flutter Purpose:** Powers **Settings Screen** (and initial onboarding). Updating `opening_balance` or `currency` refreshes **Dashboard** balance and currency symbol across the app.

---

## 4. Recommended Implementation Order

1. **Sanctum & Base Setup:** Run `php artisan install:api`, add `HasApiTokens` to `User`, create `ApiResponse` helper/trait.
2. **Database Migrations & Models:** Create migrations & Eloquent models with relationships for `categories`, `transactions`, `monthly_budgets`, and `user_settings`. Run `php artisan migrate`.
3. **Auth & Onboarding Service:** Implement `/api/v1/register`, `/login`, `/logout`, `/profile` + auto-seed default categories & `user_settings` inside `DB::transaction`.
4. **Categories CRUD:** Implement Form Requests, `CategoryResource`, and `CategoryController` (with type-lock & deactivate-if-used rules).
5. **Transactions CRUD & Filtering:** Implement `TransactionRequest`, `TransactionResource`, and `TransactionController` with query filters and pagination.
6. **Financial Service (`FinanceService`):** Centralize balance, monthly totals, budget progress, and category breakdown queries.
7. **Dashboard, Budgets, Reports & Settings APIs:** Wire controllers to `FinanceService` and test all 21 endpoints via Postman/Feature tests.
8. **Flutter Integration:** Connect Auth + Secure Storage → Home Dashboard → Add/Edit Transaction → History → Budget → Reports → Categories & Settings.
