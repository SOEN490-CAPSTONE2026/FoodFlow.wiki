# Testing Plan and Continuous Integration

## Testing Strategy
Our goal is to ensure that all core logic and endpoints are tested.

### Backend (Spring Boot)
- Unit tests using **JUnit 5** and **Mockito** for mocking dependencies.
- Coverage reports are generated using **JaCoCo**.
- Target coverage: >= 80%

### Frontend (React)
- Unit test using **Jest**.
- Coverage reports are generated using **Clover**.
- Target coverage: >= 80%

### Automated Weekly Coverage Reports
A GitHub Actions pipeline (`.github/workflows/weekly-coverage.yml`) was implemented to automatically generate and upload code coverage reports on a weekly schedule. This allows for consistent visibility into code quality and improved maintainability. The reports generated weekly can be directly accessed from the GitHub Actions artifacts section.

## Continuous Integration
Our project uses **GitHub Actions** to automate building, testing, and monitoring setup. 

The workflow is defined in `.github/workflows/ci-cd.yml` and runs automatically when code is pushed or a pull request is opened.

***

### 1. Setup Job
**Purpose:** Initialize the environment and install dependencies.   
**Runs on:** `ubuntu-latest`

**Steps:**
1. **Checkout code** – Retrieves the project repository.    

2. **Set up Node.js (v20.x)** – Installs Node.js and configures npm caching using `frontend/package-lock.json`.     

3. **Install dependencies** – Runs `npm install` inside the `frontend` directory to install all required packages.

***

### 2. Frontend Job
**Purpose:** Test the frontend application.  
**Depends on:** `setup`   
**Runs on:** `ubuntu-latest`

**Steps:**

1. **Checkout code** – Fetches the repository code.

2. **Set up Node.js (v20.x)** – Same configuration as in setup.

3. **Install dependencies** – Installs all frontend dependencies again to ensure a clean environment.

4. **Run tests** – Executes `npm test` in the `frontend` directory to run automated test suites.

***

### 3. Prometheus & Grafana Job
**Purpose:** Validate the monitoring stack (Prometheus and Grafana) using Docker.   
**Runs on:** `ubuntu-latest`   
**Steps:**
1. **Checkout code** – Retrieves the repository files.

2. **Set up Docker Compose** – Verifies Docker and Docker Compose versions.

3. **Start Prometheus and Grafana:**    
   * Creates a Docker network (`foodflow-ci`).   
   * Runs a Prometheus container using `monitoring/prometheus.yml`.   
   * Runs a Grafana container with admin credentials and disabled sign-up.   

4. **Wait for Prometheus health check** – Polls `http://localhost:9090/-/ready` up to 10 times until ready.

5. **Wait for Grafana health check** – Polls `http://localhost:3001/api/health` until Grafana is ready.

6. **Verify Prometheus targets** – Calls `http://localhost:9090/api/v1/targets` to confirm Prometheus is monitoring correctly.

***

### Key Features
* **Multi-job pipeline:** Separates setup, testing, and monitoring steps for clarity and modularity.
* **npm caching:** Speeds up builds by reusing cached dependencies.
* **Docker-based monitoring validation:** Ensures Prometheus and Grafana configurations are functional
* **Health checks:** Loops confirm that containers are healthy before continuing.

## Containerization