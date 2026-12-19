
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
<img width="1912" height="907" alt="Screenshot 2026-12-19 211105" src="https://github.com/user-attachments/assets/a328d4b9-c93a-46a8-9273-ec7e0d98d0da" />

<img width="1902" height="892" alt="Screenshot 2026-12-19 211044" src="https://github.com/user-attachments/assets/555eb7df-115a-49a3-ae11-e6fb29f309a6" />

### 2. Holdings & Portfolio

<img width="1907" height="903" alt="Screenshot 2026-12-19 211225" src="https://github.com/user-attachments/assets/512d2b83-7556-40eb-91dd-f9683b2238d6" />

<img width="1915" height="912" alt="Screenshot 2026-12-19 211240" src="https://github.com/user-attachments/assets/0e846642-70d8-4c7c-bb94-b0bb75398fea" />



###3. orders
<img width="1895" height="910" alt="Screenshot 2026-12-19 211156" src="https://github.com/user-attachments/assets/30933067-bcd6-4fc1-b442-8bd1910026f4" />

###4. buy and sell
<img width="1900" height="890" alt="Screenshot 2026-12-19 211339" src="https://github.com/user-attachments/assets/c0098f99-a8dd-43b9-a193-7180f43bf469" />

<img width="1915" height="908" alt="Screenshot 2026-12-19 211321" src="https://github.com/user-attachments/assets/4ab815cd-74dc-4631-89e7-660160c015db" />

###position
<img width="1896" height="905" alt="Screenshot 2026-12-19 211255" src="https://github.com/user-attachments/assets/0664c441-deb0-4182-a8eb-0d02f1a821c0" />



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
