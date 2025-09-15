# Login/Signup Authentication App

A full-stack authentication system using **React (Vite + Tailwind CSS)** for the frontend and **Node.js (Express.js)** with **MongoDB** for the backend. User authentication is handled using 
**JWT (JSON Web Tokens)** and passwords are securely hashed with **bcrypt**.


## ✅ Features

- User registration (signup) with email and password.
- User login with JWT-based authentication.
- Password hashing using bcrypt for secure storage.
- Token management with JWT for session handling.
- Clean and responsive UI styled with Tailwind CSS.
- Environment configuration using `.env` files.
- Secure backend with CORS support and structured routes.

2. Backend Setup
Navigate to the backend folder:
cd backend

Install dependencies:
npm install

Create a .env file with the following content:
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_secret_key
PORT=5000

Run the backend server:
node index.js

You should see:
MongoDB connected
Server running on port 5000

🔹 3. Frontend Setup
Navigate to the frontend folder:

cd ../frontend
for frontend setup with react vite + tailwind css refer below link
https://tailwindcss.com/docs/installation/using-vite

Create a .env file:
VITE_API_URL=http://localhost:5000/api/auth

Run the frontend:
npm run dev

Open http://localhost:5173 in your browser.
