# 💰 Taxginie – Personal Finance Management App

Taxginie is a modern full-stack personal finance management application that helps users track income, expenses, and savings efficiently with a clean and intuitive dashboard.

---

## 🚀 Features

- 🔐 User Authentication (Login / Signup)
- 💸 Add, edit, and delete transactions
- 📊 Dashboard with financial overview
- 📈 Income vs Expense tracking
- 💰 Savings rate calculation
- 📅 Filter data (Last 30 days, etc.)
- 📉 Expense breakdown visualization
- 📂 Transaction history management

These features align with core capabilities of modern finance apps like tracking spending, budgeting, and analyzing financial patterns :contentReference[oaicite:0]{index=0}

---

## 🖥️ Tech Stack

### Frontend
- React.js (with Vite)
- TypeScript
- Tailwind CSS
- Chart libraries (for analytics)

### Backend
- Node.js
- Express.js
- MongoDB
- JWT Authentication

---

## 📂 Project Structure

```
TAXGINIE/
│
├── Backend/
│   ├── src/
│   │   ├── controllers/      # Handles request/response logic
│   │   ├── routes/           # API route definitions
│   │   ├── models/           # MongoDB schemas
│   │   ├── middlewares/      # Auth, error handling
│   │   ├── services/         # Business logic
│   │   ├── validators/       # Request validation
│   │   ├── config/           # Config files
│   │   └── app.ts            # Express app setup
│   │
│   ├── package.json
│   ├── tsconfig.json
│   └── .env
│
├── Client/
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/            # Application pages
│   │   ├── hooks/            # Custom hooks
│   │   ├── services/         # API calls
│   │   ├── utils/            # Helper functions
│   │   ├── App.tsx
│   │   └── main.tsx
│   │
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
└── README.md
```


---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/taxginie.git
cd taxginie

## 🔧 Backend Setup

### 1️⃣ Navigate to Backend
```bash
cd Backend
```

### 2️⃣ Install Dependencies
```bash
npm install
```

### 3️⃣ Setup Environment Variables

Create a `.env` file in the Backend folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
NODE_ENV=development
```

### 4️⃣ Run Backend Server
```bash
npm run dev
```

Server runs on:
```
http://localhost:5000
```

---

## 🌐 Frontend Setup

### 1️⃣ Navigate to Client
```bash
cd Client
```

### 2️⃣ Install Dependencies
```bash
npm install
```

### 3️⃣ Run Frontend
```bash
npm run dev
```

App runs on:
```
http://localhost:5173
```

---

## 📊 Dashboard Overview

- 💰 Available Balance
- 📈 Total Income
- 📉 Total Expenses
- 📊 Savings Rate
- 📅 Recent Transactions
- 📉 Expense Breakdown (Charts)

---

## 🔐 Authentication

- JWT-based authentication system
- Secure password hashing using bcrypt
- Protected routes for authorized users
- Login & Signup functionality

---

## 🚀 Future Improvements

- 📱 Improve mobile responsiveness
- 📊 Advanced analytics & reports
- 🔔 Notifications and reminders
- 🧾 Export data (CSV / PDF)
- 🤖 AI-based spending insights

---

## 🤝 Contributing

Contributions are welcome!

### Steps:
1. Fork the repository  
2. Create a new branch  
   ```bash
   git checkout -b feature-name
   ```
3. Make your changes  
4. Commit your changes  
   ```bash
   git commit -m "Added new feature"
   ```
5. Push to your branch  
   ```bash
   git push origin feature-name
   ```
6. Open a Pull Request  

---
