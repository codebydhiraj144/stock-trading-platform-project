
# 📈 Stock Trading Platform – Zerodha Clone

A full-stack stock trading simulation platform inspired by Zerodha, built using React.js, Node.js, Express.js, and MongoDB. The application allows users to explore stock market data, manage virtual portfolios, monitor holdings, and simulate buy and sell operations.

## 🛠️ Tech Stack

**Frontend**
- React.js
- JavaScript (ES6+)
- React Router
- Axios
- Chart.js
- Material UI / Bootstrap

**Backend**
- Node.js
- Express.js
- RESTful APIs
- Mongoose
- bcryptjs

**Database**
- MongoDB

**Deployment**
- Vercel
- Render

## ✨ Key Features

### 1. User Authentication
- User registration and login functionality.
- Password hashing using bcryptjs.
- User-specific portfolio data retrieval.

### 2. Interactive Trading Dashboard
- Interactive dashboard displaying portfolio information.
- Stock watchlist to monitor selected stocks.
- Holdings and positions management.
- Order history to review simulated transactions.

### 3. Buy and Sell Operations
- Simulated stock buying and selling.
- Interactive Buy/Sell interface.
- Automatic updates to holdings and positions after trading operations.

### 4. Stock Market Data
- Integrated Yahoo Finance API to fetch stock market quotes.
- Fallback price simulation when market data is unavailable.

### 5. Portfolio Analytics
- Portfolio and investment information.
- Interactive charts and profit/loss visualizations using Chart.js.

## 🏗️ Project Structure

```text
Stock-Trading-Platform/
│
├── fronted/          # React landing page
│
├── dashboard/        # Trading dashboard
│
├── backend/          # Node.js and Express backend
│   ├── models/
│   ├── schemas/
│   ├── index.js
│   └── package.json
│
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites
- Node.js
- MongoDB
- Git
- npm

### 1. Clone the Repository

```bash
git clone https://github.com/codebydhiraj144/stock-trading-platform-project.git
cd stock-trading-platform-project
```

### 2. Install and Run Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder and add your configuration:

```env
PORT=3002
MONGO_URL=your_mongodb_connection_string
```

Replace `MONGO_URL` with the exact environment variable name used in your backend code.

Start the backend:

```bash
node index.js
```

### 3. Install and Run Frontend

Open a new terminal:

```bash
cd fronted
npm install
npm start
```

### 4. Install and Run Dashboard

Open another terminal:

```bash
cd dashboard
npm install
npm start

## 📸 Screenshots

### 1. Main Dashboard

### 1. Ma<img width="1888" height="889" alt="Screenshot 2026-02-11 110733" src="https://github.com/user-attachments/assets/5f3a1df7-7496-4a75-9896-06a308d3f02a" />
in Dashboard

### 2. Holdings & Portfolio

<img width="1899" height="872" alt="Screenshot 2026-02-11 110756" src="https://github.com/user-attachments/assets/97cb8c96-b63b-4853-a031-04aa5d956731" />


<img width="1889" height="889" alt="Screenshot 2026-02-11 111946" src="https://github.com/user-attachments/assets/1468ab67-4020-48fc-8509-19029c3d7183" />

###3. orders
<img width="1910" height="875" alt="Screenshot 2026-02-11 110833" src="https://github.com/user-attachments/assets/5bbb5392-631b-4803-b255-5e06b195468c" />

###4. funds

<img width="1905" height="868" alt="Screenshot 2026-02-11 110905" src="https://github.com/user-attachments/assets/8fca6722-2e5d-4e13-96d3-bf0cdec8aaff" />

###5. buy and sell

<img width="1896" height="851" alt="Screenshot 2026-02-11 111641" src="https://github.com/user-attachments/assets/2266a051-6903-4d12-bf31-df2c98cb9109" />



<img width="1895" height="891" alt="Screenshot 2026-02-11 111711" src="https://github.com/user-attachments/assets/c8d87ebb-d022-4c5d-9554-2e8a9471ebf7" />




## 🔮 Future Improvements

- Implement JWT-based authentication and authorization.
- Improve mobile responsiveness.
- Add stronger trading validations and transaction handling.
- Enhance portfolio analytics and stock market visualizations.

## ⚠️ Disclaimer

This project is developed for educational and demonstration purposes. It simulates stock trading and does not execute real financial transactions. Stock prices may use simulated fallback values when external market data is unavailable.

## 👨‍💻 Developer

**Dhiraj Kumar Gupta**

[GitHub Profile](https://github.com/codebydhiraj144)
