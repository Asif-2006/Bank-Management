# 🏦 Bank Management System Backend

A secure RESTful backend for a banking application built using **Node.js**, **Express.js**, and **MongoDB**. This project provides authentication, account management, fund transfers, transaction history, and secure session handling using JWT.

---

## ✨ Features

- 🔐 User Registration & Login
- 🔑 JWT Authentication
- 🚪 Logout with Token Blacklisting
- 🏦 Multiple Bank Account Support
- 💰 Initial Fund Allocation
- 💳 Deposit, Withdraw & Transfer Money
- 📜 Transaction History
- 📈 Account Balance Inquiry
- 📧 Email Notifications
- 🛡️ Password Hashing using bcrypt
- 🌐 RESTful API Design

---

## 🛠 Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT (JSON Web Token)
- bcrypt
- Nodemailer

---

## 📂 Project Structure

```
src/
├── config/
│   └── db.js
├── controllers/
│   ├── account.controller.js
│   ├── auth.controller.js
│   └── transaction.controller.js
├── middleware/
│   └── auth.middleware.js
├── models/
│   ├── account.model.js
│   ├── blacklist.model.js
│   ├── ledger.model.js
│   ├── transaction.model.js
│   └── user.model.js
├── routes/
│   ├── account.routes.js
│   ├── auth.routes.js
│   └── transaction.routes.js
├── services/
│   └── email.service.js
└── app.js

server.js
package.json
```

---

# 🚀 Getting Started

## Clone the Repository

```bash
git clone https://github.com/Asif-2006/Bank-Management.git
cd Bank-Management
```

## Install Dependencies

```bash
npm install
```

## Create a .env File

```env
PORT=3000

MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

EMAIL_USER=your_email

EMAIL_PASS=your_email_password
```

## Run the Server

```bash
npm run dev
```

or

```bash
npm start
```

---

# 📌 API Endpoints

## Authentication

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login user |
| POST | `/api/auth/logout` | Logout user |

---

## Account

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/accounts/` | Create a new bank account |
| GET | `/api/accounts/` | Get all accounts of the logged-in user |
| GET | `/api/accounts/balance/:accountId` | Get account balance |

---

## Transactions

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/transactions/system/initial-funds` | Allocate initial funds |
| POST | `/api/transactions` | Perform a transaction (Deposit / Withdraw / Transfer) |

---

# 🔒 Security

- Password hashing using bcrypt
- JWT Authentication
- Protected Routes
- Token Blacklisting
- Environment Variables
- Input Validation

---

# 📮 Testing

The APIs can be tested using:

- Postman
- Thunder Client
- Insomnia

---

# 👨‍💻 Author

**Asif Khan**

- GitHub: https://github.com/Asif-2006

---

⭐ If you found this project useful, consider giving it a star!