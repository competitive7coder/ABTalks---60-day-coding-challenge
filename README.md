# ⚡ ABTalks — 60-Day Cohort Coding Challenge

A premium, gamified developer accountability hub. Build consistency, unlock streaks, and climb the leaderboard alongside your cohort.

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjson)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?style=for-the-badge&logo=tailwindcss)](https://tailwindcss.com/)
[![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/)

> **Deployment Stack:** React/Vite frontend deployed on **Vercel** with the Node.js/Express backend deployed on **Render**.

---

## 📖 Table of Contents

- [🔗 Live Demo](#-live-demo)
- [🔑 Demo Credentials](#-demo-credentials)
- [🎨 Design System](#-design-system)
- [⚙️ Core Technical Features](#️-core-technical-features)
- [🚀 Tech Stack](#-tech-stack)
- [🛠️ Getting Started](#️-getting-started)
- [🔐 Environment Variables](#-environment-variables)
- [🔌 API Reference](#-api-reference)
- [📁 Project Structure](#-project-structure)
- [📜 Available Scripts](#-available-scripts)
- [📝 Commit Guide](#-commit-guide)
- [📄 License](#-license)

---

## 🔗 Live Demo

- 🌐 **Frontend:** [ABTalks - 60 Days Coding Challenge](https://ab-talks-60-day-coding-challenge-three.vercel.app)
- ⚙️ **Backend API:** [ABTalks API](https://abtalks-60-day-coding-challenge-2.onrender.com)

---

## 🔑 Demo Credentials

The following credentials can be used to test the different user roles in ABTalks.

> ⚠️ These are demo credentials intended for testing and demonstration purposes only.

### 👨‍💼 Admin Account

| Field | Value |
|-------|-------|
| **Email** | rahul@gmail.com |
| **Password** | 123 |
| **Role** | Admin |

### 👨‍🎓 Normal User Account

| Field | Value |
|-------|-------|
| **Email** | ayush@gmail.com |
| **Password** | 123 |
| **Role** | Normal User |

---

## 🎨 Design System

ABTalks is designed with a clean, responsive, and developer-focused interface featuring:

| Feature | Description |
|---------|-------------|
| **📱 Responsive UI** | Optimized for desktop, tablet, and mobile devices to provide a consistent experience across screen sizes. |
| **🔥 Streak-Based Progress** | Visual progress indicators help users track their daily consistency throughout the 60-day challenge. |
| **🏆 Gamified Experience** | Points, rankings, and leaderboard elements encourage users to stay consistent and compete with other participants. |
| **🗺️ Roadmap-Driven Interface** | Structured challenge roadmaps make it easy for users to navigate their daily tasks and track their journey. |
| **📊 Progress Dashboard** | Users can view their challenge progress, completed tasks, current streak, and ranking from a centralized dashboard. |
| **🛠️ Admin Dashboard** | Admin-focused interfaces allow challenge and roadmap management, including creating and modifying daily tasks. |
| **🌌 Code Rain Canvas** | HTML5 canvas particle rain rendering falling binary/ASCII characters in glowing blue and purple tones. |
| **🐚 Live Terminal Shell** | Simulated terminal (`help`, `tracks`, `about`, `start`, `clear`) for querying cohort info and initializing challenges. |
| **🔥 10-Column Heatmap** | Duolingo-style grid calendar using flame emojis (`🔥`) on completed days to showcase consistency. |

---

## ⚙️ Core Technical Features

### 1. 🔐 Authentication & Role-Based Access

- **End-to-End Authentication**: Secure user authentication and protected routes for the platform.
- **Two User Roles**: Supports **Normal Users** and **Admins** with role-based access and permissions.
- **Admin Controls**: Admins can create, update, and manage coding tasks and challenge roadmaps.

### 2. 🗺️ 60-Day Challenge & Roadmaps

- **Pre-Built Roadmaps**: Users can choose from structured roadmaps such as **Frontend, Backend, and Full Stack**.
- **Day-by-Day Progress**: Users follow their selected roadmap and complete tasks sequentially throughout the 60-day challenge.
- **Task Submission**: Users can submit their daily task work and track their challenge progress.

### 3. 🏆 Ranking & Points System

- **Points-Based Ranking**: Users earn points by completing and submitting daily challenges.
- **Leaderboard**: Users are ranked based on their earned points, encouraging consistency and healthy competition.
- **Progress Tracking**: Tracks user activity and challenge completion throughout the 60-day journey.

### 4. 🔒 Verification & Security Engine

- **Anti-Cheat Link Detector**: Automatically validates that submitted repository and post links belong to legitimate `github.com` and `linkedin.com` domains.
- **Duplicate Prevention**: Prevents cheating by ensuring no user can submit the same commit hash or social post URL across multiple days.
- **24-Hour Cooldown**: Enforces a max of one task submission per day with a 2-hour grace window.

### 5. 📱 Responsive User Experience

- **Responsive UI**: Designed to provide a consistent experience across desktop, tablet, and mobile devices.
- **User & Admin Dashboards**: Dedicated interfaces for managing challenges, roadmaps, tasks, submissions, and progress.

---

## 🚀 Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React (v19), React Router DOM (v6), Vite |
| **Styling** | Vanilla CSS, Tailwind CSS (glassmorphic utility classes) |
| **Icons** | Lucide React SVG assets |
| **Backend** | Node.js, Express |
| **Database** | MongoDB (Mongoose ODM) |
| **Session Manager** | Cookie-based JWT tokens |

---

## 🛠️ Getting Started

### Prerequisites

- Node.js (v18+)
- MongoDB local instance or MongoDB Atlas URI

### Installation & Run

**1. Clone the Repository**

```bash
git clone https://github.com/pallab-at-tech/ABTalks---60-day-coding-challenge.git
cd ABTalks---60-day-coding-challenge
```

**2. Backend Server Setup**

```bash
cd server
npm install
# Create a .env file and specify MONGODB_URL, SECRET_KEY_ACCESS_TOKEN, SECRET_KEY_REFRESSH_TOKEN, CLIENT_URL, etc.
npm run dev
```

**3. Frontend Client Setup**

```bash
cd ../client
npm install --legacy-peer-deps
# Create a .env file and specify VITE_BACKEND_URL, etc.
npm run dev
```

The backend runs on **http://localhost:5000** and the frontend on **http://localhost:5173**.

> **Note:** `client/package.json` is misnamed (`"name": "server"`). This does not affect functionality but should be corrected before publishing.

---

## 🔐 Environment Variables

### Server (`server/.env`)

| Variable | Description | Example |
|----------|-------------|---------|
| `MONGODB_URL` | MongoDB connection string | `mongodb://127.0.0.1:27017/abtalks` |
| `SECRET_KEY_ACCESS_TOKEN` | JWT access token signing secret | `your_access_secret` |
| `SECRET_KEY_REFRESSH_TOKEN` | JWT refresh token signing secret | `your_refresh_secret` |
| `CLIENT_URL` | Allowed CORS origin for the frontend | `http://localhost:5173` |

### Client (`client/.env`)

| Variable | Description | Example |
|----------|-------------|---------|
| `VITE_BACKEND_URL` | Backend API base URL | `http://localhost:5000` |

---

## 🔌 API Reference

All routes are served from the backend base URL (e.g. `http://localhost:5000` or the Render deployment).

### Auth

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/sign-up` | — | Register a new user |
| POST | `/sign-in` | — | Login; sets HttpOnly access + refresh cookies |
| POST | `/logout` | — | Clear auth cookies |
| GET | `/refreshToken` | — | Rotate access token |
| GET | `/me` | ✅ | Get current user profile |
| GET | `/leaderboard` | ✅ | Top 10 users by streak |

### Challenge

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/challenge/create` | ✅ | Start a 60-day track |
| GET | `/api/challenge/current` | ✅ | Get active challenge |
| POST | `/api/challenge/submit` | ✅ | Submit a day (repo + commit + LinkedIn) |
| GET | `/api/challenge/submissions/all` | ✅ | List user's submissions |
| GET | `/api/challenge/:day` | ✅ | Get task for a specific day |

### Dashboard & Tasks

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/dashboard` | ✅ | Dashboard aggregate data |
| GET | `/api/tasks` | ✅ + admin | List all roadmap tasks |
| POST | `/api/tasks` | ✅ + admin | Create a roadmap task |
| PUT | `/api/tasks/:id` | ✅ + admin | Update a roadmap task |
| DELETE | `/api/tasks/:id` | ✅ + admin | Delete a roadmap task |

### Admin

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| PUT | `/api/admin/upgrade-role` | ✅ + admin | Promote a user to admin |
| GET | `/api/admin/stats` | ✅ + admin | Platform stats (users, challenges, submissions) |

---

## 📁 Project Structure

```text
ABTalks---60-day-coding-challenge/
├── client/                          # React + Vite frontend (port 5173)
│   ├── index.html
│   ├── vite.config.js
│   ├── postcss.config.js
│   ├── .oxlintrc.json
│   ├── src/
│   │   ├── main.jsx
│   │   ├── App.jsx                  # React Router: /, /dashboard, /day/:dayId, /admin
│   │   ├── App.css
│   │   ├── index.css                # Tailwind v4 + theme & animations
│   │   ├── api.js                   # fetch-based API wrapper
│   │   ├── mockData.js              # static demo data (theme, user, peers, achievements)
│   │   ├── util/
│   │   │   ├── Axios.jsx            # axios instance + refresh-token interceptor
│   │   │   └── SummaryApi.jsx       # auth endpoint map
│   │   └── pages/
│   │       ├── Landing.jsx          # matrix canvas, terminal shell, auth modal
│   │       ├── Dashboard.jsx        # tabs: home / leaderboard / profile
│   │       ├── ChallengeDay.jsx     # day submission form
│   │       └── AdminPanel.jsx       # roadmap CRUD + cohort metrics
│   └── package.json
└── server/                          # Express + Mongoose backend (port 5000)
    ├── index.js                     # app entry, middleware, route mounting
    ├── .env
    ├── config/
    │   └── connectDB.js             # MongoDB + in-memory fallback
    ├── controller/
    │   ├── user.controller.js       # register/login/logout/me/refresh/leaderboard
    │   ├── submission.controller.js # submit + list submissions
    │   ├── challenge.controller.js  # create/get challenge (by day / current)
    │   ├── dashboard.controller.js  # dashboard aggregate data
    │   ├── task.controller.js       # task CRUD
    │   └── admin.controller.js      # upgrade role + platform stats
    ├── middleware/
    │   ├── auth.js                  # JWT verification (access token cookie)
    │   └── admin.js                 # role === 'admin' guard
    ├── model/
    │   ├── user.model.js            # User (streaks, social links, role)
    │   ├── submisson.model.js       # Submission
    │   ├── challenge.model.js       # Challenge + 60-day roadmap
    │   └── task.model.js            # Admin-managed daily tasks
    ├── routes/
    │   ├── challenge.route.js
    │   ├── submission.route.js
    │   ├── dashboard.route.js
    │   ├── task.route.js
    │   └── admin.route.js
    └── util/
        ├── data.js                  # 3×60-day roadmap datasets
        ├── generatedAccessToken.js
        └── generateRefreshToken.js
```

---

## 📜 Available Scripts

No root scripts — work inside `client/` and `server/`.

### Server (`server/`)

| Script | Command |
|--------|---------|
| `dev` | `nodemon index.js` |
| `start` | `node index.js` |

### Client (`client/`)

| Script | Command |
|--------|---------|
| `dev` | `vite` |
| `build` | `vite build` |
| `preview` | `vite preview` |
| `lint` | `oxlint` |

---

## 📝 Commit Guide

If you're working in a shared branch and need to push changes cleanly:

```powershell
git add .
git commit -m "feat: implement premium gamified UI and security validators"
git push origin main
```

To integrate remote edits:

```powershell
git stash -u
git pull origin main
git stash pop
```

To deploy:

```powershell
git push origin main
```

---

## 📄 License

ISC