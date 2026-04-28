# Personal Finance Tracker API (Express + PostgreSQL)

## Overview

A backend API for tracking personal finances. Users can record income and expenses, categorize transactions, and view summaries over time.

This project starts as a simple CRUD app and evolves into a more advanced system with analytics, validation, and performance optimizations.

---

# MVP Scope (Phase 1)

### Core Features

* User registration & login
* Create, read, update, delete transactions
* Each transaction includes:

  * amount
  * type (income/expense)
  * category
  * date
  * optional description

### Out of Scope (for MVP)

* Budgets
* Analytics
* Recurring transactions
* Advanced filtering

---

# Tech Stack

### Backend

* Node.js
* Express

### Database

* PostgreSQL

### Additional Tools

* pg (node-postgres)
* dotenv (environment variables)
* bcrypt (password hashing)
* jsonwebtoken (JWT auth)

---

# Database Schema

## Users Table

```sql
users (
  id SERIAL PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

## Categories Table

```sql
categories (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  type TEXT CHECK (type IN ('income', 'expense')),
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE
)
```

## Transactions Table

```sql
transactions (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  category_id INTEGER REFERENCES categories(id),
  amount NUMERIC(10,2) NOT NULL,
  type TEXT CHECK (type IN ('income', 'expense')),
  date DATE NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

---

# API Endpoints

## Auth

### Register

```
POST /api/auth/register
```

Body:

```json
{
  "email": "test@example.com",
  "password": "password123"
}
```

### Login

```
POST /api/auth/login
```

---

## Transactions

### Create Transaction

```
POST /api/transactions
```

### Get All Transactions

```
GET /api/transactions
```

### Get Single Transaction

```
GET /api/transactions/:id
```

### Update Transaction

```
PUT /api/transactions/:id
```

### Delete Transaction

```
DELETE /api/transactions/:id
```

---

## Categories

### Create Category

```
POST /api/categories
```

### Get Categories

```
GET /api/categories
```

---

# Suggested Folder Structure

```
src/
│
├── controllers/
│   ├── authController.js
│   ├── transactionController.js
│   └── categoryController.js
│
├── services/
│   ├── authService.js
│   ├── transactionService.js
│   └── categoryService.js
│
├── routes/
│   ├── authRoutes.js
│   ├── transactionRoutes.js
│   └── categoryRoutes.js
│
├── db/
│   └── index.js
│
├── middleware/
│   ├── authMiddleware.js
│   └── errorHandler.js
│
├── utils/
│   └── validators.js
│
├── app.js
└── server.js
```

---

# Development Order / Milestones

## Milestone 1: Project Setup

* Initialize project
* Install dependencies
* Setup Express server
* Connect to PostgreSQL
* Environment variables

---

## Milestone 2: Auth System

* Create users table
* Register endpoint (hash passwords)
* Login endpoint (return JWT)
* Auth middleware (protect routes)

---

## Milestone 3: Transactions (Core CRUD)

* Create transactions table
* Implement all CRUD endpoints
* Link transactions to users

---

## Milestone 4: Categories

* Create categories table
* CRUD for categories
* Link categories to transactions

---

## Milestone 5: Validation & Error Handling

* Input validation (amount, date, etc.)
* Centralized error handling middleware

---

# Phase 2 Enhancements (Intermediate)

* Filtering:

  * by date range
  * by category
* Pagination
* Sorting (date, amount)

### Example:

```
GET /api/transactions?startDate=2026-01-01&endDate=2026-01-31
```

---

# Phase 3 Enhancements (Advanced)

## Analytics

* Monthly spending summary

```sql
SELECT SUM(amount), category_id
FROM transactions
WHERE type = 'expense'
GROUP BY category_id;
```

## Budgets

* Monthly category budgets
* Compare actual vs budget

## Recurring Transactions

* Store recurrence rules
* Background job to generate entries

## Performance

* Add indexes:

```sql
CREATE INDEX idx_transactions_user_id ON transactions(user_id);
CREATE INDEX idx_transactions_date ON transactions(date);
```

---

# Stretch Goals

* Full-text search on descriptions
* Export data (CSV)
* Rate limiting
* Logging system
* Unit + integration tests

---
