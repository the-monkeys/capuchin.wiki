# Running The Project

We support two primary ways of orchestrating the project: via **Docker Compose** or via bare-metal **Native Commands**.

## Method 1: Docker (Recommended)
This approach encapsulates all dependencies (Go, Node.js, Postgres) securely and builds necessary configuration bindings dynamically.

### For Development (Hot-Reloading)
Runs the Go backend mapped natively through Air for hot-schema reload mappings, and the React frontend leveraging fast Vite HMR logic.
```sh
make dev 
# OR
docker compose --env-file .env.example -f compose-dev.yml up --build
```
- **Frontend App**: `http://localhost:5173`
- **Backend API Base**: `http://localhost:8080`

### For Production
Runs a hyper-lean production-ready sequence packaging the Go engine natively in a `scratch` container, and distributing the React codebase over `nginx`.
```bash
make prod
# OR
docker compose --env-file .env -f compose.yml up --build
```

**Shutting Down**
```bash
make down
# OR in active terminal run ctrl+c / cmd+c
```

---

## Method 2: Native (Bare-Metal)
If you wish to debug elements natively in your environment without Docker mapping.

### Prerequisites
1. Installed **Go** (1.24+).
2. Installed **Node.js** + `npm`.
3. An active **PostgreSQL** cluster running locally.

### 1. Database Setup
Ensure that your database respects local bindings via a `.env` payload in the root. Verify `POSTGRES_DB` and `POSTGRES_USER` are correctly initiated locally.

### 2. Running Server (Backend)
```bash
cd backend
go run cmd/server/main.go
# Runs by default on localhost:8080
```

### 3. Running Client (Frontend)
Make sure you ran `npm install` firstly inside the frontend directory.
```bash
cd frontend
npm run dev
# Opens on localhost:5173 natively parsing VITE_API_URL config maps
```