# 📈 SB Stocks – Stock Trading Application

SB Stocks is a full-stack MERN-based paper trading platform that enables users to practice stock trading using virtual funds. It provides a realistic trading environment where users can buy and sell stocks, manage portfolios, track transactions, and analyze stock performance without any financial risk.

---

## 🚀 Features

- 🔐 Secure User Authentication (JWT)
- 👤 User Registration & Login
- 📊 Dashboard with Portfolio Overview
- 🔍 Search Stocks by Company Name or Symbol
- 💰 Buy & Sell Stocks Using Virtual Funds
- 📁 Portfolio Management
- ⭐ Watchlist Management
- 📜 Transaction History
- 📈 Interactive Stock Charts
- 👨‍💼 Admin Panel for Stock Management
- 📱 Responsive User Interface

---

## 🛠️ Tech Stack

### Frontend
- React.js
- Redux Toolkit
- React Router
- Axios
- Bootstrap / CSS
- Chart.js

### Backend
- Node.js
- Express.js
- JWT Authentication
- bcrypt.js

### Database
- MongoDB
- Mongoose

---

## 📂 Project Structure

```
SB-Stocks/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── services/
│   │   └── App.js
│   └── package.json
│
├── server/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── config/
│   ├── server.js
│   └── package.json
│
├── README.md
└── package.json
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/Mythili369/Stock_Trading_App.git
```

### Navigate to Project

```bash
cd Stock_Trading_App
```

### Install Frontend Dependencies

```bash
cd client
npm install
```

### Install Backend Dependencies

```bash
cd ../server
npm install
```

---

## 🔧 Environment Variables

Create a `.env` file inside the **server** folder.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

---

## ▶️ Run the Application

### Start Backend

```bash
cd server
npm start
```

### Start Frontend

```bash
cd client
npm start
```

Application URLs

Frontend

```
http://localhost:3000
```

Backend

```
http://localhost:5000
```

---

## 📋 Modules

### User Module

- Register
- Login
- Dashboard
- Profile

### Stock Module

- Search Stocks
- View Stock Details
- Stock Charts

### Trading Module

- Buy Stocks
- Sell Stocks
- Virtual Wallet

### Portfolio Module

- Portfolio Management
- Profit/Loss Calculation
- Holdings

### Watchlist Module

- Add Watchlist
- Remove Watchlist

### Admin Module

- Manage Stocks
- Monitor Users

---

## 🔐 Authentication

The application uses

- JSON Web Token (JWT)
- bcrypt Password Encryption

to ensure secure authentication and authorization.

---

## 📊 Future Enhancements

- Live Stock Market API Integration
- AI-Based Stock Recommendations
- Mobile Application
- Email Notifications
- Multi-language Support
- Advanced Portfolio Analytics
- Cloud Deployment (AWS/Azure)

---

## 🎯 Project Objectives

- Learn stock trading without financial risk.
- Simulate real-world stock market trading.
- Improve investment decision-making.
- Provide portfolio analysis using virtual funds.

---

## 👥 Team Members

- Anakapalli V V S S P B Vijaya Varshini (Team Lead)
- Elluri Venkata Reddy
- Ankireddy Gari Jyothika
- Mythili Anisetti
- Hemasree Yarroju

---

## 📄 License

This project is developed for educational purposes as part of the SmartBridge Full Stack Development Program.

---

## ⭐ Acknowledgements

- SmartBridge
- React.js
- Node.js
- Express.js
- MongoDB
- Chart.js
- GitHub
