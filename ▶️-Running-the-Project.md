## ▶️ Running the Project

Follow the steps below to run the **Game Tracker MERN application** locally.

---

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Cillianw22/game-tracker.git
cd game-tracker```

###2️⃣ Install Dependencies

Backend (Server)
cd server
npm install

Frontend (Client)
cd ../client
npm install

3️⃣ Configure Environment Variables

Create a .env file inside the server directory:

MONGO_URI=your_mongodb_connection_string
PORT=5000


Make sure MongoDB is running locally or your MongoDB Atlas cluster is accessible.

4️⃣ Start the Backend Server
cd server
npm run dev

The backend will run on:

http://localhost:5000

5️⃣ Start the Frontend Client

Open a new terminal window, then run:

cd client
npm start


The frontend will run on:

http://localhost:3000