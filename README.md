---

````markdown
# 📚 E-Library

## 📌 Project Overview
The **E-Library** is a digital platform that allows users to browse, search, and borrow books online while providing admins with tools to manage the collection and users.  
It is built with a secure authentication system, RESTful API design, and role-based access control, ensuring a modern and scalable library management solution.

---

## 🚀 Features

### 🔐 Authentication & Authorization

- Passport.js (Local/Credentials + Google OAuth 2.0)
- Role-based access control (User, Admin)
- Protected routes & secure logout
- OAuth token-based session handling

### 📖 Book Management

- Searchable book list
- Borrow books with history tracking
- Detailed book information

### 📊 User Features

- Browse and search digital book collection
- View personal borrowing history
- Responsive design for mobile & desktop

### ⚡ Admin Features

- Add new books to the library
- Edit existing book details
- Remove books from the collection
- Manage users with role-based access

### 🛠 General Features

- RESTful APIs for books, users, and loans
- Secure form input handling
- Role-based navigation menus
- Toast notifications for quick feedback

---

## 🧰 Technology Stack

### Frontend

- **React.js + TypeScript + Redux Toolkit + RTK Query** – Frontend framework & state management
- **React Router v7** – Client-side routing
- **Tailwind CSS v4** – Styling
- **Axios** – Data fetching
- **Radix UI + Lucide Icons** – Modern UI components & icons
- **React Hook Form + Zod** – Form handling & validation
- **Vercel** – Hosting & deployment

### Backend

- **Node.js** – Runtime environment
- **Express.js** – Web framework
- **TypeScript** – Type validation & scalability
- **MongoDB + Mongoose** – Database & schema modeling
- **Passport.js (Local + Google OAuth 2.0)** – Authentication
- **JWT (JSON Web Token)** – Authentication & authorization
- **Bcrypt.js** – Password hashing
- **dotenv** – Environment configuration

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/mdshamim125/e-library-frontend
cd e-library-frontend
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Environment Variables

Create a `.env` file in the root directory and add:

```bash
# Example
VITE_BASE_URL=http://localhost:5000/api/v1
```

(Adjust the URL if using hosted backend.)

### 4️⃣ Run the App

```bash
npm run dev
```

---

## 🌍 Live URL

🔗 **Frontend:** [E-Library Live](https://e-library-frontend-six.vercel.app)

---

## 🔑 Demo Credentials

### Admin

- **Email:** `admin@gmail.com`
- **Password:** `123qaz!Q`

### User

- **Email:** `mdsr9510@gmail.com`
- **Password:** `123qaz!Q`

---
