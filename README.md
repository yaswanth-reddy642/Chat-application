# 💬 Chat Application – MERN Stack

A full-stack real-time chat application built using the MERN stack with secure authentication, instant messaging, private chat rooms, online user tracking, and WebSocket-based communication using Socket.io.

The application provides seamless real-time interaction with responsive UI, scalable REST APIs, and efficient state management.

---

# 🚀 Features

## 🔐 Authentication & Authorization
- User Registration & Login
- JWT Authentication
- Password Hashing using bcrypt
- Protected Routes
- Secure Session Management

## 💬 Real-Time Messaging
- Instant One-to-One Messaging
- Real-Time Chat using Socket.io
- Typing Indicators
- Message Timestamps
- Auto Scroll to Latest Messages

## 👥 Chat Rooms
- Create Private Chat Rooms
- Join Existing Rooms
- Multiple Active Conversations
- Room-Based Messaging

## 🟢 Online User Tracking
- Detect Online/Offline Users
- Real-Time User Presence
- Active User Status Indicator

## 🎨 Responsive UI
- Mobile Friendly Interface
- Modern Chat Design
- Dynamic Routing
- Smooth User Experience

## ⚡ Backend Features
- RESTful APIs
- MongoDB Database Integration
- Error Handling Middleware
- Scalable Folder Structure

---

# 🛠️ Tech Stack

## Frontend
- React.js
- Axios
- React Router DOM
- Context API / Redux
- CSS / Tailwind CSS

## Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- Socket.io
- JWT
- bcrypt.js

---

# 📂 Project Structure

```bash
chat-application/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── services/
│   │   └── App.js
│
├── server/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   ├── sockets/
│   └── server.js
│
├── .env
├── package.json
└── README.md
---

# 📦 Installation

Before running the project, make sure the following tools are installed on your system:

- Node.js
- npm or yarn
- MongoDB
- Git

## Install Node.js

Download and install Node.js from:

https://nodejs.org/

Verify installation:

```bash
node -v 
npm -v
# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/chat-application.git
