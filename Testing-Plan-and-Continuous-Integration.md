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

4. **Run frontend linting and formatting** - Executes `npm run validate` to run both ESLint and Prettier checks, ensuring code quality and formatting consistency.

5. **Run tests** – Executes `npm test` in the `frontend` directory to run automated test suites.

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

FoodFlow uses a multi-container Docker setup to separate services and simplify deployment. Each service runs in its own container, which is connected to a shared network (`foodflow-network`).
The container setup is as follows:
* **foodflow-postgres:** Runs PostgreSQL 15 as the project's database. Configuration is provided through environment variables and persistent storage is handled using a Docker volume (`postgres_data`).
* **foodflow-backend:** The backend container hosts the Spring Boot service and is built using `Dockerfile` in the `backend` directory. Configuration files and logs are mounted as volumes to allow local development and persistent logging.
* **foodflow-frontend:** This container hosts the React frontend application and is built using `Dockerfile` in the `frontend` directory. It uses environment variables, such as `REACT_APP_API_BASE_URL`, and displays the UI on port 3000. It depends on the backend container for API availability.
* **foodflow-prometheus:** Provides application and system monitoring using Prometheus. Configuration files (`prometheus.yml` and `alerts.yml`) are mounted as volumes. Exposes metrics on port 9090.
* **foodflow-grafana:** Visualizes metrics collected by Prometheus. Configured with provisioned dashboards and user settings, and persists data using the grafana_data volume. The Grafana interface is accessible on port 3001.

### Dockerfiles
* **Backend Dockerfile:** Located in the `backend` directory. Packages the Spring Boot application into a runnable JAR.
* **Frontend Dockerfile:** Located in the `frontend` directory. Builds the React application.

### Building and Running Containers
1. **Set environment variables:** Ensure all required environment variables are defined in a .env file in the `foodFlow` directory. These include database credentials, server ports, JWT settings, API keys, and CORS origins.
2. **Build and start containers:** In the project root, run the command `docker-compose up --build`. This command builds the backend and frontend images and starts all the containers.
Containers are automatically connected via the `foodflow-network` and the project will be up and running.

* `docker-compose.yml`: ensures that the backend waits for the database to be healthy before starting, and the frontend waits for the backend to be ready.
* **Volumes:** Persistent storage ensures that database and Grafana data are retained across container restarts.
