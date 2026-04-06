# Deployment Plan & Infrastructure — FoodFlow

FoodFlow runs in a **containerized environment** using **Docker Compose**, ensuring all components start and work together consistently on any machine. The system is also deployed to the cloud via **Railway**, with a controlled branching strategy for stable production releases. This document covers local setup, cloud deployment, the release strategy, and future plans.

---

## 1. Services & Architecture

FoodFlow is composed of five containerized services, each running in its own container and communicating over a shared Docker network called `foodflow`. This modular design allows each component to be built, tested, and updated independently.

| Service | Port | Description |
|---|---|---|
| Frontend (React + Nginx) | `3000` | Serves the web application and handles all client-side routes. |
| Backend (Spring Boot) | `8080` | Exposes the REST API, authentication endpoints, and WebSocket connections. |
| PostgreSQL Database | `5432` | Stores user data, donation information, and system activity logs. |
| Prometheus | `9090` | Collects application metrics and backend performance data. |
| Grafana | `3001` | Displays monitoring dashboards for system visualization. |

### Infrastructure diagram

_A visual diagram illustrating how the frontend, backend, database, and monitoring components interact._

<img width="1105" height="635" alt="FoodFlow infrastructure diagram" src="https://github.com/user-attachments/assets/116753b2-508c-47c4-bd7c-606d92f8755c" />

---

## 2. Local Setup

### Prerequisites
- Docker and Docker Compose installed on your machine.

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/SOEN490-CAPSTONE2026/FoodFlow.git
cd FoodFlow
```

**2. Create a `.env` file in the project root**
```env
POSTGRES_DB=foodflow
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
DB_HOST=postgres
DB_PORT=5432
SERVER_PORT=8080
REACT_APP_API_BASE_URL=http://localhost:8080
REACT_APP_GOOGLE_MAPS_API_KEY=your-google-maps-api-key
```

**3. Build and start the containers**
```bash
docker-compose up --build
```

**4. Access the services**

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8080 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3001 |

**5. Stop the environment**
```bash
docker-compose down
```
This stops all running containers while preserving data stored in Docker volumes.

---

## 3. Cloud Deployment (Railway)

The live application is deployed on **[Railway](https://railway.app/)**, a cloud platform that automates builds, deployments, and database hosting.

> **Live URL:** http://foodflow-app.com/

### Branch strategy

To maintain control over what reaches production, a dedicated `deployment-cd` branch is used.

| Branch | Purpose |
|---|---|
| `main` | Active development — daily commits, testing, and feature integration. |
| `deployment-cd` | Stable production branch linked to Railway. Only merged from `main` when a version is ready for deployment. |

### Deployment flow

1. Developers work and test on `main`.
2. Once a version is verified and stable, it is manually merged into `deployment-cd`.
3. Railway automatically detects the update, rebuilds, and redeploys the latest version.

This ensures predictable deployments, a clear separation between experimental and production-ready code, and easy rollback by reverting `deployment-cd` to a previous commit.

### Backup & rollback strategy

Railway provides **automated daily backups** of the PostgreSQL database. In the event of instability or a critical bug:

- Revert `deployment-cd` to the previous stable commit to restore the application.
- Restore the most recent Railway database backup if data recovery is needed.

---

## 4. Release Strategy

FoodFlow's release plan combines **semester-wide milestones** aligned with the Capstone schedule and **short iterative testing cycles** used to validate each update. This dual approach ensures steady progress, regular feedback, and continuous improvement from September to April.

### 4.1 Project-wide release plan

| Phase | Planned Period | Goals | Audience |
|---|---|---|---|
| **Stakeholder release** | Every two weeks throughout the project | Share progress, validate functionality, dashboard usability, and workflow logic. | Stakeholder (Yovann Pigenet) |
| **Friends & family release** | Ongoing during the first semester | Informal usability testing to identify UI/UX issues and visual inconsistencies. | Friends, classmates, internal testers |
| **Alpha testing** | Late first semester to early second semester | Validate stability and end-to-end flows (posting donations, claiming items, notifications). | Internal team + stakeholder |
| **Beta testing** | Second semester (starting January) | Extend to external users; evaluate scalability, real-world reliability, and integrate feedback. | Associations, NGOs, small businesses |
| **Full release** | Final month before April handoff | Deliver the final stable build with complete documentation and performance validation. | Stakeholder, professors, and reviewers |

**Tools used:**

| Tool | Purpose |
|---|---|
| GitHub Issues | Track bugs, categorize by severity, and assign fixes. |
| Google Forms | Collect structured user feedback. |
| ClickUp | Organize priorities and testing outcomes. |
| Grafana & Prometheus | Monitor backend performance during beta testing. |
| Google Docs | Consolidate qualitative feedback and progress logs. |
| Maze.co | Conduct usability tests and analyze user interaction data. |

### 4.2 Iterative testing cycle

Each release follows a **2–3 week testing cycle** to validate updates quickly before moving forward.

| Phase | Duration | Purpose | Key Deliverables |
|---|---|---|---|
| **Internal QA review** | 2–3 days | Verify new features integrate correctly and no regressions appear. | QA checklist, debug notes |
| **Stakeholder feedback round** | 2–3 days | Present updates for approval or adjustments. | Feature validation notes |
| **Friends & family testing** | 1 week | Gather hands-on usability feedback from non-technical testers. | Feedback forms, user behavior notes |
| **Bug fix & improvement sprint** | 4–5 days | Apply fixes, refine UI, and improve stability. | Updated build, resolved issue log |

Each cycle concludes with a brief **retrospective** in the team's weekly meeting, reviewing results and preparing for the next sprint.

---

## 5. Future Plans

- Add **HTTPS** for encrypted communication in production.
- Introduce **load balancing** to handle increased traffic as the user base grows.
- Implement **user-level access logging** for finer-grained security and audit trails.

---

## 6. Summary

FoodFlow's deployment approach prioritizes **reliability, scalability, and progressive testing**. Containerization ensures consistency across environments, Railway provides automated cloud deployment with daily backups, and the structured release process ensures every update is reviewed and validated before reaching production — from internal prototype to final April handoff.