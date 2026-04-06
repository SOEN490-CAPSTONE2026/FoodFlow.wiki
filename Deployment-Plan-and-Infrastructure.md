# Deployment Plan & Infrastructure — FoodFlow

FoodFlow runs in a **containerized environment** using **Docker Compose**, ensuring all components start and work together consistently on any machine. The system is also deployed to the cloud via **Railway**, with a controlled branching strategy for stable production releases. This document covers local setup, cloud deployment, the release strategy, CI/CD pipeline, and monitoring.

---

## 1. Services & Architecture

FoodFlow is composed of five containerized services, each running in its own container and communicating over a shared Docker network called `foodflow-network`. This modular design allows each component to be built, tested, and updated independently.

| Service | Port | Description |
|---|---|---|
| Frontend (React + Nginx) | `3000` | Serves the web application and handles all client-side routes. |
| Backend (Spring Boot) | `8080` | Exposes the REST API, authentication endpoints, and WebSocket connections. |
| PostgreSQL 15 Database | `5432` | Stores user data, donation information, messages, and system activity logs. |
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

Ask a team member for the required secret values.
```env
# Database
POSTGRES_DB=foodflow
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your-password
DB_HOST=postgres
DB_PORT=5432

# Backend
SERVER_PORT=8080
JWT_SECRET=your-jwt-secret
JWT_EXPIRATION=86400000
CORS_ALLOWED_ORIGINS=http://localhost:3000
FRONTEND_URL=http://localhost:3000

# Frontend
REACT_APP_API_BASE_URL=http://localhost:8080

# Email (Brevo)
BREVO_API_KEY=your-brevo-api-key
BREVO_FROM_EMAIL=noreply@foodflow.com
BREVO_FROM_NAME=FoodFlow
SUPPORT_EMAIL=support@foodflow.com
SUPPORT_PHONE=your-support-phone

# Maps
REACT_APP_GOOGLE_MAPS_API_KEY=your-google-maps-api-key

# Google Calendar Integration
GOOGLE_CALENDAR_CLIENT_ID=your-google-client-id
GOOGLE_CALENDAR_CLIENT_SECRET=your-google-client-secret
GOOGLE_CALENDAR_REDIRECT_URI=http://localhost:8080/api/calendar/oauth/callback

# Stripe Payments
STRIPE_API_KEY=your-stripe-secret-key
STRIPE_WEBHOOK_SECRET=your-stripe-webhook-secret
REACT_APP_STRIPE_PUBLISHABLE_KEY=your-stripe-publishable-key

# Twilio SMS
TWILIO_ACCOUNT_SID=your-twilio-account-sid
TWILIO_AUTH_TOKEN=your-twilio-auth-token
TWILIO_PHONE_NUMBER=your-twilio-phone-number

# AI / OpenAI
OPENAI_API_KEY=your-openai-api-key

# Rate Limiting
RATE_LIMIT_ENABLED=false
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
| Grafana | http://localhost:3001 (admin / admin) |

**5. Stop the environment**
```bash
docker-compose down
```
This stops all running containers while preserving data stored in Docker volumes.

### Docker volumes

| Volume | Purpose |
|---|---|
| `postgres_data` | Persists PostgreSQL database data across container restarts. |
| `grafana_data` | Persists Grafana dashboard configuration and settings. |
| `./backend/logs` | Stores backend application logs on the host machine. |
| `./backend/uploads` | Stores user-uploaded files (e.g., donation images) on the host machine. |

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

## 5. CI/CD Pipeline

FoodFlow uses **GitHub Actions** for continuous integration and automated quality checks. All workflows are defined under `.github/workflows/`.

### 5.1 Main CI pipeline (`ci-cd.yml`)

**Triggers:** Every push to `main` and every pull request targeting `main`.

The pipeline runs three parallel jobs after a shared setup phase:

| Job | Steps |
|---|---|
| `setup` | Checks out code, installs Node.js 20.x, and caches frontend dependencies. |
| `frontend` | Runs linting/formatting validation (`npm run validate`), executes tests with coverage, and uploads coverage and test result artifacts (30-day retention). |
| `backend` | Sets up Java 17 (Temurin), runs all backend tests with JaCoCo coverage via Maven, and uploads coverage and Surefire/Failsafe reports (30-day retention). |

**Failure notifications:** If any job fails, a Discord notification is automatically sent to the team's channel via webhook, including the branch, commit SHA, triggering actor, and a direct link to the failed run.

**Test retry policy:** Backend tests are configured with `rerunFailingTestsCount=2` for both Surefire and Failsafe plugins, reducing flaky test failures in CI.

### 5.2 Weekly coverage enforcement (`weekly-coverage.yml`)

**Triggers:** Every Monday at 7:00 AM UTC, or manually.

Enforces a minimum test coverage threshold of **80%** across both frontend and backend.

| Job | Tool | Report |
|---|---|---|
| Frontend coverage | Jest (lcov + coverage-summary.json) | Uploaded as `frontend-coverage` artifact |
| Backend coverage | JaCoCo (jacoco.csv) | Uploaded as `backend-coverage` artifact |

If either frontend or backend line coverage falls below 80%, the workflow fails and the team is notified. A coverage summary is written to the GitHub Actions step summary for quick review.

### 5.3 Weekly test reports (`test-reports.yml`)

**Triggers:** Every Monday at 9:00 AM UTC, or manually.

Generates human-readable HTML test reports for both frontend and backend, uploaded as GitHub Actions artifacts (30-day retention).

| Artifact | Contents |
|---|---|
| `frontend-html-test-reports` | HTML summary of Jest test suite results + lcov coverage report |
| `backend-html-test-reports` | JaCoCo HTML coverage report + Surefire/Failsafe XML reports |

### 5.4 Monitoring stack verification (`monitoring-deploy.yml`)

**Triggers:** Every Monday at 8:00 AM UTC, or manually.

Spins up the isolated monitoring stack (`monitoring/docker-compose.monitoring.yml`), verifies that both Prometheus and Grafana start and respond to health checks, and validates that Prometheus targets are accessible. Container logs are uploaded as artifacts on failure.

---

## 6. Monitoring & Alerting

FoodFlow uses **Prometheus** for metrics collection and **Grafana** for visualization. The backend exposes metrics via Spring Actuator at `/actuator/prometheus`, scraped by Prometheus every 5 seconds.

### 6.1 Alert rules (`monitoring/alerts.yml`)

The following Prometheus alert rules are configured to detect issues automatically:

| Alert | Condition | Severity |
|---|---|---|
| `HighErrorRate` | HTTP error rate > 5% over 5 minutes | Warning |
| `SlowResponseTime` | P95 API latency > 2 seconds over 2 minutes | Warning |
| `LowDonationCompletionRate` | Donation completion rate < 60% over 5 minutes | Warning |
| `DatabaseConnectionPoolExhaustion` | Active DB connections > 90% of pool max for 2 minutes | Critical |
| `DiskSpaceLow` | Free disk space < 10% for 5 minutes | Critical |
| `HighMemoryUsage` | JVM heap usage > 85% for 5 minutes | Warning |
| `HighAuthFailureRate` | Login failure rate > 10% over 5 minutes | Warning |
| `HighDisputeCreationRate` | Dispute creation rate > 0.5/sec for 10 minutes | Warning |
| `EmailDeliveryFailureRate` | Email failure rate > 10% over 5 minutes | Warning |
| `NotificationFailureRate` | Notification failure rate > 15% over 5 minutes | Warning |
| `LowRecommendationQuality` | High-score recommendations < 30% for 15 minutes | Info |
| `HighClaimCancellationRate` | Claim cancellation rate > 30% over 10 minutes | Warning |
| `WebSocketConnectionIssues` | WebSocket disconnection rate > 1/sec for 5 minutes | Warning |



---

## 7. Summary

FoodFlow's deployment approach prioritizes **reliability, scalability, and progressive testing**. Containerization ensures consistency across environments, Railway provides automated cloud deployment with daily backups, the CI/CD pipeline enforces code quality and coverage thresholds on every commit, and proactive monitoring with 13 alert rules ensures issues are caught before they impact users — from internal prototype to final April handoff.