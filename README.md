# 🔐 SecureAuth — Prodigy InfoTech Task-01

A full-stack **Secure User Authentication System** built with Node.js, Express, MongoDB, and Vanilla JS.

## ✅ Features

| Feature | Implementation |
|---|---|
| User Registration | POST `/api/auth/register` |
| Secure Login | POST `/api/auth/login` |
| JWT Authentication | `jsonwebtoken` with HTTP-only cookies |
| Password Hashing | `bcryptjs` with salt rounds 12 |
| Protected Routes | `protect` middleware |
| Role-Based Access | `restrictTo('admin')` middleware |
| Session Management | JWT stored in HTTP-only cookie |
| Admin Panel | View all users (admin only) |

## 🚀 Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment
```bash
cp .env.example .env
# Edit .env with your MongoDB URI and a strong JWT_SECRET
```

### 3. Start MongoDB
Make sure MongoDB is running locally, or use MongoDB Atlas (update MONGO_URI in .env).

### 4. Run the server
```bash
npm run dev    # with nodemon (auto-reload)
# or
npm start      # production
```

### 5. Open browser
Visit: `http://localhost:3000`

## 📁 Project Structure
```
auth-app/
├── server.js              # Express app entry point
├── .env.example           # Environment variables template
├── models/
│   └── User.js            # Mongoose schema with bcrypt hashing
├── routes/
│   └── auth.js            # Register, login, logout, /me, admin routes
├── middleware/
│   └── auth.js            # JWT protect + restrictTo middleware
└── public/
    └── index.html         # Frontend SPA
```

## 🔗 API Endpoints

| Method | Route | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Create account |
| POST | `/api/auth/login` | Public | Sign in |
| POST | `/api/auth/logout` | Public | Clear cookie |
| GET | `/api/auth/me` | Protected | Get own profile |
| GET | `/api/auth/admin` | Admin only | Admin check |
| GET | `/api/auth/users` | Admin only | List all users |

## 🛠 Tech Stack
- **Backend**: Node.js, Express.js
- **Database**: MongoDB + Mongoose
- **Auth**: JSON Web Tokens (JWT)
- **Security**: bcryptjs, HTTP-only cookies, role-based access
- **Frontend**: Vanilla HTML/CSS/JS (SPA)
