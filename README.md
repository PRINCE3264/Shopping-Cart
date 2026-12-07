# 🛒 Shopping Cart – Full-Stack E-Commerce Application

<p align="center">
  <strong>A Modern Shopify-Style E-Commerce Platform</strong><br/>
  <em>Secure Authentication | Product Management | Shopping Cart | Order Processing</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-App%20Router-black?style=for-the-badge&logo=next.js" />
  <img src="https://img.shields.io/badge/TypeScript-Strict-blue?style=for-the-badge&logo=typescript" />
  <img src="https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma" />
  <img src="https://img.shields.io/badge/Authentication-JWT-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Email-Nodemailer-orange?style=for-the-badge&logo=gmail" />
</p>

## 📌 1. Project Overview

Shopping Cart is a full-stack e-commerce web application inspired by modern platforms like Shopify. It provides a complete online shopping experience with secure user authentication, OTP-based email verification, product browsing, shopping cart management, checkout, and order tracking.

The application is developed using Next.js App Router, TypeScript, Prisma ORM, and JWT authentication, with a structured API architecture and database integration.

The primary objective is to build a scalable, responsive, and secure e-commerce platform that demonstrates real-world full-stack development concepts.

## 🚀 2. Key Features

### 🔐 Authentication & User Management
- User registration and login.
- Email-based OTP verification.
- JWT-based authentication.
- Secure password handling.
- Protected application routes.

### 🛍️ Product Management
- Product listing and browsing.
- Individual product details.
- Product information management.
- Dynamic product data retrieval.

### 🛒 Shopping Cart
- Add products to cart.
- Remove products from cart.
- Update product quantities.
- Calculate cart totals.
- Manage cart items.

### 💳 Checkout & Order Management
- Checkout workflow.
- Order creation and processing.
- Order history.
- Order details management.
- User-specific order tracking.

### 📧 Email Notifications
- OTP verification emails.
- Registration-related notifications.
- Order confirmation emails.
- Email communication using Nodemailer.

### 📱 Responsive User Interface
- Modern e-commerce interface.
- Responsive layouts.
- User-friendly navigation.
- Mobile and desktop compatibility.

## 🧑‍💻 3. Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js App Router |
| Programming Language | TypeScript |
| Backend | Next.js API Routes |
| Database | MySQL / PostgreSQL |
| ORM | Prisma ORM |
| Authentication | JWT |
| Verification | Email OTP |
| Email Service | Nodemailer |
| API Testing | Postman |
| Package Manager | npm |
| Version Control | Git & GitHub |

## 🏗️ 4. Project Architecture

The application follows a modular Next.js App Router architecture.

```text
Shopping-Cart/
│
├── app/
│   ├── api/
│   │   ├── auth/
│   │   │   ├── register/
│   │   │   ├── login/
│   │   │   └── verify-otp/
│   │   │
│   │   ├── products/
│   │   ├── cart/
│   │   └── orders/
│   │
│   ├── products/
│   ├── cart/
│   ├── checkout/
│   └── orders/
│
├── lib/
│   ├── prisma.ts
│   └── auth.ts
│
├── prisma/
│   └── schema.prisma
│
├── public/
│
├── .env
├── package.json
├── tsconfig.json
└── README.md
```

## ⚙️ 5. Installation & Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MySQL or PostgreSQL
- Git
- Code Editor (VS Code recommended)

### Step 1: Clone Repository

```bash
git clone https://github.com/PRINCE3264/Shopping-Cart.git
```

### Step 2: Navigate to Project

```bash
cd Shopping-Cart
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root directory.

```env
DATABASE_URL="your_database_connection_url"

JWT_SECRET="your_secure_jwt_secret"

EMAIL_USER="your_email_address"

EMAIL_PASS="your_email_app_password"
```

**Important:** Never commit your `.env` file or expose database credentials, JWT secrets, or email passwords in a public repository.

### Step 5: Generate Prisma Client

```bash
npx prisma generate
```

### Step 6: Run Database Migrations

```bash
npx prisma migrate dev
```

### Step 7: Start Development Server

```bash
npm run dev
```

Open your browser:

```text
http://localhost:3000
```

## 🔌 6. API Documentation

The backend APIs are developed using Next.js App Router.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate user |
| POST | `/api/auth/verify-otp` | Verify email OTP |
| GET | `/api/products` | Retrieve products |
| POST | `/api/cart` | Add item to cart |
| POST | `/api/orders` | Create an order |

**API Testing:** Use Postman to test endpoints, validate responses, and verify authentication workflows.

*Note: The API list represents the documented core endpoints. Additional methods and endpoints depend on the implemented routes.*

## 🔒 7. Security & Data Management

- JWT-based authentication.
- Secure password hashing.
- OTP-based email verification.
- Environment-based configuration.
- Protected API endpoints.
- Prisma ORM for structured database operations.
- User-specific cart and order management.

## 🎯 8. Project Objectives

This project was developed to:

- Understand full-stack development using Next.js.
- Implement secure authentication and OTP verification.
- Build real-world e-commerce business logic.
- Work with relational databases using Prisma ORM.
- Develop RESTful APIs using Next.js App Router.
- Understand shopping cart and order processing workflows.
- Improve frontend and backend development skills.

## 📈 9. Future Enhancements

Potential improvements for future versions:

- Online payment gateway integration.
- Admin dashboard and analytics.
- Product categories and advanced filtering.
- Product reviews and ratings.
- Wishlist functionality.
- Inventory and stock management.
- Discount coupons and promotional offers.
- Shipping and delivery tracking.

## 👨‍💻 10. Developer

**Prince Kumar Vidyarthi**

Full-Stack Developer

**Project:** Shopping Cart – E-Commerce Application

**GitHub Repository:**  
https://github.com/PRINCE3264/Shopping-Cart

---

<p align="center">
  <strong>🛒 Shopping Cart – Making Online Shopping Simple</strong><br/>
  <em>Built with Next.js, TypeScript & Prisma</em>
</p>
