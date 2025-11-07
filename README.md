## FS Project – Setup & Development Guide

This repository contains a Vite + React + TypeScript frontend and a Node.js (Express + TypeScript) API server backed by MongoDB.

- **Frontend**: Vite React app in the repository root (`src/`, `vite.config.ts`)
- **Backend**: Express API in `server/` (TypeScript)
- **Database**: MongoDB (via local install or Docker Compose)

### Prerequisites
- **Node.js** 18+ and **npm**
- **Docker** (optional, recommended for MongoDB)

### Quick Start
1) Start MongoDB (Docker):

```bash
npm run docker:up
```

2) Install dependencies:

```bash
# Frontend (root)
npm install

# Backend
cd server && npm install
```

3) Set environment variables (examples below), then run the apps:

```bash
# Terminal A (API server)
cd server
npm run dev

# Terminal B (frontend)
cd ..
npm run dev
```

- Frontend: http://localhost:5173
- API: http://localhost:3000
- MongoDB: mongodb://localhost:27017

### Environment Variables

Create the following files if you need to override defaults.

Frontend (`.env` in repo root):

```bash
# Defaults to http://localhost:3000 if not set
VITE_API_URL=http://localhost:3000

# Optional, falls back to VITE_API_URL with ws://
VITE_WS_URL=ws://localhost:3000
```

Backend (`server/.env`):

```bash
# Mongo connection (adjust if using auth or different host)
MONGODB_URI=mongodb://localhost:27017/order-pipeline

# API port
PORT=3000

# Self URL used by server-to-server callbacks
API_URL=http://localhost:3000

# Frontend origin for CORS and WebSocket
FRONTEND_URL=http://localhost:5173

# Optional: seed data when running setup-db
# SEED_DATA=true
```

### Database Setup
Indexes and collections are created automatically, but you can explicitly create them (and optionally seed) with:

```bash
cd server
npm run setup-db
```

To run MongoDB with Docker (recommended locally):

```bash
# from project root
npm run docker:up      # starts MongoDB on 27017
npm run docker:logs    # follow MongoDB health logs
# npm run docker:down  # stop
# npm run docker:clean # stop and remove volumes
```

### Common Scripts

Frontend (root `package.json`):

```bash
npm run dev         # start Vite dev server
npm run build       # production build
npm run preview     # preview built assets
npm run test        # run Vitest tests
npm run lint        # run ESLint
```

Backend (`server/package.json`):

```bash
npm run dev         # start API with tsx (watch)
npm run start       # start API once
npm run build       # type-check/compile
npm run setup-db    # create indexes (and optional seed)
```

### Ports & Connectivity
- Frontend dev server: `5173`
- API server: `3000`
- MongoDB: `27017`

If the frontend cannot reach the API, set `VITE_API_URL` in the root `.env` to your API base URL. If you see CORS errors, ensure `FRONTEND_URL` in `server/.env` matches the frontend origin.

### Troubleshooting
- **Cannot connect to API**: Verify the API is running on `PORT` (default 3000) and `VITE_API_URL` is set accordingly.
- **CORS/WebSocket issues**: Ensure `FRONTEND_URL` matches the frontend origin (e.g., `http://localhost:5173`).
- **Mongo connection errors**: Make sure MongoDB is up (`npm run docker:up`) and `MONGODB_URI` points to the correct instance.
- **Windows users**: Run shells as Administrator when needed; ensure ports 27017, 3000, 5173 are free.

### Project Structure (high level)

```
.
├─ src/                # React app
├─ server/             # Express API (TypeScript)
├─ public/             # Static assets
├─ docker-compose.yml  # MongoDB service
└─ README.md
```

### License
Add your license information here. 
