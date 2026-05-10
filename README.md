# Docker Compose Multi-Service Application Lab

This project demonstrates how to build and manage a multi-container application using Docker Compose.

The lab was completed step-by-step by gradually improving the same `docker-compose.yml` file.

---

# Objectives

This project demonstrates:

- Multi-container Docker applications
- Service dependency management
- PostgreSQL integration
- Persistent database storage using volumes
- Health checks for services
- Redis caching integration
- Automatic container restart after Docker daemon restart

---

# Technologies Used

| Service | Image |
|---|---|
| Backend | nginx:latest |
| Frontend | nginx:latest |
| PostgreSQL | postgres:15 |
| Redis | redis:7 |

---

# Project Structure

```text
.
├── docker-compose.yml
├── README.md
└── images/
    ├── backend&frontend.png
    ├── db_health_check.png
    ├── redis_added.png
    ├── after-restart-4-services-running.png
    └── persistent-data-after-restart.png
```

---

# Challenge 1: Launch the Basic App

The first step was creating two services:

- Backend service using Nginx
- Frontend service using Nginx

The frontend service was configured to start only after the backend service using `depends_on`.

---

## Backend and Frontend Running

![Backend and Frontend](images/backend&frontend.png)

---

# Challenge 2: Add PostgreSQL Database

A PostgreSQL database service was added using the `postgres:15` image.

Environment variables were used to configure:

- Database username
- Password
- Database name

---

## PostgreSQL Configuration

```yaml
environment:
  POSTGRES_USER: admin
  POSTGRES_PASSWORD: admin123
  POSTGRES_DB: db-container
```

---

# Challenge 3: Persistent Database Storage

Initially, database data was lost after containers were removed.

To solve this problem, a Docker named volume was added:

```yaml
volumes:
  - postgres_data:/var/lib/postgresql/data
```

This allows PostgreSQL data to remain persistent even after:

```bash
docker compose down
```

---

## Persistent Data Verification

The following screenshot shows that database data still exists after restarting the containers.

![Persistent Data](images/persistent-data-after-restart.png)

---

# Challenge 4: PostgreSQL Health Check

The backend service sometimes started before PostgreSQL was fully ready.

To solve this issue, a health check was added using `pg_isready`.

---

## PostgreSQL Health Check Configuration

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U admin -d db-container"]
  interval: 5s
  timeout: 5s
  retries: 5
```

The backend service waits until PostgreSQL becomes healthy.

---

## Database Health Check

![DB Health Check](images/db_health_check.png)

---

# Challenge 5: Add Redis for Caching

A Redis caching service was added using the `redis:7` image.

A Redis health check was also added using:

```yaml
test: ["CMD", "redis-cli", "ping"]
```

The backend service waits until Redis becomes healthy.

---

## Redis Added Successfully

![Redis Added](images/redis_added.png)

---

# Challenge 6: Automatic Restart After Docker Restart

To ensure production reliability, all services were configured to automatically restart after:

- Docker daemon restart
- System reboot

This was implemented using:

```yaml
restart: always
```

---

# Final docker-compose.yml

```yaml
services:
  backend:
    image: nginx:latest
    ports:
      - "8080:80"
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: always

  frontend:
    image: nginx:latest
    ports:
      - "3001:80"
    depends_on:
      - backend
    restart: always

  db:
    image: postgres:15
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin123
      POSTGRES_DB: db-container
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d db-container"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: always

  redis:
    image: redis:7
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: always

volumes:
  postgres_data:
```

---

# Running the Project

## Start All Services

```bash
docker compose up -d
```

---

## Check Running Containers

```bash
docker compose ps
```

---

# Verifying Persistent Database Storage

## Step 1: Enter PostgreSQL Container

```bash
docker exec -it app-db-1 psql -U admin -d db-container
```

---

## Step 2: Create Table

```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name TEXT
);
```

---

## Step 3: Insert Data

```sql
INSERT INTO students(name)
VALUES
('Rafi'),
('Karim'),
('Sakib'),
('Nabil'),
('Tanvir');
```

---

## Step 4: Verify Data

```sql
SELECT * FROM students;
```

---

## Step 5: Restart Containers

```bash
docker compose down
docker compose up -d
```

---

## Step 6: Verify Data Again

```sql
SELECT * FROM students;
```

The data still exists because of Docker volumes.

---

# Verifying Automatic Restart After Docker Restart

Restart Docker daemon:

```bash
sudo systemctl restart docker
```

Wait a few seconds and check:

```bash
docker compose ps
```

All services automatically restart successfully.

---

## All Services Running After Docker Restart

![Docker Restart](images/after-restart-4-services-running.png)

---

# Access URLs

| Service | URL |
|---|---|
| Backend | http://localhost:8080 |
| Frontend | http://localhost:3001 |

---

# Key Docker Compose Concepts Used

| Feature | Purpose |
|---|---|
| depends_on | Service startup order |
| healthcheck | Verify service readiness |
| volumes | Persistent database storage |
| restart: always | Automatic restart after reboot |
| environment | Configure PostgreSQL |

---

# Learning Outcomes

By completing this lab, the following Docker concepts were learned:

- Docker Compose orchestration
- Multi-container architecture
- Service dependencies
- Health checks
- Persistent volumes
- Redis integration
- PostgreSQL container management
- Automatic restart policies

---

# Conclusion

This lab demonstrates how Docker Compose can be used to manage a complete multi-service application environment efficiently.

The final setup includes:

- Frontend service
- Backend service
- PostgreSQL database
- Redis cache
- Persistent storage
- Health monitoring
- Automatic restart recovery

All services are fully containerized and managed through a single `docker-compose.yml` file.