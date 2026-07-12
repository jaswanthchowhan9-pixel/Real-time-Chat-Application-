# ChatSphere — Real-time Chat Application

A production-ready full-stack real-time chat application built with **Socket.IO**, **MongoDB**, **JWT authentication**, and **React**.

## Features

- 🔐 JWT-based authentication (register, login, logout, persistent sessions)
- ⚡ Real-time 1:1 messaging via Socket.IO (with group chat support in the data model)
- 🟢 Live online/offline presence indicators
- ✍️ Typing indicators
- ✅ Message delivered/read receipts
- 🔍 Live user search to start new conversations
- 📱 Responsive UI built with React + Tailwind CSS
- 🛡️ Rate limiting, centralized error handling, password hashing (bcrypt)
- 🗄️ MongoDB persistence via Mongoose (users, conversations, messages)

## Tech Stack

**Backend:** Node.js, Express, Socket.IO, MongoDB, Mongoose, JWT, bcryptjs
**Frontend:** React 18, Vite, Tailwind CSS, Socket.IO client, Axios, React Router, react-hot-toast

## Project Structure

```
realtime-chat-app/
├── backend/
│   ├── config/db.js
│   ├── controllers/          # auth, user, conversation, message logic
│   ├── middleware/           # JWT auth guard, error handler
│   ├── models/                # User, Conversation, Message (Mongoose schemas)
│   ├── routes/                # REST API routes
│   ├── socket/socketHandler.js  # Socket.IO auth + real-time events
│   ├── utils/generateToken.js
│   ├── server.js              # App entrypoint
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── components/        # Sidebar, MessageBubble, MessageInput, TypingIndicator
    │   ├── context/           # AuthContext, SocketContext
    │   ├── pages/              # Login, Register, Chat
    │   ├── services/          # api.js (axios), socket.js
    │   └── App.jsx / main.jsx
    └── .env.example
```

## Setup Instructions

### Prerequisites
- Node.js 18+
- MongoDB running locally, or a MongoDB Atlas connection string

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env
# Edit .env: set MONGO_URI and a strong JWT_SECRET
npm run dev
```
Backend runs on `http://localhost:5000`.

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```
Frontend runs on `http://localhost:5173` (Vite dev server proxies `/api` and `/socket.io` to the backend — see `vite.config.js`).

### 3. Try it out
1. Open two browser windows (or one normal + one incognito) at `http://localhost:5173`.
2. Register two different accounts.
3. Search for the other user by username/email in the sidebar and start chatting — messages, typing indicators, and online status update instantly across both windows.

## REST API Overview

| Method | Endpoint                        | Description                        |
|--------|----------------------------------|-------------------------------------|
| POST   | /api/auth/register              | Register new user                   |
| POST   | /api/auth/login                 | Login, returns JWT                  |
| POST   | /api/auth/logout                | Logout current user                 |
| GET    | /api/auth/me                    | Get current authenticated user      |
| GET    | /api/users?search=               | Search/list users                   |
| PUT    | /api/users/profile               | Update profile                      |
| GET    | /api/conversations               | List my conversations               |
| POST   | /api/conversations               | Create/access a 1:1 conversation    |
| POST   | /api/conversations/group         | Create a group conversation         |
| GET    | /api/messages/:conversationId    | Paginated message history           |
| POST   | /api/messages                    | Send message (REST fallback)        |
| PUT    | /api/messages/:conversationId/read | Mark conversation as read         |

## Socket.IO Events

| Event               | Direction        | Payload                                  |
|----------------------|------------------|--------------------------------------------|
| `conversation:join`  | client → server  | conversationId                           |
| `message:send`       | client → server  | { conversationId, text, attachment }     |
| `message:new`        | server → client  | populated message object                 |
| `typing:start/stop`  | both directions  | { conversationId, userId }               |
| `message:read`       | both directions  | { conversationId, userId }               |
| `presence:update`    | server → client  | { userId, status }                        |

Authentication for sockets is done via a JWT passed in `socket.handshake.auth.token` — enforced in `backend/socket/socketHandler.js` before any connection is accepted.

## Deployment Notes

- Set `NODE_ENV=production`, a strong random `JWT_SECRET`, and your production `CLIENT_URL`/`MONGO_URI` in the backend `.env`.
- Build the frontend with `npm run build` (outputs to `frontend/dist`) and serve statically (e.g. via Nginx, Vercel, or Express `express.static`) pointing API/socket calls at your deployed backend URL.
- Use a managed MongoDB (Atlas) instance in production.
- Put the backend behind HTTPS so `secure` cookies and WSS work correctly.

## Possible Extensions
- File/image upload attachments (schema already supports `attachment` on messages)
- Group chat UI (backend already supports `isGroup` conversations)
- Push notifications, message reactions, message editing/deletion
