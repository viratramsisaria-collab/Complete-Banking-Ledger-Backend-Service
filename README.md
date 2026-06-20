# 💰 Ledger Service API

A backend-only financial ledger and transaction management system built with **Node.js**, **Express.js**, **MongoDB**, and **JWT Authentication**.

The project provides secure user authentication, account management, and transaction tracking while following a scalable REST API architecture.

---

# 🚀 Features

### Authentication & Authorization

* User Registration
* User Login
* JWT Authentication
* Protected Routes
* Cookie-Based Authentication
* Secure Session Handling

### Account Management

* Create Financial Accounts
* View Account Details
* Manage Multiple Accounts
* Account Ownership Validation
* User-Specific Account Access

### Transaction Management

* Create Transactions
* Deposit Funds
* Withdraw Funds
* Transaction History
* Account-Based Transaction Tracking
* Financial Record Management

### Security

* Password Hashing
* JWT Authentication
* Protected API Routes
* Cookie Parsing & Validation
* User Ownership Checks
* Secure Request Handling

---

# 📌 API Endpoints

## Authentication

### Register User

```http
POST /api/auth/register
```

Creates a new user account.

### Login User

```http
POST /api/auth/login
```

Authenticates a user and returns access credentials.

### Logout User

```http
POST /api/auth/logout
```

Terminates the current authenticated session.

---

## Account Management

### Create Account

```http
POST /api/accounts
```

Creates a new ledger account for the authenticated user.

### Get User Accounts

```http
GET /api/accounts
```

Returns all accounts belonging to the authenticated user.

### Get Account Details

```http
GET /api/accounts/:accountId
```

Returns detailed information about a specific account.

### Update Account

```http
PUT /api/accounts/:accountId
```

Updates account information.

### Delete Account

```http
DELETE /api/accounts/:accountId
```

Removes an account from the system.

---

## Transactions

### Create Transaction

```http
POST /api/transactions
```

Creates a new transaction for an account.

### Get Transactions

```http
GET /api/transactions
```

Returns transaction history.

### Get Transaction Details

```http
GET /api/transactions/:transactionId
```

Returns details for a specific transaction.

### Update Transaction

```http
PUT /api/transactions/:transactionId
```

Updates an existing transaction.

### Delete Transaction

```http
DELETE /api/transactions/:transactionId
```

Removes a transaction from the ledger.

---

# 🏦 Ledger Workflow

```text
User Registers
      ↓
User Logs In
      ↓
Create Account
      ↓
Deposit / Withdraw Funds
      ↓
Store Transactions
      ↓
Track Financial History
      ↓
Generate Account Records
```

---

# 🔒 Security Features

### JWT Authentication

Authenticated routes require a valid JWT token.

### Protected Resources

Users can only access:

* Their own accounts
* Their own transactions
* Their own financial records

### Ownership Validation

Every account and transaction is validated against the authenticated user before access is granted.

### Cookie Security

Authentication data is securely managed through cookies and request validation.

---

# ⚡ Backend Concepts Demonstrated

This project demonstrates several important backend engineering concepts:

### Authentication

* JWT Tokens
* Protected Routes
* Middleware Authorization

### Database Design

* User Relationships
* Account Relationships
* Transaction Relationships

### API Design

* RESTful Architecture
* Resource-Based Routing
* Error Handling

### Business Logic

* Account Management
* Financial Record Tracking
* Transaction Processing

### Security

* Authentication
* Authorization
* Ownership Validation

---

# 🛠️ Tech Stack

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication

* JWT
* Cookies

### Middleware

* Express Middleware
* Cookie Parser

---

# 📦 Environment Variables

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret
```

---

# 📈 Learning Outcomes

This project focuses on practical backend development skills including:

* Authentication Systems
* REST API Design
* Financial Data Modeling
* MongoDB Relationships
* Middleware Architecture
* Route Protection
* Business Logic Separation
* Error Handling
* Scalable Backend Structure

---

# 🎯 Project Level

**Early Advanced Backend Project**

This project goes beyond basic CRUD operations by introducing:

* Authentication & Authorization
* Account Ownership Logic
* Financial Transaction Workflows
* Protected Resources
* Multi-Model Relationships
* Real-World Business Logic

It serves as a strong intermediate-to-advanced backend portfolio project and demonstrates backend concepts commonly used in production systems.

---

# License

This project is available under the MIT License.