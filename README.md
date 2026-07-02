# ApexScheduler: Production-Grade Distributed Job Scheduler

ApexScheduler is a reliable, high-performance distributed job scheduling platform designed to handle immediate, delayed, and recurring (cron) asynchronous background jobs across multiple worker processes.

This repository is structured as a monorepo consisting of:
- [backend/](file:///C:/Users/reddy/.gemini/antigravity/scratch/distributed-job-scheduler/backend): Node.js + Express API server, WebSocket hub, database migration configuration, and integration tests.
- [worker/](file:///C:/Users/reddy/.gemini/antigravity/scratch/distributed-job-scheduler/worker): Autonomous worker daemon that registers, polls queues, runs concurrent tasks, reports heartbeats, and supports graceful shutdown.
- [frontend/](file:///C:/Users/reddy/.gemini/antigravity/scratch/distributed-job-scheduler/frontend): Single-page React dashboard styled with premium Vanilla CSS featuring real-time state telemetry, queue configuration, and resource tracking.

---

## 1. System Architecture

```mermaid
graph TD
    User([User Dashboard Client]) -- Auth/REST API --> API[Express Backend API Server]
    User -- Real-time Sync --> WS[Socket.io WebSocket Server]
    
    API -- Read/Write --> DB[(SQLite Database via Prisma)]
    API -- Broadcast --> WS
    
    subgraph Background Services
        Sched[Scheduler Daemon] -- Check Delayed & Cron --> DB
    end

    subgraph Distributed Worker Cluster
        W1[Worker Node 1] -- REST Poll / Claim --> API
        W1 -- Heartbeat / Exec Updates --> API
        W2[Worker Node 2] -- REST Poll / Claim --> API
        W2 -- Heartbeat / Exec Updates --> API
    end
```

### Component Details
1. **Express Backend Server**: Exposes endpoints for managing queues, monitoring workers, checking execution logs, and submitting jobs.
2. **WebSocket Server**: Broadcasts job states, worker statistics, and system events to keep active dashboard clients in sync without polling.
3. **Database (SQLite + Prisma)**: SQLite transactions ensure ACID guarantees. The `BEGIN IMMEDIATE TRANSACTION` mechanism is used during polling to prevent duplicate claims.
4. **Scheduler Daemon**: An internal service loop that moves due `SCHEDULED` jobs to `QUEUED` and evaluates recurring cron schedules.
5. **Workers**: Independent client daemons that fetch jobs, run task scripts, monitor native memory/CPU usage, and post execution results.

---

## 2. Entity Relationship (ER) Diagram

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : "contains"
    ORGANIZATION ||--o{ PROJECT : "owns"
    PROJECT ||--o{ QUEUE : "contains"
    USER ||--o{ JOB : "submits"
    QUEUE ||--o{ JOB : "groups"
    RETRY_POLICY ||--o{ QUEUE : "governs"
    JOB ||--o{ JOB_EXECUTION : "logs attempt"
    JOB ||--o{ DEAD_LETTER_QUEUE : "dlq fallback"
    JOB ||--o{ JOB_LOG : "stores output"
    WORKER ||--o{ JOB_EXECUTION : "executes"
    WORKER ||--o{ WORKER_HEARTBEAT : "checks in"
    SCHEDULED_JOB ||--o{ JOB : "spawns"
```

---

## 3. Design Decisions & Trade-Offs

### A. Database Choice: SQLite in WAL Mode
*   **Decision**: SQLite is utilized using Prisma ORM.
*   **Trade-off**: While Postgres is the default choice for large distributed schedulers, it requires dedicated infrastructure hosting. Using SQLite in WAL (Write-Ahead Logging) mode with interactive transactions allows us to run a single-file, zero-dependency local setup that supports ACID transactions. 
*   **Mitigation**: To prevent concurrent database busy locking under high thread counts, the worker claim endpoint runs inside a loop that handles `SQLITE_BUSY` (P2034) with an exponential random backoff.

### B. Worker Claiming: REST API Polling vs. WebSocket/TCP Push
*   **Decision**: Workers poll the backend REST API (`/api/jobs/worker/claim`) rather than receiving pushed tasks via WebSockets.
*   **Trade-off**: WebSockets reduce network overhead but complicate load-balancing, connection dropouts, and backpressure. 
*   **Mitigation**: Polling simplifies worker scaling (workers can boot and claim jobs immediately). We implement a **fast-path poller** inside the worker: if a worker successfully claims a job, it bypasses the polling interval and requests another job immediately. If no job is found, it backs off to a 1-second interval.

### C. Live Updates: Event Logging Hub
*   **Decision**: Every execution event, failure transition, and worker heartbeat is broadcasted via Socket.io to dashboards.
*   **Trade-off**: This adds memory load on the Express backend.
*   **Mitigation**: Broadcasts are fire-and-forget; client side keeps only a maximum of 100 historical event records to prevent UI memory leaks.

---

## 4. API Documentation

### Authentication Routes

#### `POST /api/auth/register`
Creates an Organization, an Admin User, and a default Project containing a standard queue and default retry policy.
*   **Request Body**:
    ```json
    {
      "email": "admin@company.com",
      "password": "password123",
      "organizationName": "Acme Corp"
    }
    ```
*   **Response**: `201 Created` returning JWT token, user details, organization, and project IDs.

#### `POST /api/auth/login`
Authenticates a user and returns a token.
*   **Request Body**:
    ```json
    {
      "email": "admin@company.com",
      "password": "password123"
    }
    ```
*   **Response**: `200 OK` returning JWT token.

---

### Queue & Job Routes

#### `GET /api/queues?projectId={id}`
Lists all queues and aggregates metrics (Running, Queued, Completed, Failed) for each queue.
*   **Headers**: `Authorization: Bearer <token>`
*   **Response**: `200 OK` containing queue list with stat totals.

#### `POST /api/jobs`
Submits a job to a queue. Supports immediate, delayed, or cron scheduling.
*   **Headers**: `Authorization: Bearer <token>`
*   **Request Body**:
    ```json
    {
      "queueId": "queue-uuid-1234",
      "payload": {
        "type": "http_request",
        "url": "https://httpbin.org/get",
        "method": "GET"
      },
      "delaySeconds": 10,
      "cronExpression": "*/10 * * * * *" // Optional: recurring cron schedule
    }
    ```
*   **Response**: `201 Created` returning the Job record.

#### `GET /api/jobs`
Search, pagination, and status-filtering explorer endpoint for dashboard logs.
*   **Query Parameters**: `projectId`, `queueId`, `status`, `search`, `page`, `limit`
*   **Headers**: `Authorization: Bearer <token>`
*   **Response**: `200 OK` with lists and pagination metadata.

#### `POST /api/jobs/:id/retry`
Resets a failed or cancelled job status back to `QUEUED` and schedules it to run immediately. Clears its dead letter queue entry.
*   **Headers**: `Authorization: Bearer <token>`
*   **Response**: `200 OK`

---

### Worker API Routes (Public/Internal)

#### `POST /api/jobs/worker/claim`
Used by worker instances to request jobs. Evaluates concurrency limits of queues and returns the highest priority job.
*   **Request Body**:
    ```json
    {
      "workerId": "worker-uuid-1111",
      "workerName": "Primary Node",
      "concurrencyCapacity": 3
    }
    ```
*   **Response**: `200 OK` returning `{ job: JobRecord, executionId: string }` or `{ job: null }`.

#### `POST /api/workers/heartbeat`
Saves worker health statistics (CPU/Memory load) and resets worker timeout status.
*   **Request Body**:
    ```json
    {
      "workerId": "worker-uuid-1111",
      "workerName": "Primary Node",
      "cpuUsage": 12.5,
      "memoryUsage": 45.2,
      "activeJobsCount": 1
    }
    ```
*   **Response**: `200 OK` returning `{ status: "OK" }`.

---

## 5. Getting Started & Setup Instructions

### Prerequisites
- Node.js (version 18 or higher recommended)
- npm (Node Package Manager)

### Step 1: Install Dependencies
Open three separate terminal windows to run each component, or initialize directories.

In the **Backend** folder:
```bash
cd backend
npm install
npx prisma db push
npx ts-node prisma/seed.ts
```

In the **Worker** folder:
```bash
cd worker
npm install
```

In the **Frontend** folder:
```bash
cd frontend
npm install
```

---

### Step 2: Running the System

#### 1. Start the Backend API & WebSocket Server
```bash
cd backend
npm run dev
```
*(Server starts on `http://localhost:4000`)*

#### 2. Start the Worker Node
```bash
cd worker
npm start
```
*(Starts polling the backend for queue tasks)*

#### 3. Start the Frontend Dashboard
```bash
cd frontend
npm run dev
```
*(Open the console link shown by Vite - usually `http://localhost:5173`)*

---

### Authentication Credentials
You can log in to the dashboard immediately using the seeded default admin profile:
- **Email**: `admin@acme.com`
- **Password**: `password123`

---

## 6. Running Integration Tests

A comprehensive integration test suite verifies:
1. Concurrency limits are strictly respected during claims.
2. Dynamic resource capacity releasing upon execution completions.
3. Queue backoff policy delays (Exponential calculations).

To execute the test suite:
```bash
cd backend
npx ts-node src/tests/integration.ts
```
