# ▶️ Running the Project

This page explains how to run the **Game Tracker MERN application** locally.

---

## 1️⃣ Clone the Repository

```ruby
git clone https://github.com/Cillianw22/game-tracker.git
cd game-tracker
```

## 2️⃣ Install Dependencies
Backend (Server)

```ruby
cd server
npm install
```

Frontend (Client)
```ruby
cd ../client
npm install
```

## 3️⃣ Configure Environment Variables
Create a .env file inside the server directory:
```ruby
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

## 4️⃣ Start the Backend Server
```ruby
cd server
npm run dev
```
port runs on http://localhost:4000/
## 5️⃣ Start the Frontend Client

Open a new terminal window and run:
```ruby
cd client
npm run dev
```

##6️⃣ Open the Application

Open your browser and go to http://localhost:5173/