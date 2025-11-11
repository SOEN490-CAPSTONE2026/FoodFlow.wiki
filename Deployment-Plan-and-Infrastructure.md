## 1. Overview

This section outlines how **FoodFlow** is deployed, how its services are organized, and the team’s plan for releasing and testing new versions.  
The system runs in a **containerized environment** using **Docker Compose**, which ensures that all components start and work together consistently on any machine.  
This setup simplifies collaboration, testing, and deployment at every stage of the project.

---

## 2. Deployment Plan

FoodFlow is deployed as a collection of containerized services: the frontend, backend, database, and monitoring tools. Each service runs in its own container and communicates through a shared Docker network called `foodflow`. 

This modular design allows each component to be built, tested, and updated separately without affecting the others. The same setup is used for local development, internal testing, and stakeholder reviews.

### Deployment Overview


| Service | Port | Description |
|---------|------|-------------|
| Frontend (React + Nginx) | `3000` | Serves the web application and handles all client-side routes. |
| Backend (Spring Boot) | `8080` | Exposes the REST API, authentication endpoints, and WebSocket connections. |
| PostgreSQL Database | `5432` | Stores user data, donation information, and system activity logs. |
| Prometheus | `9090` | Collects application metrics and backend performance data. |
| Grafana | `3001` | Displays monitoring dashboards for system visualization. |


### Deployment Steps

**1. Clone the repository**

```bash
git clone https://github.com/SOEN490-CAPSTONE2026/FoodFlow.git
cd FoodFlow
```

**2. Create a `.env` file**

Create a `.env` file in the project root with the following environment variables:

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

**4. Access the application**

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8080 |
| Prometheus Dashboard | http://localhost:9090 |
| Grafana Dashboard | http://localhost:3001 |

**5. Stop the environment**

```bash
docker-compose down
```

This command stops all running containers while preserving data stored in Docker volumes.


---

## 3. Infrastructure Diagram

_A visual diagram of the FoodFlow architecture is added here to illustrate how the frontend, backend, database, and monitoring components interact._

<img width="1105" height="635" alt="Screenshot 2025-11-05 at 12 21 46" src="https://github.com/user-attachments/assets/116753b2-508c-47c4-bd7c-606d92f8755c" />

---

## 4. Release Strategy

FoodFlow’s release plan combines **long-term structured milestones** (aligned with the Capstone schedule) and **short-term iterative testing cycles** (used to refine each release).  
This dual approach ensures steady progress, regular feedback, and continuous improvement from September to April.

---

### 4.1 Project-Wide Release Plan (Full Capstone Timeline)

Throughout the academic year, FoodFlow will progress through multiple controlled releases, expanding its testing audience as stability and functionality improve.  
The first semester focuses on stakeholder validation and small-scale usability testing, while the second semester introduces external beta testers such as **associations and small businesses**, leading to the **final handoff in April**.

| **Phase** | **Planned Period** | **Goals** | **Audience / Focus** |
|------------|--------------------|------------|-----------------------|
| **Stakeholder Release** | *Every two weeks — throughout the project* | Share progress with the stakeholder for feedback and alignment. Validate functionality, dashboard usability, and workflow logic. | Stakeholder (Yovann Pigenet) |
| **Friends & Family Release** | *Ongoing during the first semester* | Conduct informal usability testing with trusted users to identify UI/UX issues, confusing interactions, or visual inconsistencies. | Friends, classmates, and internal testers |
| **Alpha Testing** | *Late first semester to early second semester* | Validate stability and end-to-end flows (posting donations, claiming items, notifications). Ensure the app performs reliably under expected use. | Internal team + stakeholder |
| **Beta Testing** | *Second semester (starting January)* | Extend testing to external users such as food redistribution organizations and local businesses. Evaluate system scalability, real-world reliability, and feedback integration. | Associations, NGOs, small businesses |
| **Full Release** | *Final month before April handoff* | Deliver the final, stable build with complete documentation, performance and validation. | Stakeholder, professors, and reviewers |

**Tools Used for Testing and Tracking:**
- **GitHub Issues** – Track bugs, categorize by severity, and assign fixes.  
- **Google Forms / Surveys** – Collect structured user feedback.  
- **ClickUp Boards** – Organize priorities and testing outcomes.  
- **Grafana & Prometheus** – Monitor backend performance during Beta testing.  
- **Google Docs** – Consolidate qualitative feedback and progress logs.
- **Maze.co** - Conduct usability tests and analyze user interaction data to validate design decisions and improve UX flow.

---

### 4.2 Iterative Testing Cycle (Micro-Level Plan)

In addition to the semester-wide progression, each release will follow a **short-term testing cycle** usually lasting **2–3 weeks per iteration**.  
This ensures each update is validated quickly and efficiently before moving forward.

| **Cycle Phase** | **Duration** | **Purpose** | **Key Deliverables** |
|------------------|--------------|--------------|----------------------|
| **Internal QA Review** | 2–3 days | The team verifies that new features integrate correctly and no regressions appear. | QA checklist, debug notes |
| **Stakeholder Feedback Round** | 2–3 days | Present updates to the stakeholder for approval or adjustments. | Feature validation notes |
| **Friends & Family Testing Round** | 1 week | Gather hands-on usability feedback from non-technical testers using the live app. | Feedback forms, user behavior notes |
| **Bug Fix & Improvement Sprint** | 4–5 days | Apply fixes, refine UI, and improve stability based on collected data. | Updated build, resolved issue log |

Each testing cycle concludes with a brief **retrospective** in our weekly meeting, where the team reviews results, prioritizes next steps, and prepares for the following cycle/sprint.

---

### 4.3 Summary

At the **macro level**, the team follows a clear semester-long roadmap that expands testing from internal validation to real-world usage with community partners.  
At the **micro level**, short 2–3-week testing cycles ensure that every update is measured, reviewed, and improved systematically.  

Ultimately, this structured yet flexible release approach ensures that by the time of the **final April handoff**, FoodFlow is **tested, refined, and ready for real-world deployment**.

---

## 5. Deployment &amp; Infrastructure
### 5.1 Deployment Overview
The **FoodFlow** application is deployed on [Railway](https://railway.app/), a cloud platform that automates builds, deployments, and database hosting.<br>
To maintain greater control over what is deployed, a dedicated branch named `deployment-cd` is used for Continuous Deployment (CD).

Branch | Purpose
-- | --
main | Active development branch used for daily commits, testing, and feature integration.
deployment-cd | Stable deployment branch directly linked to Railway. Only merged from main when a version is ready for production.


**Deployment Flow**
1. Developers work and test in the `main` branch.
2. Once the version is verified and stable, it is manually merged into `deployment-cd`.
3. Railway automatically detects updates on `deployment-cd`, rebuilds, and redeploys the latest version of the app.</ol>
<p>This approach ensures:</p>
<ul>
<li>
<p><strong>Predictable and stable deployments.</strong></p>
</li>
<li>
<p><strong>Separation</strong> between experimental and production-ready code.</p>
</li>
<li>
<p><strong>Easy rollback</strong> to previous versions by reverting the <code inline="">deployment-cd</code> branch to an earlier commit.</p>
</li>
</ul>
<hr>
<h3><strong>5.2 Backup &amp; Rollout Strategy</strong></h3>
<p>Railway provides <strong>automated daily backups</strong> of the PostgreSQL database, ensuring data safety and quick recovery in case of unexpected issues.<br>
These backups serve as the primary disaster recovery mechanism for the current deployment setup.</p>
<p>If a deployment introduces instability or critical bugs:</p>
<ul>
<li>
<p>The team can <strong>revert <code inline="">deployment-cd</code></strong> to the previous stable commit to restore the application.</p>
</li>
<li>
<p>The <strong>most recent Railway database backup</strong> can be restored if necessary.</p>
</li>
</ul>
<h4><strong>Future Improvements</strong></h4>
<ul>
<li>
<p>Implement <strong>automated pre-deployment tests</strong> (via GitHub Actions) to verify builds before merging to <code inline="">deployment-cd</code>.</p>
</li>
<li>
<p>Add <strong>manual approval gates</strong> for production pushes, ensuring stakeholder validation before deployment.</p>
</li>
<li>
<p>Configure <strong>monitoring alerts</strong> in Grafana to notify the team of performance or uptime issues.</p>
</li>
</ul>
<hr>
<h3><strong>5.3 Summary</strong></h3>
<p>By combining Railway’s automated deployment pipeline with a controlled branch structure, FoodFlow achieves:</p>
<ul>
<li>
<p><strong>Reliable, reversible deployments</strong></p>
</li>
<li>
<p><strong>Automated data backups</strong></p>
</li>
<li>
<p><strong>Safe, incremental release cycles</strong></p>
</li>
</ul>
<p>This ensures that new versions are deployed only when stable — minimizing risk while maintaining continuous improvement.</p>
<hr>
<p>Would you like me to also add a short note in this section that links it back to your <strong>Release Strategy</strong> (section 4)?<br>
For example, a one-line reference like:</p>
<blockquote>
<p>“Each deployment corresponds to a validated build from the release cycle described in Section 4.”</p>
</blockquote></body></html>Perfect 👍 — here’s the **Deployment & Infrastructure** section written in clean `.md` (Markdown) format, ready to paste into your GitHub Wiki:

---

## **5. Deployment & Infrastructure**

### **5.1 Deployment Overview**

The **FoodFlow** application is deployed on **[[Railway](https://railway.app/)](https://railway.app)**, a cloud platform that automates builds, deployments, and database hosting.
To maintain greater **control over what is deployed**, a dedicated branch named **`deployment-cd`** is used for Continuous Deployment (CD).

| **Branch**      | **Purpose**                                                                                                          |
| --------------- | -------------------------------------------------------------------------------------------------------------------- |
| `main`          | Active development branch used for daily commits, testing, and feature integration.                                  |
| `deployment-cd` | Stable deployment branch directly linked to Railway. Only merged from `main` when a version is ready for production. |

#### **Deployment Flow**

1. Developers work and test in the `main` branch.
2. Once the version is verified and stable, it is manually merged into `deployment-cd`.
3. Railway automatically detects updates on `deployment-cd`, rebuilds, and redeploys the latest version of the app.

This approach ensures:

* **Predictable and stable deployments.**
* **Separation** between experimental and production-ready code.
* **Easy rollback** to previous versions by reverting the `deployment-cd` branch to an earlier commit.

---

### **5.2 Backup & Rollout Strategy**

Railway provides **automated daily backups** of the PostgreSQL database, ensuring data safety and quick recovery in case of unexpected issues.
These backups serve as the primary disaster recovery mechanism for the current deployment setup.

If a deployment introduces instability or critical bugs:

* The team can **revert `deployment-cd`** to the previous stable commit to restore the application.
* The **most recent Railway database backup** can be restored if necessary.

#### **Future Improvements**

* Implement **automated pre-deployment tests** (via GitHub Actions) to verify builds before merging to `deployment-cd`.
* Add **manual approval gates** for production pushes, ensuring stakeholder validation before deployment.
* Configure **monitoring alerts** in Grafana to notify the team of performance or uptime issues.

---

### **5.3 Summary**

By combining Railway’s automated deployment pipeline with a controlled branch structure, FoodFlow achieves:

* **Reliable, reversible deployments**
* **Automated data backups**
* **Safe, incremental release cycles**

This ensures that new versions are deployed only when stable — minimizing risk while maintaining continuous improvement.


## 6. Future Deployment Plans
- **Security & Scaling:** Later iterations may include HTTPS, load balancing, and user-level access logging.  

---

## 7. Summary

FoodFlow’s deployment plan prioritizes **reliability, scalability, and progressive testing**.  
By combining containerization with an incremental release process, the project ensures that every stage—from prototype to final release—is stable, reviewed, and ready for real-world use.

---