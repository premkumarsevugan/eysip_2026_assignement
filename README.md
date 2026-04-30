# 🧪 Assignment: Containerized Counter Application (Concurrency Safe)

## 🎯 Note
It is not mandatory to complete the entire assignment for the interview. Please aim to complete as much as possible. The discussion during the interview will be based on your approach, implementation, and progress.

## 🎯 Objective
Build a full-stack application where multiple concurrent requests increment a shared counter stored in a database, ensuring **no increments are lost**.

---

## 🏗️ Requirements

### 1. Architecture
Create a **containerized system** using Docker with the following services:

- Frontend (UI)
- Backend (API)
- Database

All components must run in **separate containers** and communicate over a shared network.

---

### 2. Database
- Use any relational database (e.g., MySQL, PostgreSQL)
- Create a table:

```sql
CREATE TABLE counter (
  id INT PRIMARY KEY,
  value INT NOT NULL
);
```

- Initialize with:

```sql
INSERT INTO counter (id, value) VALUES (1, 0);
```

---

### 3. Backend API
Expose an endpoint:

```
POST /increment
```

Each request must:
- Safely increment the counter by 1
- Return the updated value

⚠️ **Critical Requirement:**
- The system must handle **high concurrency**
- If 1000 requests are sent simultaneously → final counter must be exactly **+1000**
- **No lost updates allowed**

---

### 4. Frontend
Build a simple UI (React, Vue, or plain JavaScript):

- Button: **"Increment Counter"**
- Display current counter value

**Optional:**
- Add a **“Load Test” button** to fire multiple parallel requests

---

### 5. Concurrency Handling
Ensure correctness using good strategy.

📌 Clearly explain your approach in the documentation.

---

### 6. Containerization
- Use Docker for all services
- Provide:
  - `Dockerfile` for frontend
  - `Dockerfile` for backend
  - `docker-compose.yml` to run the entire system

---

### 7. Deliverables
- Source code (GitHub repository)
- Setup instructions
- API documentation
- Explanation of:
  - Concurrency strategy
  - How you tested high-load scenarios

---
